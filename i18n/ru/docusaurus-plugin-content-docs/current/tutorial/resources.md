---
sidebar_position: 4
title: Ресурсы и промпт
description: Каждая заметка как ресурс и промпт, который начинает разговор с того, что сохранено по теме.
---

# Ресурсы и промпт

Инструменты вызывает модель. В MCP есть ещё два примитива, и оба — для
пользователя: **ресурс** — это данные, которые пользователь (или хост)
прикрепляет к разговору, а **промпт** — шаблон сообщения, который пользователь
выбирает, часто из меню слэш-команд. В этой главе каждая заметка становится
ресурсом, а промпт открывает разговор с того, что сохранено по теме.

## Каждая заметка — ресурс {#every-note-a-resource}

У ресурса есть URI. У заметки это `memo://notes/{id}`:

```rust
    fn uri(&self) -> String {
        format!("memo://notes/{}", self.id)
    }
```

Ресурсами заметки делают два обработчика.
[`#[resources]`](../mcp-server/resources#handling-list_resources) отвечает на
`resources/list` — список, который хост показывает пользователю. Его первый
параметр — параметры запроса, а нужные ему сервисы идут после:

```rust
#[resources]
fn list_notes(_params: ListResourcesRequestParams, memory: Dc<Memory>) -> Vec<Resource> {
    memory
        .recall("")
        .into_iter()
        .map(|note| Resource::new(note.uri(), format!("note {}", note.id))
            .with_descr(note.text)
            .with_mime("text/plain"))
        .collect()
}
```

[`#[resource]`](../mcp-server/resources) с шаблоном URI отвечает на
`resources/read` для каждого URI, который под шаблон подходит. `{id}` из
шаблона читается в параметр `id` и разбирается как `u64`:

```rust
#[resource(uri = "memo://notes/{id}", title = "A saved note", mime = "text/plain")]
fn note(memory: Dc<Memory>, uri: Uri, id: u64) -> Result<ResourceContents, Error> {
    let note = memory
        .get(id)
        .ok_or_else(|| Error::new(ErrorCode::RESOURCE_NOT_FOUND, format!("there is no note {id}")))?;
    Ok(ResourceContents::new(uri).with_text(note.text))
}
```

Для этого `Memory` нужен ещё один метод:

```rust
    fn get(&self, id: u64) -> Option<Note> {
        let notes = self.notes.lock().unwrap();
        notes.iter().find(|note| note.id == id).cloned()
    }
```

Ошибка здесь работает иначе, чем в инструменте. Неудачное чтение ресурса —
это неудачный запрос: хост получает ошибку JSON-RPC, а не содержимое для
модели. `ErrorCode::RESOURCE_NOT_FOUND` — код, который MCP отводит
отсутствующему ресурсу.

## Промпт {#a-prompt}

Промпт возвращает сообщения, с которых начинается разговор. `catch_up`
принимает тему, находит заметки о ней и передаёт их модели в реплике
пользователя:

```rust
#[prompt(descr = "Starts a conversation with the notes saved about a topic.")]
fn catch_up(memory: Dc<Memory>, topic: String) -> PromptMessage {
    let notes = memory.recall(&topic);
    let mut text = if notes.is_empty() {
        format!("Nothing is saved about {topic} yet.\n")
    } else {
        format!("Here is what is saved about {topic}, newest first:\n")
    };
    for note in notes {
        text.push_str(&format!("- {} (note {})\n", note.text, note.id));
    }
    text.push_str("\nKeep it in mind for the rest of this conversation.");
    PromptMessage::user().with(text)
}
```

Если `recall` — это модель, которая что-то ищет, то `catch_up` — это
пользователь, который говорит «начни с того, что ты об этом знаешь». Хост
показывает промпт с его аргументом, и пользователь вписывает тему. См.
[Промпты](../mcp-server/prompts).

## Проверка {#try-it}

Клиент читает ресурсы и получает промпты через `client.resources()` и
`client.prompts()`:

```rust
    #[tokio::test]
    async fn notes_are_resources() {
        let client = TestClient::connect(app(memory("resources"))).await.unwrap();
        client.tools().call("remember", [("text", "The staging database is pg-staging-2")]).await.unwrap();

        let listed = client.resources().list(None).await.unwrap();
        for resource in &listed.resources {
            println!("listed   -> {} {}", resource.uri, resource.name);
        }

        let read = client.resources().read("memo://notes/1").await.unwrap();
        println!("read     -> {}", read.contents[0].text().unwrap());

        let missing = client.resources().read("memo://notes/7").await;
        println!("missing  -> {}", missing.unwrap_err());

        client.shutdown().await.unwrap();
    }

    #[tokio::test]
    async fn catch_up_prompt_lists_the_notes() {
        let client = TestClient::connect(app(memory("prompt"))).await.unwrap();
        client
            .tools()
            .call("remember", json!({ "text": "Releases are cut from main", "tags": ["release"] }))
            .await
            .unwrap();

        let prompt = client.prompts().get("catch_up", [("topic", "release")]).await.unwrap();
        println!("{}", prompt.messages[0].content.as_text().unwrap().text);

        client.shutdown().await.unwrap();
    }
```

```bash
cargo test notes_are_resources -- --nocapture
```

```text
running 1 test
listed   -> memo://notes/1 note 1
read     -> The staging database is pg-staging-2
missing  -> there is no note 7
test tests::notes_are_resources ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 4 filtered out; finished in 0.11s
```

Отсутствующая заметка на стороне клиента — это `Err`, в отличие от `forget` из
предыдущей главы: чтение ресурса либо возвращает содержимое, либо завершается
ошибкой.

```bash
cargo test catch_up -- --nocapture
```

```text
running 1 test
Here is what is saved about release, newest first:
- Releases are cut from main (note 1)

Keep it in mind for the rest of this conversation.
test tests::catch_up_prompt_lists_the_notes ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 4 filtered out; finished in 0.10s
```

## Программа целиком {#the-whole-program}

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

    fn uri(&self) -> String {
        format!("memo://notes/{}", self.id)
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

    fn get(&self, id: u64) -> Option<Note> {
        let notes = self.notes.lock().unwrap();
        notes.iter().find(|note| note.id == id).cloned()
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

#[resources]
fn list_notes(_params: ListResourcesRequestParams, memory: Dc<Memory>) -> Vec<Resource> {
    memory
        .recall("")
        .into_iter()
        .map(|note| Resource::new(note.uri(), format!("note {}", note.id))
            .with_descr(note.text)
            .with_mime("text/plain"))
        .collect()
}

#[resource(uri = "memo://notes/{id}", title = "A saved note", mime = "text/plain")]
fn note(memory: Dc<Memory>, uri: Uri, id: u64) -> Result<ResourceContents, Error> {
    let note = memory
        .get(id)
        .ok_or_else(|| Error::new(ErrorCode::RESOURCE_NOT_FOUND, format!("there is no note {id}")))?;
    Ok(ResourceContents::new(uri).with_text(note.text))
}

#[prompt(descr = "Starts a conversation with the notes saved about a topic.")]
fn catch_up(memory: Dc<Memory>, topic: String) -> PromptMessage {
    let notes = memory.recall(&topic);
    let mut text = if notes.is_empty() {
        format!("Nothing is saved about {topic} yet.\n")
    } else {
        format!("Here is what is saved about {topic}, newest first:\n")
    };
    for note in notes {
        text.push_str(&format!("- {} (note {})\n", note.text, note.id));
    }
    text.push_str("\nKeep it in mind for the rest of this conversation.");
    PromptMessage::user().with(text)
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
    async fn notes_are_resources() {
        let client = TestClient::connect(app(memory("resources"))).await.unwrap();
        client.tools().call("remember", [("text", "The staging database is pg-staging-2")]).await.unwrap();

        let listed = client.resources().list(None).await.unwrap();
        for resource in &listed.resources {
            println!("listed   -> {} {}", resource.uri, resource.name);
        }

        let read = client.resources().read("memo://notes/1").await.unwrap();
        println!("read     -> {}", read.contents[0].text().unwrap());

        let missing = client.resources().read("memo://notes/7").await;
        println!("missing  -> {}", missing.unwrap_err());

        client.shutdown().await.unwrap();
    }

    #[tokio::test]
    async fn catch_up_prompt_lists_the_notes() {
        let client = TestClient::connect(app(memory("prompt"))).await.unwrap();
        client
            .tools()
            .call("remember", json!({ "text": "Releases are cut from main", "tags": ["release"] }))
            .await
            .unwrap();

        let prompt = client.prompts().get("catch_up", [("topic", "release")]).await.unwrap();
        println!("{}", prompt.messages[0].content.as_text().unwrap().text);

        client.shutdown().await.unwrap();
    }
}
```

</details>
