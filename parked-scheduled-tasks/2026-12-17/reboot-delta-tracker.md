---
id: reboot-delta-tracker
title: Reboot delta tracker — snapshot per boot, diff vs previous
enabled: false
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-12-10T08:13:00
  every: 5m
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Run `python3 ~/workspace/reboot-deltas/snapshot.py`. It snapshots the environment once per boot_id (customization files, custom + system skills, connectors, dpkg/pip packages, connected accounts, cron files) into ~/workspace/reboot-deltas/snapshots/ and appends a diff vs the previous boot to ~/workspace/reboot-deltas/DELTAS.md.

- If the output says "already snapshotted" — do nothing, report nothing.
- If it reports "No deltas vs previous boot" — do nothing, report nothing.
- If it reports actual deltas (added/removed/changed entries, or a first snapshot on a fresh tracker) — send Will a brief summary in the main chat naming what changed, grouped by category. Keep it short; the full record lives in DELTAS.md.
- Never edit the snapshots or DELTAS.md by hand; the script owns them.
