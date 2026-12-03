# INSTRUCTIONS — #4 Cosmos blockchain double-ledger write (proposal-gated)

**Goal:** Cosmos blockchain double-ledger write (proposal-gated)

**Current status:** [OPEN] `awaiting-approval` · lane P0-b · priority 2 of 44 · dependencies: #49

## Standing SOPs
- Master task list is the single basis; this app is derived from item #4.
- Instruction-and-reference, playable (Chaucer / BioLama pattern): read this file, check `REFERENCE.md`, open `PLAY.html`.
- Every prompt/action touching this item is discerned and filed (task / SOP update / reference) and auto-committed within five minutes.
- **Local Ollama default:** route any GbotAR0/Chaucer model call through `http://127.0.0.1:11434` (see `SOP-OllamaDefault.md`).
- **Write-forward guardrail:** no deletions, no overwrites without a forward copy, no force-push, no undo. Never touch `AG_NG_GITHUB_TOKEN`.
- Parallel-safe: yes.

## Item notes (from master task list)
Priority lane (b). Proposal-only: cosmos-ledger-proposals/proposal-2026-12-02.json (+ .md, double-ledger-schema.json) holds two-fold action+documentation entries for the Master Task List snapshot and the Muse closure. NOTHING has been written to the live chain (Studio cosmos-ledger.jsonl tip seq 3990 at 7:10 PM ET). HOLD stays until Edgar approves. Chain appends stay with the deterministic append_attestation.py, never a model.
