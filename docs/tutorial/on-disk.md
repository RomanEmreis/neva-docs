---
sidebar_position: 3
title: Notes on disk
description: The notes in a JSON file that a crash cannot corrupt and several servers can share, ids that are never reused, a forget tool, and errors the model can read.
---

# Notes on disk

A memory that ends with the process is not much of one. This chapter keeps the
notes in a JSON file that every call reads and every change writes. It also
adds `forget`, for a note that turned out wrong, and with it the first tool
that can fail.

The file has to survive more than a restart. A host starts a server for each
session, so two sessions open at once are two `memo` processes on the same
file, and a note one of them saves must not be lost when the other saves its
own.

## The file

Add `serde_json` to the dependencies, to read and write the file:

```toml title="Cargo.toml"
[dependencies]
neva = { version = "0.10", features = ["server-full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tokio = { version = "1", features = ["full"] }
```

The file holds the notes and the last id handed out. A new note gets the id
after it, so an id is never handed out twice, even once the newest note is
forgotten: a model that remembers "note 2" from an older conversation cannot
reach a different fact by it.

```rust
/// What the file holds: the notes, and the last id handed out.
#[derive(Default, Serialize, Deserialize)]
struct Store {
    last_id: u64,
    notes: Vec<Note>,
}
```

`Memory` keeps only the path. Nothing of the notes stays in the process
between calls: every call reads the file, so it sees what another server saved
a moment ago. `open` reads the file once, so that a file that is not valid JSON
stops the server at startup rather than failing every call:

```rust
/// The notes, kept in a JSON file that several servers can share.
struct Memory {
    path: PathBuf,
}
```

```rust
    /// Opens the notes in `path`. The file is created with the first note.
    fn open(path: impl Into<PathBuf>) -> io::Result<Self> {
        let memory = Self { path: path.into() };
        // Fail now, not on the first call, on a file that cannot be read.
        memory.load()?;
        Ok(memory)
    }
```

## Several servers, one file

