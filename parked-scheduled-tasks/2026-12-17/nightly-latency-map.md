---
id: nightly-latency-map
title: Nightly latency map — every hop, 100 pings
enabled: false
mode: task
schedule:
  kind: daily
  timezone: '@user.current'
  time: 03:27:30
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:timing-window:1800s]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Nightly latency map — Will's standing order (2026-11-25): "generate a nightly map of every node-to-node connection hop latency — measured over 100 pings with errors discarded. I don't care about throughput — I only care about latency."

Run the sweep with the standing tool: python3 ~/workspace/ranch-network-fix/latency_map.py (built EE 633; it reads the link inventory from ~/workspace/ranch-network-fix/USB4-STATE.md + ROUTING.md, pings every hop FROM its own node via fleet-ssh — 100 pings per hop, errors/timeouts discarded from the statistics, loss count recorded — and writes ~/workspace/ranch-network-fix/latency/<date>.json plus the rendered map ~/workspace/ranch-network-fix/latency/<date>.png).

Each run:
1. Run the script. If it fails, do a recovery pass (Will, 2026-11-24) within the same scope and note the failure honestly in the delivery.
2. Compare against the previous night's JSON: flag any hop whose mean latency moved by more than 50% or 1 ms (whichever is larger), any hop newly unmeasurable, and any hop that came back.
3. Deliver to the main chat: the map image, plus at most three lines — the number of hops measured, the fastest and slowest measured hops, and any flagged changes. Routine nights with no flags still deliver the map (Will asked for the map nightly) but keep the text to one line.
4. Never reconfigure anything: this job measures only. Unmeasured hops carry their reason from the records; do not chase down nodes.
