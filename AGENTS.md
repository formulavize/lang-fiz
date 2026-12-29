# AGENTS.md

Design notes for `@formulavize/lang-fiz`. Read this before changing the node
props or the language data — both are keyed on node names that belong to
`@formulavize/lezer-fiz`, and a key that does not match one fails silently.

## Project overview

fiz language support for the [CodeMirror](https://codemirror.net/6/) editor.
`src/index.ts` wraps the `LRParser` exported by
[`@formulavize/lezer-fiz`](https://github.com/formulavize/lezer-fiz) as an
`LRLanguage`, adding the editor behaviour a bare parser has no opinion about:
indentation, folding, bracket closing, and comment tokens.

**It stops there.** The grammar below it is `lezer-fiz`; what a parsed recipe
_means_ is
[`@formulavize/compiler-frontend-fiz`](https://github.com/formulavize/compiler-frontend-fiz);
how the resulting `Dag` is drawn is a renderer. Nothing about DAG semantics,
diagnostics or renderer vocabulary belongs here.

Two exports:

| Export        | What it is                                                            |
| ------------- | --------------------------------------------------------------------- |
| `fizLanguage` | the configured `LRLanguage` — the parser plus its node props          |
| `fiz()`       | a `LanguageSupport` wrapping `fizLanguage`, for an `extensions` array |

`fiz()` constructs a fresh `LanguageSupport` per call around the one shared
`fizLanguage`, so calling it twice in one app is harmless. A consumer that
wants only the syntax tree out of an `EditorState` — which is how
`compiler-frontend-fiz` reads a tree from a live editor — uses `fizLanguage`
directly and never goes through `fiz()`.

## Setup

Node >= 26, pnpm >= 12 — what CI installs with. **Neither is enforced**: there
is no `engines` field and no `only-allow` preinstall hook (both removed in
`chore: remove engine enforcement on consumers`), so nothing stops another
manager or an older node locally.

```sh
pnpm install
```

## Build and test commands

```sh
pnpm all           # run-s build test — the usual one-shot check
pnpm build         # cm-buildhelper src/index.ts -> dist/ (ESM + CJS + .d.ts + .d.cts)
pnpm test          # mocha test/test-*.js
pnpm dev:watch     # chokidar on {src,test}/**/*.ts, re-running `all`
pnpm format        # prettier --write .
```

**`pnpm test` reads `dist/`, not `src/`.** Both test files import
`../dist/index.js`, so an edit to `src/index.ts` is invisible to the tests
until `pnpm build` has run — a bare `pnpm test` after an edit passes against
the _previous_ build. Always use `pnpm all` or `pnpm dev:watch`.

**`cm-buildhelper` also compiles `test/*.ts` to `test/*.js` in place.** That is
why `/test/*.js` is gitignored and why `pnpm test` on a clean checkout finds no
files and exits 1 rather than reporting a pass — mocha with no matching glob is
an error. (`cm-runtests` used to print "No tests" and exit 0, so a forgotten
build read as green.)

**`mocha` is a direct devDependency at 12.x and must stay that way.** This
package runs `mocha test/test-*.js` directly rather than through
`cm-runtests`, which is what lets it track current mocha. `cm-runtests`
delegates to `@marijn/testtool`, which declares `mocha: '^10.0.0'` and drives
the suite with its own copy; once mocha is a direct devDependency at any other
major, the test files' `import { describe, it } from "mocha"` resolves to a
second instance whose module-level `currentContext` the 10.x runner never
assigns, and `describe` crashes at import with "Cannot read properties of
undefined". Nothing was lost in the switch: testtool only globbed
`test/test-*.js` into mocha here, and its browser path (test server, selenium)
needs `webtest-*.js` files, which this package does not have. Do not
reintroduce `cm-runtests` to pick up a browser-test runner without also pinning
mocha back to 10.x.

**`cm-buildhelper` is still the build and must stay** — it is backed by
`@marijn/buildtool`, not testtool. `@marijn/testtool` and its mocha 10.x remain
installed as transitive deps of `@codemirror/buildhelper`; nothing loads them,
so they cost install size only.

## Architecture

`src/index.ts` is one `LRLanguage.define` call and a three-line `fiz()`. It is
small on purpose: it configures the parser with two groups of node props and
declares the language data CodeMirror's generic extensions read.

### Indentation

Each of the three bracketed lists gets `delimitedIndent`, so a newline inside
one indents a level and the closing bracket comes back out:

| Node            | Closes with | Example      |
| --------------- | ----------- | ------------ |
| `ArgList`       | `)`         | `f(` … `)`   |
| `StyleArgList`  | `}`         | `f(){` … `}` |
| `StatementList` | `]`         | `ns[` … `]`  |

`align: false` throughout: continuation lines take one indent unit rather than
lining up under the opening bracket.

### Folding

The same three lists fold on their contents via `foldInside`. `BlockComment`
folds with an explicit range (`from + 2`, `to - 2`) so the `/*` and `*/` stay
visible on the collapsed line.

### Language data

This package declares the data; it does not turn the extensions on. A host that
wants either behaviour adds the generic extension itself.

- **`closeBrackets`** — `(`, `{`, `[`, `'`, `"`, read by
  `@codemirror/autocomplete`'s `closeBrackets()`.
- **`commentTokens`** — `//` for lines and `/* */` for blocks, read by
  `@codemirror/commands`' comment keymap.

### Load-bearing details

- **Every prop key is a grammar node name**, and a key the grammar does not
  have is ignored without failing a build or a test — the same silent failure
  mode `lezer-fiz`'s highlighting rules have. Verify an indentation change with
  `getIndentation` and a folding change against a real tree, not with a green
  `pnpm all`.
- **Highlighting is not here.** Highlight tags ship with the grammar:
  `lezer-fiz`'s `src/highlight.js` attaches `@lezer/highlight` tags through
  `@external propSource` (moved there in `move highlight info to lezer-fiz`).
  This package adds none of its own, and an editor picks a theme
  (`defaultHighlightStyle`, `oneDarkHighlightStyle`, …) on its own side.
- **One copy of `fizLanguage` per app.** `compiler-frontend-fiz` resolves the
  same language to read a tree out of an `EditorState`, and both sides must
  reach the same instance or the `instanceof` checks on `Tree` and `TreeCursor`
  fail. That is why this package is one of that package's **peers** rather than
  an internal detail of it, and why `@codemirror/language` is a peer here.

## Package boundary

- **`@codemirror/language` is a `peerDependency`** (moved there in
  `fix: update @codemirror/language to peerDependencies`), so the host supplies
  the single copy. It is also a devDependency, for the build and the tests.
- **`@formulavize/lezer-fiz` is a regular dependency** and comes along with an
  install. The dependency range tracks the grammar's current minor
  (`^2.3.3`), and most commits in this repo are exactly that bump — a new node
  name in the grammar is not reachable from a `props` key here until it is.
- **`@codemirror/state` and `@lezer/common` are devDependencies only.**
  `src/index.ts` imports neither; the tests do (`EditorState`, `Tree`). Keep
  them out of `dependencies`: a second copy of `@lezer/common` in a consumer's
  tree is the broken-`instanceof` bug again.
- **Dual ESM + CJS.** `main` is `dist/index.cjs`, `module` is `dist/index.js`,
  and the `exports` map gives each condition its own types (`.d.ts` /
  `.d.cts`). `sideEffects: false`, so a bundler can drop it when nothing
  imports it.
- **`files` publishes `dist` only** (`.npmignore` excludes `src` and `test`
  as well), unlike `lezer-fiz`, which ships its `src` so the grammar can be
  read.

## Testing instructions

| File             | Covers                                                                    |
| ---------------- | ------------------------------------------------------------------------- |
| `test-indent.ts` | `getIndentation` for arg lists, nested calls, style and statement lists   |
| `test-syntax.ts` | a tree resolves out of an `EditorState`, and stays current across changes |

`test-indent.ts` checks each line's own leading whitespace against what
`getIndentation` would produce at that position, so **a fixture is written
already indented the way the language should indent it** — the assertion is
that the two agree. Each fixture starts with a newline that the `check` helper
strips, so the first line of a template literal is column 0.

`test-syntax.ts` asserts on node names from the grammar (`Assignment`,
`RhsVariable`), so it is also the place a grammar rename shows up.

Both files import `../dist/index.js`. A new test file needs no registration —
the mocha glob is `test/test-*.js` — but it does need a build before it runs.

## Commit and PR guidelines

Conventional commits. CI (`.github/workflows/ci.yml`) runs
`pnpm install --frozen-lockfile`, `pnpm build`, `pnpm test` on pushes and PRs
to `main`. There is no lint or format job, so Prettier is enforced only by
running `pnpm format` locally.

## Publishing

Automated. release-please reads the conventional commits on `main` and keeps
a release PR open that bumps `package.json`, writes `CHANGELOG.md` and, once
merged, tags `vX.Y.Z` and cuts a GitHub release. The `publish` job in the same
workflow (`.github/workflows/release-please.yml`) then checks out that tag and
runs `npm stage publish --access public --provenance`.

That **stages** the version rather than publishing it: it sits in the registry
unavailable to installs until a maintainer approves it, with 2FA, so every
release has a human in the loop:

```sh
npm stage list @formulavize/lang-fiz
npm stage download <stage-id>   # optional: inspect the tarball
npm stage approve <stage-id>    # or: npm stage reject <stage-id>
```

A staged version holds its version number, so a bad stage must be rejected
before the same version can be staged again.

It is a job in that workflow, not a separate `on: release` workflow, on
purpose: a release created with `GITHUB_TOKEN` does not trigger other
workflows, so a `release: published` trigger would never fire for
release-please's releases.

It authenticates with npm **trusted publishing** (OIDC, `id-token: write`), so
there is no `NPM_TOKEN` secret. `--provenance` is passed explicitly because
`npm stage publish` defaults it to false. That needs a trusted publisher on
npmjs.com for `@formulavize/lang-fiz`: repository `formulavize/lang-fiz`,
workflow `release-please.yml`, no environment, and **"Allow npm publish" left
unticked** — the workflow only ever runs `npm stage publish`, which is always
allowed, and leaving direct publish off is what npm recommends. Renaming the
workflow file breaks publishing until that setting is updated. `npm stage` is
recent: it was verified against npm 11.19 (Node 26.7), and the job relies on
the npm bundled with the Node 26 that `setup-node` resolves. Provenance also
requires `repository.url` in `package.json` to keep matching the repository.

A manual fallback, from the tagged commit:

```sh
pnpm publish --access public
```

release-please runs from a manifest config: `release-please-config.json`
holds the settings and `.release-please-manifest.json` the current version,
which each release PR bumps along with `package.json`. Do not edit either
version by hand. `include-component-in-tag` is `false` so tags stay plain
`vX.Y.Z`, like `v2.3.4`; manifest mode otherwise defaults to
`lang-fiz-vX.Y.Z`, which would not match the existing tags.

`prepack` is `run-s build test`, so packing or publishing rebuilds and retests
first — a stale `dist/` cannot be published by accident.

Consumers resolve this package **from the registry, not a workspace link**, so
a change here is invisible to `compiler-frontend-fiz` and the editor until it
is published, or until `dist/` is overlaid into the pnpm store. Publish order
is `lezer-fiz` → `lang-fiz` → `compiler-frontend-fiz`.
