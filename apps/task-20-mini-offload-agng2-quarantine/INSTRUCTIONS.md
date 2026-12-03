# INSTRUCTIONS — #20 Mini offload: stale ag-ng-2 folder quarantine with audit log

**Goal:** Mini offload: stale ag-ng-2 folder quarantine with audit log

**Current status:** [OPEN] `in-progress` · lane P1 · priority 15 of 44 · dependencies: #8

## Standing SOPs
- Master task list is the single basis; this app is derived from item #20.
- Instruction-and-reference, playable (Chaucer / BioLama pattern): read this file, check `REFERENCE.md`, open `PLAY.html`.
- Every prompt/action touching this item is discerned and filed (task / SOP update / reference) and auto-committed within five minutes.
- **Local Ollama default:** route any GbotAR0/Chaucer model call through `http://127.0.0.1:11434` (see `SOP-OllamaDefault.md`).
- **Write-forward guardrail:** no deletions, no overwrites without a forward copy, no force-push, no undo. Never touch `AG_NG_GITHUB_TOKEN`.
- Parallel-safe: no (serialize with its dependency chain).

## Item notes (from master task list)
AGNG2 quarantine of stale ag-ng-2 folders with full audit log; active .git and SOURCE untouched.
