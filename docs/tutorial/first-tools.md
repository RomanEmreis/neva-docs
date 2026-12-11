---
sidebar_position: 2
title: Project and first tools
description: A stdio server with remember and recall tools, the notes in a shared service, and a test that calls them through an MCP client.
---

# Project and first tools

This chapter builds a server with two tools: `remember` saves a note, and
`recall` finds notes by a word. The notes are kept in memory for now; the
[next chapter](./on-disk) puts them on disk. At the end, a test starts the
server and calls both tools through a real MCP client.

## The project

```bash
cargo new memo
cd memo
```

Replace the dependencies in `Cargo.toml`:

```toml title="Cargo.toml"
[dependencies]
neva = { version = "0.10", features = ["server-full"] }
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["full"] }

[dev-dependencies]
neva = { version = "0.10", features = ["server-full", "testing"] }
```

`server-full` brings the attribute macros, dependency injection and both
transports; see [Feature Flags](../features). `testing` adds
[`neva::testing`](../mcp-server/testing), which the test at the end of this
chapter uses. It is in `[dev-dependencies]`, so it never reaches the server
you ship.

## A note and the memory

A note is a sentence and a few tags, with an id to refer to it by:

```rust
/// One thing worth keeping.
#[json_schema(serde)]
#[derive(Clone)]
struct Note {
    id: u64,
    text: String,
    tags: Vec<String>,
}
```

