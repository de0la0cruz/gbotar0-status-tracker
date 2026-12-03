# INSTRUCTIONS — #52 Per-prompt governance: update git tree, master task list, SOPs and MO on every prompt

**Goal:** Per-prompt governance: update git tree, master task list, SOPs and MO on every prompt

**Current status:** [OPEN] `in-progress` · lane P3 · priority 44 of 44 · dependencies: #50

## Standing SOPs
- Master task list is the single basis; this app is derived from item #52.
- Instruction-and-reference, playable (Chaucer / BioLama pattern): read this file, check `REFERENCE.md`, open `PLAY.html`.
- Every prompt/action touching this item is discerned and filed (task / SOP update / reference) and auto-committed within five minutes.
- **Local Ollama default:** route any GbotAR0/Chaucer model call through `http://127.0.0.1:11434` (see `SOP-OllamaDefault.md`).
- **Write-forward guardrail:** no deletions, no overwrites without a forward copy, no force-push, no undo. Never touch `AG_NG_GITHUB_TOKEN`.
- Parallel-safe: no (serialize with its dependency chain).

## Item notes (from master task list)
Ongoing. Every prompt or significant action updates the git tree, this list, SOPs and MO; commit by explicit path with a summary; push without force after verification. Use append-task.js --add/--update --commit.
