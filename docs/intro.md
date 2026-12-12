---
sidebar_position: 1
---

# Getting Started

## Model Context Protocol (MCP)
MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems. Using MCP, AI applications like Claude or ChatGPT can connect to data sources (e.g. local files, databases), tools (e.g. search engines, calculators) and workflows (e.g. specialized prompts) - enabling them to access key information and perform tasks.

You may learn more about MCP [here](https://modelcontextprotocol.io/docs/getting-started/intro).

## Neva
Neva provides everything you need to quickly build MCP clients and servers in
Rust, fully aligned with the latest MCP specification. This site describes
**neva 0.10**.

:::warning
This project is currently in preview. Breaking changes can be introduced without prior notice.
:::

:::info MCP 2026-07-28 is the default
A plain build speaks MCP **2026-07-28**, and this site documents that
generation. The previous one (MCP 2024-11-05 … 2025-11-25) lives behind the
[`legacy-spec`](./legacy-spec) feature.

Read **[MCP 2026-07-28](./spec-2026-07-28)** for what that generation changed,
and **[Legacy spec](./legacy-spec)** for the older profile.
:::

## Where to Start

* **[Tutorial](./tutorial/overview):** build a memory server for a model,
  from the first tool to a host that uses it.
* **[Feature Flags](./features):** pick the Cargo features your app needs.
* **[MCP Server](./mcp-server/basics)** and **[MCP Client](./mcp-client/basics):**
  one feature per page.
* **[Migration](./reference/migration):** what to change when you upgrade
  neva. Every change, release by release, is in the
  [CHANGELOG](https://github.com/RomanEmreis/neva/blob/main/CHANGELOG.md).

## Supported Platforms
Neva runs on Rust stable on Linux, macOS, and Windows.

## Install Rust
If you don’t have Rust installed yet, the easiest way is via [`rustup`](https://doc.rust-lang.org/book/ch01-01-installation.html).  
Neva requires Rust **1.90 or newer**. Running `rustup update` ensures you’re on the latest version.

## Under the Hood
Neva is powered by **Tokio**, Rust’s battle-tested async runtime.  
This gives your MCP apps **efficient concurrency** and **production-ready performance** right from the start.

## Learn by Example
For full examples, check out the [examples directory](https://github.com/RomanEmreis/neva/tree/main/examples).
