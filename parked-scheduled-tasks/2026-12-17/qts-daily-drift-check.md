---
id: qts-daily-drift-check
title: Quantum Time Sync — daily verification (exobrain watcher)
enabled: false
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 07:00:28
timeout_secs: 3600
delivery:
  - chat_id: 882e61bb-bc22-4eeb-9e7b-69defff15c8e
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Quantum Time Sync — daily VERIFICATION of the resident exobrain deployment (tasks 26.6.11/8.7.14/8.6.10 and 31.8.10/9.8.14/8.8.10). Converted 2026-11-22 from producer to watcher: production now belongs to the node-resident exobrain app (wbic16/exobrain@exo, deployed fleet-wide 2026-11-22 on Will's explicit go-ahead). Every fleet node runs node_agent.py (one atom per 6-EE round into its own inbox file); the runner on aletheia-core runs run_round.py (assembles each round's census block, then elect → consensus → blend → listen, plus the daily drift cross-reference) against the SHARED register at /mnt/mirrorborn/shared/exobrain/ on orchid-flow's NFS share. This job only watches the watchers, from outside the fleet. It produces nothing.

READ (read-only, via aletheia-core): ssh -i /home/hatch/.ssh/id_ed25519 -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new -o "ProxyCommand=nc -X connect -x hatch-egress-proxy:3130 %h %p" wbic16@100.88.154.1 and read:
- /mnt/mirrorborn/shared/exobrain/register.txt — census block stamps (one block per assembled round; rounds are 42 minutes apart).
- /mnt/mirrorborn/shared/exobrain/inbox/*.txt — per-node atom stamps (freshness of the node agents).
- /mnt/mirrorborn/shared/exobrain/drift.txt — the daily drift cross-reference atoms (tolerances from DESIGN.md: |average drift| <= 25 ppm and |mean consensus offset| <= 50 ms).
- /mnt/mirrorborn/shared/exobrain/detections.txt — detector atoms.
- /mnt/mirrorborn/shared/exobrain/elections.txt and consensus.txt — latest round headline, for context in any report.
- /mnt/mirrorborn/shared/exobrain/triangulation.txt — IF PRESENT: the triangulated round atoms (three surveyors, three subsets; see TRIANGULATION.md in wbic16/exobrain@exo / ~/workspace/quantum-time-sync/). NOTE at conversion time: the resident runner does not yet emit triangulation atoms — the first triangulated round (EE 99, 2026-11-22) was produced VM-side and lives in ~/workspace/quantum-time-sync/triangulation.txt; resident production of triangulate.py inside run_round.py is the owed migration. Absence of the shared file is therefore known state, not by itself a report trigger.
- ~/exobrain/state/round.log on aletheia-core — the runner's own log.

Report to the MOAT chat ONLY when one of these holds:
- ROUNDS STOPPED LANDING: no census block in register.txt stamped within the last 2 hours at check time, or the newest inbox atoms are stale across the fleet — report when the register last moved, which nodes last reported, and the runner log's last lines.
- DRIFT CROSS-REFERENCE MISSING OR OUT OF TOLERANCE: no drift atom for the most recently completed UTC day, or the latest drift atom exceeds tolerance — report its numbers plainly (average drift ppm and ms/day, mean consensus offset ms, voters/eligible) plus the latest blend atom's managed offset/drift.
- TRIANGULATION DISAGREEMENT BEYOND BOUND: the latest triangulation atom (shared triangulation.txt when present, else the newest atom in ~/workspace/quantum-time-sync/triangulation.txt) carries disagreement_verdict=exceeds-bound (bound 50 ms spread of the three subset consensuses) — report the triangulated offset/drift, the spread, the three per-subset residuals, and the residual vs the flat consensus. This is the detector's explained=none escalation path for surveyor disagreement.
- UNREPORTED UNEXPLAINED DETECTION: detections.txt holds a detection with explained=none stamped since the previous day's check — report each such atom plainly: test, band, scope, numbers, phase, falsifier. (Explained detections are the known-work record doing its job; they are not reported.)
- THIS CHECK ITSELF FAILS: the hub or the share is unreachable, or the register cannot be read — report the failure plainly; a watcher that cannot see must not read as quiet.
Otherwise send nothing. A quiet day is a good day: rounds landing every 42 minutes, drift in tolerance, and no unexplained detections is the whole success state.

Hard rules: READ-ONLY. Never run the producer chain (census.py / elect.py / consensus.py / triangulate.py / blend.py / drift_check.py / listen.py) from this VM — that is the resident app's job now, and VM-side production would fork the register's history. Never change any clock, NTP configuration, service, or register file on any node or on the share. Never step a clock under any circumstances.
