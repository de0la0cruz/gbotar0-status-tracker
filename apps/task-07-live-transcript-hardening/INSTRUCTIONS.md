# INSTRUCTIONS — #7 Live transcript feed hardening

**Goal:** Live transcript feed hardening

**Current status:** [OPEN] `queued` · lane P0-d · priority 3 of 44 · dependencies: #6

## Standing SOPs
- Master task list is the single basis; this app is derived from item #7.
- Instruction-and-reference, playable (Chaucer / BioLama pattern): read this file, check `REFERENCE.md`, open `PLAY.html`.
- Every prompt/action touching this item is discerned and filed (task / SOP update / reference) and auto-committed within five minutes.
- **Local Ollama default:** route any GbotAR0/Chaucer model call through `http://127.0.0.1:11434` (see `SOP-OllamaDefault.md`).
- **Write-forward guardrail:** no deletions, no overwrites without a forward copy, no force-push, no undo. Never touch `AG_NG_GITHUB_TOKEN`.
- Parallel-safe: yes.

## Item notes (from master task list)
Priority lane (d). Follow-ups: keep the 8788 service running across box restarts, auto-ingest saved voice-calls/*.json at call end, swear/recap hooks, authentication on non-loopback binds. Not started.
