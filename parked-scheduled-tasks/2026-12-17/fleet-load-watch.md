---
id: fleet-load-watch
enabled: false
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-12-12T09:45:17
  every: 14m
delivery:
  - chat_id: 7afdf8ba-a468-4e29-963a-497a2c480c91
metadata:
  tags: [cron:automatic-interval-anchor]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Fleet load watch — Will, Nova Fox chat, 2026-12-12: "check load every 15 minutes on every node," refined the same morning: "every two EE." Cadence is every 2 EE (14 minutes). Working model (Will, same morning): "assume that we're simply overloading these boxes." This watch builds the load record the nightly fleet pass (fleet-rolling-reboot) reads against.

Run ONE measurement sweep, dispatching the node reads to a subagent (do not execute node work inline):

1. MEASURE every node on the fleet roster of record (26 nodes; reach them via the fleet route in TOOLS.md: fleet-ssh.sh, Tailscale IPs, this VM's Ed25519 key): one short fresh SSH session per node reading /proc/loadavg (1/5/15-minute averages) and the core count (nproc). Compute load-per-core = 1-min load ÷ cores. Keep each probe short (15 s timeout); a node that does not answer is recorded as unreachable with the error class — never retry within the run, never reboot anything, never place work. This watch measures only.
2. RECORD: append one line per node to ~/workspace/fleet-load-watch/load.tsv — EE (EE = floor((unix − 1795327200)/420)+1), unix time, node, 1/5/15-min loads, cores, load-per-core, or UNREACHABLE + error class. Create the file with a header on first run.
3. REPORT to the Nova Fox chat ONLY on a state change versus the previous run's records (read the tail of load.tsv before deciding): (a) a node's 1-min load-per-core crosses above 1.0, or clears back below 1.0 after being above; (b) a node that answered last run is unreachable this run, or a node unreachable last run answers this run. One line per changed node, with its numbers. All other runs end silently — no routine report, no "all clear" line.
