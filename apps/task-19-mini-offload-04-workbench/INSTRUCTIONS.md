# INSTRUCTIONS — #19 Mini offload: 04 Workbench (36.17 GiB) to Studio archive

**Goal:** Mini offload: 04 Workbench (36.17 GiB) to Studio archive

**Current status:** [OPEN] `in-progress` · lane P1 · priority 14 of 44 · dependencies: #8

## Standing SOPs
- Master task list is the single basis; this app is derived from item #19.
- Instruction-and-reference, playable (Chaucer / BioLama pattern): read this file, check `REFERENCE.md`, open `PLAY.html`.
- Every prompt/action touching this item is discerned and filed (task / SOP update / reference) and auto-committed within five minutes.
- **Local Ollama default:** route any GbotAR0/Chaucer model call through `http://127.0.0.1:11434` (see `SOP-OllamaDefault.md`).
- **Write-forward guardrail:** no deletions, no overwrites without a forward copy, no force-push, no undo. Never touch `AG_NG_GITHUB_TOKEN`.
- Parallel-safe: no (serialize with its dependency chain).

## Item notes (from master task list)
Stream Mini to Studio with gzip -t / tar -tzf integrity check, then Mini cleanup approval.
