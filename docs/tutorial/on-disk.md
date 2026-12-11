---
sidebar_position: 3
title: Notes on disk
description: The notes in a JSON file that a crash cannot corrupt, a forget tool, and errors the model can read.
---

# Notes on disk

A memory that ends with the process is not much of one. This chapter keeps the
notes in a JSON file: read when the server starts, written after every change.
It also adds `forget`, for a note that turned out wrong, and with it the first
tool that can fail.

## The file

Add `serde_json` to the dependencies, to read and write the file:

```toml title="Cargo.toml"
[dependencies]
neva = { version = "0.10", features = ["server-full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tokio = { version = "1", features = ["full"] }
```

`Memory` gets the path of its file, and loses its `Default`: it is opened from
a file now.

```rust
/// Every note, kept in a JSON file.
struct Memory {
    path: PathBuf,
    notes: Mutex<Vec<Note>>,
}
```

`open` reads the notes, or starts with none when the file does not exist yet,
which is the case on the first run. Any other failure, a file that is not
valid JSON say, is an error: the server should not start and then overwrite
notes it could not read.

```rust
    /// Reads the notes saved in `path`, or starts with none if it does not exist.
    fn open(path: impl Into<PathBuf>) -> io::Result<Self> {
        let path = path.into();
        let notes = match fs::read(&path) {
            Ok(bytes) => serde_json::from_slice(&bytes)?,
            Err(err) if err.kind() == io::ErrorKind::NotFound => Vec::new(),
            Err(err) => return Err(err),
        };
        Ok(Self { path, notes: Mutex::new(notes) })
    }
```

`save` writes every note to a temporary file next to the real one, then
renames it over the real one. A rename within one directory replaces the file
in one step, so a crash halfway through a write leaves the old file whole
instead of half a new one:

```rust
    /// Writes `notes` to a temporary file and renames it over the old one,
    /// so that a crash halfway leaves the old file whole.
    fn save(&self, notes: &[Note]) -> io::Result<()> {
        let tmp = self.path.with_extension("tmp");
        fs::write(&tmp, serde_json::to_vec_pretty(notes)?)?;
        fs::rename(&tmp, &self.path)
    }
```

`remember` saves while it still holds the lock, so two calls cannot write the
file in the wrong order. If the write fails, the note is taken back out, and
memory and file stay the same:

```rust
    fn remember(&self, text: String, tags: Vec<String>) -> io::Result<Note> {
        let mut notes = self.notes.lock().unwrap();
        let id = notes.last().map_or(1, |last| last.id + 1);
        let note = Note { id, text, tags };
        notes.push(note.clone());
        if let Err(err) = self.save(&notes) {
            notes.pop();
            return Err(err);
        }
        Ok(note)
    }
```

`forget` does the same in reverse, and returns `None` for an id it does not
have:

```rust
    /// Removes note `id`, and returns it; `None` if there is no such note.
    fn forget(&self, id: u64) -> io::Result<Option<Note>> {
        let mut notes = self.notes.lock().unwrap();
        let Some(at) = notes.iter().position(|note| note.id == id) else {
            return Ok(None);
        };
        let note = notes.remove(at);
        if let Err(err) = self.save(&notes) {
            notes.insert(at, note);
            return Err(err);
        }
        Ok(Some(note))
    }
```

The file is a plain JSON array, which you can read and edit by hand while the
server is stopped:

