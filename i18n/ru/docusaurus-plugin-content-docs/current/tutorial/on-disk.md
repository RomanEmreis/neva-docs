---
sidebar_position: 3
title: Заметки на диске
description: Заметки в JSON-файле, который не испортит сбой и могут делить несколько серверов, идентификаторы, которые не используются повторно, инструмент forget и ошибки, которые может прочитать модель.
---

# Заметки на диске

Память, которая заканчивается вместе с процессом, — так себе память. В этой
главе заметки хранятся в JSON-файле, который читает каждый вызов и записывает
каждое изменение. Ещё глава добавляет `forget` для заметки, которая оказалась
неверной, а вместе с ним — первый инструмент, который может завершиться
ошибкой.

Файл должен переживать не только перезапуск. Хост запускает сервер на каждую
сессию, поэтому две одновременно открытые сессии — это два процесса `memo` на
одном файле, и заметка, сохранённая одним из них, не должна теряться, когда
другой сохраняет свою.

## Файл {#the-file}

Добавьте в зависимости `serde_json`, чтобы читать и писать файл:

```toml title="Cargo.toml"
[dependencies]
neva = { version = "0.10", features = ["server-full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tokio = { version = "1", features = ["full"] }
```

Файл хранит заметки и последний выданный идентификатор. Новая заметка
получает следующий за ним, поэтому идентификатор никогда не выдаётся дважды,
даже если забыта самая новая заметка: модель, которая помнит «заметку 2» из
старого разговора, не попадёт по ней в другой факт.

```rust
/// What the file holds: the notes, and the last id handed out.
#[derive(Default, Serialize, Deserialize)]
struct Store {
    last_id: u64,
    notes: Vec<Note>,
}
```

`Memory` хранит только путь. Между вызовами в процессе не остаётся ничего из
заметок: каждый вызов читает файл, поэтому видит то, что другой сервер
сохранил мгновением раньше. `open` один раз читает файл, чтобы файл с
некорректным JSON останавливал сервер при запуске, а не ломал каждый вызов:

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

## Несколько серверов, один файл {#several-servers-one-file}

Прочитать файл, добавить заметку и записать его обратно нужно одним шагом:
если между этим другой сервер сохранит свою заметку, обратная запись её
сотрёт. `Mutex` этого не обеспечит — он живёт в одном процессе. А блокировка
файла обеспечит:
[`File::lock`](https://doc.rust-lang.org/std/fs/struct.File.html#method.lock)
берёт исключительную блокировку, которую соблюдает каждый процесс на машине, а
`lock_shared` — блокировку, которую читатели делят между собой, но не с
писателем.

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

Блокировка берётся на отдельном файле, `memo.lock` рядом с `memo.json`,
потому что сам `memo.json` заменяется при каждом сохранении, и блокировка
старого файла не удержала бы новый.

`load` читает хранилище или начинает с пустого, если файла ещё нет, — так
бывает при первом запуске. `save` записывает его во временный файл рядом с
настоящим, а затем переименовывает его поверх настоящего. Переименование в
пределах одного каталога заменяет файл за один шаг, поэтому сбой посреди
записи оставляет старый файл целым, а не половину нового:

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

`remember` держит исключительную блокировку от чтения хранилища до его записи,
поэтому никакой другой сервер не сохранит ничего посередине:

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

`recall` только читает, поэтому берёт разделяемую блокировку, и много вызовов
`recall` идут одновременно:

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

`forget` — это `remember` в обратную сторону, и он возвращает `None` для
идентификатора, которого нет:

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

Файл — обычный JSON, который можно читать и править руками, пока ни один
сервер не запущен:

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

`blocking` тоже новый. Теперь каждый инструмент читает файл через `std::fs` и
может ждать блокировку другого сервера, а это блокирует поток; `blocking`
запускает обработчик в блокирующем пуле Tokio, чтобы собственные потоки среды
выполнения тем временем обслуживали другие запросы. См.
[Формы обработчиков](../mcp-server/handlers). `recall` тоже получает его и
теперь может завершиться ошибкой:

```rust
#[tool(blocking, descr = "Finds saved notes that mention any word of the query \
    or carry it as a tag, newest first. An empty query returns every note.")]
fn recall(memory: Dc<Memory>, query: String) -> Result<Json<Recalled>, Error> {
    Ok(Json(Recalled { notes: memory.recall(&query)? }))
}
```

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

Теперь тестов пять. Теги проходят через `remember` и находятся `recall`;
заметки, сохранённые одним сервером, есть у следующего, который откроет файл;
`forget` с неизвестным идентификатором — это ошибка инструмента, а не
неудачный вызов; идентификатор не выдаётся снова после того, как его заметку
забыли; и два сервера на одном файле сохраняют заметки оба:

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

`json!` из `serde_json` передаёт аргументы разных типов в одном вызове, как в
`remembers_and_recalls`, который сохраняет заметку с тегами.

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

`--test-threads=1` лишь держит вместе строки, напечатанные одним тестом.
`forget` вернулся как `Ok` с установленным `is_error`: хост показывает модели
сообщение, и разговор продолжается. Заметка, сохранённая после `forget(2)`, —
это заметка 3, а сервер, сохранивший «Staging deploys need a ticket», находит
заметку, которую после него сохранил другой сервер.

## Программа целиком {#the-whole-program}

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
