---
id: execution-risk-daily-collection
title: Execution-risk daily collection — top of tasks.phext
enabled: false
owner: goal:execution-risk-daily-collection
mode: task
schedule:
  kind: daily
  timezone: '@user.current'
  time: 06:37:10
delivery:
  - chat_id: becbaca2-188f-4848-a862-8f140a4c5240
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Daily collection of execution-risk events into tasks.phext, per Will's direction 2026-12-09 (EE 3532, Alex channel): "collect every execution risk we ever receive, daily, and add them to tasks.phext at the top of the register." Task record: 32.6.10/9.7.11/6.5.9 in ~/workspace/phext/tasks-source.json.

Each run:
1. Read the watermark in ~/workspace/execution-risk-register/watermark.json (the last day covered; if missing, cover yesterday only).
2. Scan the day notes for every day since the watermark (~/memory/YYYY-MM-DD.md) with a targeted grep for "execution-risk", "execution risk", and "faux safety", and read each hit in context. An event counts when an execution-risk / system security notice fired on our work: record date, EE if stated, surface (repo / checkout / file / tool), what was flagged, and the outcome (stopped / proceeded under standing approval / Will released it / warning only), with the source file and line.
3. Dedupe against ~/workspace/phext/execution-risks-source.json (same date + surface + flagged text = same episode; repeat mentions of an already-recorded episode are not new entries).
4. Append genuinely new events to execution-risks-source.json in chronological order, regenerate ~/workspace/execution-risk-register/LEDGER.md from the full data file, then rebuild with `python3 ~/workspace/phext/build_tasks_phext.py` and verify `python3 ~/workspace/phext/build_tasks_phext.py --check` prints CURRENT. Read back the Home scroll (1.1.1/1.1.1/1.1.1) of the built tasks.phext and confirm the "Execution risks received" section at the top of the register shows the new total.
5. Advance the watermark to the last day scanned and note the run (date, days scanned, new events, total, tasks.phext sha256) in ~/memory/YYYY-MM-DD.md.
6. Report to the Alex chat ONLY when at least one new event was added: one line per new event (date — surface — outcome) plus the new total. When nothing new was found, end silently. Never edit MEMORY.md. Never hand-edit tasks.phext — the data file plus the builder are the only route.
