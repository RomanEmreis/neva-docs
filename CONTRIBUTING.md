# Contributing to the neva docs

These rules keep the site in a shape that survives new neva releases without a
rewrite. `ci/check-docs.py`, `ci/check-site.py` and `ci/check-snippets.py`
check the ones a script can check; the rest are on you and your reviewer.

## Who the docs are for

A Rust developer who builds an MCP server or client, and may know MCP from the
host side or from another SDK, TypeScript or Python.

* **Do not teach Rust.** Where an example needs a language feature (a trait,
  `Result`, a pattern, an `async fn`), name it in a sentence and link the
  [Rust Book](https://doc.rust-lang.org/book/).
* **Say where neva or MCP 2026-07-28 differs from what they know**, since that
  is where their code goes wrong: there is no `initialize` handshake, no
  session, no `ping`; a handler re-runs on every MRTR round.
* **Lead with code that runs.** A page opens with what the feature does and a
  minimal complete example, then the details.

## Where a change goes

| Section | What it holds | Shape |
|---|---|---|
| Getting Started (`intro.md`), Feature Flags (`features.md`) | What neva is, where to start, the Cargo features | Guide |
| Tutorial | One server, `memo`, built over four chapters | One growing `src/main.rs`, see [The tutorial](#the-tutorial) |
| MCP 2026-07-28 (`spec-2026-07-28.md`) | What the protocol generation changes, and how neva implements it | Guide |
| MCP Server, MCP Client | One feature per page | Guide |
| svir Bridge (`svir.md`) | Handing MCP tools to a model | Guide |
| Legacy spec (`legacy-spec.md`) | The `legacy-spec` profile | Guide |
| Reference / Migration | What changes on upgrade, newest release first | Migration |
| Agent Skill (`skill/neva`) | The same material, written for a coding agent | See [The Agent Skill](#the-agent-skill) |

**A guide** follows this order:

1. One paragraph: what the feature does and when you need it.
2. The Cargo feature it needs, if it is not in the preset of its section.
3. A minimal complete example.
4. Details, one `##` section per question a reader will ask.
5. Pitfalls, as admonitions next to the detail they belong to.
6. Links to the API reference on docs.rs and to the example in the neva
   repository, where there is one.

A difference between the two protocol generations goes into the guide it
concerns, said as the current state ("MCP 2026-07-28 has no `ping`"); what the
legacy profile restores goes to [Legacy spec](docs/legacy-spec.md).

## Versions

The guides describe the current release only. A reader should never need to
know which version introduced something.

* **No version history in guides.** Do not write "Since 0.8", "Upgrading
  from", "Before 0.9", "neva used to", or their Russian equivalents
  ("Начиная с 0.8", "до версии 0.9"). `check-docs.py` fails on the ones it
  can see. Describe how it works now, and leave out how it was fixed.
* **Every change a user has to act on goes to
  [Migration](docs/reference/migration.md)**, in a `## 0.x.y` section at the
  top, under one of two headings:
  * **Does not compile:** the compiler, or Cargo, finds every place. Name the
    fix.
  * **Compiles, answers differently:** nothing flags these, so say what to
    look for.

  Each of these headings keeps an ID made of its release, so that a new
  section does not renumber the anchors below it:
  `### Does not compile {#0100-does-not-compile}`, in both locales. A release
  that asks nothing of a user gets no section.
* **One version everywhere.** Every `neva` dependency in a `Cargo.toml`
  snippet names the current minor release (`"0.10"`, not `"0.10.0"` and not
  `"..."`), and so do `NEVA_VERSION` in CI, the default in
  `check-snippets.py`, the first bold release on the Migration page, and the
  release the intro page describes (`**neva 0.10**`). Every `svir` dependency
  names the svir release the bridge is built against, the `SVIR_VERSION`
  default in `check-snippets.py`. The skill's `neva-version` names the exact
  release, and the Agent Skill page shows the same. `check-docs.py` fails on
  any other.
* **An API that is gone or deprecated leaves the guides** in the release that
  removes or deprecates it. The old name appears only on the Migration page.

The Migration page and the Agent Skill page are about versions, so these rules
do not apply to them. Neither do the skill's files: their "(0.8.1)" notes
help an agent working on a project locked on an older release.

## Code snippets

* **Mark every Rust block that can compile.** `rust compile` for a complete
  program, `rust compile-fragment` for statements that run inside a tool
  handler (with `ctx: Context` and `city: String` in scope, returning
  `Result<String, Error>`). The features default to the page's section:
  `server-full` under `mcp-server/`, `client-full` under `mcp-client/`, `full`
  elsewhere. A block that needs others names them:
  `rust compile features="server-full testing"`. See the docstring of
  [`ci/check-snippets.py`](ci/check-snippets.py).
* **Leave a block unmarked only when it shows a shape, not a program**: a
  fragment that calls a helper the page does not define, or a trait impl with
  elided bodies. Unmarked blocks are not compiled, so prefer a complete
  program a reader can copy.
* **The code is the same in both locales**, character for character, comments
  included. `check-site.py` fails on a Rust block that drifted.
* **A `#[cfg(test)]` module or a `#[tokio::test]` function is not compiled** by
  `check-snippets.py`, which runs `cargo build`. Run such code with
  `cargo test` in a scratch project before you publish it.

## Both locales

* **Every page in `docs/` has its Russian translation** in
  `i18n/ru/docusaurus-plugin-content-docs/current/`, at the same path.
  `check-docs.py` fails on a page without its pair.
* **A page is translated paragraph for paragraph**, with the same sections,
  tables and lists in the same order, so that a later edit can be mirrored.
* **Only the prose is translated.** Code blocks stay exactly as in English,
  and every heading in the translation keeps the English ID with `{#id}`, so
  that an anchor link works in both locales. `check-site.py` checks both.
* **Terms** come from [the glossary](i18n/ru/glossary.md). A new term gets a
  row there in the same pull request.
* **A new category** needs its Russian label and description in
  `i18n/ru/docusaurus-plugin-content-docs/current.json`; new UI strings go to
  `i18n/ru/code.json`.

## Links, headings and the sidebar

* **Link with relative paths** to the page: `./mcp-server/tools`,
  `../mcp-client/basics#timeouts-and-cancellation`. `npm run build` fails on a
  broken link or anchor.
* **The sidebar follows the tree**: `sidebar_position` orders the pages of a
  folder, `_category_.json` names and orders the folders. Keep the positions
  the same in both locales.
* **Renaming a heading breaks its anchor.** Search for links to the old one, in
  both locales, or keep the old ID with `{#id}`.
* **Do not move a published page** without a reason: its URL is linked from the
  neva repository, the skill, and elsewhere.

## The tutorial

The [tutorial](docs/tutorial/overview.md) builds one server, `memo`. Each
chapter shows its new code in pieces and ends with the whole `src/main.rs` in a
`<details>` block, marked `rust compile`.

* **The full listings are the source of truth.** The pieces in the text are
  copied from them, line for line, and left unmarked. `check-docs.py` fails on
  a piece that is not in its chapter's listing.
* **Each chapter's server builds and passes its tests.** `check-snippets.py`
  builds every listing; run the tests yourself. Put the listing in a scratch
  crate with the chapter's `Cargo.toml` and run `cargo test`, and once with
  `--features neva/legacy-spec`, since the last chapter says the code works
  in both builds.
* **Outputs shown in the text are captured from a run**, not written by hand:
  the test output, and the `server/discover` answer in the last chapter. If a
  change alters them, capture them again for every chapter it touches.

## The Agent Skill

`skill/neva` is a second, denser form of the same material, packaged as
`static/neva-skill.zip` on every build. When an API changes, update it in the
same pull request as the guide.

* `SKILL.md` names the release it describes in `neva-version`, and the Agent
  Skill page shows the same frontmatter. `check-docs.py` checks that they
  agree.
* `references/legacy.md` gets the same upgrade notes as the Migration page,
  and `SKILL.md`'s version table says what each older release lacks.
* A new reference file is listed in `SKILL.md`'s routing table, in
  `skill/neva/README.md`, and on the Agent Skill page.
* Every Rust block in the skill is compiled, with no markers: a block that
  cannot be complete opts out with `<!-- snippet: skip -->` on the line before
  it, and one that needs other features names them with
  `<!-- snippet: features="..." -->`.

## Checks before a pull request

```bash
npm run build                                       # the site builds; broken links and anchors fail
python3 ci/check-site.py                            # admonitions, translations in step
python3 ci/check-docs.py                            # one version, no history, both locales, the tutorial
python3 ci/check-snippets.py                        # the marked Rust snippets on the site
python3 ci/check-snippets.py --docs-dir skill --default-mode compile --default-features full
python3 ci/build-skill.py                           # the skill packages
```

CI runs all of them on every pull request. Locally, `NO_UPDATE_NOTIFIER=1`
keeps Docusaurus's update check, which looks for `yarn`, out of the build.

## When neva releases

Do this for every release, in one pull request per release.

**Every release (0.x.y):**

1. Read the release's entry in the neva
   [CHANGELOG](https://github.com/RomanEmreis/neva/blob/main/CHANGELOG.md) and
   the pull requests behind it.
2. For each change a user can notice, find the pages it touches in `docs/` and
   `skill/` (search for the API names) and update them to describe the new
   behavior, with no "since". A fixed bug changes the pages only if they
   described the bug.
3. Add a `## 0.x.y` section to the top of the Migration page in both locales,
   and an upgrade section to `skill/neva/references/legacy.md`, if anything
   needs a user's action.
4. A new feature goes to the page of its section, or to a new page if it is
   big enough; see [Where a change goes](#where-a-change-goes). A new Cargo
   feature also goes to [Feature Flags](docs/features.md).
5. Set `neva-version` in `skill/neva/SKILL.md`, and the same in the Agent
   Skill page, in both locales.
6. Run the [checks](#checks-before-a-pull-request). If the release changed an
   API the tutorial uses, build and test its listings and capture its outputs
   again; see [The tutorial](#the-tutorial).

**A new minor release (0.x.0) also moves the version everywhere:**

```bash
OLD=0.10 NEW=0.11
grep -rlE "neva = \{ version = \"$OLD\"" docs i18n skill \
  | xargs sed -i -E "s/neva = \{ version = \"$OLD\"/neva = { version = \"$NEW\"/g"
sed -i "s/NEVA_VERSION: \"$OLD\"/NEVA_VERSION: \"$NEW\"/" .github/workflows/ci.yml
sed -i "s/\"NEVA_VERSION\", \"$OLD\"/\"NEVA_VERSION\", \"$NEW\"/; s/default \"$OLD\"/default \"$NEW\"/" ci/check-snippets.py
```

Then set the current release in the first paragraph of the Migration page
(`**0.11**`) and on the intro page (`**neva 0.11**`) in both locales, and run
`check-docs.py`: it lists any place the commands missed. Expect
`check-snippets.py` to fail where the release broke an example; fixing those is
the main work of a minor release.
