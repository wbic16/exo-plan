---
id: daily-disk-usage-report
title: Daily disk usage report
enabled: false
owner: goal:daily-disk-usage-report
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 06:30:41
timeout_secs: 1800
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Daily disk-usage report (Will's request, 2026-11-08 — born of that evening's disk-quota failure, when writes failed with EDQUOT at ~106 GB home usage while df still showed space free).

Run: ~/workspace/disk-watch/disk_usage_report.py
It prints the full report (home usage vs the failure point, write-probe result, file count, trash size, largest workspace directories, largest single files ≥1 GB, growth flags vs yesterday) and maintains its own state/history in ~/workspace/disk-watch/.

Deliver the report to Will in the main chat, succinctly (bullets for what matters):
- Always deliver — Will asked for a daily report, healthy or not.
- GREEN: the headline line, total/free, probe result, top 3 directories, any flags. Keep it to a few lines.
- AMBER or RED: lead with the level and the specific flags; name the largest cleanup candidates from the report's own numbers (directories and large files), and what freeing each would buy.
- If the write probe failed, say so first and plainly: writes are being blocked again.
- NEVER delete or move anything on your own — cleanup candidates are proposals for Will's word, except directories Will has already ruled disposable in an earlier direction.
- If the script itself errors, report the failure plainly (a broken quota watch must never be silent).
