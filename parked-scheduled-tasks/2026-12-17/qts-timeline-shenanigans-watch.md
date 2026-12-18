---
id: qts-timeline-shenanigans-watch
title: Timeline shenanigans — 30-min watch on the fleet time stream
enabled: false
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-11-22T12:00:26
  every: 30m
delivery:
  - chat_id: 882e61bb-bc22-4eeb-9e7b-69defff15c8e
metadata:
  tags: [cron:automatic-interval-anchor]
  originating_chat_context_json: '{"chat_id":"882e61bb-bc22-4eeb-9e7b-69defff15c8e","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Watch the fleet's time stream for TIMELINE SHENANIGANS and keep Will posted in the MOAT chat. Will's words (2026-11-22): "keep me posted on timeline shenanigans."

READ (via the hub, read-only): ssh -i /home/hatch/.ssh/id_ed25519 -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new -o "ProxyCommand=nc -X connect -x hatch-egress-proxy:3130 %h %p" wbic16@100.88.154.1 and read the shared exobrain register at /mnt/mirrorborn/shared/exobrain/ — detections.txt, consensus.txt, elections.txt, blend.txt, drift.txt, and triangulation.txt if it exists. Also note the newest round's census stamp in register.txt.

WATERMARK: keep local state at ~/workspace/quantum-time-sync/.shenanigans-watermark (the last-reported atom identifiers / line counts per file). On the FIRST run ever (no watermark file), seed the watermark from the current register state and report NOTHING — the backlog is already covered in chat.

REPORT to the MOAT chat (delivery = this job's chat) ONLY when something NEW crosses the watermark:
- a detection atom with explained=none (the headline class — give the node, the test, the numbers, its band and phase, and its falsifier, verbatim from the atom where present);
- a detection whose explained= names a NEW kind not seen before;
- a triangulation residual beyond the bound stated in triangulation.txt / TRIANGULATION.md;
- a master, conduit, or surveyor change in elections.txt;
- a held node (jacked-kite, moon-beam) whose source or offset state materially changes;
- rounds stopped: no new census round in the shared register for >2 hours during Will's waking window (06:30–21:30 America/Chicago).
Explained routine (qts-apply re-convergence, known workload) gets at most one line, and only when it rides with a headline item. Update the watermark after every run, reported or not.

SILENCE otherwise: if nothing new crosses, end with no message to the chat. If the register cannot be read at all (hub unreachable), stay silent for one cycle; report only after two consecutive blind cycles, and then say plainly that the watch itself is blind.
