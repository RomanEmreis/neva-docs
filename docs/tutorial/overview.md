---
sidebar_position: 1
title: A memory server
sidebar_label: Overview
description: What the tutorial builds, how it works, and what you need before you start.
---

# Tutorial: a memory server

A model forgets everything when a conversation ends. This tutorial builds
`memo`, an MCP server that gives it a memory that outlives one: a few tools to
save a fact, find it again and delete it, the saved notes as resources, and a
prompt that brings them into a new conversation. The notes live in a JSON file,
so they survive a restart, and the server speaks stdio, so any MCP host can
start it: Claude Code, Claude Desktop, or a client of your own.

It is deliberately primitive. A note is a sentence and a few tags, and a search
is a word match. That keeps every chapter about neva, not about search, and
leaves an obvious place to plug in something better later.

Each chapter adds to the same program and ends with the whole `src/main.rs`,
so you can stop after any chapter with a server that builds and passes its
tests.

It is written for developers who know some Rust and have used MCP from the
host side, or know another MCP SDK. It does not teach Rust: where the code
needs a language feature, the text names it and links to the
[Rust Book](https://doc.rust-lang.org/book/).

## How it works

```text
host (Claude Code, Claude Desktop, ...)
  │  starts `memo notes.json` and talks MCP over its stdin and stdout
  ▼
memo
  ├── tools       remember(text, tags?)   recall(query)   forget(id)
  ├── resources   memo://notes/{id}, one per note
  ├── prompt      catch_up(topic)
  └── Memory      the notes, in notes.json, which several servers can share
```

The host decides when the model sees what. The model calls the tools on its
own, guided by their descriptions and by the server's instructions; the user
picks a prompt or attaches a resource. The server never talks to the model
directly.

1. **[Project and first tools](./first-tools):** a stdio server with
   `remember` and `recall`, the notes in a shared service, and a test that
   calls them through a real MCP client.
2. **[Notes on disk](./on-disk):** the notes in a JSON file that a crash
   cannot corrupt and several sessions can share, ids that are never reused,
   a `forget` tool, and errors the model can read.
3. **[Resources and a prompt](./resources):** every note as a resource, and a
   prompt that starts a conversation with what is saved about a topic.
4. **[Instructions and a host](./host):** what the model is told about the
   server, a release build, and the server connected to Claude Code or Claude
   Desktop.

## Before you start

- **Rust 1.90 or newer.** Install it with [rustup](https://rustup.rs/).
- **An MCP host, for the last chapter.** The server is tested from Rust in
  every chapter, so you need a host only to use it.

Start with [Project and first tools](./first-tools).
