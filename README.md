# AI Courier

Handing update packages between coding agents breaks trust the moment an unexpected file sneaks in, so this isolated gate checks every manifest and SHA-256 digest before anything lands.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/courier-dark.svg">
  <img width="480" src="docs/diagrams/courier-light.svg" alt="Candidate package flows through an inventory and digest check to a review decision.">
</picture>

- **What:** An isolated Python 3 (stdlib) manifest and SHA-256 verification gate for agent-to-agent update packages (`mundaneb3at/ai-courier`).
- **How:** Compares the candidate file list against a declared manifest, verifies every file's SHA-256 digest with zero side effects, and refuses any undeclared or modified payload.
- **Run:** `python3 -m unittest discover -s tests` (expects exit `0`, 3 tests: accept declared, refuse modified, refuse undeclared).

Interactive 3D view: [mundaneb3at.github.io/showroom](https://mundaneb3at.github.io/showroom/)

## Pilot Architecture

- **Scope & boundary:** Local-first pilot gate using synthetic fixtures; deterministic manifest + SHA-256 verification runs fail-closed before human or AI review.
- **Verification contract:** Exit-`0` stdlib smoke suite plus receipt-checked handoff rules; see [Pilot Architecture](docs/PILOT-ARCHITECTURE.md).

## Deep Docs

- [Architecture & Flow](docs/ARCHITECTURE.md#ai-courier)
- [Usage & Quick-Check Matrix](docs/USAGE.md#ai-courier)
- [Verification & Provenance](docs/VERIFICATION.md#ai-courier)
- [Handoff & Audit Gate Playbooks](docs/PLAYBOOKS.md)
