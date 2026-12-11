---
sidebar_position: 11
---

# Промежуточные обработчики

Neva поддерживает конвейер промежуточных обработчиков, позволяющий перехватывать, изучать или изменять запросы до и после их обработки. Промежуточные обработчики — это асинхронные функции, принимающие [`MwContext`](https://docs.rs/neva/latest/neva/middleware/struct.MwContext.html) и обратный вызов [`Next`](https://docs.rs/neva/latest/neva/middleware/type.Next.html).

## Написание промежуточного обработчика {#writing-a-middleware}

Промежуточный обработчик имеет следующую сигнатуру:

```rust
async fn my_middleware(ctx: MwContext, next: Next) -> Response {
    // Logic before the handler runs
    let resp = next(ctx).await;
    // Logic after the handler runs
    resp
}
```

Вызов `next(ctx).await` передаёт управление следующему промежуточному
обработчику или конечному обработчику. Код после него выполняется, когда
обработчик закончил: здесь удобно записать, сколько длился запрос, или
освободить то, что подготовил промежуточный обработчик.

## Ответить на запрос самому {#answering-a-request-yourself}

Промежуточный обработчик, который возвращается, **не** вызвав `next`, сам
отвечает на запрос: то, что он вернул, уходит вызывающей стороне — по любому
транспорту и внутри пакета тоже. Ответ стройте с id запроса:

```rust compile
use neva::prelude::*;

async fn require_params(ctx: MwContext, next: Next) -> Response {
    if ctx.request().is_some_and(|req| req.params.is_none()) {
        let err = Error::new(ErrorCode::InvalidParams, "a tool call needs params");
        return Response::error(ctx.id(), err);
    }
    next(ctx).await
}
```

Если промежуточный обработчик уже вызвал `next`, вызывающая сторона получает
ответ обработчика: он уходит, когда запрос доходит до конца конвейера, поэтому
другой `Response`, возвращённый после этого, не отправляется. И этот ответ —
не то, что возвращает `next(ctx).await`: после ответа на запрос `next` отдаёт
заглушку с идентификатором запроса и результатом `null`. Всё, что нужно
промежуточному обработчику, берите из запроса до вызова `next`, а не из ответа.

Исключение — промежуточный обработчик, который перестал ждать `next` до того,
как ответ ушёл, например по таймауту: тогда ответом становится его
собственный.

```rust compile
use neva::prelude::*;
use std::time::Duration;

async fn deadline(ctx: MwContext, next: Next) -> Response {
    let id = ctx.id();
    match tokio::time::timeout(Duration::from_secs(5), next(ctx)).await {
        Ok(resp) => resp,
        Err(_) => Response::error(id, Error::new(ErrorCode::InternalError, "timed out")),
    }
}
```

Уведомление ответа не получает ни в каком случае.

## Кто вызывает {#who-is-calling}

На HTTP-сервере с аутентификацией
[`MwContext::claims()`](https://docs.rs/neva/latest/neva/middleware/struct.MwContext.html#method.claims)
возвращает claims токена вызывающей стороны — те же, что обработчик читает через
[`ctx.claims()`](./oauth#who-is-calling), и `None` в тех же случаях:

```rust compile
use neva::prelude::*;

async fn audit(ctx: MwContext, next: Next) -> Response {
    let client = ctx.claims().and_then(|c| c.client_id()).unwrap_or("-");
    tracing::info!("tool call by client {client}");
    next(ctx).await
}
```

## Глобальный промежуточный обработчик {#global-middleware}

Используйте [`wrap()`](https://docs.rs/neva/latest/neva/app/struct.App.html#method.wrap) для регистрации промежуточного обработчика, который оборачивает **все входящие запросы**:

```rust
async fn logging_middleware(ctx: MwContext, next: Next) -> Response {
    let id = ctx.id();
    tracing::info!("Request start: {id:?}");
    let resp = next(ctx).await;
    tracing::info!("Request end: {id:?}");
    resp
}

#[tokio::main]
async fn main() {
    App::new()
        .with_options(|opt| opt.with_stdio())
        .wrap(logging_middleware)
        .run()
        .await;
}
```

## Промежуточный обработчик для инструментов {#tool-scoped-middleware}

Используйте [`wrap_tools()`](https://docs.rs/neva/latest/neva/app/struct.App.html#method.wrap_tools) для применения промежуточного обработчика ко **всем запросам `tools/call`**:

```rust
async fn global_tool_middleware(ctx: MwContext, next: Next) -> Response {
    tracing::info!("Tool called");
    next(ctx).await
}

App::new()
    .with_options(|opt| opt.with_stdio())
    .wrap_tools(global_tool_middleware)
    .run()
    .await;
```

## Промежуточный обработчик для конкретного обработчика {#per-handler-middleware}

Промежуточный обработчик можно привязать к конкретному инструменту, запросу или обработчику, используя параметр `middleware` в атрибутном макросе:

```rust
async fn specific_middleware(ctx: MwContext, next: Next) -> Response {
    tracing::info!("Hello from specific middleware");
    next(ctx).await
}

#[tool(middleware = [specific_middleware])]
async fn greeter(name: String) -> String {
    format!("Hello, {name}!")
}

#[prompt(middleware = [specific_middleware])]
async fn my_prompt(topic: String) -> PromptMessage {
    PromptMessage::user()
        .with(format!("Topic: {topic}"))
}

#[handler(command = "ping", middleware = [specific_middleware])]
async fn ping_handler() {
    eprintln!("pong");
}
```

## Комбинирование промежуточных обработчиков {#combining-middlewares}

Глобальные, инструментальные и поэлементные промежуточные обработчики можно комбинировать в одном приложении. Для запроса `tools/call` они выполняются в следующем порядке:

1. Глобальный промежуточный обработчик (`wrap`)
2. Промежуточный обработчик инструментов (`wrap_tools`)
3. Поэлементный промежуточный обработчик (`middleware = [...]`)
4. Обработчик инструмента

```rust
async fn logging_middleware(ctx: MwContext, next: Next) -> Response {
    tracing::info!("1. Global");
    next(ctx).await
}

async fn tool_middleware(ctx: MwContext, next: Next) -> Response {
    tracing::info!("2. Tool-scoped");
    next(ctx).await
}

async fn specific_middleware(ctx: MwContext, next: Next) -> Response {
    tracing::info!("3. Per-handler");
    next(ctx).await
}

#[tool(middleware = [specific_middleware])]
async fn greeter(name: String) -> String {
    format!("Hello, {name}!")
}

#[tokio::main]
async fn main() {
    App::new()
        .with_options(|opt| opt.with_stdio())
        .wrap(logging_middleware)
        .wrap_tools(tool_middleware)
        .run()
        .await;
}
```

## Обучение на примерах {#learn-by-example}

Полный [пример](https://github.com/RomanEmreis/neva/tree/main/examples/middlewares) доступен здесь.