```json title="notes.json"
[
  {
    "id": 1,
    "text": "The user prefers tabs over spaces",
    "tags": [
      "style"
    ]
  }
]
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

`blocking` is new as well. `remember` writes a file with `std::fs`, which
blocks the thread until the disk answers; `blocking` runs the handler on
Tokio's blocking pool, so that the runtime's own threads keep serving other
requests meanwhile. `recall` stays as it is: it only reads memory. See
[Handler shapes](../mcp-server/handlers).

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

Three tests now: tags travel through `remember` and are found by `recall`;
notes saved by one server are there for the next one that opens the file; and
`forget` with an unknown id is a tool error, not a failed call. `serde_json`'s
`json!` passes arguments of different types in one call:

```rust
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
```

```bash
cargo test -- --nocapture --test-threads=1
```

```text
running 3 tests
test tests::forgetting_a_missing_note_is_a_tool_error ... forget   -> is_error: true, there is no note 42
ok
test tests::notes_outlive_the_server ... recall   -> {"notes":[{"id":1,"tags":[],"text":"Deploys go out on Tuesdays"}]}
ok
test tests::remembers_and_recalls ... remember -> Remembered as note 1.
recall   -> {"notes":[{"id":1,"tags":["style"],"text":"The user prefers tabs over spaces"}]}
ok

test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.42s
```

`--test-threads=1` only keeps the printed lines of one test together.
`forget` came back `Ok` with `is_error` set: the host shows the model the
message, and the conversation goes on.

## The whole program

<details>
<summary>src/main.rs</summary>

```rust compile features="server-full" title="src/main.rs"
use neva::prelude::*;
use std::{fs, io, path::PathBuf, sync::Mutex};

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

/// Every note, kept in a JSON file.
struct Memory {
    path: PathBuf,
    notes: Mutex<Vec<Note>>,
}

impl Memory {
    /// Reads the notes saved in `path`, or starts with none if it does not exist.
    fn open(path: impl Into<PathBuf>) -> io::Result<Self> {
        let path = path.into();
        let notes = match fs::read(&path) {
            Ok(bytes) => serde_json::from_slice(&bytes)?,
            Err(err) if err.kind() == io::ErrorKind::NotFound => Vec::new(),
            Err(err) => return Err(err),
        };
        Ok(Self { path, notes: Mutex::new(notes) })
    }

    /// Writes `notes` to a temporary file and renames it over the old one,
    /// so that a crash halfway leaves the old file whole.
    fn save(&self, notes: &[Note]) -> io::Result<()> {
        let tmp = self.path.with_extension("tmp");
        fs::write(&tmp, serde_json::to_vec_pretty(notes)?)?;
        fs::rename(&tmp, &self.path)
    }

    fn remember(&self, text: String, tags: Vec<String>) -> io::Result<Note> {
        let mut notes = self.notes.lock().unwrap();
        let id = notes.last().map_or(1, |last| last.id + 1);
        let note = Note { id, text, tags };
        notes.push(note.clone());
        if let Err(err) = self.save(&notes) {
            notes.pop();
            return Err(err);
        }
        Ok(note)
    }

    fn recall(&self, query: &str) -> Vec<Note> {
        let words: Vec<String> = query.split_whitespace().map(str::to_lowercase).collect();
        let notes = self.notes.lock().unwrap();
        notes
            .iter()
            .rev()
            .filter(|note| words.is_empty() || words.iter().any(|word| note.mentions(word)))
            .cloned()
            .collect()
    }

    /// Removes note `id`, and returns it; `None` if there is no such note.
    fn forget(&self, id: u64) -> io::Result<Option<Note>> {
        let mut notes = self.notes.lock().unwrap();
        let Some(at) = notes.iter().position(|note| note.id == id) else {
            return Ok(None);
        };
        let note = notes.remove(at);
        if let Err(err) = self.save(&notes) {
            notes.insert(at, note);
            return Err(err);
        }
        Ok(Some(note))
    }
}

#[tool(blocking, descr = "Saves a fact worth keeping between conversations: \
    a preference, a decision, a name. Tags are single words to find it by later.")]
fn remember(memory: Dc<Memory>, text: String, tags: Option<Vec<String>>) -> Result<String, Error> {
    let note = memory.remember(text, tags.unwrap_or_default())?;
    Ok(format!("Remembered as note {}.", note.id))
}

#[tool(descr = "Finds saved notes that mention any word of the query or carry \
    it as a tag, newest first. An empty query returns every note.")]
fn recall(memory: Dc<Memory>, query: String) -> Json<Recalled> {
    Json(Recalled { notes: memory.recall(&query) })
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
}
```

</details>
