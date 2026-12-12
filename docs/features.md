---
sidebar_position: 2
---

# Feature Flags

Neva uses Cargo feature flags to keep compile times low and binary size minimal — only the code you actually need gets compiled. This page explains all available features and how to combine them for common scenarios.

## Quick Start

For most projects, the bundled presets are all you need:

```toml
[dependencies]
# Full-featured MCP server
neva = { version = "0.10", features = ["server-full"] }

# Full-featured MCP client
neva = { version = "0.10", features = ["client-full"] }

# Both server and client
neva = { version = "0.10", features = ["full"] }
```

## Feature Reference

### Presets

| Feature | Includes | Description |
|---------|----------|-------------|
| `full` | `server-full` + `client-full` | Everything — for apps that run both a server and a client |
| `server-full` | `server-macros`, `tracing`, `http-server-volga`, `server-tls`, `server-oauth`, `di`, `tasks`, `apps`, `registry` | All server capabilities, including the default Volga-based HTTP server |
| `client-full` | `client-macros`, `tracing`, `http-client`, `client-tls`, `client-oauth`, `client-oauth-jwt`, `client-oauth-dpop`, `tasks`, `apps` | All client capabilities |

`full` is *every* feature **except** three: the protocol-generation flag
below, [`svir`](#the-svir-bridge), which stays opt-in while svir is `0.x`, and
[`testing`](#testing), which belongs in `[dev-dependencies]`. `docs.rs`
publishes `full` with `svir` and `testing` on top.

### Server Features

| Feature | Includes | Description |
|---------|----------|-------------|
| `server` | — | Core server runtime: tool, resource, and prompt handler registration, stdio transport |
| `server-macros` | `server`, `macros` | Adds attribute macros (`#[tool]`, `#[resource]`, `#[prompt]`, etc.) |
| `http-server` | `server` | Engine-agnostic Streamable HTTP abstractions — pulls in no HTTP framework. Plug in your own stack (axum, hyper, actix-web, …) by implementing [`HttpEngine`](./mcp-server/custom-http) |
| `http-server-volga` | `http-server` | Default [Volga](https://docs.rs/volga)-based HTTP server adapter, including JWT auth |
| `server-tls` | `http-server-volga` | TLS support for the default HTTP server, including automatic dev certificate generation |
| `server-oauth` | `http-server` | [OAuth 2.1](./mcp-server/oauth) protected-resource metadata and token validation on the server |
| `registry` | `server` | [`server.json` manifests](./mcp-server/registry) for the [MCP Registry](https://registry.modelcontextprotocol.io), generated from the app and the crate, and validated before the upload. Types and a validator only — no new dependencies |

### Client Features

| Feature | Includes | Description |
|---------|----------|-------------|
| `client` | — | Core client runtime: tool calls, resource reads, prompt fetching, stdio transport |
| `client-macros` | `client`, `macros` | Adds attribute macros (`#[sampling]`, `#[elicitation]`) |
| `http-client` | `client` | Streamable HTTP transport and SSE stream support |
| `client-tls` | — | TLS support for the HTTP client (rustls) |
| `client-oauth` | `http-client` | Client-side [OAuth 2.1 authorization](./mcp-client/oauth): discovery, all three registration mechanisms, authorization code + PKCE, client credentials and JWT bearer |
| `client-oauth-jwt` | `client-oauth` | `private_key_jwt` client authentication — the client signs a short-lived assertion with its own key instead of presenting a shared secret. The only part of the OAuth client that needs a JWS backend, which is why it is separate |
| `client-oauth-dpop` | `client-oauth` | [DPoP](./mcp-client/oauth#dpop-sender-constrained-tokens) sender-constrained tokens ([RFC 9449](https://www.rfc-editor.org/rfc/rfc9449)) — every token is bound to a key the client holds and proved on each request |

### Shared Features

| Feature | Description |
|---------|-------------|
| `macros` | Procedural macro infrastructure (shared between `server-macros` and `client-macros`) |
| `di` | [Dependency injection](./mcp-server/di) — service container with singleton, scoped, and transient lifetimes |
| `tasks` | [Task-augmented requests](./mcp-server/tasks) — long-running async tool execution with polling |
| `apps` | [MCP Apps](./mcp-server/apps) ([SEP-1865](https://github.com/modelcontextprotocol/ext-apps)) — `ui://` HTML resources and the `_meta.ui` blocks that bind a tool to one. Additive, and pulls in no new dependencies. The server half needs the default protocol generation; the [client half](./mcp-client/apps) works in both |
| `tracing` | Structured logging via the [`tracing`](https://docs.rs/tracing) ecosystem and MCP log notifications |

### The svir Bridge

| Feature | Description |
|---------|-------------|
| `svir` | [Hands MCP tools to a model](./svir) as a [svir](https://docs.rs/svir) `Toolbox` — a connected server's through `RemoteTools`, a server's own through `App::into_toolbox` and `ctx.tools().toolbox()` — and turns prompts, resources and sampling into svir's types. Works with the server, the client, or both. svir comes in without its default features, so add `svir` to your own dependencies to call a model |

`svir` is in **no preset**: svir is still `0.x`, and a preset that included it
would make each breaking svir release a breaking neva one. Name it next to
the preset:

```toml
neva = { version = "0.10", features = ["full", "svir"] }
svir = { version = "0.2", features = ["tls-ring"] }
```

svir's default build has no TLS: `tls-ring` (or `tls-aws-lc`) is what lets it
reach a hosted model over `https://`. A model server on `http://localhost`
needs neither.

### Testing

| Feature | Includes | Description |
|---------|----------|-------------|
| `testing` | `server`, `client` | [`neva::testing`](./mcp-server/testing): `TestClient` runs an `App` on a task of the test and connects a `Client` to it over an in-memory pipe, with no process and no port |

Name it in `[dev-dependencies]`, so that it never reaches a release build:

```toml
[dev-dependencies]
neva = { version = "0.10", features = ["server-full", "testing"] }
```

### Protocol Generation

| Feature | Description |
|---------|-------------|
| `legacy-spec` | Switches the build from [MCP 2026-07-28](./spec-2026-07-28) (the default) back to the previous generation, MCP 2024-11-05 … 2025-11-25 |

:::warning `legacy-spec` is a switch, not an addition
Enabling `legacy-spec` compiles the 2026-07-28 surface **out** — the two
generations never coexist in one build. And because Cargo features are
additive, `--all-features` turns it on and therefore exercises the *legacy*
profile; the default profile needs an explicit list such as
`--features "server-full client-full"`. See [Legacy spec](./legacy-spec).
:::

## Common Configurations

### Minimal stdio server (no macros)

```toml
neva = { version = "0.10", features = ["server"] }
```

Use this when you prefer to register handlers manually with `map_tool()`, `map_resource()`, and `map_prompt()` instead of attribute macros.

### Server with macros, without HTTP

```toml
neva = { version = "0.10", features = ["server-macros", "tracing"] }
```

Attribute macros and logging, but no HTTP transport compiled in. Useful for stdio-only servers.

### HTTP server without TLS

```toml
neva = { version = "0.10", features = ["server-macros", "http-server-volga", "tracing", "di", "tasks"] }
```

Default (Volga-based) HTTP transport without TLS — suitable for local or internal deployments behind a reverse proxy. With JWT auth on, a proxy that ends TLS needs [`require_https(false)`](./mcp-server/http#plain-http-behind-a-proxy).

### HTTP server on a custom stack (axum / hyper / actix-web)

```toml
neva = { version = "0.10", features = ["server-macros", "http-server", "tracing", "di", "tasks"] }
# plus your framework of choice
axum = "0.8"
```

The `http-server` feature ships the engine-agnostic abstractions only — no Volga, no framework dependency. You implement [`HttpEngine`](./mcp-server/custom-http) for your stack and wire it in via `HttpServer::from_engine(...)`. See [Custom HTTP Stack](./mcp-server/custom-http) for a complete walk-through.

### Minimal HTTP client

```toml
neva = { version = "0.10", features = ["http-client"] }
```

A lightweight client that connects to remote MCP servers over HTTP, without macros or tracing.

### Server + embedded client (agent pattern)

```toml
neva = { version = "0.10", features = ["server-full", "http-client"] }
```

An MCP server that also acts as a client — for example, a server that delegates sampling requests or fans out to other MCP servers.

## Feature Composition

The diagram below shows how features build on each other:

```
full
├── server-full
│   ├── server-macros
│   │   ├── server
│   │   └── macros
│   ├── http-server-volga
│   │   └── http-server
│   │       └── server
│   ├── server-tls
│   │   └── http-server-volga
│   ├── server-oauth
│   │   └── http-server
│   ├── tracing
│   ├── di
│   ├── tasks
│   ├── apps
│   └── registry
│       └── server
└── client-full
    ├── client-macros
    │   ├── client
    │   └── macros
    ├── http-client
    │   └── client
    ├── client-tls
    ├── client-oauth
    │   └── http-client
    ├── client-oauth-jwt
    │   └── client-oauth
    ├── client-oauth-dpop
    │   └── client-oauth
    ├── tracing
    ├── tasks
    └── apps

svir          (opt-in, in no preset: the bridge to a model, for the server, the client or both)
testing       (opt-in, in no preset: server + client, for tests)
legacy-spec   (orthogonal: selects the protocol generation, not a capability)
```
