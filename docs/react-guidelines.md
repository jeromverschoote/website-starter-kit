# React in this repository

The React rules themselves are the global skill `react-guidelines`: sixteen chapters and a section
on the Next.js App Router (`~/.agents/skills/react-guidelines`). This file holds only how they land
in this codebase. Until 13 Dec 2026 it carried a copy of the chapters; that copy is in git history.

## How this applies in this repository

Fill this in once the project has its own shape: the versions in use (Next.js, React, whether the
React Compiler is on), which components are client islands and why, and any deliberate deviation
from a chapter. The template's defaults:

- **Server first.** Views and sections are async server components that own their Sanity fetch;
  `'use client'` goes only on the smallest leaf that needs state, effects or the browser.
- **Lint-enforced.** Several chapters (5, 6, 8, 9, 15, 16) are wired into ESLint
  (`packages/eslint-config`); the linter is the source of truth for those.
- **Error boundaries.** Every distinct UI region sits in an `ErrorBoundary` (chapter 16), and the
  route handlers delegate to `layouts/` (`docs/component-guidelines.md`).
