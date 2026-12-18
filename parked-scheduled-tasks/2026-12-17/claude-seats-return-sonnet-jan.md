---
id: claude-seats-return-sonnet-jan
title: Return Claude seats to Sonnet (January)
enabled: false
mode: task
schedule:
  kind: runonce
  timezone: America/Chicago
  at: 2027-01-01T10:16:07
delivery:
  - chat_id: 7afdf8ba-a468-4e29-963a-497a2c480c91
metadata:
  tags: [cron:timing-window:7200s]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Will's direction (2026-12-06): the Claude seats run Opus through December 2026 ("burn the credits") and return to Sonnet in January, when the Claude subscription downgrades to Pro. This run dispatches the return: switch every reachable Claude seat's model from Opus back to Sonnet at the same config source the December switch used (see the DEV-LOOP-LOG entry for the Opus switch, EE ~3005, for the source and per-seat list), verify per seat by read-back, name any seat that cannot switch, and record the return in DEV-LOOP-LOG.md with an EE stamp. Report the result to the Nova Fox chat: seats returned, seats named as not returned, nothing else.
