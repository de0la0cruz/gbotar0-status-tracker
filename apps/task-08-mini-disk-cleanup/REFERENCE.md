# REFERENCE — #8 Mac Mini disk cleanup to restore 5 GB free-disk floor

| Field | Value |
|---|---|
| ID | 8 |
| State | [OPEN] |
| Status | blocked |
| Priority lane | P0-e |
| Priority rank (open) | 4 / 44 |
| Owner | GbotAR0 |
| Dependencies | none |
| Parallel | False |
| Refs | GAR-38, GAR-49 |
| Last updated (source) | 2026-12-02 7:30 PM ET |
| Branch | `app/task-08-mini-disk-cleanup` |

## Host paths
- Mac Studio: `~/Desktop/gbotar0-status-tracker/apps/task-08-mini-disk-cleanup/`
- Box mirror: `/workspace/gbotar0-status-tracker/apps/task-08-mini-disk-cleanup/`
- Source list: `GbotAR0/apps/master-task-list/master-task-list.json`

## Notes
Priority lane (e). Mini had 911 MiB free of 460 GiB (95% used) at 7:21 PM ET; floor is 5 GB and git writes halt under 1 GiB. Unblocks qwen2.5-coder:7b (4.7 GB) + qwen CLI + Mini git writes. Candidates: .agng/aen-production-unpark 4.2 GB after zip verification; tmp_pack_* 6.71 GB after approval. Zero deletions until verified copy and Edgar approval.
