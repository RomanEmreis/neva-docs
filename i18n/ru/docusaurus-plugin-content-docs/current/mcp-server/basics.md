---
sidebar_position: 1
---

# Основы

Давайте создадим простой MCP-сервер с Neva и добавим обработчики инструментов, промптов и ресурсов.

## Создание приложения {#create-an-app}

Создайте новое бинарное приложение:
```bash
cargo new neva-mcp-server
cd neva-mcp-server
```

Добавьте следующие зависимости в ваш `Cargo.toml`:

```toml
[dependencies]
neva = { version = "0.10", features = ["server-full"] }
tokio = { version = "1", features = ["full"] }
```

## Настройка инструмента {#setup-a-tool}
Начнём с добавления простого инструмента — функции, которая приветствует пользователя по имени.

Создайте основной файл приложения `main.rs`:

```rust
use neva::prelude::*;

#[tool(descr = "A say hello tool")]
async fn hello(name: String) -> String {
    format!("Hello, {name}!")
}

#[tokio::main]
async fn main() {
    App::new()
        .with_options(|opt| opt
            .with_stdio()
            .with_name("Sample MCP server")
            .with_version("1.0.0"))
        .run()
        .await;
}
```

В приведённом коде настроен MCP-сервер, работающий на транспорте `stdio`, и объявлен асинхронный обработчик инструмента с помощью атрибутного макроса [tool](https://docs.rs/neva/latest/neva/attr.tool.html). Макрос извлекает параметр `name` как `String` и ожидает возврата строки `String`. Он также регистрирует инструмент `hello` с указанным описанием.

Помимо `descr`, инструмент можно настроить с помощью следующих параметров:
- `title` — заголовок инструмента.
- `input_schema` — схема входных данных инструмента.
- `output_schema` — схема выходных данных инструмента.
- `annotations` — произвольные [метаданные](https://docs.rs/neva/latest/neva/types/tool/struct.ToolAnnotations.html).
- `roles` и `permissions` — определяют, кто может запускать инструмент при использовании потокового HTTP-транспорта с OAuth.
- `scopes` — OAuth scope'ы, которые должен выдавать токен доступа вызывающего, все до одного. Токен, которому не хватает хотя бы одного, получает `403` со [step-up-вызовом](./oauth#scopes).

## Тестирование MCP-сервера {#testing-the-mcp-server}

Для тестирования можно воспользоваться [MCP Inspector](https://github.com/modelcontextprotocol/inspector), запустив следующую команду:
```bash
npx @modelcontextprotocol/inspector cargo run
```
Это запустит пользовательский интерфейс MCP Inspector, позволяющий интерактивно исследовать инструменты, промпты и ресурсы сервера.

Чтобы тестировать сервер из Rust, `neva::testing::TestClient` запускает
приложение внутри теста и вызывает его через канал в памяти. См.
[Тестирование](./testing).

## Добавление обработчика промпта {#adding-a-prompt-handler}

Далее аналогичным образом добавим обработчик промпта с помощью атрибутного макроса [prompt](https://docs.rs/neva/latest/neva/attr.prompt.html):
```rust
#[prompt(descr = "Generates a user message requesting a hello world code generation.")]
async fn hello_world_code(lang: String) -> PromptMessage {
    PromptMessage::user()
        .with(format!("Write a hello-world function on {lang}"))
}
```

## Добавление обработчика шаблона ресурса {#adding-a-resource-tempate-handler}

По той же схеме с помощью специального атрибутного макроса [resource](https://docs.rs/neva/latest/neva/attr.resource.html) можно определить обработчик ресурса с минимальным количеством шаблонного кода:
```rust
#[resource(
    uri = "res://{name}",
    title = "Read resource",
    descr = "Some details about resource",
    mime = "application/octet-stream",
    annotations = r#"{
        "audience": ["user"],
        "priority": 1.0
    }"#
)]
async fn get_res(uri: Uri, name: String) -> ResourceContents {
    let data = "some file contents"; // Read a resource from some source

    ResourceContents::new(uri)
        .with_title(name)
        .with_blob(data)
}
```

## Произвольные обработчики {#custom-handlers}

Используйте [`#[handler]`](https://docs.rs/neva/latest/neva/attr.handler.html) для обработки любого сырого JSON-RPC метода — в том числе нестандартных методов, выходящих за рамки спецификации MCP. Это полезно для реализации собственных расширений протокола или сообщений координации между серверами.

Параметр `command` задаёт имя обрабатываемого JSON-RPC метода:

```rust
use neva::prelude::*;

#[handler(command = "custom/ping")]
async fn ping_handler() {
    eprintln!("pong");
}
```

:::note
В MCP 2026-07-28 нет собственного метода `ping`, поэтому проверку живости вы
определяете сами: выбирайте имя за пределами стандартного пространства имён,
как выше.
:::

Функции-обработчики могут принимать любые параметры, реализующие [`FromHandlerParams`](https://docs.rs/neva/latest/neva/app/handler/trait.FromHandlerParams.html):

```rust
use neva::prelude::*;

/// Receives the full request and the current MCP context
#[handler(command = "custom/status")]
async fn status_handler(ctx: Context, req: Request) -> String {
    let session = ctx.session_id
        .map(|id| id.to_string())
        .unwrap_or_else(|| "none".into());
    format!("session={session} method={}", req.method)
}
```

Доступные встроенные типы параметров:

| Тип | Предоставляет |
|-----|---------------|
| `Context` | Текущий контекст запроса (изменение реестров инструментов, промптов и ресурсов, уведомление [подписчиков](./subscriptions), запрос ввода у клиента и т.д.) |
| `Request` | Сырой JSON-RPC запрос (метод, параметры, заголовки, claims) |
| `RequestId` | Идентификатор запроса |
| `RuntimeMcpOptions` | Конфигурация сервера во время выполнения |

Обработчики также поддерживают параметр `middleware`, как и `#[tool]` и `#[prompt]`:

```rust
async fn audit(ctx: MwContext, next: Next) -> Response {
    tracing::info!("custom command called");
    next(ctx).await
}

#[handler(command = "custom/action", middleware = [audit])]
async fn action_handler(req: Request) {
    tracing::info!("handling {}", req.method);
}
```

## Как подключается клиент {#how-a-client-connects}

Рукопожатия `initialize` / `initialized` больше нет. Клиент открывает
соединение единственным запросом **`server/discover`**, и neva отвечает на
него за вас: `DiscoverResult` объявляет версии, которые поддерживает сервер
(`supportedVersions`), и его возможности, собранные из того, что вы
зарегистрировали и настроили.

Сервер представляется в `_meta` **каждого** результата, под ключом
`io.modelcontextprotocol/serverInfo`, — по значениям `with_name()` /
`with_version()` выше.

Подробнее — [MCP 2026-07-28](../spec-2026-07-28.md#discovery-replaces-the-handshake),
а если нужно обслуживать клиентов до 2026-07-28 — см.
[Легаси-спецификация](../legacy-spec.md).

## Инструкции для клиента {#instructions-for-the-client}

Сервер может ещё и сказать, для чего он нужен.
[`with_instructions()`](https://docs.rs/neva/latest/neva/app/options/struct.McpOptions.html#method.with_instructions)
задаёт поле `instructions`, которое neva отправляет в результате
`server/discover`:

```rust compile
use neva::prelude::*;

#[tokio::main]
async fn main() {
    App::new()
        .with_options(|opt| opt
            .with_stdio()
            .with_name("memory")
            .with_version("1.0.0")
            .with_instructions("Recall before answering; record what you learn."))
        .run()
        .await;
}
```

Клиент может передать их своей модели — часто раньше, чем модель увидит хоть
один инструмент, — поэтому здесь место тому, чего не скажет описание
отдельного инструмента: для чего инструменты нужны вместе и когда модели
браться за них без подсказки.

Спецификация не ограничивает длину, но клиенты могут обрезать текст — Claude
Code оставляет первые 4 096 символов, — поэтому главное ставьте в начало.
Сервер без `with_instructions()` не отправляет `instructions` вовсе. В профиле
[`legacy-spec`](../legacy-spec.md) они уходят в результате `initialize`, а
клиент в обоих случаях читает их через
[`server_instructions()`](../mcp-client/basics#server-instructions).

## Поддержка пакетных запросов JSON-RPC 2.0 {#json-rpc-20-batch-support}

Neva-серверы обрабатывают [пакетные запросы JSON-RPC 2.0](https://www.jsonrpc.org/specification#batch) автоматически — на транспортах `stdio` и HTTP — без какой-либо дополнительной настройки.
Когда клиент отправляет пакет (JSON-массив объектов запросов), сервер обрабатывает каждый запрос и возвращает ответы в виде JSON-массива в том же порядке.
JSON-массив всегда читается как пакет, и на каждый элемент отвечают отдельно;
элемент, который не является запросом, ответом или уведомлением JSON-RPC,
получает собственную ошибку.

Клиентский API описан в [руководстве по пакетным запросам](/docs/mcp-client/batch).

## Обучение на примерах {#learn-by-example}
Полный [пример](https://github.com/RomanEmreis/neva/tree/main/examples/server) доступен здесь.
