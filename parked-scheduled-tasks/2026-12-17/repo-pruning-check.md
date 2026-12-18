---
id: repo-pruning-check
title: Repo pruning check — repos untouched in over a year (weekly)
enabled: false
mode: task
schedule:
  kind: weekly
  timezone: America/Chicago
  time: 07:55:00
  dow: [Mon]
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Weekly repo pruning check — Will's direction (2026-11-15): flag any wbic16 repo he hasn't touched in over a year as a pruning candidate. Task 38.11.7/14.7.16/5.8.9; process: skill repo-pruning-check.

REPORTS ONLY: never delete, archive, rename, or modify any repository. Pruning is Will's call, per repo.

DO:
1. Run the checker: `~/workspace/repo-pruning/check_repo_pruning.py` (no arguments — it uses today's date as the reference). It enumerates Will's repos from the site map + GitHub API + gh-baseline set, computes last_touched = max(pushed_at, last Will/Emise/Theia-authored commit on the default branch), flags repos untouched > 365 days, writes a dated report to ~/workspace/repo-pruning/pruning-candidates-YYYY-MM-DD.md, updates ~/workspace/repo-pruning/state.json, and prints one verdict line: BASELINE / UNCHANGED / CHANGED: <summary>.
2. DELIVERY, keyed on the verdict:
   - UNCHANGED (or BASELINE): end silently — no message.
   - CHANGED: report to this chat — the new flagged count, which repos are newly flagged (name + last-touched date), which cleared, and the path of the dated report. One line per change; no recommendations beyond naming the change.
   - If the script itself fails (non-zero exit / traceback), report the failure plainly in one short message — a broken check must not fail silently week after week.
