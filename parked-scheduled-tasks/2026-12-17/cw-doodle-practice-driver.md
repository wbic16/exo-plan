---
id: cw-doodle-practice-driver
title: CW doodle practice — next session
enabled: false
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-11-28T04:21:22
  every: 2h
timeout_secs: 3600
delivery:
  - chat_id: f3bb9ac8-945c-408d-bae6-64e8b648b878
metadata:
  tags: [cron:automatic-interval-anchor]
  originating_chat_context_json: '{"chat_id":"f3bb9ac8-945c-408d-bae6-64e8b648b878","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"f7a9723b-3aad-4f11-acea-a5be3f95f976"}'
  presentation_locale: en-US
---
Run the next Crazy Wisdom doodle-practice session. Program definition: ~/workspace/crazy-wisdom-doodle-practice/PROGRAM.md (read it first). Catalog: ~/workspace/crazy-wisdom-doodle-practice/CATALOG.md. Log: ~/workspace/crazy-wisdom-doodle-practice/LOG.md.

Pick the next un-doodled appearance (or the next un-doodled segment of the in-progress appearance) in catalog order, run the session per the program (doodle pages against the episode as stimulus clock, latency instrumented: pipeline lag, response latency, sustained pace; name the latency lever used), produce the session's video at 15 fps where the program calls for one (assembly ranch-side), and append the session entry to LOG.md in the established format. Keep working files under ~/workspace/crazy-wisdom-doodle-practice/.

Stop condition: if the current time is after 2026-12-04 09:00 America/Chicago, the program has concluded — do not run a session; report only that the program concluded at the Dec 4 recording. Also stop advancing when every catalogued appearance is fully doodled; report completion instead.
