---
sidebar_position: 2
title: Проект и первые инструменты
description: stdio-сервер с инструментами remember и recall, заметки в общем сервисе и тест, который вызывает их через MCP-клиент.
---

# Проект и первые инструменты

В этой главе мы построим сервер с двумя инструментами: `remember` сохраняет
заметку, а `recall` находит заметки по слову. Пока заметки хранятся в памяти;
[следующая глава](./on-disk) переносит их на диск. В конце тест запускает
сервер и вызывает оба инструмента через настоящий MCP-клиент.

## Проект {#the-project}

```bash
cargo new memo
cd memo
```

Замените зависимости в `Cargo.toml`:

```toml title="Cargo.toml"
[dependencies]
neva = { version = "0.10", features = ["server-full"] }
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["full"] }

[dev-dependencies]
neva = { version = "0.10", features = ["server-full", "testing"] }
```

`server-full` приносит атрибутные макросы, внедрение зависимостей и оба
транспорта; см. [Флаги компонентов](../features). `testing` добавляет
[`neva::testing`](../mcp-server/testing), которым пользуется тест в конце
главы. Он в `[dev-dependencies]`, поэтому не попадает в сервер, который вы
выпускаете.

## Заметка и память {#a-note-and-the-memory}

Заметка — это предложение и несколько тегов, плюс идентификатор, чтобы на неё
ссылаться:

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
выводит `Serialize` и `Deserialize` из serde и JSON Schema для типа. По этой
схеме neva сообщает клиенту, что возвращает инструмент.

Заметка подходит под слово поиска, если слово есть в её тексте или совпадает с
одним из тегов, без учёта регистра:

```rust
impl Note {
    /// Whether `word`, already lowercase, is in the text or is one of the tags.
    fn mentions(&self, word: &str) -> bool {
        self.text.to_lowercase().contains(word)
            || self.tags.iter().any(|tag| tag.to_lowercase() == word)
    }
}
```

`Memory` хранит все заметки. До неё могут одновременно дойти несколько
запросов, поэтому список лежит за
[`Mutex`](https://doc.rust-lang.org/std/sync/struct.Mutex.html). Здесь
подходит мьютекс из `std`: никакой код не держит блокировку через `.await`.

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

`recall` возвращает сначала новые заметки, а на пустой запрос — все.

## Два инструмента {#two-tools}

Инструмент — это функция с [`#[tool]`](../mcp-server/tools). Макрос берёт имя
инструмента из имени функции, а входную схему — из параметров; описание — это
то, что читает модель, решая, когда его вызвать, поэтому оно говорит, для чего
инструмент, а не как он устроен:

```rust
#[tool(descr = "Saves a fact worth keeping between conversations: a preference, \
    a decision, a name. Tags are single words to find it by later.")]
fn remember(memory: Dc<Memory>, text: String, tags: Option<Vec<String>>) -> String {
    let note = memory.remember(text, tags.unwrap_or_default());
    format!("Remembered as note {}.", note.id)
}
```

В параметрах происходят три вещи:

* **`memory: Dc<Memory>`** — не аргумент инструмента. `Dc<T>` запрашивает у
  [внедрения зависимостей](../mcp-server/di) neva экземпляр `Memory`, который
  приложение регистрирует ниже, и не попадает в публикуемую схему.
* **`text: String`** — обязательный аргумент, публикуется как строка.
* **`tags: Option<Vec<String>>`** —
  [необязательный аргумент](../mcp-server/tools#optional-arguments):
  публикуется как массив строк, не попадает в `required` и равен `None`, если
  вызов его не передал.

Обработчик — обычная `fn`, а не `async fn`: он ничего не ожидает, поэтому
выполняется прямо в потоке, принявшем запрос. См.
[Формы обработчиков](../mcp-server/handlers).

`recall` возвращает структурированные данные. Результат `Json<T>` отправляется
как JSON-текст для модели и как `structuredContent` для клиента, который его
читает, с выходной схемой, выведенной из `T`. MCP требует, чтобы эта схема
описывала объект, поэтому список — поле отдельного типа:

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

## Сервер {#the-server}

Приложение собирается в отдельной функции, чтобы `main` и тесты запускали один
и тот же сервер:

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

`App::new()` регистрирует каждую функцию с `#[tool]` в крейте. `with_stdio()`
обслуживает MCP через stdin и stdout процесса — так хост запускает локальный
сервер. `add_singleton` регистрирует единственный `Memory`, который получает
каждый `Dc<Memory>`.

:::warning[stdout принадлежит протоколу]
Через stdio каждая строка в stdout должна быть сообщением MCP. Диагностику
выводите через `eprintln!`, никогда через `println!`.
:::

## Проверка {#try-it}

`neva::testing::TestClient` запускает приложение внутри теста и подключает к
нему `Client` через канал в памяти — тот же построчный JSON, который хост
отправил бы в stdin. Тест вызывает инструменты так же, как хост: по имени, с
именованными аргументами:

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

`remember` ответил своим предложением, а `recall` — заметкой в виде JSON:
именно этот текст читает модель. Сервер работает, он просто забывает всё при
остановке. Это исправляет [следующая глава](./on-disk).

## Программа целиком {#the-whole-program}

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
