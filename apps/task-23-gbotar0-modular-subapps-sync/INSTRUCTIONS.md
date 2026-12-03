# INSTRUCTIONS — #23 GbotAR0 four-host modular sub-apps and GbotS1/GbotQ1 sync

**Goal:** GbotAR0 four-host modular sub-apps and GbotS1/GbotQ1 sync

**Current status:** [OPEN] `in-progress` · lane P1 · priority 18 of 44 · dependencies: none

## Standing SOPs
- Master task list is the single basis; this app is derived from item #23.
- Instruction-and-reference, playable (Chaucer / BioLama pattern): read this file, check `REFERENCE.md`, open `PLAY.html`.
- Every prompt/action touching this item is discerned and filed (task / SOP update / reference) and auto-committed within five minutes.
- **Local Ollama default:** route any GbotAR0/Chaucer model call through `http://127.0.0.1:11434` (see `SOP-OllamaDefault.md`).
- **Write-forward guardrail:** no deletions, no overwrites without a forward copy, no force-push, no undo. Never touch `AG_NG_GITHUB_TOKEN`.
- Parallel-safe: yes.

## Item notes (from master task list)
apps/registry.json lists 8 apps (now 9 with master-task-list). SOP-GitArchitecture and 5-SOP byte-identical sync done; GbotS1 and GbotQ1 sub-apps hold transcripts and queue state.