Reading the file, adding a note and writing it back must happen as one step:
if another server saved its note in between, writing back would drop it. A
`Mutex` cannot ensure that, since it lives in one process. A lock on a file
can: [`File::lock`](https://doc.rust-lang.org/std/fs/struct.File.html#method.lock)
takes an exclusive lock that every process on the machine respects, and
`lock_shared` a lock that readers share with each other but not with a writer.

```rust
    /// Locks `<name>.lock` next to the file: exclusively to change the notes,
    /// shared to read them. Every server on the same file takes the same
    /// lock, so none of them reads a half-written file or writes over a note
    /// another has just saved. The lock is released when the `File` drops.
    fn lock(&self, exclusive: bool) -> io::Result<File> {
        let lock = File::options()
            .create(true)
            .truncate(false)
            .write(true)
            .open(self.path.with_extension("lock"))?;
        if exclusive {
            lock.lock()?;
        } else {
            lock.lock_shared()?;
        }
        Ok(lock)
    }
```

The lock is on a file of its own, `memo.lock` next to `memo.json`, because
`memo.json` itself is replaced on every save, and a lock on the old file would
not hold the new one.

`load` reads the store, or starts with an empty one when the file does not
exist yet, which is the case on the first run. `save` writes it to a temporary
file next to the real one, then renames it over the real one. A rename within
one directory replaces the file in one step, so a crash halfway through a
write leaves the old file whole instead of half a new one:

```rust
    /// Reads the file, or an empty store if it does not exist yet.
    fn load(&self) -> io::Result<Store> {
        match fs::read(&self.path) {
            Ok(bytes) => Ok(serde_json::from_slice(&bytes)?),
            Err(err) if err.kind() == io::ErrorKind::NotFound => Ok(Store::default()),
            Err(err) => Err(err),
        }
    }
```

```rust
    /// Writes `store` to a temporary file and renames it over the old one,
    /// so that a crash halfway leaves the old file whole.
    fn save(&self, store: &Store) -> io::Result<()> {
        let tmp = self.path.with_extension("tmp");
        fs::write(&tmp, serde_json::to_vec_pretty(store)?)?;
        fs::rename(&tmp, &self.path)
    }
```

`remember` holds the exclusive lock from reading the store to writing it, so
no other server can save in between:

```rust
    fn remember(&self, text: String, tags: Vec<String>) -> io::Result<Note> {
        let _lock = self.lock(true)?;
        let mut store = self.load()?;
        store.last_id += 1;
        let note = Note { id: store.last_id, text, tags };
        store.notes.push(note.clone());
        self.save(&store)?;
        Ok(note)
    }
```

`recall` only reads, so it takes the shared lock, and many recalls run at
once:

```rust
    fn recall(&self, query: &str) -> io::Result<Vec<Note>> {
        let words: Vec<String> = query.split_whitespace().map(str::to_lowercase).collect();
        let _lock = self.lock(false)?;
        let store = self.load()?;
        Ok(store
            .notes
            .into_iter()
            .rev()
            .filter(|note| words.is_empty() || words.iter().any(|word| note.mentions(word)))
            .collect())
    }
```

`forget` is `remember` in reverse, and returns `None` for an id it does not
have:

```rust
    /// Removes note `id`, and returns it; `None` if there is no such note.
    fn forget(&self, id: u64) -> io::Result<Option<Note>> {
        let _lock = self.lock(true)?;
        let mut store = self.load()?;
        let Some(at) = store.notes.iter().position(|note| note.id == id) else {
            return Ok(None);
        };
        let note = store.notes.remove(at);
        self.save(&store)?;
        Ok(Some(note))
    }
```

The file is plain JSON, which you can read and edit by hand while no server is
running:

```json title="memo.json"
{
  "last_id": 1,
  "notes": [
    {
      "id": 1,
      "text": "The user prefers tabs over spaces",
      "tags": [
        "style"
      ]
    }
  ]
}
```

## Tools that can fail

A tool that returns `Result<_, Error>` can fail, and `?` turns an
`io::Error` into neva's `Error`. For a tool, a failure is not a protocol error:
the call succeeds, with a result marked `isError` that carries the message,
so the model can read what went wrong and try something else. See
[Error Handling](../mcp-server/error-handling).

```rust
#[tool(blocking, descr = "Saves a fact worth keeping between conversations: \
    a preference, a decision, a name. Tags are single words to find it by later.")]
fn remember(memory: Dc<Memory>, text: String, tags: Option<Vec<String>>) -> Result<String, Error> {
    let note = memory.remember(text, tags.unwrap_or_default())?;
    Ok(format!("Remembered as note {}.", note.id))
}
```

`blocking` is new as well. Every tool now reads a file with `std::fs`, and may
wait for another server's lock, which blocks the thread; `blocking` runs the
handler on Tokio's blocking pool, so that the runtime's own threads keep
serving other requests meanwhile. See [Handler shapes](../mcp-server/handlers).
`recall` takes it too, and can fail now:

```rust
#[tool(blocking, descr = "Finds saved notes that mention any word of the query \
    or carry it as a tag, newest first. An empty query returns every note.")]
fn recall(memory: Dc<Memory>, query: String) -> Result<Json<Recalled>, Error> {
    Ok(Json(Recalled { notes: memory.recall(&query)? }))
}
```

`forget` answers an id it does not know with an error the model can act on:

```rust
#[tool(blocking, descr = "Deletes a saved note by its id, for a fact that is \
    wrong or no longer true.")]
fn forget(memory: Dc<Memory>, id: u64) -> Result<String, Error> {
    match memory.forget(id)? {
        Some(note) => Ok(format!("Forgot note {}: {}", note.id, note.text)),
        None => Err(Error::new(ErrorCode::InvalidParams, format!("there is no note {id}"))),
    }
}
```

## The path

The server takes the file's path as its first argument, `memo.json` in the
working directory when there is none. A host starts the server from a
directory of its own choosing, so the last chapter passes an absolute path.

```rust
#[tokio::main]
async fn main() {
    let path = std::env::args().nth(1).unwrap_or_else(|| "memo.json".into());
    let memory = match Memory::open(&path) {
        Ok(memory) => memory,
        Err(err) => {
            eprintln!("memo: cannot read {path}: {err}");
            std::process::exit(1);
        }
    };
    app(memory).run().await;
}
```

## Try it

Each test opens a file of its own in the temporary directory, so that tests
running in parallel do not share notes:

```rust
    /// A memory in a file of its own, removed first if an earlier run left it.
    fn memory(name: &str) -> Memory {
        let path = std::env::temp_dir().join(format!("memo-test-{name}.json"));
        let _ = fs::remove_file(&path);
        Memory::open(path).unwrap()
    }
```

Five tests now. Tags travel through `remember` and are found by `recall`;
notes saved by one server are there for the next one that opens the file;
`forget` with an unknown id is a tool error, not a failed call; an id is not
handed out again after its note is forgotten; and two servers on one file both
keep their notes:

```rust
    #[tokio::test]
    async fn ids_are_never_reused() {
        let client = TestClient::connect(app(memory("ids"))).await.unwrap();
        client.tools().call("remember", [("text", "The API key rotates monthly")]).await.unwrap();
        client.tools().call("remember", [("text", "The API key rotates weekly")]).await.unwrap();
        client.tools().call("forget", [("id", 2)]).await.unwrap();

        let saved = client.tools().call("remember", [("text", "Logs are kept 30 days")]).await.unwrap();
        println!("remember -> {}", text(&saved));
        assert_eq!(text(&saved), "Remembered as note 3.");

        client.shutdown().await.unwrap();
    }
```

```rust
    #[tokio::test]
    async fn two_servers_share_one_file() {
        let first = memory("shared");
        let second = Memory::open(&first.path).unwrap();
        let a = TestClient::connect(app(first)).await.unwrap();
        let b = TestClient::connect(app(second)).await.unwrap();

        a.tools().call("remember", [("text", "Staging deploys need a ticket")]).await.unwrap();
        b.tools().call("remember", [("text", "Production deploys need two reviews")]).await.unwrap();

        let found = a.tools().call("recall", [("query", "deploys")]).await.unwrap();
        println!("recall   -> {}", text(&found));
        assert!(text(&found).contains("ticket") && text(&found).contains("reviews"));

        a.shutdown().await.unwrap();
        b.shutdown().await.unwrap();
    }
```

`serde_json`'s `json!` passes arguments of different types in one call, as in
`remembers_and_recalls`, which saves a note with tags.

```bash
cargo test -- --nocapture --test-threads=1
```

```text
running 5 tests
test tests::forgetting_a_missing_note_is_a_tool_error ... forget   -> is_error: true, there is no note 42
ok
test tests::ids_are_never_reused ... remember -> Remembered as note 3.
ok
test tests::notes_outlive_the_server ... recall   -> {"notes":[{"id":1,"tags":[],"text":"Deploys go out on Tuesdays"}]}
ok
test tests::remembers_and_recalls ... remember -> Remembered as note 1.
recall   -> {"notes":[{"id":1,"tags":["style"],"text":"The user prefers tabs over spaces"}]}
ok
test tests::two_servers_share_one_file ... recall   -> {"notes":[{"id":2,"tags":[],"text":"Production deploys need two reviews"},{"id":1,"tags":[],"text":"Staging deploys need a ticket"}]}
ok

test result: ok. 5 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.74s
```

`--test-threads=1` only keeps the printed lines of one test together.
`forget` came back `Ok` with `is_error` set: the host shows the model the
message, and the conversation goes on. The note saved after `forget(2)` is
note 3, and the server that saved "Staging deploys need a ticket" finds the
note the other server saved after it.

## The whole program

<details>
<summary>src/main.rs</summary>

```rust compile features="server-full" title="src/main.rs"
use neva::prelude::*;
use serde::{Deserialize, Serialize};
use std::{
    fs::{self, File},
    io,
    path::PathBuf,
};

/// One thing worth keeping.
#[json_schema(serde)]
#[derive(Clone)]
struct Note {
    id: u64,
    text: String,
    tags: Vec<String>,
}

impl Note {
    /// Whether `word`, already lowercase, is in the text or is one of the tags.
    fn mentions(&self, word: &str) -> bool {
        self.text.to_lowercase().contains(word)
            || self.tags.iter().any(|tag| tag.to_lowercase() == word)
    }
}

/// The notes found for a query, newest first.
#[json_schema(serde)]
struct Recalled {
    notes: Vec<Note>,
}

/// What the file holds: the notes, and the last id handed out.
#[derive(Default, Serialize, Deserialize)]
struct Store {
    last_id: u64,
    notes: Vec<Note>,
}

/// The notes, kept in a JSON file that several servers can share.
struct Memory {
    path: PathBuf,
}

impl Memory {
    /// Opens the notes in `path`. The file is created with the first note.
    fn open(path: impl Into<PathBuf>) -> io::Result<Self> {
        let memory = Self { path: path.into() };
        // Fail now, not on the first call, on a file that cannot be read.
        memory.load()?;
        Ok(memory)
    }

    /// Locks `<name>.lock` next to the file: exclusively to change the notes,
    /// shared to read them. Every server on the same file takes the same
    /// lock, so none of them reads a half-written file or writes over a note
    /// another has just saved. The lock is released when the `File` drops.
    fn lock(&self, exclusive: bool) -> io::Result<File> {
        let lock = File::options()
            .create(true)
            .truncate(false)
            .write(true)
            .open(self.path.with_extension("lock"))?;
        if exclusive {
            lock.lock()?;
        } else {
            lock.lock_shared()?;
        }
        Ok(lock)
    }

    /// Reads the file, or an empty store if it does not exist yet.
    fn load(&self) -> io::Result<Store> {
        match fs::read(&self.path) {
            Ok(bytes) => Ok(serde_json::from_slice(&bytes)?),
            Err(err) if err.kind() == io::ErrorKind::NotFound => Ok(Store::default()),
            Err(err) => Err(err),
        }
    }

    /// Writes `store` to a temporary file and renames it over the old one,
    /// so that a crash halfway leaves the old file whole.
    fn save(&self, store: &Store) -> io::Result<()> {
        let tmp = self.path.with_extension("tmp");
        fs::write(&tmp, serde_json::to_vec_pretty(store)?)?;
        fs::rename(&tmp, &self.path)
    }

    fn remember(&self, text: String, tags: Vec<String>) -> io::Result<Note> {
        let _lock = self.lock(true)?;
        let mut store = self.load()?;
        store.last_id += 1;
        let note = Note { id: store.last_id, text, tags };
        store.notes.push(note.clone());
        self.save(&store)?;
        Ok(note)
    }

    fn recall(&self, query: &str) -> io::Result<Vec<Note>> {
        let words: Vec<String> = query.split_whitespace().map(str::to_lowercase).collect();
        let _lock = self.lock(false)?;
        let store = self.load()?;
        Ok(store
            .notes
            .into_iter()
            .rev()
            .filter(|note| words.is_empty() || words.iter().any(|word| note.mentions(word)))
            .collect())
    }

    /// Removes note `id`, and returns it; `None` if there is no such note.
    fn forget(&self, id: u64) -> io::Result<Option<Note>> {
        let _lock = self.lock(true)?;
        let mut store = self.load()?;
        let Some(at) = store.notes.iter().position(|note| note.id == id) else {
            return Ok(None);
        };
        let note = store.notes.remove(at);
        self.save(&store)?;
        Ok(Some(note))
    }
}

#[tool(blocking, descr = "Saves a fact worth keeping between conversations: \
    a preference, a decision, a name. Tags are single words to find it by later.")]
fn remember(memory: Dc<Memory>, text: String, tags: Option<Vec<String>>) -> Result<String, Error> {
    let note = memory.remember(text, tags.unwrap_or_default())?;
    Ok(format!("Remembered as note {}.", note.id))
}

#[tool(blocking, descr = "Finds saved notes that mention any word of the query \
    or carry it as a tag, newest first. An empty query returns every note.")]
fn recall(memory: Dc<Memory>, query: String) -> Result<Json<Recalled>, Error> {
    Ok(Json(Recalled { notes: memory.recall(&query)? }))
}

#[tool(blocking, descr = "Deletes a saved note by its id, for a fact that is \
    wrong or no longer true.")]
fn forget(memory: Dc<Memory>, id: u64) -> Result<String, Error> {
    match memory.forget(id)? {
        Some(note) => Ok(format!("Forgot note {}: {}", note.id, note.text)),
        None => Err(Error::new(ErrorCode::InvalidParams, format!("there is no note {id}"))),
    }
}

fn app(memory: Memory) -> App {
    App::new()
        .with_options(|opt| opt
            .with_stdio()
            .with_name("memo")
            .with_version(env!("CARGO_PKG_VERSION")))
        .add_singleton(memory)
}

#[tokio::main]
async fn main() {
    let path = std::env::args().nth(1).unwrap_or_else(|| "memo.json".into());
    let memory = match Memory::open(&path) {
        Ok(memory) => memory,
        Err(err) => {
            eprintln!("memo: cannot read {path}: {err}");
            std::process::exit(1);
        }
    };
    app(memory).run().await;
}

#[cfg(test)]
mod tests {
    use super::*;
    use neva::testing::TestClient;
    use serde_json::json;

    /// A memory in a file of its own, removed first if an earlier run left it.
    fn memory(name: &str) -> Memory {
        let path = std::env::temp_dir().join(format!("memo-test-{name}.json"));
        let _ = fs::remove_file(&path);
        Memory::open(path).unwrap()
    }

    fn text(result: &CallToolResponse) -> &str {
        &result.content[0].as_text().unwrap().text
    }

    #[tokio::test]
    async fn remembers_and_recalls() {
        let client = TestClient::connect(app(memory("recall"))).await.unwrap();

        let saved = client
            .tools()
            .call("remember", json!({ "text": "The user prefers tabs over spaces", "tags": ["style"] }))
            .await
            .unwrap();
        println!("remember -> {}", text(&saved));

        let found = client.tools().call("recall", [("query", "style")]).await.unwrap();
        println!("recall   -> {}", text(&found));

        client.shutdown().await.unwrap();
    }

    #[tokio::test]
    async fn notes_outlive_the_server() {
        let first = memory("reopen");
        let path = first.path.clone();
        let client = TestClient::connect(app(first)).await.unwrap();
        client.tools().call("remember", [("text", "Deploys go out on Tuesdays")]).await.unwrap();
        client.shutdown().await.unwrap();

        let client = TestClient::connect(app(Memory::open(&path).unwrap())).await.unwrap();
        let found = client.tools().call("recall", [("query", "deploys")]).await.unwrap();
        println!("recall   -> {}", text(&found));
        assert!(text(&found).contains("Tuesdays"));
        client.shutdown().await.unwrap();
    }

    #[tokio::test]
    async fn forgetting_a_missing_note_is_a_tool_error() {
        let client = TestClient::connect(app(memory("forget"))).await.unwrap();

        let result = client.tools().call("forget", [("id", 42)]).await.unwrap();
        println!("forget   -> is_error: {}, {}", result.is_error, text(&result));
        assert!(result.is_error);

        client.shutdown().await.unwrap();
    }

    #[tokio::test]
    async fn ids_are_never_reused() {
        let client = TestClient::connect(app(memory("ids"))).await.unwrap();
        client.tools().call("remember", [("text", "The API key rotates monthly")]).await.unwrap();
        client.tools().call("remember", [("text", "The API key rotates weekly")]).await.unwrap();
        client.tools().call("forget", [("id", 2)]).await.unwrap();

        let saved = client.tools().call("remember", [("text", "Logs are kept 30 days")]).await.unwrap();
        println!("remember -> {}", text(&saved));
        assert_eq!(text(&saved), "Remembered as note 3.");

        client.shutdown().await.unwrap();
    }

    #[tokio::test]
    async fn two_servers_share_one_file() {
        let first = memory("shared");
        let second = Memory::open(&first.path).unwrap();
        let a = TestClient::connect(app(first)).await.unwrap();
        let b = TestClient::connect(app(second)).await.unwrap();

        a.tools().call("remember", [("text", "Staging deploys need a ticket")]).await.unwrap();
        b.tools().call("remember", [("text", "Production deploys need two reviews")]).await.unwrap();

        let found = a.tools().call("recall", [("query", "deploys")]).await.unwrap();
        println!("recall   -> {}", text(&found));
        assert!(text(&found).contains("ticket") && text(&found).contains("reviews"));

        a.shutdown().await.unwrap();
        b.shutdown().await.unwrap();
    }
}
```

</details>
