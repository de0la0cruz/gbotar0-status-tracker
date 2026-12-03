# REFERENCE — #17 GbotAR0-only GitHub PATs and Studio git sync

| Field | Value |
|---|---|
| ID | 17 |
| State | [OPEN] |
| Status | in-progress |
| Priority lane | P1 |
| Priority rank (open) | 12 / 44 |
| Owner | GbotAR0 |
| Dependencies | none |
| Parallel | True |
| Refs | GAR-48 |
| Last updated (source) | 2026-12-02 7:30 PM ET |
| Branch | `app/task-17-gbotar0-pats-studio-sync` |

## Host paths
- Mac Studio: `~/Desktop/gbotar0-status-tracker/apps/task-17-gbotar0-pats-studio-sync/`
- Box mirror: `/workspace/gbotar0-status-tracker/apps/task-17-gbotar0-pats-studio-sync/`
- Source list: `GbotAR0/apps/master-task-list/master-task-list.json`

## Notes
Minimum-scope PATs for GbotAR0 only (Contents read/write, Metadata read), stored git-ignored mode 600, never in tracked paths. Studio has an unreviewed local commit that must not be pushed accidentally; pushes use the GitHub connector with explicit paths. AGNG2 tokens/keys (32/62, counts only) stay quarantined in AGNG2.
