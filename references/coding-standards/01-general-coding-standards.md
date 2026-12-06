# General Coding Standards

Language-agnostic rules. Language files (Python, Java, Rust, TypeScript) extend these and may tighten, never loosen, the limits below. Agent-specific rules live in `02-ai-agent-standards.md`.

**Precedence:** safety and security rules > AI agent standards (`02`) > language file > this file > personal style.

---

## 1. Limits (hard numbers)

Limits are tripwires for review, not targets. When one is hit, split at a real responsibility boundary, never just to get under the number. If a limit must be exceeded, record the reason in a comment next to the code and in the PR.

| Measure | Target | Hard ceiling |
|---|---|---|
| Cyclomatic complexity per function | ≤ 8 | 10 |
| Cognitive complexity per function | ≤ 10 | 15 |
| Function / method length | ≤ 25 lines | 40 |
| Parameters per function | ≤ 3 | 4 (use a typed object beyond that) |
| Nesting depth | ≤ 2 | 3 |
| File length | ≤ 250 lines | 400 |
| Class / struct / module length | ≤ 150 lines | 250 |
| Public members per class | ≤ 7 | 10 |
| Files per folder | ≤ 8 | 12 |
| Folder depth from source root | ≤ 4 | 5 |
| Line length | 100 | 120 |

Enforce with tooling in CI (linter complexity rules, file-size check). A rule that is not automated will drift.

## 2. One purpose per file

Every code file has exactly one purpose, stated in a header comment at the very top, before imports:

```text
Purpose: <one sentence, present tense, no "and">.
```

- If the sentence needs "and", the file is two files.
- The file name must match the purpose. `utils`, `helpers`, `common`, `misc`, `manager` are not purposes.
- Test files state what behaviour they cover, and mirror the path of the code they test.
- Generated files say so in the header and are never hand-edited.

## 3. Folder structure

- Organise by feature or domain first, technical layer second. A reader should find everything about "payments" in one place.
- Dependencies point inward: entry points → application logic → domain → nothing. Domain code never imports framework, database, network or vendor SDK code.
- Adapters (database, HTTP, queue, model provider, file system) live in their own folders and implement interfaces owned by the domain.
- Composition happens once, at startup, in a single composition root. No hidden global construction.
- Keep tests, docs and configuration in predictable, top-level locations. Docs that describe a module sit beside it.
- No circular dependencies between folders. Check this in CI.

Reference layout:

```text
src/
  <feature>/
    domain/        pure rules and types
    application/   use cases, orchestration
    adapters/      database, network, vendor SDKs
    api/           entry points (HTTP, CLI, events)
  shared/          only genuinely cross-feature, stable code
  bootstrap/       composition root, config loading
tests/             mirrors src/
docs/
```

## 4. Functions and modules

- One responsibility each. Split long code at meaningful boundaries, not merely to meet a line budget.
- Prefer top-level functions or focused methods over nested function definitions. Keep orchestration readable top to bottom.
- Use named callbacks with explicit arguments instead of closures where practical.
- Keep nested functions where a framework registration or a signature-preserving decorator requires them. Do not replace them with extra classes or clever adapters solely to remove nesting.
- Search for existing helpers before adding logic. Consolidate duplication only after confirming that behaviour, ordering and error handling are equivalent. Two similar pieces of code that differ in error semantics are not duplicates.

## 5. Readability of decisions

- Express conditions as named checks (`is_expired(token)`, not an inline four-clause expression).
- Use early exits to keep the main path flat.
- Keep explicit security, privacy, and domain-validation branches. Never delete a branch just to lower the branch count.
- Prefer boring and explicit over clever. If a reviewer has to run it in their head twice, rewrite it.
- Comments explain why, not what. Names explain what.

## 6. Constants and configuration

- Use named constants for repeated stable values.
- Do not turn schema constraints or domain policy into free-form configuration. Example: changing a vector dimension, a currency precision or a state-machine transition requires a reviewed schema change and migration, not an environment variable.
- Configuration is typed, validated at startup, and fails fast on unsupported or conflicting combinations.
- Secrets never appear in code, config files in the repo, logs, prompts, build artifacts, images or fingerprints. Load them from a secrets manager or the runtime environment.

## 7. Data access

- All SQL is parameterised. No string concatenation of user-influenced values, ever.
- Keep queries close to the persistence layer that owns them. Name or extract substantial queries when that improves readability.
- Preserve transactions, locking, timeouts and lease or fencing semantics when refactoring. These are behaviour, not implementation detail.
- Schema changes go through reviewed migrations.

## 8. Errors, logging, observability

- Fail loudly at boundaries; never swallow exceptions silently.
- Convert internal failures to safe, typed errors before they cross a trust boundary. Error messages shown to callers never contain internals, queries or secrets.
- Put reusable instrumentation at existing lifecycle boundaries (request start/end, job start/end, retry, shutdown), not scattered through business code.
- Telemetry is metadata only: IDs, durations, counts, outcome codes. Use an approved allowlist of fields.
- Never log credentials, personal data, sensitive business content, or raw third-party exception payloads.
- Diagnostics that print rich local data are for local synthetic data only and must be disabled in production.

## 9. Concurrency, timeouts, resources

- Every external call has a timeout and a bounded retry policy with backoff.
- Bound queues, pools, batch sizes and payload sizes.
- Cancellation must actually stop work. Late results from cancelled or timed-out work must not be allowed to complete a response or mutate state.
- Cleanup is explicit, and an incomplete cleanup is reported, not hidden.

## 10. Change safety

- Do not silently change behaviour that others depend on: API contracts, configuration precedence, versioned artefacts, pinned identifiers, mandatory review steps.
- Use the existing versioned mechanisms for policy changes. Never edit a published or pinned artefact in place.
- Never mutate immutable history (audit logs, ledgers, published versions). Append or supersede.
- Dependency upgrades, provider changes and region changes are reviewed changes, never side effects.
- Fail closed: if a safety dependency is unavailable, deny or stop. Do not fall back to a weaker path.

## 11. Testing

- Add focused tests for every changed behaviour. Preserve existing contract, privacy and database tests.
- Test real supported paths, denied actions, failure paths and privacy properties, not just the happy path.
- Test fixtures are synthetic and isolated from real operator or customer data.
- Tests that call live external services are opt-in, explicitly approved for the data and location involved, and skipped by default. Record skipped and unverified checks plainly; never overstate evidence.
- A feature flag, a manifest or a mock-based implementation does not by itself establish production readiness.

## 12. Documentation and reporting

- Update documentation directly affected by a change, in the same PR.
- Distinguish implemented behaviour from planned or target behaviour in docs. Mark unverified gates as unverified.
- When finishing a task, report any validation that was not run.

## 13. Review checklist

- [ ] Header states a single purpose
- [ ] Complexity, size and nesting within limits (or exception justified)
- [ ] No secrets, personal data or sensitive content in logs, prompts, config or images
- [ ] Inputs validated; queries parameterised; errors safe
- [ ] Timeouts, bounds and cleanup present
- [ ] Tests added for new behaviour, including failure paths
- [ ] Docs updated; skipped validation reported
