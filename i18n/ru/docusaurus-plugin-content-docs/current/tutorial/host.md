---
sidebar_position: 5
title: Инструкции и хост
description: Что модели сообщают о сервере, релизная сборка и сервер, подключённый к Claude Code или Claude Desktop.
---

# Инструкции и хост

Сервер работает, и его инструменты описывают себя по одному. Ни одно описание
инструмента не говорит, как они сочетаются: что модели стоит заглянуть в
память, прежде чем начать, и сохранять то, что она узнаёт по ходу. Эта глава
говорит это в инструкциях сервера, собирает релизный бинарник и подключает его
к хосту.

## Инструкции для модели {#instructions-for-the-model}

[`with_instructions`](../mcp-server/basics#instructions-for-the-client) задаёт
`instructions`, которые сервер отправляет при подключении клиента. Хост может
передать их своей модели, часто ещё до того, как модель увидит хоть один
инструмент, поэтому они говорят, когда обращаться к инструментам без просьбы:

```rust
/// What the model reads about memo before it sees a single tool.
const INSTRUCTIONS: &str = "memo is your memory between conversations. \
    At the start of a task, call `recall` with its key words. When the user \
    states a preference, makes a decision, or corrects you, call `remember` \
    with one short sentence. When a note turns out wrong, `forget` it and \
    remember the right one.";

fn app(memory: Memory) -> App {
    App::new()
        .with_options(|opt| opt
            .with_stdio()
            .with_name("memo")
            .with_version(env!("CARGO_PKG_VERSION"))
            .with_instructions(INSTRUCTIONS))
        .add_singleton(memory)
}
```

Пишите их коротко и ставьте важное в начало: хост может обрезать длинные
инструкции, а Claude Code оставляет первые 4096 символов.

Клиент читает их через `server_instructions()`, поэтому их легко проверить
тестом:

```rust
    #[tokio::test]
    async fn tells_the_model_what_memo_is_for() {
        let client = TestClient::connect(app(memory("instructions"))).await.unwrap();
        assert_eq!(client.server_instructions(), Some(INSTRUCTIONS));
        client.shutdown().await.unwrap();
    }
```

```bash
cargo test
```

```text
running 8 tests
test tests::tells_the_model_what_memo_is_for ... ok
test tests::forgetting_a_missing_note_is_a_tool_error ... ok
test tests::notes_are_resources ... ok
test tests::catch_up_prompt_lists_the_notes ... ok
test tests::remembers_and_recalls ... ok
test tests::ids_are_never_reused ... ok
test tests::two_servers_share_one_file ... ok
test tests::notes_outlive_the_server ... ok

test result: ok. 8 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.22s
```

## Релизная сборка {#a-release-build}

Хост запускает сервер на каждую сессию, поэтому соберите его один раз, с
оптимизациями:

```bash
cargo build --release
```

Бинарник — `target/release/memo` (`memo.exe` в Windows). Он говорит на MCP
через stdin и stdout, так что с ним можно поговорить вручную. Запустите его с
файлом для заметок:

```bash
./target/release/memo /tmp/memo-try.json
```

и вставьте одну строку — запрос `server/discover`, первое, что отправляет
клиент:

```json
{"jsonrpc":"2.0","id":1,"method":"server/discover","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}
```

Сервер отвечает одной строкой:

```json
{"jsonrpc":"2.0","id":1,"result":{"_meta":{"io.modelcontextprotocol/serverInfo":{"name":"memo","version":"0.1.0"}},"cacheScope":"private","capabilities":{"completions":{},"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"instructions":"memo is your memory between conversations. At the start of a task, call `recall` with its key words. When the user states a preference, makes a decision, or corrects you, call `remember` with one short sentence. When a note turns out wrong, `forget` it and remember the right one.","resultType":"complete","supportedVersions":["2026-07-28"],"ttlMs":0}}
```

В ответе — имя и версия сервера, возможности, которые neva вывела из того, что
регистрирует приложение, и инструкции. Остановите сервер через Ctrl+C.

## Подключение хоста {#connecting-a-host}

Хосту нужны две вещи: команда, которая запускает сервер, и её аргументы.
Указывайте абсолютные пути и к бинарнику, и к файлу заметок: хост запускает
сервер из каталога по своему выбору. Храните файл заметок там, где делаете
резервные копии. Каждая сессия запускает на этом файле собственный `memo`, и
блокировка из главы [Заметки на диске](./on-disk#several-servers-one-file)
позволяет им его делить: заметка, сохранённая в одной сессии, видна в
следующем же вызове другой.

**Claude Code.** Добавьте сервер из терминала:

```bash
claude mcp add memo -- /absolute/path/to/memo/target/release/memo /absolute/path/to/memo.json
```

`claude mcp add` сохраняет сервер для текущего проекта; добавьте
`--scope user`, чтобы он был во всех проектах. В сессии `/mcp` показывает
сервер и его инструменты.

**Claude Desktop.** Добавьте сервер в `claude_desktop_config.json`, который
открывает Settings → Developer → Edit Config, и перезапустите приложение:

```json title="claude_desktop_config.json"
{
  "mcpServers": {
    "memo": {
      "command": "/absolute/path/to/memo/target/release/memo",
      "args": ["/absolute/path/to/memo.json"]
    }
  }
}
```

**Другой хост** принимает те же команду и аргументы в собственном формате
конфигурации.

Затем скажите модели что-нибудь, что стоит сохранить, например
предпочтение, и в новом разговоре спросите об этом. Обратится ли модель к
`recall` сама, зависит от модели и хоста; инструкции делают это вероятным, а
промпт `catch_up` — явным.

:::note[Хост, который говорит на более старом MCP]
`memo` говорит на MCP 2026-07-28. Хост, который знает только предыдущее
поколение (2024-11-05 … 2025-11-25), к нему не подключится. Для такого хоста
соберите его с фичей neva [`legacy-spec`](../legacy-spec):

```bash
cargo build --release --features neva/legacy-spec
```

Ни строчки кода этого туториала не меняется, и его тесты проходят в обеих
сборках. Тогда сервер отправляет инструкции в результате `initialize`.
:::

## Что дальше {#where-to-go-next}

* **Поиск получше.** `Memory::recall` — единственное место, где происходит
  поиск: замените совпадение слов полнотекстовым поиском или эмбеддингами с
  векторным хранилищем, и больше ничего не изменится.
* **Одна память на несколько машин.** Обслуживайте её через
  [Streamable HTTP](../mcp-server/http) с `with_default_http()`, за
  [аутентификацией](../mcp-server/oauth), чтобы все хосты делили одни и те же
  заметки.
* **Сообщайте клиентам об изменении списка.** Хосту, который показывает
  заметки, можно сообщать, когда они меняются; см.
  [Подписки](../mcp-server/subscriptions).
* **Опубликуйте сервер.** [MCP Registry](../mcp-server/registry) описывает
  сервер для реестра, чтобы другие могли его установить.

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

    fn uri(&self) -> String {
        format!("memo://notes/{}", self.id)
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

    fn get(&self, id: u64) -> io::Result<Option<Note>> {
        let _lock = self.lock(false)?;
        let store = self.load()?;
        Ok(store.notes.into_iter().find(|note| note.id == id))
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

#[resources(blocking)]
fn list_notes(_params: ListResourcesRequestParams, memory: Dc<Memory>) -> Vec<Resource> {
    // A listing cannot fail, so a file that cannot be read lists nothing.
    let notes = memory.recall("").unwrap_or_else(|err| {
        eprintln!("memo: cannot read the notes: {err}");
        Vec::new()
    });
    notes
        .into_iter()
        .map(|note| Resource::new(note.uri(), format!("note {}", note.id))
            .with_descr(note.text)
            .with_mime("text/plain"))
        .collect()
}

#[resource(blocking, uri = "memo://notes/{id}", title = "A saved note", mime = "text/plain")]
fn note(memory: Dc<Memory>, uri: Uri, id: u64) -> Result<ResourceContents, Error> {
    let note = memory
        .get(id)?
        .ok_or_else(|| Error::new(ErrorCode::RESOURCE_NOT_FOUND, format!("there is no note {id}")))?;
    Ok(ResourceContents::new(uri).with_text(note.text))
}

#[prompt(blocking, descr = "Starts a conversation with the notes saved about a topic.")]
fn catch_up(memory: Dc<Memory>, topic: String) -> Result<PromptMessage, Error> {
    let notes = memory.recall(&topic)?;
    let mut text = if notes.is_empty() {
        format!("Nothing is saved about {topic} yet.\n")
    } else {
        format!("Here is what is saved about {topic}, newest first:\n")
    };
    for note in notes {
        text.push_str(&format!("- {} (note {})\n", note.text, note.id));
    }
    text.push_str("\nKeep it in mind for the rest of this conversation.");
    Ok(PromptMessage::user().with(text))
}

/// What the model reads about memo before it sees a single tool.
const INSTRUCTIONS: &str = "memo is your memory between conversations. \
    At the start of a task, call `recall` with its key words. When the user \
    states a preference, makes a decision, or corrects you, call `remember` \
    with one short sentence. When a note turns out wrong, `forget` it and \
    remember the right one.";

fn app(memory: Memory) -> App {
    App::new()
        .with_options(|opt| opt
            .with_stdio()
            .with_name("memo")
            .with_version(env!("CARGO_PKG_VERSION"))
            .with_instructions(INSTRUCTIONS))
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

    #[tokio::test]
    async fn tells_the_model_what_memo_is_for() {
        let client = TestClient::connect(app(memory("instructions"))).await.unwrap();
        assert_eq!(client.server_instructions(), Some(INSTRUCTIONS));
        client.shutdown().await.unwrap();
    }
}
```

</details>
