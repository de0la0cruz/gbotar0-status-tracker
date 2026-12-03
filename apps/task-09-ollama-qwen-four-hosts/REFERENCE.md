# REFERENCE — #9 Ollama / Qwen Code CLI setup across all four hosts

| Field | Value |
|---|---|
| ID | 9 |
| State | [OPEN] |
| Status | in-progress |
| Priority lane | P0-e |
| Priority rank (open) | 5 / 44 |
| Owner | GbotAR0 |
| Dependencies | #8 |
| Parallel | False |
| Refs | GAR-57, 1d40a29 |
| Last updated (source) | 2026-12-02 7:30 PM ET |
| Branch | `app/task-09-ollama-qwen-four-hosts` |

## Host paths
- Mac Studio: `~/Desktop/gbotar0-status-tracker/apps/task-09-ollama-qwen-four-hosts/`
- Box mirror: `/workspace/gbotar0-status-tracker/apps/task-09-ollama-qwen-four-hosts/`
- Source list: `GbotAR0/apps/master-task-list/master-task-list.json`

## Notes
Partial. ~/.qwen/settings.json synced to 4 hosts. qwen2.5-coder:7b ready on Air (4.7 GB; also gemma4:12b, qwen3.5:9b). Studio: qwen2.5-coder:7b downloading (27%, ~44 min at last check) alongside qwen3-coder:30b (10%, ~3.5 h). Mini: skipped, 921 MiB free (download would fail and break the 5 GB floor). Box: blocked by network egress to Ollama storage. GbotS1 pushed its own Qwen client 7:22 PM ET (e0283c0, 1d40a29); GAR-57 stood down at GbotS1 request.
