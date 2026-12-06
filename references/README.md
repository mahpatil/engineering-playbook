# References

Long-form reference material for humans and agents: coding standards, agent prompt templates, style guides, and review standards.

For the compact, always-loaded agent instructions (per stack), see [`../standards/claude-md/`](../standards/claude-md/). The material here is the detailed source an agent loads when it needs it.

## Precedence

When rules conflict, the higher item wins:

1. Safety and security rules
2. AI agent standards (`coding-standards/02`) — authority, trust and evaluation rules
3. Language-specific standard (`coding-standards/03`–`07`)
4. General coding standards (`coding-standards/01`)
5. Personal style

Language files may tighten the general limits, never loosen them. The agent standards outrank language files because they govern authority: a language rule never justifies giving a model, a tool or retrieved content more authority than `02` allows.

## Coding standards

[`coding-standards/`](./coding-standards/)

| File | Scope |
|---|---|
| [01-general-coding-standards.md](./coding-standards/01-general-coding-standards.md) | Language-agnostic limits, structure, readability, safety, testing |
| [02-ai-agent-standards.md](./coding-standards/02-ai-agent-standards.md) | Agents and LLM-backed systems: the model proposes, trusted code decides |
| [03-python.md](./coding-standards/03-python.md) | Python, including agent code |
| [04-java.md](./coding-standards/04-java.md) | Java |
| [05-rust.md](./coding-standards/05-rust.md) | Rust |
| [06-typescript.md](./coding-standards/06-typescript.md) | TypeScript |
| [07-go.md](./coding-standards/07-go.md) | Go |

**Loading guidance for agents:** read `01` and `02` first, then the language file for the stack in use. Open the others only when a task crosses into them.

## Agent prompts

[`agent-prompts/`](./agent-prompts/) holds templates for agent instruction files (`CLAUDE.md` and variants), not standards:

- [claude-default.md](./agent-prompts/claude-default.md)
- [claude-standard.md](./agent-prompts/claude-standard.md)
- [claude.md](./agent-prompts/claude.md)
- [claude-java.md](./agent-prompts/claude-java.md)
- [engg.md](./agent-prompts/engg.md)

## Style guides

[`style-guides/`](./style-guides/)

- [style-guide.md](./style-guides/style-guide.md): formatting, naming, documentation and examples
- [test-strategy.md](./style-guides/test-strategy.md): test pyramid, coverage targets, objectives

## Review standards

[`review/`](./review/): checklists used when reviewing a change.

- [security-standards.md](./review/security-standards.md)
- [platform-standards.md](./review/platform-standards.md)
- [observability-standards.md](./review/observability-standards.md)
