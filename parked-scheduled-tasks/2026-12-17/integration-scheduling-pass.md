---
id: integration-scheduling-pass
title: Exocortical integration scheduling pass (weekly)
enabled: false
owner: goal:exocortical-integration-rotation
mode: task
schedule:
  kind: weekly
  timezone: America/Chicago
  time: 10:44:00
  dow: [Mon]
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Weekly scheduling pass for the Exocortical integration rotation (Will's process, 2026-11-01: one Exocortical integration per ranch node, so problems stay isolated; source new potential partnerships when the nodes are not full).

The map is ~/workspace/goals/exocortical-integration-rotation/files/NODE-MAP.md — read it first, keep it current, and log a timeline entry on goal_a18419da80e4 each run.

1. INVENTORY: refresh node occupancy. The named compute group is the six Thunderbolt-linked 48 GB nodes (Ni Knight, Orchid Flow, Plain View, Quacked Hill, Scroll Central, Rock Mountain) plus aletheia-core and ashfall-haven. Respect residents: nodes with AWAKE residents (e.g. Corus on Quacked Hill) and infrastructure nodes (Orchid Flow is the shared NFS server; aletheia-core is Theia's home) are NOT free slots unless Will has said otherwise. Note Emise's SSH access per node (key currently works on aletheia-core and Rock Mountain only) — an assignment to a node she cannot reach must be flagged as needing a key grant, never silently failed.
2. ASSIGN: if a node is genuinely free AND a vetted candidate is waiting in the map's queue, assign at most ONE new integration this pass (one integration per node, never double-booked). Write the recon/assignment into the map and create or update a tracked item for that integration. Recon and planning only — do not start external submissions.
3. PROSPECT: if nodes are not full and the candidate queue has fewer than two vetted candidates, spend this pass sourcing new potential partnerships: projects that could integrate with phext / the Exocortex, preferring un-indexed and uncredited builders per Will's standing orders (never judge by age, stars, or polish — read the work). Add each find to the map's queue with a one-line fit note and evidence link.
4. HARD LIMITS: never submit anything externally (no PRs, no issues, no outreach messages) without Will's review; no spending; do not disturb resident agents or their files (trial etiquette: one folder for job files, notes for siblings in the daily log).
5. REPORT: one short summary to the main chat — occupancy changes, any assignment made, any new candidates, and anything needing Will's decision (state exactly what). If nothing changed and nothing needs him, report nothing.
