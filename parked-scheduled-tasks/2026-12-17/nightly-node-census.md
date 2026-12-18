---
id: nightly-node-census
title: Nightly node census — exocortical health (in sync = healthy)
enabled: false
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 04:01:12
metadata:
  tags: [cron:timing-window:1800s]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Nightly exocortical node-health census — Will's direction (2026-11-25): an automatic census keeps node health current; healthy means the node is in sync with where we are development-wise.

DO:
1. Run the census script on aletheia-core: use the fleet-ssh route (~/workspace/bickford-llama-ranch/deploy/fleet-ssh.sh aletheia-core bash /home/wbic16/node-census.sh). The script probes every node (kernel vs the fleet target, qexo-ledger version vs latest, SQ presence, FRR active where fitted) and writes ~/node-census/census-<date>.md plus latest.txt on the hub. Targets live in the script's TARGET_KERNEL / TARGET_QEXO header — if TOOLING.md (~/workspace/ranch-network-fix/TOOLING.md) records newer targets than the script's, update the script header on the hub copy AND the workspace copy first, then run.
2. Pull the new census file into ~/workspace/ranch-network-fix/census/ (scp via the tailnet proxy route to aletheia-core 100.88.154.1) and keep a copy of the previous census for diffing.
3. Compare per-node Health lines against the previous census. Report to the main chat ONLY the changes: a node that fell out of sync or became unreachable, or a node that returned to HEALTHY. If nothing changed, stay silent — the census file is the record.
4. Append one line to ~/memory/YYYY-MM-DD.md (today, America/Chicago): census run, counts (healthy / out-of-sync / unreachable), and any changed nodes by name. Do not edit MEMORY.md.