[`#[json_schema(serde)]`](https://docs.rs/neva/latest/neva/attr.json_schema.html)
derives serde's `Serialize` and `Deserialize`, and a JSON Schema for the type.
neva uses the schema to tell a client what a tool returns.

A note matches a search word when the word is in its text or is one of its
tags, case aside:

```rust
impl Note {
    /// Whether `word`, already lowercase, is in the text or is one of the tags.
    fn mentions(&self, word: &str) -> bool {
        self.text.to_lowercase().contains(word)
            || self.tags.iter().any(|tag| tag.to_lowercase() == word)
    }
}
```

`Memory` holds every note. Several requests can reach it at once, so the list
sits behind a [`Mutex`](https://doc.rust-lang.org/std/sync/struct.Mutex.html).
A `std` mutex is the right one here: no code holds the lock across an
`.await`.

```rust
/// Every note, for as long as the server runs.
#[derive(Default)]
struct Memory {
    notes: Mutex<Vec<Note>>,
}

impl Memory {
    fn remember(&self, text: String, tags: Vec<String>) -> Note {
        let mut notes = self.notes.lock().unwrap();
        let id = notes.last().map_or(1, |last| last.id + 1);
        let note = Note { id, text, tags };
        notes.push(note.clone());
        note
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
}
```

`recall` returns the newest notes first, and every note for an empty query.

## Two tools

A tool is a function with [`#[tool]`](../mcp-server/tools). The macro takes the
tool's name from the function and its input schema from the parameters; the
description is what the model reads to decide when to call it, so it says what
the tool is for, not how it works:

```rust
#[tool(descr = "Saves a fact worth keeping between conversations: a preference, \
    a decision, a name. Tags are single words to find it by later.")]
fn remember(memory: Dc<Memory>, text: String, tags: Option<Vec<String>>) -> String {
    let note = memory.remember(text, tags.unwrap_or_default());
    format!("Remembered as note {}.", note.id)
}
```

Three things are going on in the parameters:

* **`memory: Dc<Memory>`** is not an argument of the tool. `Dc<T>` asks neva's
  [dependency injection](../mcp-server/di) for the `Memory` the app registers
  below, and is left out of the published schema.
* **`text: String`** is a required argument, published as a string.
* **`tags: Option<Vec<String>>`** is an
  [optional argument](../mcp-server/tools#optional-arguments): published as an
  array of strings, left out of `required`, and `None` when a call omits it.

The handler is a plain `fn`, not an `async fn`: it awaits nothing, so it runs
inline on the thread that took the request. See
[Handler shapes](../mcp-server/handlers).

`recall` returns structured data. A `Json<T>` result is sent as JSON text for
the model, and as `structuredContent` for a client that reads it, with an
output schema derived from `T`. MCP wants that schema to describe an object,
so the list is a field of a type of its own:

```rust
/// The notes found for a query, newest first.
#[json_schema(serde)]
struct Recalled {
    notes: Vec<Note>,
}
```

```rust
#[tool(descr = "Finds saved notes that mention any word of the query or carry \
    it as a tag, newest first. An empty query returns every note.")]
fn recall(memory: Dc<Memory>, query: String) -> Json<Recalled> {
    Json(Recalled { notes: memory.recall(&query) })
}
```

## The server

The app is built in a function of its own, so that `main` and the tests start
the same server:

```rust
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
    app(Memory::default()).run().await;
}
```

`App::new()` registers every `#[tool]` function in the crate. `with_stdio()`
serves MCP over the process's stdin and stdout, which is how a host runs a
local server. `add_singleton` registers the one `Memory` every `Dc<Memory>`
gets.

:::warning[stdout belongs to the protocol]
Over stdio, every line on stdout must be an MCP message. Print diagnostics
with `eprintln!`, never `println!`.
:::

## Try it

`neva::testing::TestClient` starts the app inside a test and connects a
`Client` to it over an in-memory pipe, the same line-delimited JSON a host
would send over stdin. The test calls the tools the way a host does, by name
with named arguments:

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use neva::testing::TestClient;

    #[tokio::test]
    async fn remembers_and_recalls() {
        let client = TestClient::connect(app(Memory::default())).await.unwrap();

        let saved = client
            .tools()
            .call("remember", [("text", "The user prefers tabs over spaces")])
            .await
            .unwrap();
        println!("remember -> {}", saved.content[0].as_text().unwrap().text);

        let found = client.tools().call("recall", [("query", "tabs")]).await.unwrap();
        println!("recall   -> {}", found.content[0].as_text().unwrap().text);

        client.shutdown().await.unwrap();
    }
}
```

```bash
cargo test -- --nocapture
```

```text
running 1 test
remember -> Remembered as note 1.
recall   -> {"notes":[{"id":1,"tags":[],"text":"The user prefers tabs over spaces"}]}
test tests::remembers_and_recalls ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.11s
```

`remember` answered with its sentence, and `recall` with the note as JSON:
that text is what a model reads. The server works; it just forgets everything
when it stops. The [next chapter](./on-disk) fixes that.

## The whole program

<details>
<summary>src/main.rs</summary>

```rust compile features="server-full" title="src/main.rs"
use neva::prelude::*;
use std::sync::Mutex;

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

/// Every note, for as long as the server runs.
#[derive(Default)]
struct Memory {
    notes: Mutex<Vec<Note>>,
}

impl Memory {
    fn remember(&self, text: String, tags: Vec<String>) -> Note {
        let mut notes = self.notes.lock().unwrap();
        let id = notes.last().map_or(1, |last| last.id + 1);
        let note = Note { id, text, tags };
        notes.push(note.clone());
        note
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
}

#[tool(descr = "Saves a fact worth keeping between conversations: a preference, \
    a decision, a name. Tags are single words to find it by later.")]
fn remember(memory: Dc<Memory>, text: String, tags: Option<Vec<String>>) -> String {
    let note = memory.remember(text, tags.unwrap_or_default());
    format!("Remembered as note {}.", note.id)
}

#[tool(descr = "Finds saved notes that mention any word of the query or carry \
    it as a tag, newest first. An empty query returns every note.")]
fn recall(memory: Dc<Memory>, query: String) -> Json<Recalled> {
    Json(Recalled { notes: memory.recall(&query) })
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
    app(Memory::default()).run().await;
}

#[cfg(test)]
mod tests {
    use super::*;
    use neva::testing::TestClient;

    #[tokio::test]
    async fn remembers_and_recalls() {
        let client = TestClient::connect(app(Memory::default())).await.unwrap();

        let saved = client
            .tools()
            .call("remember", [("text", "The user prefers tabs over spaces")])
            .await
            .unwrap();
        println!("remember -> {}", saved.content[0].as_text().unwrap().text);

        let found = client.tools().call("recall", [("query", "tabs")]).await.unwrap();
        println!("recall   -> {}", found.content[0].as_text().unwrap().text);

        client.shutdown().await.unwrap();
    }
}
```

</details>
