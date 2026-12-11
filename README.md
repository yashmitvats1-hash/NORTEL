# NORTEL

Nortel is a research project exploring a compact, offline-capable AI agent with hybrid local/remote intelligence, persistent memory, procedural learning, and a controlled self-improvement system.

## Current status

**Phase: Research only — 2026-12-11. No implementation is authorized yet.**

The project is investigating whether Nortel can safely improve its own prompts, skills, tools, workflows, source code, and eventually model adapters through a reproducible mutation-and-evaluation loop.

The agent core is intended to be small. The offline distribution may include a separately packaged local model; the complete model package is not expected to fit in a few megabytes.

## Research coordination

- [Master research sprint and decision log](https://github.com/yashmitvats1-hash/NORTEL/issues/1)
- [Gemini — architecture, self-evolution and authorized-compute research](https://github.com/yashmitvats1-hash/NORTEL/issues/2)
- [Claude — feasibility, security and red-team research](https://github.com/yashmitvats1-hash/NORTEL/issues/3)
- [ChatGPT — preliminary independent findings](research/chatgpt_initial_findings_2026-12-11.md)

## Ground rules

1. Research and measured evidence precede implementation.
2. Self-modifications must be traceable, reproducible, evaluated against a stable baseline, and reversible.
3. The mutator cannot be the sole evaluator of its own changes.
4. The live stable agent must be isolated from untrusted candidate code.
5. Offline operation is a core requirement; internet services are optional acceleration only.
6. Public/free compute may be used only through authorized accounts and within the provider's published terms, limits and quotas. No quota evasion, account farming, idle-timeout workarounds, or unauthorized resource use.
7. No cloud resources, deployment, implementation PRs or spending during the initial research sprint.
8. A task is complete only when its outcome is independently verifiable; failed, skipped or denied work is never success.

No implementation should begin until the research is reconciled, architecture and acceptance criteria are frozen, and the project owner approves the decision record.
