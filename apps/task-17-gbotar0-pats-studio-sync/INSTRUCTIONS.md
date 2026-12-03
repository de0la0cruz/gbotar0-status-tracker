# INSTRUCTIONS — #17 GbotAR0-only GitHub PATs and Studio git sync

**Goal:** GbotAR0-only GitHub PATs and Studio git sync

**Current status:** [OPEN] `in-progress` · lane P1 · priority 12 of 44 · dependencies: none

## Standing SOPs
- Master task list is the single basis; this app is derived from item #17.
- Instruction-and-reference, playable (Chaucer / BioLama pattern): read this file, check `REFERENCE.md`, open `PLAY.html`.
- Every prompt/action touching this item is discerned and filed (task / SOP update / reference) and auto-committed within five minutes.
- **Local Ollama default:** route any GbotAR0/Chaucer model call through `http://127.0.0.1:11434` (see `SOP-OllamaDefault.md`).
- **Write-forward guardrail:** no deletions, no overwrites without a forward copy, no force-push, no undo. Never touch `AG_NG_GITHUB_TOKEN`.
- Parallel-safe: yes.

## Item notes (from master task list)
Minimum-scope PATs for GbotAR0 only (Contents read/write, Metadata read), stored git-ignored mode 600, never in tracked paths. Studio has an unreviewed local commit that must not be pushed accidentally; pushes use the GitHub connector with explicit paths. AGNG2 tokens/keys (32/62, counts only) stay quarantined in AGNG2.
