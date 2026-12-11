---
sidebar_position: 1
title: Migration
description: What to change when you upgrade neva, newest release first.
---

# Migration

The other pages describe neva **0.10** as it is. This one lists what changes
when you upgrade, newest release first. A release that asks nothing of you is
not here; every change, additions included, is in the
[CHANGELOG](https://github.com/RomanEmreis/neva/blob/main/CHANGELOG.md).

Each release splits its changes in two:

- **Does not compile**: the compiler, or Cargo, finds every place. The fix is
  named.
- **Compiles, answers differently**: nothing flags these, so the entry says
  what to look for.

To move several releases at once, apply the sections from your release up, in
order.

## 0.10.0

### Does not compile {#0100-does-not-compile}

- **The svir bridge needs svir 0.2.** `neva::svir` hands tools to svir 0.2's
  `Toolbox`, so a crate that names svir itself moves with it, or Cargo builds
  two svir versions whose types do not match. svir 0.2's TLS feature is
  `tls-ring`, and its default build has no TLS:

  ```toml title="Cargo.toml"
  [dependencies]
  neva = { version = "0.10", features = ["full", "svir"] }
  svir = { version = "0.2", features = ["tls-ring"] }
  ```

  See the [svir migration notes](https://romanemreis.github.io/svir-docs/docs/reference/migration)
  for the rest of svir 0.2.
- **`neva::auth` re-exports volga 0.15.** `DecodingKey`, `Algorithm`,
  `Authorizer`, `AuthClaims` and `ClaimsDerive` are volga 0.15's types. A crate
  that depends on volga directly and mixes its types with neva's moves to
  `volga = "0.15"`.

### Compiles, answers differently {#0100-compiles-answers-differently}

- **An empty HMAC secret fails the server start.**
  `AuthConfig::set_decoding_key` with an empty secret stops `App::run` with an
  error, and `DecodingKey::from_secret` panics on one. A secret read from an
  environment variable that is unset in some environment is the usual cause.
  `DecodingKey::try_from_secret` returns the error instead of panicking. See
  [HTTP → Auth configuration options](../mcp-server/http#auth-configuration-options).
- **`next(ctx)` returns a placeholder.** In a middleware, what `next(ctx).await`
  returns once the request is answered carries the request's id and a `null`
  result, not the handler's reply; the reply itself is already on its way to
  the caller. Look for middleware that reads the `Response` it got from `next`,
  to log or inspect a result; read what it needs from the request instead. See
  [Middlewares → Answering a request yourself](../mcp-server/middlewares#answering-a-request-yourself).
- **Client handlers no longer hold up the answers.** The client handles
  notifications in order on a task of their own, and each request from the
  server (elicitation, sampling, roots) on a task of its own. A call can
  therefore return before a notification that arrived ahead of its answer has
  been handled. Look for code that expects a `subscribe` or `on_*` handler to
  have run by the time a call returns; wait for what the handler records
  instead. See [Client → Basics](../mcp-client/basics#notifications-and-server-requests).
- **A JSON array is always a batch.** A message such as
  `["2.0", 1, "ping", null]` is read as a batch and answered per element. An
  object that is not a message fails with "not a JSON-RPC request, response or
  notification".
- **The HTTP server's own `401`, `403`, `404` and `405` have a short text
  body.** A test that expects an empty body there fails.
- **`spawn_fair!` and `shared::mt::yield_fair` are deprecated.** Use
  `tokio::spawn` and `tokio::task::yield_now`; the warning names them.

## 0.9.0

### Does not compile {#090-does-not-compile}

- **`ErrorCode` is `#[non_exhaustive]`.** A `match` on it outside neva needs a
  wildcard arm. A code neva has no variant for is kept as
  `ErrorCode::Other(i32)`.
- **`ErrorCode` converts with `From<i32>`, and has no discriminants.**
  `ErrorCode::try_from(n)` becomes `ErrorCode::from(n)`, and `code as i32`
  becomes `i32::from(code)`. `Error::new` takes `impl Into<ErrorCode>`, so a
  plain number works there too.
- **`neva` requires the `neva_macros` of its own version** (`=0.9.0`). A crate
  that names `neva_macros` directly names the same version, or drops it: the
  macros are re-exported by `neva`.

### Compiles, answers differently {#090-compiles-answers-differently}

- **An error with a code neva does not name reaches the caller.** An error
  response with such a code used to fail to parse; the caller now gets the
  code, message and `data` the peer sent, as `ErrorCode::Other(code)`. And
  `Error::new(-32001, ..)` keeps `-32001` instead of turning it into
  `InternalError`. Look for code that matched a parse failure, or
  `InternalError`, to detect a server's own codes.
- **The dual-mode client falls back to `initialize` on a `server/discover`
  error from `-32000` to `-32099`**, the range JSON-RPC leaves to
  implementations. A code of the server's own outside that range reaches the
  caller of `connect` instead of starting the fallback.
- **A recursive argument type is described through `$defs`.** A `#[tool]`
  argument of a recursive `JsonSchema` type is inlined once, and its
  self-references point into a `$defs` table at the `inputSchema` root, where
  they resolve. A test that pins such a tool's `inputSchema` sees the new
  shape; a hand-written `input_schema` for it is no longer needed.

## 0.8.1

### Compiles, answers differently {#081-compiles-answers-differently}

- **A structured argument carries no `$schema` and no type-name `title`.** The
  schema of a `#[tool]` argument of a `JsonSchema` type, `Json<T>` among them,
  no longer carries `$schema`, or the type's name as `title`, inside
  `properties`; a `#[schemars(title = "...")]` is kept. A test that pins a
  tool's `inputSchema` needs the new shape.
- **An authenticated server behind a TLS-terminating proxy** answers plain
  HTTP from a non-loopback peer with `400`. Turn that off with
  [`require_https(false)`](../mcp-server/http#plain-http-behind-a-proxy).

## 0.8.0

### Does not compile {#080-does-not-compile}

- **`DefaultClaims.aud` is a `Vec<String>`**, every audience the token names;
  it was `Option<String>`. `DefaultClaims` also has `client_id` and `scope`. A
  struct built with `..Default::default()` compiles as before; code that reads
  `aud` or names every field changes:

  ```rust
  // before
  let aud: Option<String> = claims.aud.clone();

  // after: or `claims.aud`, the Vec itself
  let aud: &[String] = claims.audience();
  ```

- **`ErrorCode` has a new variant**, `InsufficientScope` (`-31403`). An
  exhaustive `match` needs an arm for it.

### Compiles, answers differently {#080-compiles-answers-differently}

- **`AuthConfig::with_alg` replaces the default `HS256`** instead of adding to
  it; later calls add. Name every algorithm the tokens are signed with. A
  static key that does not suit all of them fails the server start, with a
  message naming the algorithms the key can serve.
- **`AuthConfig::with_iss` requires the `iss` claim.** A token without one is
  refused. OAuth mode always validated the issuer, so only a JWT configuration
  whose tokens carry no `iss` is affected.
- **A token whose `aud` is an array is accepted.**
- **A middleware's own answer reaches the caller**, when it returns without
  calling `next` or stops waiting for it. It used to be dropped, and the caller
  waited out its timeout.
- **`requestState` is bound to the caller's issuer as well as its subject.** In
  a rolling upgrade from 0.7, an elicitation that straddles the two versions
  starts over; states lapse within the 5-minute TTL. An unauthenticated caller
  is unaffected.
- **`scopes_supported` is derived** from the scopes the server's items declare,
  when `with_scopes` is not called.
- **Start failures reach stderr without a subscriber.** With `tracing` on and no
  subscriber installed, a failed start and the MCP Apps resource warning go to
  stderr; stdout, which the stdio transport owns, is untouched.
- **The Volga adapter requires volga 0.13.3**, which matters only to a crate
  that depends on volga directly.

## 0.7.0

The client's and the `Context`'s calls moved into namespaces, one per MCP
method prefix. The old spellings compile with a deprecation warning naming the
replacement, except `ctx.tools()`, whose name the new namespace took.

### Does not compile {#070-does-not-compile}

- **`ctx.tools()` is the tools namespace.** It used to list the server's tools:

  ```rust
  // before
  let tools = ctx.tools().await;

  // after
  let tools = ctx.tools().list().await;
  ```

- **`TaskApi` methods take `&self`**, and `wait_to_completion` takes `&A`. Only
  an implementation of the trait outside neva is affected.
- **`map_sampling` is bound by
  `ClientHandler<_, Result<CreateMessageResult, Error>, _>`**, so a sampling
  handler [can fail](../mcp-client/sampling#a-handler-that-can-fail). A handler
  returning a plain `CreateMessageResult` still fits; only code that names the
  old bound changes.

The deprecated calls and their replacements, on the client:

| 0.6 | 0.7 |
|---|---|
| `client.list_tools(cursor)` | `client.tools().list(cursor)`, or `list_all()` for every page |
| `client.call_tool(name, args)` | `client.tools().call(name, args)` |
| `client.call_tool_raw(params)` | `client.tools().call_raw(params)` |
| `client.task().call_tool(name, args)` | `client.tools().as_task().call(name, args)` |
| `client.call_tool_as_task(name, args, ttl)` | `client.tools().as_task().with_ttl(ttl).call(name, args)` |
| `client.list_resources(cursor)` | `client.resources().list(cursor)` |
| `client.list_resource_templates(cursor)` | `client.resources().templates(cursor)` |
| `client.read_resource(uri)` | `client.resources().read(uri)` |
| `client.subscribe_to_resource(uri)` / `unsubscribe_from_resource(uri)` | `client.resources().subscribe(uri)` / `unsubscribe(uri)`, legacy peers only |
| `client.list_prompts(cursor)` | `client.prompts().list(cursor)` |
| `client.get_prompt(name, args)` | `client.prompts().get(name, args)` |

And on the server, in a handler:

| 0.6 | 0.7 |
|---|---|
| `ctx.find_tool(name)` / `find_tools(names)` | `ctx.tools().find(name)` / `find_many(names)` |
| `ctx.use_tool(tool)` / `use_tools(tools)` | `ctx.tools().call(tool)` / `call_all(tools)` |
| `ctx.add_tool(tool)` / `remove_tool(name)` | `ctx.tools().add(tool)` / `remove(name)` |
| `ctx.prompt(name, args)` | `ctx.prompts().get(name, args)` |
| `ctx.add_prompt(prompt)` / `remove_prompt(name)` | `ctx.prompts().add(prompt)` / `remove(name)` |
| `ctx.resource(uri)` | `ctx.resources().read(uri)` |
| `ctx.add_resource(res)` / `remove_resource(uri)` | `ctx.resources().add(res)` / `remove(uri)` |
| `ctx.resource_updated(uri)` | `ctx.resources().notify_updated(uri)` |
| `ctx.is_subscribed(&uri)` | `ctx.resources().is_subscribed(&uri)` |
| `ctx.subscribe_to_resource(uri)` / `unsubscribe_from_resource(&uri)` | `ctx.resources().subscribe(uri)` / `unsubscribe(&uri)`, `legacy-spec` only |

The batch builder keeps its flat methods: `client.batch().call_tool(..)` is not
deprecated.

### Compiles, answers differently {#070-compiles-answers-differently}

- **`Client` requests take `&self`**, so a connected client can be
  [shared](../mcp-client/basics#sharing-a-client) as an `Arc<Client>`.
  `Context` methods take `&self` too, and a leftover `mut ctx` draws an
  `unused_mut` warning.
- **A request the client stops waiting for is cancelled**, on a timeout or
  when the call is dropped. The server stops the handler; a request that used
  to finish quietly after its caller gave up now does not. See
  [Timeouts and Cancellation](../mcp-client/basics#timeouts-and-cancellation).
- **Closing a request's stream cancels it** on a 2026-07-28 HTTP server; the
  handler used to run on.
- **`call_batch` numbers the requests itself** and puts your ids back on the
  responses.
- **A `tasks/update` or `tasks/cancel` the server refuses is an error**, not
  `Ok(())`, and `wait_to_completion` stops at it.

## 0.6.1

### Compiles, answers differently {#061-compiles-answers-differently}

- **The [`registry`](../mcp-server/registry) feature is in `server-full`.** A
  hand-picked feature list adds it explicitly.
- **A transport that cannot start fails `connect()` and `run()`** instead of
  timing out later, and a failed
  [`Client::connect`](../mcp-client/basics#when-connect-fails) can be retried
  on the same client.

## 0.6.0

### Does not compile {#060-does-not-compile}

- **`UiResource::with_permissions` sets who may read the resource**, as on
  every other resource. The iframe's browser permissions are
  `with_ui_permissions`:

  ```rust
  // before
  app.add_ui_resource("ui://scan/app.html", "scan", html)
      .with_permissions(UiPermissions::new().with_camera());

  // after
  app.add_ui_resource("ui://scan/app.html", "scan", html)
      .with_ui_permissions(UiPermissions::new().with_camera());
  ```

- **Registration methods take one more generic parameter**, the handler-shape
  marker that lets one call accept both an `async fn` and a plain `fn`. It is
  inferred, so only a call that spells out its generics changes:

  ```rust
  // before
  app.map_tool::<_, _, (String,)>("greet", greet);

  // after
  app.map_tool::<_, _, (String,), _>("greet", greet);
  ```

  Affected: `App::map_tool`, `map_prompt`, `map_resource`, `map_ui_resource`,
  `map_handler`, `map_resources`, `map_completion`, `Tool::new` and
  `Prompt::new`. Bounds such as `where F: ToolHandler<Args, Output = R>` keep
  their meaning: the marker has a default.

## 0.5.0

MCP 2026-07-28 became the default protocol generation.

### Does not compile {#050-does-not-compile}

- **The `proto-2026-07-28-rc` feature is gone**: what it gated is the default.
  Drop it. A build that relied on the old default adds
  [`legacy-spec`](../legacy-spec) to keep the old wire, or moves to
  [MCP 2026-07-28](../spec-2026-07-28).
- **Removed calls**: `ping`, `complete_elicitation`,
  `on_elicitation_completed`, `with_logging` and `set_log_level`. See
  [Removed in this generation](../spec-2026-07-28#removed-in-this-generation).
- **Tasks**: `opt.with_tasks()` takes no closure, `list_tasks()` is gone (poll
  `tasks/get`), and `Task::ttl` is `Option<usize>`, serialized as `ttlMs`.
- **HTTP engine adapters**: `SseResponse` is `StreamResponse` (its `Status`
  variant is `Complete`), and `handlers::dispatch_post` returns
  `StreamResponse<…>`. See [Custom HTTP Stack](../mcp-server/custom-http).
- **Resource subscriptions** are a URI in the
  [`subscriptions/listen`](../spec-2026-07-28#subscriptions) filter: replace
  `client.subscribe_to_resource(uri)` with
  `client.listen(SubscriptionFilter::new().with_resource(uri))`, and drop
  `ctx.subscribe_to_resource(..)` from handlers.
- **The `#[sampling]` macro** belongs to the legacy push model; wire the handler
  with `map_sampling`.

### Compiles, answers differently {#050-compiles-answers-differently}

- **Every success result carries `resultType`.** Code that parses raw responses
  reads it with `Response::result_type()`.
- **Sampling and roots are MRTR input requests**, and `#[deprecated]`; see
  [Input-request kinds](../spec-2026-07-28#input-request-kinds-elicitation-sampling-roots).

## Older releases

For 0.4 and before, see the
[CHANGELOG](https://github.com/RomanEmreis/neva/blob/main/CHANGELOG.md).
