<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Principles

KISS (Keep It Simple):

- Use early returns for readability.
- Make minimal, targeted fixes; do not refactor unrelated code.
- Do not over-engineer; do not add features beyond what was asked.
- Prefer simple solutions over clever ones.

DRY (Don't Repeat Yourself):

- Clean up dead code when you encounter it.
- Extract constants: no magic numbers or repeated strings.
- Eliminate duplication: extract shared logic to hooks or utilities.
- Reuse existing utilities and hooks before creating new ones.

SOLID:

- Single responsibility: each component/hook does one thing.
- Open/closed: extend behavior via composition, not modification.
- Dependency inversion: depend on abstractions (hooks, services), not implementations.
- Backwards compatibility: maintain it unless explicitly told otherwise.
