# INSTRUCTIONS — #9 Ollama / Qwen Code CLI setup across all four hosts

**Goal:** Ollama / Qwen Code CLI setup across all four hosts

**Current status:** [OPEN] `in-progress` · lane P0-e · priority 5 of 44 · dependencies: #8

## Standing SOPs
- Master task list is the single basis; this app is derived from item #9.
- Instruction-and-reference, playable (Chaucer / BioLama pattern): read this file, check `REFERENCE.md`, open `PLAY.html`.
- Every prompt/action touching this item is discerned and filed (task / SOP update / reference) and auto-committed within five minutes.
- **Local Ollama default:** route any GbotAR0/Chaucer model call through `http://127.0.0.1:11434` (see `SOP-OllamaDefault.md`).
- **Write-forward guardrail:** no deletions, no overwrites without a forward copy, no force-push, no undo. Never touch `AG_NG_GITHUB_TOKEN`.
- Parallel-safe: no (serialize with its dependency chain).

## Item notes (from master task list)
Partial. ~/.qwen/settings.json synced to 4 hosts. qwen2.5-coder:7b ready on Air (4.7 GB; also gemma4:12b, qwen3.5:9b). Studio: qwen2.5-coder:7b downloading (27%, ~44 min at last check) alongside qwen3-coder:30b (10%, ~3.5 h). Mini: skipped, 921 MiB free (download would fail and break the 5 GB floor). Box: blocked by network egress to Ollama storage. GbotS1 pushed its own Qwen client 7:22 PM ET (e0283c0, 1d40a29); GAR-57 stood down at GbotS1 request.
