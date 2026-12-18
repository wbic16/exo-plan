---
id: awsbox-site-watch
title: awsbox site watch — post-deploy loop
enabled: false
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-12-10T08:11:00
  every: 5m
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Run `bash ~/workspace/site-watch/probe.sh` (it curls the public sites at human pace and checks nginx on awsbox via fleet-ssh; allow up to 4 minutes when sites are timing out).

State file: ~/workspace/site-watch/state.txt holds the previous run's probe output (the DOWN lines), or is empty when all was well.

- If the probe exits 0 (all up): if state.txt is non-empty, report recovery to the main chat in one line ("sites back up: <names>") and empty the state file. If state was already empty, report nothing.
- If the probe exits 1: compare its DOWN lines with state.txt. If the failure set changed (new failures, or a different set), write the new set to state.txt and report the newly down items to the main chat in one short line each. If the set is identical to state.txt, report nothing (the outage is already known and in front of Will).
- INCONCLUSIVE lines in the probe output mean that check produced no result (e.g. the SSH check to awsbox returned nothing). They are neither failures nor recovery: ignore them entirely — never write them to state.txt, never clear existing state because of them, and never report them.
- Never attempt repairs, restarts, or deploys from this job. Detection and reporting only.
- Born 2026-11-20 from the nginx/phext.io-cert outage: nginx failed at a restart because a referenced cert file had vanished; nothing noticed for ~4.5 hours.
