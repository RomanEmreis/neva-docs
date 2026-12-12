---
sidebar_position: 23
---

# Тестирование

[`neva::testing::TestClient`](https://docs.rs/neva/latest/neva/testing/struct.TestClient.html)
запускает `App` в задаче теста и подключает к нему `Client` через канал в
памяти. Нет ни дочернего процесса, ни порта: тест вызывает инструменты
сервера, читает его ресурсы и получает промпты так же, как клиент на другом
конце stdio, и проверяет, что пришло в ответ.

Канал несёт тот же построчный JSON, что и транспорт stdio, через те же
читатель и писатель, поэтому запрос проходит тот же путь, что и в реальном
обмене, а тип, который не переживает сериализацию, падает в тесте так же, как
упал бы в продакшене.

## Фичи Cargo {#cargo-features}

`TestClient` находится за фичей `testing`, которая включает `server` и
`client`. Указывайте её в `[dev-dependencies]`, чтобы она не попала в
релизную сборку:

```toml title="Cargo.toml"
[dependencies]
neva = { version = "0.10", features = ["server-full"] }
tokio = { version = "1", features = ["full"] }

[dev-dependencies]
neva = { version = "0.10", features = ["server-full", "testing"] }
```

## Первый тест {#a-first-test}

Собирайте `App` в отдельной функции, чтобы `main` и тесты запускали один и тот
же сервер:

```rust compile features="server-full testing"
use neva::prelude::*;

#[tool(descr = "Adds two numbers")]
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn app() -> App {
    App::new().with_options(|opt| opt
        .with_stdio()
        .with_name("calculator")
        .with_version("1.0.0"))
}

#[tokio::main]
async fn main() {
    app().run().await;
}

#[cfg(test)]
mod tests {
    use super::*;
    use neva::testing::TestClient;

    #[tokio::test]
    async fn adds() {
        let client = TestClient::connect(app()).await.unwrap();

        let result = client.tools().call("add", [("a", 2), ("b", 3)]).await.unwrap();
        assert_eq!(result.content[0].as_text().unwrap().text, "5");

        client.shutdown().await.unwrap();
    }
}
```

`TestClient::connect` заменяет транспорт, с которым настроено приложение,
поэтому `with_stdio()` в `app()` для теста не важен. `TestClient`
разыменовывается в [`Client`](../mcp-client/basics), так что на нём работает
всё, что умеет клиент: `tools()`, `resources()`, `prompts()`, `listen(..)`,
`server_instructions()`.

## Ошибки инструмента и ошибки протокола {#tool-errors-and-protocol-errors}

Инструмент, который завершился ошибкой, отвечает результатом с установленным
`is_error`, и вызов возвращает `Ok`: модель читает ошибку как содержимое.
Запрос, который сервер отклонил, например вызов несуществующего инструмента,
возвращает `Err` с кодом, присланным сервером. См.
[Обработка ошибок](./error-handling).

```rust
#[tool(descr = "Divides a by b")]
fn divide(a: f64, b: f64) -> Result<f64, Error> {
    if b == 0.0 {
        return Err(Error::new(ErrorCode::InvalidParams, "b must not be zero"));
    }
    Ok(a / b)
}

#[tokio::test]
async fn a_tool_error_is_a_result() {
    let client = TestClient::connect(app()).await.unwrap();

    let result = client.tools().call("divide", [("a", 1.0), ("b", 0.0)]).await.unwrap();
    assert!(result.is_error);
    assert_eq!(result.content[0].as_text().unwrap().text, "b must not be zero");

    let err = client.tools().call("subtract", [("a", 1), ("b", 2)]).await.unwrap_err();
    assert_eq!(err.code(), ErrorCode::InvalidParams);

    client.shutdown().await.unwrap();
}
```

Обработчик, который паникует, получает ответ `InternalError`, и вызов
возвращает `Err`: тест за вас не падает, поэтому проверяйте результат.

## Клиент, который отвечает серверу {#a-client-that-answers-the-server}

Инструменту, который запрашивает у клиента ввод через
[elicitation](./elicitation) или другие виды MRTR, нужен клиент с
обработчиком для этого. Настройте `Client` и передайте его в
`TestClient::connect_with`, который заменит его транспорт:

```rust
use neva::prelude::*;
use neva::testing::TestClient;
use neva::types::elicitation::ElicitResult;
use serde_json::json;

#[json_schema(de)]
struct Contact {
    name: String,
}

#[tool(descr = "Greets the caller by name")]
async fn greet(ctx: Context) -> Result<String, Error> {
    let ask = ElicitRequestParams::form("What is your name?").with_schema::<Contact>();
    let contact: Contact = ctx
        .elicit("name", ask.into())
        .await?
        .content()
        .ok_or_else(|| Error::new(ErrorCode::InvalidParams, "no name given"))?;
    Ok(format!("Hello, {}!", contact.name))
}

#[tokio::test]
async fn asks_for_a_name() {
    let mut client = Client::new();
    client.map_elicitation(|_params: ElicitRequestParams| async {
        ElicitResult::accept().with_content(json!({ "name": "Ada" }))
    });

    let client = TestClient::connect_with(App::new(), client).await.unwrap();

    let result = client.tools().call("greet", ()).await.unwrap();
    assert_eq!(result.content[0].as_text().unwrap().text, "Hello, Ada!");

    client.shutdown().await.unwrap();
}
```

Многораундовый обмен происходит внутри `tools().call`, как и по настоящему
транспорту. Параметры вроде `with_timeout` задаются на том же `Client`.

## Остановка сервера {#stopping-the-server}

`client.shutdown().await` останавливает сервер так же, как
[`App::with_shutdown`](./shutdown), сначала отвечая на живые потоки
`subscriptions/listen`, дожидается его и отключает клиент. `TestClient`,
сброшенный без этого вызова, останавливает обе стороны и не ждёт ни одной.

Чтобы проверить, что видит клиент, когда сервер пропадает,
`client.shutdown_handle().shutdown()` останавливает сервер и оставляет
клиент подключённым. Вызов после этого завершится ошибкой, когда истечёт
таймаут запроса клиента, поэтому задайте такому тесту короткий таймаут через
`with_timeout`.

## Что регистрирует тестовый бинарник {#what-a-test-binary-registers}

С макросами `App::new()` регистрирует каждую функцию с `#[tool]`, `#[prompt]`
и `#[resource]`, слинкованную в бинарник. Поэтому модуль модульных тестов в
`src/main.rs` видит собственные инструменты приложения, а интеграционный тест
в `tests/` — те, что объявляет сам, и те, что есть в слинкованных
библиотеках. Тесты, которым нужны разные наборы инструментов, размещайте в
разных файлах.

## Чего он не покрывает {#what-it-does-not-cover}

`TestClient` проверяет обработчики сервера, промежуточные обработчики, DI и
MRTR поверх формата stdio. Он не переносит:

* **Поведение транспорта, отличное от stdio:** HTTP-заголовки, проверку
  заголовков маршрутизации, проверку `Origin`, OAuth и откат к `initialize` в
  двойном режиме по HTTP. Это проверяйте на запущенном
  [HTTP-сервере](./http).
* **Уведомления журнала и прогресса в области запроса.** Их создаёт слой
  `tracing`, который на stdio пишет в собственный stdout процесса.
  [Подписка](./subscriptions) через `listen` до `TestClient` доходит.

Стартовый баннер сервера отключён.

## Обучение на примерах {#learn-by-example}

[Туториал](../tutorial/overview) тестирует так целый сервер, глава за главой.
Справочник API — [`neva::testing`](https://docs.rs/neva/latest/neva/testing/index.html).
