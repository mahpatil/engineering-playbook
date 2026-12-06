# TypeScript Standards

Extends `01-general-coding-standards.md`.

## Tooling

- `strict: true`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`. ESLint (typescript-eslint), Prettier, Vitest or Jest.
- ESLint: `complexity` ≤ 10, `max-lines` 400, `max-lines-per-function` 40, `max-params` 4, `max-depth` 3.

## Rules

- Each file opens with a comment `Purpose: ...`. One exported concept per file; avoid barrel files that hide dependency direction.
- No `any`. Use `unknown` and narrow. Validate all external input at the boundary with a schema library (Zod or equivalent) and derive types from schemas.
- Prefer named functions over inline arrow closures for non-trivial callbacks. Use `async/await`; never leave a promise floating; handle rejections.
- Use discriminated unions for results and state. Exhaustiveness checked with `never`.
- Every `fetch` and client call has a timeout via `AbortSignal`, and bounded retries.
- Parameterised queries only. No string-built SQL or shell commands.
- Config loaded once, validated at startup, typed. No `process.env` reads outside the config module.
- Structured logging with allowlisted fields. No secrets or user content in logs.
- Tests colocated or mirrored; mock at adapter boundaries, not inside domain code.
