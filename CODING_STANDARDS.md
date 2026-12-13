# Coding standards

The standards for code in this repository. They live in `docs/`; this file points there, so a
reviewer (the `code-review` of `mattpocock-skills`, `/gate`) reads the same rules as the author.

- **React:** the global skill `react-guidelines` (sixteen chapters and the App Router rules), then
  `docs/react-guidelines.md` for how it applies here. Rules ESLint enforces are caught by the
  linter; the linter is the source of truth for those.
- **Structure:** `docs/component-guidelines.md`.

## Component and view structure

Follow the structural conventions in [`docs/component-guidelines.md`](docs/component-guidelines.md)
for every component, section, view, and layout: a folder per component with a
sibling `.styles.ts` and `index.ts`, a view's sections under `_components/` with
co-located `.queries.ts`, async server-component sections that own their Sanity
fetch, page composition with `<Suspense>`, and `loading`/`error`/`not-found`
route handlers that delegate to `layouts/`. Scaffold components with `turbo gen`.

## Definition of done

Run **`yarn verify`** (turbo: `lint` → `check-types` → `test`, cached and
affected-only) and make sure it passes before handing back any change. This is
the single "done" gate; it's also what the pre-push hook runs. CI additionally
enforces coverage, e2e, and bundle size.

## When a rule changes

A new rule goes into the document it belongs to; a mechanical one becomes a lint rule or a test.
Lessons go into the repo (`AGENTS.md`, `docs/`), never into an agent's memory.
