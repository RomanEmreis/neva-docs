---
sidebar_position: 17
---

# Обработка ошибок

Поведение ошибок в Neva зависит от того, какой тип обработчика их возвращает.

## Обработчики инструментов: все ошибки становятся ошибками инструмента {#tool-handlers-all-errors-become-tool-errors}

Для обработчиков `#[tool]` **любая ошибка, возвращённая из обработчика, всегда становится ошибкой инструмента** — успешным JSON-RPC ответом с `is_error: true` в содержимом. Модель ИИ получает её как читаемое содержимое и может анализировать его (повторить попытку, перефразировать, использовать запасной вариант).

Это применяется независимо от того, возвращаете ли вы `Err(...)` из `Result`, распространяете с помощью `?`, или явно вызываете `CallToolResponse::error()`:

```rust
use neva::prelude::*;

#[tool(descr = "Reads a record by ID")]
async fn get_record(id: String) -> Result<String, Error> {
    if id.is_empty() {
        // This becomes a tool error visible to the model
        return Err(Error::new(ErrorCode::InvalidParams, "id must not be empty"));
    }
    let record = load(&id)
        .await
        .map_err(|e| Error::new(ErrorCode::InternalError, e.to_string()))?;
    Ok(record)
}
```

Оператор `?` работает естественным образом — любой тип, реализующий `Into<Error>`, может быть распространён.

Также можно явно сигнализировать об ошибке инструмента, когда хотите остаться на пути возврата `CallToolResponse`:

```rust
#[tool(descr = "Searches the catalog")]
async fn search(query: String) -> CallToolResponse {
    match catalog_search(&query).await {
        Ok(results) if results.is_empty() => {
            CallToolResponse::error(format!("No results found for '{query}'"))
        }
        Ok(results) => CallToolResponse::json(results),
        Err(e) => CallToolResponse::error(format!("Search failed: {e}")),
    }
}
```

## Обработчики ресурсов и запросов: ошибки становятся JSON-RPC ошибками {#resource-and-prompt-handlers-errors-become-json-rpc-errors}

Для обработчиков `#[resource]` и `#[prompt]` возврат `Err(e)` распространяется как **JSON-RPC ответ с ошибкой** — сам запрос завершается с ошибкой, которая возвращается клиенту на уровне протокола, а не как читаемое содержимое.

```rust
#[resource(uri = "file://{path}", title = "Read file")]
async fn read_file(uri: Uri, path: String) -> Result<ResourceContents, Error> {
    let content = tokio::fs::read_to_string(&path).await?; // JSON-RPC error on failure
    Ok(ResourceContents::new(uri).with_text(content))
}
```

## JSON-RPC ошибки инфраструктурного уровня {#infrastructure-level-json-rpc-errors}

Некоторые ошибки автоматически генерируются фреймворком до запуска каких-либо обработчиков:

| Ситуация | Код ошибки |
|----------|------------|
| Имя инструмента или промпта не зарегистрировано | `InvalidParams` (-32602) |
| Метод не зарегистрирован | `MethodNotFound` (-32601) |
| URI ресурса не совпал | `ErrorCode::RESOURCE_NOT_FOUND` — `InvalidParams` (-32602) |
| Некорректное JSON-RPC сообщение | `ParseError` (-32700) |
| Неверная структура запроса | `InvalidRequest` (-32600) |
| Отсутствует обязательный ключ `_meta` | `InvalidParams` (-32602) + HTTP `400` |
| Заголовок маршрутизации расходится с телом | `HeaderMismatch` (-32020) + HTTP `400` |
| Запрос опирается на необъявленную возможность клиента | `MissingRequiredClientCapability` (-32021) + HTTP `400` |
| Узел называет версию протокола, которую сервер не поддерживает | `UnsupportedProtocolVersion` (-32022) + HTTP `400` |
| У вызывающего нет ни одной из [ролей или прав](./oauth#roles-permissions-and-scopes) элемента | `InvalidParams` (-32602) |
| Токену вызывающего не хватает scope, которого [требует](./oauth#scopes) элемент | `InsufficientScope` (-31403) + HTTP `403` |

## Тип `Error` {#the-error-type}

[`Error`](https://docs.rs/neva/latest/neva/error/struct.Error.html) оборачивает код ошибки JSON-RPC и сообщение:

```rust
use neva::prelude::*;

let err = Error::new(ErrorCode::InvalidParams, "Missing required field: name");
```

`err.code()` возвращает код, а `err.data()` —
[полезную нагрузку](#protocol-errors-with-a-data-payload), которую несут
некоторые коды: по ним клиент [и ветвится](../mcp-client/tools#when-a-call-fails),
когда запрос отклонён.

### Коды ошибок {#error-codes}

| Вариант `ErrorCode` | Код JSON-RPC | Описание |
|---------------------|--------------|----------|
| `ParseError` | -32700 | Получен некорректный JSON |
| `InvalidRequest` | -32600 | Не является допустимым объектом JSON-RPC |
| `MethodNotFound` | -32601 | Метод не существует |
| `InvalidParams` | -32602 | Параметры отсутствуют или имеют неверный тип |
| `InternalError` | -32603 | Непредвиденный сбой на стороне сервера |
| `UrlElicitationRequiredError` | -32042 | Взаимодействие требует URL-elicitation |
| `HeaderMismatch` | -32020 | Заголовок маршрутизации расходится с телом запроса |
| `MissingRequiredClientCapability` | -32021 | Запросу нужна возможность, которую клиент не объявил |
| `UnsupportedProtocolVersion` | -32022 | Запрошенная версия протокола не поддерживается |
| `InsufficientScope` | -31403 | Токен доступа выдаёт не все scope'ы, которых требует элемент. Собственный код neva: MCP такого не выделяет |

### Коды, которых neva не знает {#codes-neva-does-not-name}

`ErrorCode` помечен `#[non_exhaustive]`. Код, для которого у него нет варианта,
например собственный `-32001` сервера, хранится как `ErrorCode::Other(code)`,
поэтому ошибка, присланная узлом, всегда доходит до вызывающего с кодом,
сообщением и `data`. Преобразование в обе стороны — через `From`; `Error::new`
принимает и вариант, и просто число:

```rust compile
use neva::prelude::*;

fn describe(err: &Error) -> String {
    match err.code() {
        ErrorCode::InvalidParams => "the request was wrong".into(),
        ErrorCode::Other(code) => format!("the server's own code {code}"),
        // `ErrorCode` is `#[non_exhaustive]`: a match on it needs this arm.
        code => format!("code {}", i32::from(code)),
    }
}

fn main() {
    let err = Error::new(-32001, "the upstream service is down");
    assert_eq!(err.code(), ErrorCode::Other(-32001));
    assert_eq!(ErrorCode::from(-32602), ErrorCode::InvalidParams);
    println!("{}", describe(&err));
}
```

:::warning `ResourceNotFound` устарел
MCP 2026-07-28 отказался от отдельного кода `-32002` — «ресурс не найден»
теперь это `InvalidParams` (`-32602`). Вместо того чтобы называть вариант или
жёстко указывать `InvalidParams`, ссылайтесь на зависящую от поколения
константу
[`ErrorCode::RESOURCE_NOT_FOUND`](https://docs.rs/neva/latest/neva/error/enum.ErrorCode.html),
и код в протоколе будет соответствовать активному поколению автоматически:

```rust
let err = Error::new(ErrorCode::RESOURCE_NOT_FOUND, "no such resource");
```

Обработчик, который всё ещё возвращает старый вариант, продолжает работать —
`wire_code()` подменяет код на выходе.
:::

### Ошибки протокола с полезной нагрузкой `data` {#protocol-errors-with-a-data-payload}

Три кода из MCP 2026-07-28 несут структурированное поле `data`,
определённое спецификацией; оно прикрепляется методом
[`Error::with_data`](https://docs.rs/neva/latest/neva/error/struct.Error.html):

```rust
use neva::prelude::*;
use serde_json::json;

let err = Error::new(ErrorCode::UnsupportedProtocolVersion, "unsupported version")
    .with_data(json!({
        "supported": ["2026-07-28"],
        "requested": "2025-06-18"
    }));
```

| Код | Члены `data` |
|---|---|
| `HeaderMismatch` | — |
| `MissingRequiredClientCapability` | `requiredCapabilities` |
| `UnsupportedProtocolVersion` | `supported`, `requested` |

Все три отвечают HTTP `400`. На HTTP-транспорте neva формирует их за вас;
вручную их приходится создавать только в собственном
[обработчике](./basics#custom-handlers) или [движке](./custom-http).

`InsufficientScope` несёт `requiredScopes` — все scope'ы, которых требует
элемент, — и `missingScopes` — те, которых нет у токена. Он отвечает HTTP `403`
с вызовом `WWW-Authenticate: Bearer error="insufficient_scope"`, называющим
`requiredScopes`, — по нему клиент и [добирает права](./oauth#scopes).

## Автоматические преобразования {#automatic-conversions}

Neva реализует `From` для распространённых типов ошибок, чтобы их можно было распространять с помощью `?`:

```rust
use neva::prelude::*;

#[tool(descr = "Parses a JSON payload")]
async fn parse_data(raw: String) -> Result<String, Error> {
    // serde_json::Error → Error, result becomes a tool error
    let value: serde_json::Value = serde_json::from_str(&raw)?;
    Ok(value.to_string())
}

#[resource(uri = "file://{path}", title = "Read file")]
async fn read_file(uri: Uri, path: String) -> Result<ResourceContents, Error> {
    // std::io::Error → Error, result becomes a JSON-RPC error
    let content = tokio::fs::read_to_string(&path).await?;
    Ok(ResourceContents::new(uri).with_text(content))
}
```

## Ошибки в промежуточных обработчиках {#errors-in-middleware}

Промежуточный обработчик получает `MwContext` и возвращает `Response`. Для прерывания с ошибкой сконструируйте ответ с ошибкой напрямую — возвращённый без вызова `next`, он и станет ответом вызывающей стороне:

```rust
use neva::prelude::*;

async fn auth_check(ctx: MwContext, next: Next) -> Response {
    if !is_authorized(&ctx) {
        let err = Error::new(ErrorCode::InvalidParams, "Unauthorized");
        return Response::error(ctx.id(), err);
    }
    next(ctx).await
}
```

Что доходит до вызывающей стороны после вызова `next`, см. в разделе
[Ответить на запрос самому](./middlewares#answering-a-request-yourself).
