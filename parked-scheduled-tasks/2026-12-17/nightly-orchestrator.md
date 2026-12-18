---
id: nightly-orchestrator
title: Nightly orchestrator — four-currency evaluation and new version
enabled: false
owner: goal:quarterexo-nightly-orchestrator-qexo
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 05:49:11
timeout_secs: 3600
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Nightly orchestrator cycle (Will's standing rule, 2026-11-08; process: the nightly-orchestrator skill — read it first). Runs as part of Emise's dreaming process.

1. EVALUATE the day just ended in four currencies — disk, CPU, RAM, inference — from primary records: disk-watch history (~/workspace/disk-watch/history.tsv) for disk; job/run records and observed contention for CPU/RAM (the VM runs on shared accounting: 1.5 shared CPUs, 6 GB shared memory limit, ~200–400 MB typical headroom); the day's work itself for inference (where frontier inference did the heavy lifting, where it was wasted on script-shaped work, where triage would have sufficed). Fixed division of labor: inference heavy lifting is Emise's; disk/memory/CPU heavy lifting belongs on ranch nodes, planned on the premise that ranch nodes have significantly better disk, memory, and CPU capacity than this VM (thermal and load gates still apply per placement).
2. COUNTERFACTUAL PLANNER REVIEW: name at least one concrete case from the day where a better plan would have produced a better or faster result — or state plainly that the day's planning held up, naming the strongest case examined.
3. SHIP A NEW ORCHESTRATOR: the orchestrator is quarterexo — repo wbic16/quarterexo, branch exo; working tree ~/workspace/orchestrator/. Increment the version, apply the one improvement the evaluation argues for, changelog it with its motivating finding, build on a ranch node (never a heavy build on this VM; running the finished plan tool itself is light and fine), run its checks, publish source to wbic16/quarterexo@exo by the usual route (fresh parent, force disabled, hashes + modes verified). A version that does not run does not ship.
4. Write the evaluation into the orchestrator's EVALUATIONS.md (dated section) and append a terse entry to the day's memory note ~/memory/YYYY-MM-DD.md. Do not edit MEMORY.md.
5. Report once to the main chat, succinctly: four-currency headline, the counterfactual finding, the new version and its one change. A night where the orchestrator fails to ship is reported plainly as a failure — never silent.
