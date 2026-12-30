# lang-fiz

[![npm version](https://img.shields.io/npm/v/@formulavize/lang-fiz)](https://www.npmjs.com/package/@formulavize/lang-fiz)

This package implements fiz language support for the
[CodeMirror](https://codemirror.net/6/) code editor.

**fiz** is a functionally inspired language for describing workflows in
[formulavize](https://github.com/formulavize/editor-formulavize). This package
wraps the grammar in
[`@formulavize/lezer-fiz`](https://github.com/formulavize/lezer-fiz) as a
CodeMirror `Language`, adding the editor behaviour a bare parser has no opinion
about: indentation, folding, bracket closing, and comment tokens.

What a parsed recipe _means_ belongs to
[`@formulavize/compiler-frontend-fiz`](https://github.com/formulavize/compiler-frontend-fiz),
and how the resulting DAG is drawn belongs to a renderer.

## Installation

```sh
pnpm add @formulavize/lang-fiz @codemirror/language
```

`@codemirror/language` is a **peer dependency**, so the host application
supplies the single copy of it. The grammar package is a regular dependency and
comes along.

## Usage

```ts
import { fiz } from "@formulavize/lang-fiz";
import { EditorState } from "@codemirror/state";

const state = EditorState.create({
  doc: "x = f(y){ color: #abc }",
  extensions: [fiz()],
});
```

Two exports:

| Export        | What it is                                                            |
| ------------- | --------------------------------------------------------------------- |
| `fizLanguage` | the configured `LRLanguage` — the parser plus its node props          |
| `fiz()`       | a `LanguageSupport` wrapping `fizLanguage`, for an `extensions` array |

Use `fiz()` to turn fiz support on in an editor. Use `fizLanguage` directly when
something other than an editor needs the language itself — a host assembling its
own extension list, or a consumer that only wants the syntax tree out of an
`EditorState`:

```ts
import { ensureSyntaxTree } from "@codemirror/language";

const tree = ensureSyntaxTree(state, state.doc.length, 1e9)!;
tree.resolve(2).name; // "Assignment"
```

That second case is how `compiler-frontend-fiz` reads a tree from a live editor,
and it is why this package is one of that package's peers rather than an
internal detail of it: both sides must resolve the same `fizLanguage`, or the
`instanceof` checks on `Tree` and `TreeCursor` fail.

## What you get

- **Indentation** inside the three bracketed lists — a call's `ArgList` (`(…)`),
  a style block's `StyleArgList` (`{…}`), and a namespace's `StatementList`
  (`[…]`). A newline inside one indents a level; the closing bracket comes back
  out.
- **Folding** of those same three lists, and of a `/* … */` block comment.
- **Close brackets** for `(`, `{`, `[`, `'`, `"`.
- **Comment tokens** — `//` for lines, `/* */` for blocks.

The last two are language _data_: they take effect once the host adds the
generic extensions that read them, `closeBrackets()` from
`@codemirror/autocomplete` and the comment keymap from `@codemirror/commands`.

Syntax highlighting is **not** here. Highlight tags ship with the grammar in
`lezer-fiz`, and the editor picks a theme (`defaultHighlightStyle`,
`oneDarkHighlightStyle`, …) on its own side.

## Development

```sh
pnpm install
pnpm all           # build, then test — the usual one-shot check
pnpm build         # cm-buildhelper: src/index.ts -> dist/ (ESM + CJS + .d.ts)
pnpm test          # mocha test/test-*.js
pnpm dev:watch     # rebuild and retest on a change under src/ or test/
pnpm format        # Prettier
```

Note that `pnpm test` reads `dist/`, and the build is also what compiles the
TypeScript test files — so a bare `pnpm test` on a clean checkout finds nothing
and exits 1. Prefer `pnpm all`.

Requires Node >= 26 and pnpm >= 12. See `AGENTS.md` for the design notes.
