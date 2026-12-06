# AI Agent Development Standards

For building agents and LLM-backed systems with any popular framework (LangChain, LangGraph, LlamaIndex, CrewAI, AutoGen, Semantic Kernel, provider SDKs, and similar). Read together with `01-general-coding-standards.md`, which sets the complexity, file-size and folder rules that also apply here.

**Precedence:** safety and security rules > this file > language file > general coding standards (`01`) > personal style. Where a language rule and an authority rule in this file conflict, this file wins.

**Core idea:** the model proposes, trusted code decides. Anything with authority lives in deterministic code, not in a prompt.

---

## 1. Architecture

- Keep domain contracts and deterministic authority separate from framework, model-provider, storage and transport adapters.
- Compose dependencies once, at startup. No dependency construction inside request handlers or tools.
- Extend the existing composition before creating a parallel runtime. Two orchestration stacks in one codebase is a defect.
- Do not introduce a graph or multi-agent orchestration framework without a demonstrated need (state that must survive restarts, branching that cannot be expressed as plain control flow, human-in-the-loop pauses). A function calling a function is often enough.
- Framework types stop at the adapter boundary. Domain code never imports a framework class.
- Swapping provider, model or framework should touch adapters and configuration only.

Suggested layout (each file keeps a one-line `Purpose:` header):

```text
agent/
  domain/        contracts, policies, result types (no framework imports)
  application/   use cases, orchestration, step sequencing
  adapters/
    models/      provider clients, one file per provider
    retrieval/   vector store, search, document access
    tools/       one file per tool
    storage/     persistence, checkpoints
  prompts/       versioned prompt files + manifest
  config/        typed settings, profiles
  api/           transport (HTTP, queue, CLI)
  bootstrap/     composition root
tests/
  unit/  contract/  privacy/  evals/  live/ (opt-in)
```

## 2. Roles and contracts

- Every model or agent call has a bounded role and an explicit input/output contract (typed schema).
- One call, one job. If a prompt asks for classification, retrieval planning and policy decisions together, split it.
- Validate model outputs against the schema before use. Reject, repair once at most, or fail. Never pass unvalidated output downstream.
- Validate tool results and final responses before they reach the caller.
- Give each agent the minimum tools it needs. Tool lists are allowlists, not discoveries.

## 3. Authority and trust

- Enforce policy in trusted code. Never treat model output, retrieved content, or a prompt as authority.
- Treat retrieved documents, tool outputs and user text as untrusted data. They can inform an answer; they cannot change instructions, permissions or policy.
- Bind trusted identity, credentials and retrieval scope server-side. The model never supplies who the caller is, which tenant to read, or which credentials to use.
- Authorisation checks happen at the tool and data layers, per call, using server-held identity.
- Where a human decision is mandatory, keep it mandatory. Do not auto-approve, and do not let the model mark its own work as reviewed.
- Do not broaden an agent's authority through prompt edits, new tools or relaxed validation without an explicit, reviewed change.
- Where the domain is high-stakes, preserve provenance, return empty rather than guess when there is no confirmed match, and report confidence as unknown rather than inventing a score.

## 4. Configuration and secrets

- Use typed settings with explicit named profiles (local, test, staging, production).
- Reject unsupported combinations and conflicting pinned values at startup.
- Keep secrets out of registries, fingerprints, prompts, logs and container images.
- Configuration precedence is documented and tested. Do not change it silently.

## 5. Prompt and model lifecycle

- Prompts are versioned artefacts in a registry or manifest. Published versions are immutable; changes create a new version.
- Never edit prompt text in place, and never choose "latest" or other mutable versions at runtime. Pin them.
- Keep compatible identity across: code and dependencies, configuration, provider/model/location, prompt, policy, data source and publication, and embedding profile and build.
- Changes to any of these are reviewed and evaluated before release. Never silently change provider, region, model or retrieval semantics.
- If a pin cannot be satisfied, fail. Do not fall back to a different model, prompt or index.
- Changing an embedding model or vector dimension requires a reviewed schema migration and re-indexing, not a config flip.

## 6. Pipeline separation

- Keep import, review, publication, generation and serving as separate stages with separate permissions.
- Do not auto-approve, mutate immutable history, or add side effects without authorisation.
- A dependency failure (model down, index unavailable) is an error or a safe refusal. It is never converted into a confident "no result" or "no match".

## 7. Resource bounds

- Bound calls, tokens, deadlines, queues, retries, tool-call depth and cleanup time.
- Cancellation does not stop blocking work by itself: make blocking work interruptible or isolate it.
- Late results from timed-out or cancelled calls must never authorise a response or mutate state.
- Report incomplete cleanup rather than hiding it.
- Set per-request cost and token budgets and enforce them in code.

## 8. Observability and privacy

- Instrument shared lifecycle boundaries (request, model call, tool call, retrieval, retry, completion) with allowlisted metadata: IDs, model/prompt version, latency, token counts, outcome code.
- Never log sensitive user text, prompts, tool arguments or values, credentials, or raw provider exception payloads.
- Local, synthetic-only diagnostics are not production logging and must be disabled outside local profiles.
- Traces record outcomes and decisions, not content.

## 9. Testing and evaluation

- Test the actual supported trajectories: normal path, denied actions, failure paths, timeouts, and privacy.
- Maintain contract tests for every schema and tool, and privacy tests asserting nothing sensitive reaches logs or traces.
- Fixtures are synthetic and isolated from operator or customer data.
- Evaluation sets are versioned. Prompt, model or retrieval changes must show eval results before release.
- Live provider tests are opt-in and require approved model, location and data use.
- Record skipped and unverified gates plainly without overstating evidence.

## 10. Deployment

- Keep protected deployments fail-closed until all of these exist: trusted identity, real input screening, least-privilege access, and accountable approvals.
- A feature flag, a manifest or a synthetic screening implementation does not establish production readiness.
- Release gates are explicit and recorded.

## 11. Framework notes

- Wrap framework chains, graphs and agents in your own interface. Tests target your interface.
- Pin framework versions; read release notes before upgrades. Agent frameworks change quickly.
- Prefer explicit control flow you can read top to bottom over framework magic. If a graph is justified, keep each node a single-purpose function within the size limits.
- Keep tool functions small, typed and side-effect-aware (read vs write marked in the contract).

## 12. Review checklist

- [ ] Each model call has a bounded role and a validated typed contract
- [ ] No authority comes from model output, retrieved text or prompts
- [ ] Identity, credentials and retrieval scope bound server-side
- [ ] Prompts, models and indexes pinned; no silent fallback
- [ ] Timeouts, budgets and cancellation behaviour defined
- [ ] No sensitive content in logs, traces, prompts or images
- [ ] Failure paths and privacy tested; evals updated
- [ ] Mandatory human review preserved; fail-closed in protected environments
