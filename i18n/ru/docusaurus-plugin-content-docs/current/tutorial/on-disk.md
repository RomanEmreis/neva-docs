---
sidebar_position: 3
title: Заметки на диске
description: Заметки в JSON-файле, который не испортит сбой, инструмент forget и ошибки, которые может прочитать модель.
---

# Заметки на диске

Память, которая заканчивается вместе с процессом, — так себе память. В этой
главе заметки хранятся в JSON-файле: он читается при запуске сервера и
записывается после каждого изменения. Ещё глава добавляет `forget` для
заметки, которая оказалась неверной, а вместе с ним — первый инструмент,
который может завершиться ошибкой.

## Файл {#the-file}

Добавьте в зависимости `serde_json`, чтобы читать и писать файл:

```toml title="Cargo.toml"
[dependencies]
neva = { version = "0.10", features = ["server-full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tokio = { version = "1", features = ["full"] }
```

`Memory` получает путь к своему файлу и теряет `Default`: теперь она
открывается из файла.

```rust
/// Every note, kept in a JSON file.
struct Memory {
    path: PathBuf,
    notes: Mutex<Vec<Note>>,
}
```

`open` читает заметки или начинает без них, если файла ещё нет, — так бывает
при первом запуске. Любой другой сбой, например файл с некорректным JSON, —
ошибка: сервер не должен запуститься и затем перезаписать заметки, которые не
смог прочитать.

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

`save` записывает все заметки во временный файл рядом с настоящим, а затем
переименовывает его поверх настоящего. Переименование в пределах одного
каталога заменяет файл за один шаг, поэтому сбой посреди записи оставляет
старый файл целым, а не половину нового:

```rust
    /// Writes `notes` to a temporary file and renames it over the old one,
    /// so that a crash halfway leaves the old file whole.
    fn save(&self, notes: &[Note]) -> io::Result<()> {
        let tmp = self.path.with_extension("tmp");
        fs::write(&tmp, serde_json::to_vec_pretty(notes)?)?;
        fs::rename(&tmp, &self.path)
    }
```

`remember` сохраняет, пока ещё держит блокировку, поэтому два вызова не могут
записать файл в неправильном порядке. Если запись не удалась, заметка
убирается обратно, и память с файлом остаются согласованными:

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

`forget` делает то же в обратную сторону и возвращает `None` для
идентификатора, которого нет:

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

Файл — обычный JSON-массив, который можно читать и править руками, пока
сервер остановлен:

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

## Инструменты, которые могут завершиться ошибкой {#tools-that-can-fail}

Инструмент, возвращающий `Result<_, Error>`, может завершиться ошибкой, а `?`
превращает `io::Error` в `Error` из neva. Для инструмента ошибка — не ошибка
протокола: вызов проходит успешно, с результатом, помеченным `isError`, который
несёт сообщение, — модель может прочитать, что пошло не так, и попробовать
по-другому. См. [Обработка ошибок](../mcp-server/error-handling).

```rust
#[tool(blocking, descr = "Saves a fact worth keeping between conversations: \
    a preference, a decision, a name. Tags are single words to find it by later.")]
fn remember(memory: Dc<Memory>, text: String, tags: Option<Vec<String>>) -> Result<String, Error> {
    let note = memory.remember(text, tags.unwrap_or_default())?;
    Ok(format!("Remembered as note {}.", note.id))
}
```

`blocking` тоже новый. `remember` пишет файл через `std::fs`, который блокирует
поток, пока диск не ответит; `blocking` запускает обработчик в блокирующем пуле
Tokio, чтобы собственные потоки среды выполнения тем временем обслуживали другие
запросы. `recall` остаётся как был: он только читает память. См.
[Формы обработчиков](../mcp-server/handlers).

`forget` отвечает на незнакомый идентификатор ошибкой, с которой модель может
что-то сделать:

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

## Путь {#the-path}

Сервер принимает путь к файлу первым аргументом, а без него — `memo.json` в
рабочем каталоге. Хост запускает сервер из каталога по своему выбору, поэтому
последняя глава передаёт абсолютный путь.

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

## Проверка {#try-it}

Каждый тест открывает собственный файл во временном каталоге, чтобы тесты,
идущие параллельно, не делили заметки:

```rust
    /// A memory in a file of its own, removed first if an earlier run left it.
    fn memory(name: &str) -> Memory {
        let path = std::env::temp_dir().join(format!("memo-test-{name}.json"));
        let _ = fs::remove_file(&path);
        Memory::open(path).unwrap()
    }
```

Теперь тестов три: теги проходят через `remember` и находятся `recall`;
заметки, сохранённые одним сервером, есть у следующего, который откроет файл;
а `forget` с неизвестным идентификатором — это ошибка инструмента, а не
неудачный вызов. `json!` из `serde_json` передаёт аргументы разных типов в
одном вызове:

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

`--test-threads=1` лишь держит вместе строки, напечатанные одним тестом.
`forget` вернулся как `Ok` с установленным `is_error`: хост показывает модели
сообщение, и разговор продолжается.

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
