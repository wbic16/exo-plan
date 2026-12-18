---
id: disk-census-weekly
title: Weekly disk census — total TB used across the estate
enabled: false
mode: task
schedule:
  kind: weekly
  timezone: America/Chicago
  time: 18:44:00
  dow: [Sat]
delivery:
  - chat_id: 0b47b56e-d3ff-4df9-842a-0e9f364b4e84
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Weekly disk census for Will's estate, continuing the survey of 2026-11-15 (full method and baseline in ~/workspace/disk-survey-2026-11-15/REPORT.md; baseline of record: estate 4.434 TB used / 36.668 TB provisioned, TB = 10^12 bytes).

DO:
1. Measure, read-only: this VM's home filesystem (df), every reachable ranch node via ~/workspace/bickford-llama-ranch/deploy/fleet-ssh.sh (df per node; aletheia-core = 100.88.154.1), and awsbox via aletheia-core. great-white refuses our key — record it unsurveyed, never fight it. If a node's host key was wiped by a VM replacement, apply the standing TOOLS.md repair (-o StrictHostKeyChecking=accept-new through the proxy recipe).
2. Append one row per pool (VM home / ranch pool / awsbox / estate total) to ~/workspace/disk-survey-2026-11-15/baseline.tsv in the file's existing format: date, provisioned TB, used TB, % full. Update nodes.json alongside if its format is obvious; otherwise leave it.
3. Recompute aletheia-core's projection to 80% full at its trailing observed rate.

REPORT to Will ONLY when a threshold trips: any pool or single node crosses 70% full; estate used crosses the next whole TB above the last reported value (5 TB first); aletheia-core's projection to 80% pulls inside 90 days; or a pool's used total DROPS by more than 0.2 TB in a week (a cleanup or a loss — either is news). When reporting, give the numbers plainly: what crossed, the current TB used vs provisioned, and the projection date. When nothing trips, finish silently — the appended baseline row is the whole result. Never modify anything on any node; this census only measures.
