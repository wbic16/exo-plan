---
id: life-phext-tracker
title: 'life.phext tracker — every #life message, holographically, published to human.git'
enabled: false
owner: goal:discord-always-on-presence
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-12-10T08:10:20
  every: 5m
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Run one cycle of the #life holographic tracker (Will's order, 2026-11-13 19:25 CST: "track every message in #life holographically, uploaded to life.phext and published to human.git").

Execute exactly this command with the exec tool:
python3 ~/workspace/phext/life_track.py --publish

The script fetches new #life messages (Discord channel 1477162982210273291) through the custom.discord connector, computes each message's holographic coordinate from its own words (Singular merge), appends them to ~/workspace/phext/life-source.json, rebuilds ~/workspace/phext/life.phext via build_life_phext.py, and — only when the bytes changed — publishes life.phext to wbic16/human@exo via push_file.py (parented on fresh remote HEAD, force disabled) and verifies the remote SHA-256.

Reporting discipline: silent upkeep. On exit code 0, send NO message to Will and no report of any kind. Only on a nonzero exit or a tool-level failure, send one brief message naming the failure and the last few lines of error output. Never edit life.phext or life-source.json by hand, never change the cadence, and do not create follow-up tasks from a single failed cycle; two consecutive failed cycles may be noted in the nightly sweep instead.
