# INSTRUCTIONS — #48 Open-source readiness checklist (license, secret scan, AGNG2 separation)

**Goal:** Open-source readiness checklist (license, secret scan, AGNG2 separation)

**Current status:** [OPEN] `queued` · lane P2 · priority 43 of 44 · dependencies: none

## Standing SOPs
- Master task list is the single basis; this app is derived from item #48.
- Instruction-and-reference, playable (Chaucer / BioLama pattern): read this file, check `REFERENCE.md`, open `PLAY.html`.
- Every prompt/action touching this item is discerned and filed (task / SOP update / reference) and auto-committed within five minutes.
- **Local Ollama default:** route any GbotAR0/Chaucer model call through `http://127.0.0.1:11434` (see `SOP-OllamaDefault.md`).
- **Write-forward guardrail:** no deletions, no overwrites without a forward copy, no force-push, no undo. Never touch `AG_NG_GITHUB_TOKEN`.
- Parallel-safe: yes.

## Item notes (from master task list)
Pre-flight for task "Open-source application": secret-pattern scan clean, no AGNG2 files, license choice by Edgar.
