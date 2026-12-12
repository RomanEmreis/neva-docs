---
sidebar_position: 23
---

# Testing

[`neva::testing::TestClient`](https://docs.rs/neva/latest/neva/testing/struct.TestClient.html)
runs an `App` on a task of the test and connects a `Client` to it over an
in-memory pipe. There is no child process and no port: a test calls the
server's tools, reads its resources and gets its prompts the way a client on
the other end of stdio would, and asserts on what comes back.

The pipe carries the same line-delimited JSON the stdio transport does,
through the same reader and writer, so a request takes the path it takes on
the wire, and a type that does not survive serialization fails in the test as
it would in production.

## Cargo Features

`TestClient` is behind the `testing` feature, which brings in `server` and
`client`. Name it in `[dev-dependencies]`, so it never reaches a release build:

```toml title="Cargo.toml"
[dependencies]
neva = { version = "0.10", features = ["server-full"] }
tokio = { version = "1", features = ["full"] }

[dev-dependencies]
neva = { version = "0.10", features = ["server-full", "testing"] }
```

## A First Test

Build the `App` in a function of its own, so that `main` and the tests start
the same server:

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

`TestClient::connect` replaces the transport the app was configured with, so
`with_stdio()` in `app()` does not matter to the test. `TestClient`
dereferences to [`Client`](../mcp-client/basics), so everything a client does
works on it: `tools()`, `resources()`, `prompts()`, `listen(..)`,
`server_instructions()`.

## Tool Errors and Protocol Errors

A tool that fails answers with a result whose `is_error` is set, and the call
returns `Ok`: the model reads the error as content. A request the server
refuses, such as a tool that does not exist, returns `Err` with the code the
server sent. See [Error Handling](./error-handling).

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

A handler that panics is answered with `InternalError`, and the call returns
`Err`: the test is not failed for you, so assert on the result.

## A Client That Answers the Server

A tool that asks the client for input, with
[elicitation](./elicitation) or the other MRTR kinds, needs a client with a
handler for it. Configure a `Client` and hand it to
`TestClient::connect_with`, which replaces its transport:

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

The multi-round exchange happens inside `tools().call`, as it does over a real
transport. Options such as `with_timeout` go on the same `Client`.

## Stopping the Server

`client.shutdown().await` stops the server the way
[`App::with_shutdown`](./shutdown) does, answering live
`subscriptions/listen` streams first, waits for it, and disconnects the
client. A `TestClient` dropped without it stops both ends and waits for
neither.

To test what a client sees when the server goes away,
`client.shutdown_handle().shutdown()` stops the server and leaves the client
connected. A call made after that fails once the client's request timeout
passes, so give such a test a short one with `with_timeout`.

## What a Test Binary Registers

With the macros, `App::new()` registers every `#[tool]`, `#[prompt]` and
`#[resource]` function linked into the binary. A unit test module in
`src/main.rs` therefore sees the app's own tools, and an integration test in
`tests/` sees the ones it declares, plus those of any library it links. Tests
that need different sets of tools belong in different test files.

## What It Does Not Cover

`TestClient` tests the server's handlers, middleware, DI and MRTR, over the
stdio framing. It does not carry:

* **Transport behaviour that is not stdio's:** HTTP headers, routing-header
  validation, `Origin` checks, OAuth and the dual-mode `initialize` fallback
  over HTTP. Test those against a running [HTTP server](./http).
* **Request-scoped log and progress notifications.** They come from the
  `tracing` layer, which on stdio writes to the process's own stdout. A
  [subscription](./subscriptions) over `listen` does reach a `TestClient`.

The server's startup banner is turned off.

## Learn By Example

The [tutorial](../tutorial/overview) tests a whole server this way, chapter
by chapter. The API reference is
[`neva::testing`](https://docs.rs/neva/latest/neva/testing/index.html).
