# INSTRUCTIONS — gbotar0-status-tracker

Instruction-and-reference, playable app (Chaucer / BioLama pattern).

1. Open `PLAY.html` in any browser (works offline from `file://`; data is embedded from `status-tracker.json`).
2. Filter by `open`, `complete`, or any detailed status (`blocked`, `awaiting-approval`, `in-progress`, `for-review`, `held`, `queued`); search titles and notes.
3. Open items are listed in priority order (priority lane P0-a … P3, then task id). Each has a branch `app/task-<NN>-<slug>` containing `apps/task-<NN>-<slug>/` (INSTRUCTIONS, REFERENCE, PLAY, TASKS).
4. Source of truth is `GbotAR0/apps/master-task-list/master-task-list.json`. To refresh, regenerate `status-tracker.json`/`STATUS-TRACKER.md`/`PLAY.html` from it and commit forward.

## Standing rules
- Write-forward only. Zero deletions. No force-push. No undo.
- Master task list is the single basis for creating every app.
- Local Ollama (`http://127.0.0.1:11434`) is the default model route for any GbotAR0/Chaucer call.
- Never touch `AG_NG_GITHUB_TOKEN`. Push only with the `de0la0cruz` gh keyring login.
- Five-minute auto-commit/push applies to this tree once the hook is enabled on the host.
