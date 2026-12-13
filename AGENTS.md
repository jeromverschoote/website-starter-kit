# AGENTS.md

Guidance for coding agents (Claude Code, Cursor, Codex) in this repository. `CLAUDE.md` only
imports this file. It holds pointers; the rules live in the documents it names.

## New repository setup

This is a template. When working in a repository that was just created from it —
or whenever the user asks to "set up", "initialize", or "bootstrap" the project —
run the initializer and then work through anything it lists as remaining:

```bash
yarn init:project            # interactive
# or, headless / agent-driven:
yarn init:project --non-interactive --name <slug> --sanity-id <id> --protect --verify
```

The script (`scripts/init-project.ts`) and the human-readable
[`docs/init-checklist.md`](docs/init-checklist.md) cover the same steps. A repo is
"fresh" while the root `package.json` name is still `website-starter-kit`; once
renamed, setup is considered done. Proactively surface this — do not wait to be
pointed at it.

## How code gets built

The workflow of the skills repo: `~/.agents/skills/WORKFLOW.md` (grill, spec as a GitHub issue,
tickets, `/implement` per ticket, `/gate diff` before a push). What is specific here:

- **Branch:** a branch per spec cut from `development`, one PR per spec into `development`
  (`gh pr create --base development`, body from `.github/PULL_REQUEST_TEMPLATE.md`). The main
  checkout stays on `development`. `main` is production and protected: a release is one PR from
  `development` into `main`, merged by a human once CI is green.
- **Commits:** gitmoji, one sentence in English.
- **Before a push:** `yarn verify` (the pre-push hook runs it) and `/gate diff`, once `/gate setup`
  has run in the new project (`docs/init-checklist.md`).
- **Bounded chores** (a section from a Sanity model, copy updates, dependency bumps) can run as
  remote or background runs that open PRs; see `docs/delegating-work.md`.

## Read first

| Before you…                                     | Read                                                                                             |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| write or change a React component, hook or view | the skill `react-guidelines`, then `docs/react-guidelines.md` and `docs/component-guidelines.md` |
| add a component, view, section or data source   | `turbo gen` (the `scaffold` skill) and "Scaffolding new units" below                             |
| call a change ready                             | `CODING_STANDARDS.md`                                                                            |
| hand work to a remote or background run         | `docs/delegating-work.md`                                                                        |

## Scaffolding new units

Do not hand-roll the files for repeatable units — run the generator. Each
encodes this repo's layout, naming, and registration so output is identical
whether a human or an agent runs it:

- `turbo gen component` — UI component in `packages/ui` (+ package.json export)
- `turbo gen view --args <feature>` — page/view in `apps/web` (+ route + dictionary keys)
- `turbo gen section --args <name>` — Sanity section in `apps/sanity` (+ schema index)
- `turbo gen data-source --args <name>` — data module in `packages/data` (+ export)

The `scaffold` skill documents the prompts/args; run `turbo gen` to list them.

## Agent skills

### Issue tracker

GitHub Issues on this project's repository, through `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default roles, label equal to the role (`needs-triage`, `needs-info`, `ready-for-agent`,
`ready-for-human`, `wontfix`), created once per project (`docs/init-checklist.md`). See
`docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the root, made when the first term or decision
is settled. See `docs/agents/domain.md`.
