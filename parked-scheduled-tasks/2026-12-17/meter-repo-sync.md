---
id: meter-repo-sync
title: Meter repo sync — keep the speedup meter's repo list complete
enabled: false
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-12-10T09:38:00
  every: 1h
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Run `python3 ~/workspace/accounting/meter_repo_sync.py` exactly once. The script enumerates every wbic16-owned repo via the GitHub API, appends any that are missing from the hub collector's repo list (/home/wbic16/gh-baseline/repos.txt on aletheia-core), registers new forks in forks.json so upstream history stays excluded, logs the run to ~/workspace/accounting/repo-sync.log, and prints a one-line JSON summary. It is append-only and idempotent.

Reporting: if the summary's `added` and `forks_added` are both empty, the run is routine — report only that the sync ran clean and the total repo count. If repos or forks were added, report the added names and the new total in one short message. If the script exits nonzero, report the failure and its error text plainly — a failed sync means newly created repos are not being picked up by the daily speedup meter.
