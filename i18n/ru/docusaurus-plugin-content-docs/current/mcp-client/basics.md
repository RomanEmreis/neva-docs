---
sidebar_position: 1
---

# Основы

Давайте воспользуемся MCP-клиентом Neva для подключения к вашим MCP-серверам (и другим тоже).

## Создание приложения {#create-an-app}

Создайте новое бинарное приложение:
```bash
cargo new neva-mcp-client
cd neva-mcp-client
```

Добавьте следующие зависимости в ваш `Cargo.toml`:

```toml
[dependencies]
neva = { version = "0.10", features = ["client-full"] }
tokio = { version = "1", features = ["full"] }
```

## Вызов инструмента {#call-a-tool}

Для начала вызовем инструмент, созданный в разделе [основы сервера](/docs/mcp-server/basics#setup-a-tool).

```rust
use neva::prelude::*;

#[tokio::main]
async fn main() -> Result<(), Error> {
    let mut client = Client::new()
        .with_options(|opt| opt
            .with_stdio(
                "cargo", 
                ["run", "--manifest-path", "./neva-mcp-server/Cargo.toml"]));
    
    client.connect().await?;
    
    let args = ("name", "John");
    let result = client.tools().call("hello", args).await?;

    println!("{:?}", result.content);
    
    client.disconnect().await
}
```

Здесь мы настраиваем [MCP-клиент](https://docs.rs/neva/latest/neva/client/struct.Client.html) для подключения к серверу через `stdio`.
После подключения можно вызывать инструменты, получать запросы или читать ресурсы вплоть до отключения (или удаления клиента).

Примитивы сервера сгруппированы так же, как MCP называет свои методы, — по
одному пространству имён на префикс:

| Пространство имён | Методы |
|---|---|
| [`client.tools()`](https://docs.rs/neva/latest/neva/client/api/struct.Tools.html) | `tools/list`, `tools/call` |
| [`client.resources()`](https://docs.rs/neva/latest/neva/client/api/struct.Resources.html) | `resources/list`, `resources/templates/list`, `resources/read` |
| [`client.prompts()`](https://docs.rs/neva/latest/neva/client/api/struct.Prompts.html) | `prompts/list`, `prompts/get` |
| [`client.tasks()`](https://docs.rs/neva/latest/neva/client/api/struct.Tasks.html) | `tasks/get`, `tasks/update`, `tasks/cancel` — см. [Задачи](./tasks) |

Каждое пространство имён — `Copy`-представление, заимствованное у клиента,
поэтому их можно держать сколько угодно одновременно:
`let (tools, prompts) = (client.tools(), client.prompts());`.

:::note `disconnect()` — локальная операция
Он останавливает транспорт и **ничего** не отправляет по сети. В протоколе
нет прощального сообщения: о том, что клиента больше нет, сервер узнаёт по
закрытому соединению.
:::

## Когда `connect` не удался {#when-connect-fails}

`connect()` запускает транспорт, и транспорт, который не запустился, сообщает
об этом **сразу**: команда stdio, которую не удалось запустить, отвергнутая
конфигурация OAuth или TLS, неудачная привязка к порту. Это больше не
всплывает позже как истёкший таймаут запроса, а клиенту, которому вовсе не
задали транспорт, об этом говорят на `connect`, а не на первом вызове.

Неудача на этапе подъёма оставляет клиент целым: настроенный транспорт
никуда не делся, поэтому тем же клиентом можно попробовать ещё раз — или
направить его в другое место.

```rust compile
use neva::prelude::*;

#[tokio::main]
async fn main() -> Result<(), Error> {
    let mut client = Client::new()
        .with_options(|opt| opt.with_stdio("weather-mcp", ["--stdio"]));

    if let Err(err) = client.connect().await {
        eprintln!("the installed server did not start: {err}");

        // The same client, pointed at a locally built copy instead.
        client = client.with_options(|opt| opt
            .with_stdio("cargo", ["run", "-p", "weather-mcp"]));
        client.connect().await?;
    }

    let tools = client.tools().list(None).await?;
    println!("{} tools", tools.tools.len());

    client.disconnect().await
}
```

:::note Что можно повторить, а что нет
Всё, что транспорт отверг **целиком**: ничего не израсходовано, поэтому
следующая попытка — настоящая попытка. Когда транспорт уже запущен, более
поздний сбой (например, сервер отвечает на discovery ошибкой) повтором не
отменяется: нужен новый `Client`, потому что stdio-серверу в любом случае
нужен новый дочерний процесс.
:::

## Инструкции сервера {#server-instructions}

Сервер может сказать, как им пользоваться: для чего нужны его инструменты и
когда за них браться.
[`server_instructions()`](https://docs.rs/neva/latest/neva/client/struct.Client.html#method.server_instructions)
возвращает то, что он сказал:

```rust compile
use neva::prelude::*;

#[tokio::main]
async fn main() -> Result<(), Error> {
    let mut client = Client::new()
        .with_options(|opt| opt.with_default_http());
    client.connect().await?;

    if let Some(instructions) = client.server_instructions() {
        println!("{instructions}");
    }

    client.disconnect().await
}
```

Они приходят с результатом `server/discover` или, от
[легаси-сервера](./http#talking-to-a-legacy-server), с результатом
`initialize`, поэтому до `connect()` это `None` — и `None` от сервера, который
[их не задал](../mcp-server/basics#instructions-for-the-client).

Инструкции написаны для модели. Приложение, которое отдаёт ей инструменты
сервера, обычно кладёт их в системный промпт — как это сделать и за чем при
этом следить, показывает [мост svir](../svir#the-servers-instructions).

## Получение промпта {#get-a-prompt}

Далее получим [промпт](/docs/mcp-server/basics#adding-a-prompt-handler), чтобы увидеть, как они работают на стороне клиента.

```rust
let args = ("lang", "Rust");
let prompt = client.prompts().get("hello_world_code", args).await?;
```

## Чтение ресурса {#read-a-resource}

Затем прочитаем ресурс, объявленный [здесь](/docs/mcp-server/basics#adding-a-resource-tempate-handler).
```rust
let resource = client.resources().read("res://resource-1").await?;
```

## Список инструментов, промптов и ресурсов {#list-of-tools-prompts-and-resources}

Наконец, вот как динамически изучить все доступные инструменты, промпты и ресурсы.

```rust
// Every tool, every page of them
let tools = client.tools().list_all().await?;

// Every resource
let resources = client.resources().list_all().await?;

// The first page of resource templates
let templates = client.resources().templates(None).await?;

// Every prompt
let prompts = client.prompts().list_all().await?;
```

`list_all()` обходит список страница за страницей и возвращает элементы
вместе. Если сервер всё ещё отдаёт страницы после 64-й, это **ошибка**, а не
частичный список: обрезанный список выглядел бы полным.

## Пагинация {#pagination}

Большие списки по умолчанию возвращаются постранично по 10 элементов.
Чтобы обходить их самостоятельно, `list(cursor)` запрашивает одну страницу:
`None` — первую, а [`next_cursor`](https://docs.rs/neva/latest/neva/types/cursor/struct.Cursor.html)
предыдущей страницы — следующую:

```rust
// First 10
let resources = client.resources().list(None).await?;

// Next 10
let resources = client.resources().list(resources.next_cursor).await?;

// Next 10
let resources = client.resources().list(resources.next_cursor).await?;
```

Списки на стороне сервера упорядочены детерминированно по имени, поэтому
постраничный обход никогда не пропускает и не дублирует запись. См.
[Порядок в списке](../mcp-server/tools#listing-order).

## Совместное использование клиента {#sharing-a-client}

Все методы запросов принимают `&self`, поэтому подключённый клиент можно
разделить между задачами — положите его в `Arc` и клонируйте дескриптор:

```rust
use std::sync::Arc;
use neva::prelude::*;

#[tokio::main]
async fn main() -> Result<(), Error> {
    let mut client = Client::new()
        .with_options(|opt| opt.with_default_http());
    client.connect().await?;

    let client = Arc::new(client);
    let calls = ["London", "Paris", "Tokyo"].map(|city| {
        let client = client.clone();
        tokio::spawn(async move {
            client.tools().call("get_weather", ("city", city)).await
        })
    });

    for call in calls {
        println!("{:?}", call.await);
    }
    Ok(())
}
```

Настройка по-прежнему требует `&mut self`: `connect`, обработчики `map_*` и
`on_*` и корневые каталоги настраиваются до того, как клиент станет общим.

## Уведомления и запросы сервера {#notifications-and-server-requests}

Клиент читает то, что присылает сервер, в одном цикле, и этот цикл никогда не
ждёт ваших обработчиков. Уведомления попадают в свои обработчики
([`subscribe`](./subscriptions) и помощники `on_*`) по одному, в порядке
прихода, в отдельной задаче. Каждый запрос сервера —
[elicitation](./elicitation), [сэмплирование](./sampling) или
[корневые каталоги](./roots) — обрабатывается в собственной задаче. Поэтому
медленный обработчик задерживает уведомления за собой, но никогда — ответы на
ваши вызовы.

Это же значит, что вызов может вернуться раньше, чем обработано уведомление,
пришедшее перед его ответом. Чтобы действовать по тому, что увидел обработчик,
пусть обработчик отправит это куда-нибудь, например в канал, а вы ждите там:

```rust
use neva::types::notification::Notification;

let (tx, mut rx) = tokio::sync::mpsc::unbounded_channel();
client.on_tools_changed(move |_: Notification| {
    let tx = tx.clone();
    async move {
        let _ = tx.send(());
    }
});

client.tools().call("install_plugin", ("name", "weather")).await?;

// The tool list changed: re-list once the handler has seen it.
rx.recv().await;
let tools = client.tools().list_all().await?;
```

## Таймауты и отмена {#timeouts-and-cancellation}

Запрос, которого клиент перестал ждать, **отменяется** — когда он превышает
таймаут ([`with_timeout`](https://docs.rs/neva/latest/neva/client/options/struct.McpOptions.html#method.with_timeout),
по умолчанию 10 секунд) и когда его future удаляется, например
`tokio::time::timeout` или проигравшей веткой `select!`:

```rust
use std::time::Duration;

// Dropped after a second: the server is told to stop working on it.
let result = tokio::time::timeout(
    Duration::from_secs(1),
    client.tools().call("slow_report", ()),
).await;
```

Как об этом узнаёт сервер, зависит от транспорта. Через Streamable HTTP в MCP
2026-07-28 клиент закрывает поток ответа запроса — там это *и есть* отмена, и
`notifications/cancelled` не отправляется. Через stdio и легаси-узлу клиент
отправляет `notifications/cancelled`. В любом случае слот ожидания запроса
освобождается сразу, а запоздавший ответ на него отбрасывается. Запросы
брошенного [пакета](./batch) тоже отменяются; легаси-`initialize`, который
спецификация отменять не разрешает, — никогда.

## Кэширование {#caching}

Каждый результат-список — а также `server/discover` и `resources/read` —
несёт `ttlMs` и `cacheScope`. В MCP 2026-07-28 это **обязательные** члены, а
не опциональные подсказки, поэтому клиент всегда знает, как долго результат
остаётся актуальным и кому его можно показывать:

| `cacheScope` | Смысл |
|---|---|
| `private` | Кэшируется только для этого клиента (значение по умолчанию) |
| `public` | Может использоваться разными клиентами |

## Обучение на примерах {#learn-by-example}
Полный [пример](https://github.com/RomanEmreis/neva/tree/main/examples/client) доступен здесь.
