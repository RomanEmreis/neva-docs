---
sidebar_position: 10
---

# Пакетные запросы

Neva поддерживает **пакетные запросы JSON-RPC 2.0** — способ отправить несколько запросов к серверу за один сетевой обмен и получить все ответы сразу.
Это удобно, когда нужно получить несколько независимых данных (список инструментов, ресурсы, результаты промптов и т.д.) и хочется минимизировать задержку.

## Создание пакета {#building-a-batch}

Используйте [`client.batch()`](https://docs.rs/neva/latest/neva/client/struct.Client.html#method.batch), чтобы получить [`BatchBuilder`](https://docs.rs/neva/latest/neva/client/batch/struct.BatchBuilder.html), добавьте нужные запросы цепочкой и вызовите `.send()`:

```rust
use neva::prelude::*;

#[tokio::main]
async fn main() -> Result<(), Error> {
    let mut client = Client::new()
        .with_options(|opt| opt.with_default_http());

    client.connect().await?;

    let responses = client
        .batch()
        .list_tools()
        .list_resources()
        .call_tool("add", [("a", 40_i32), ("b", 2_i32)])
        .send()
        .await?;

    println!("{responses:?}");

    client.disconnect().await
}
```

[`send()`](https://docs.rs/neva/latest/neva/client/batch/struct.BatchBuilder.html#method.send) возвращает `Vec<Response>` в том же порядке, в котором были добавлены запросы.

## Доступные методы пакета {#available-batch-methods}

| Метод | Эквивалент одиночного вызова |
|---|---|
| `.list_tools()` | `client.tools().list(None)` |
| `.call_tool(name, args)` | `client.tools().call(name, args)` |
| `.list_resources()` | `client.resources().list(None)` |
| `.read_resource(uri)` | `client.resources().read(uri)` |
| `.list_resource_templates()` | `client.resources().templates(None)` |
| `.list_prompts()` | `client.prompts().list(None)` |
| `.get_prompt(name, args)` | `client.prompts().get(name, args)` |
| `.notify(method, params)` | уведомление без ожидания ответа |

:::warning `ping` нет
В MCP 2026-07-28 нет метода `ping`, поэтому в сборке по умолчанию нет
`BatchBuilder::ping` и `Client::ping`. Если нужна проверка живости,
используйте [собственный обработчик](../mcp-server/basics#custom-handlers)
под своим именем метода. Под флагом
[`legacy-spec`](../legacy-spec.md) они возвращаются.
:::

## Пакеты и multi round-trip запросы {#batches-and-multi-round-trip-requests}

Пакет, в котором происходит получение данных, проходит через цикл повторов
[MRTR](../spec-2026-07-28.md#multi-round-trip-requests-mrtr) пошагово: одна
запись в транспорт на раунд, а слоты возвращаются в порядке ввода независимо
от того, сколько раундов потребовалось каждому. Число повторов на слот
ограничивается через `McpOptions::with_max_mrtr_rounds`.

:::note Заголовки маршрутизации на пакете отклоняются
Ни один метод и ни одно имя не описывают пакет, поэтому `Mcp-Method` /
`Mcp-Name` / `Mcp-Param-{name}` с ним отправлять **нельзя** — пакет с этими
заголовками отклоняется целиком. Клиент neva не добавляет их за вас; это
важно, если вы находитесь за прокси, который подставляет заголовки.

Обязательные ключи `_meta` при этом действуют, и запросы внутри пакета
проверяются по одному.
:::

## Обработка ответов {#processing-responses}

Каждый элемент возвращаемого `Vec<Response>` соответствует запросу по порядку. Используйте [`into_result::<T>()`](https://docs.rs/neva/latest/neva/types/enum.Response.html#method.into_result) для десериализации ответа в нужный тип:

```rust
let responses = client
    .batch()
    .list_tools()
    .call_tool("add", [("a", 40_i32), ("b", 2_i32)])
    .send()
    .await?;

let tools = responses[0].clone().into_result::<ListToolsResult>()?;
let add   = responses[1].clone().into_result::<CallToolResponse>()?;

println!("Tools: {:?}", tools.tools);
println!("add(40, 2) = {:?}", add.content);
```

### Деструктуризация по шаблону {#pattern-destructuring}

Для пакета фиксированного размера можно деструктурировать срез напрямую:

```rust
let responses = client
    .batch()
    .list_tools()
    .list_resources()
    .list_prompts()
    .call_tool("add", [("a", 40_i32), ("b", 2_i32)])
    .read_resource("notes://daily")
    .get_prompt("greeting", [("name", "Neva")])
    .send()
    .await?;

let [tools, resources, prompts, add_result, daily, greeting] =
    responses.as_slice() else {
        return Err(Error::new(ErrorCode::InternalError, "unexpected number of responses"));
    };

let tools   = tools.clone().into_result::<ListToolsResult>()?;
let add     = add_result.clone().into_result::<CallToolResponse>()?;
let daily   = daily.clone().into_result::<ReadResourceResult>()?;
let greeting = greeting.clone().into_result::<GetPromptResult>()?;
```

## Уведомления в пакете {#notifications-in-a-batch}

Уведомления отправляются без ожидания ответа — они включаются в запрос, но **не** порождают слот в возвращаемом `Vec`:

```rust
use serde_json::json;

let responses = client
    .batch()
    .notify("notifications/message", Some(json!({ "level": "info", "data": "hello" })))
    .list_tools()
    .send()
    .await?;

// responses has 1 element (only list_tools produced a response)
let tools = responses[0].clone().into_result::<ListToolsResult>()?;
```

## Пакеты, собранные вручную {#hand-built-batches}

[`client.call_batch(items)`](https://docs.rs/neva/latest/neva/client/struct.Client.html#method.call_batch)
отправляет `Vec<MessageEnvelope>`, собранный вами, — `BatchBuilder` построен
поверх него. Клиент нумерует каждый отправляемый запрос, и эти тоже: в сети
каждый несёт идентификатор, сгенерированный клиентом, а каждый ответ
возвращается с тем идентификатором, который дали вы. Ваш собственный
идентификатор мог бы совпасть с идентификатором запроса, ответ на который ещё
не пришёл, — брошенного запроса или другого пакета в полёте, — и тогда этот
ответ достался бы не тому ожидающему.

Как и любой запрос, пакет, который вызывающий перестал ждать,
[отменяется](./basics#timeouts-and-cancellation) — каждый запрос в нём.

## На стороне сервера {#server-side}

Никакой дополнительной настройки сервера не требуется. Любой Neva-сервер — на транспортах `stdio` и HTTP — обрабатывает пакетные запросы JSON-RPC 2.0 автоматически.
Стандартной конфигурации достаточно:

```rust
use neva::prelude::*;

#[tokio::main]
async fn main() {
    App::new()
        .with_options(|opt| opt.with_default_http())
        .run()
        .await;
}
```

## Обучение на примерах {#learn-by-example}

Полный [пример](https://github.com/RomanEmreis/neva/tree/main/examples/batch) доступен здесь.
