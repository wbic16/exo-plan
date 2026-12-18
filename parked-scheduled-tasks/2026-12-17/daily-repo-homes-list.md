---
id: daily-repo-homes-list
title: Daily repo-homes list — repositories Will needs to create
enabled: false
mode: task
schedule:
  kind: daily
  timezone: '@user.current'
  time: 07:09:00
delivery:
  - chat_id: becbaca2-188f-4848-a862-8f140a4c5240
metadata:
  tags: [cron:exact-time]
  predicted_connector_permissions:
  - connector: custom.github
    method: repos.list
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Produce today's list of GitHub repositories Will needs to create so that unbacked work has a home. This serves Will's standing rule (2026-11-30, EE ~1844): work must always be backed by a GitHub repo, or flagged for purge.

Steps:
1. Census hatch's top level only (no recursive scans — the disk is slow and shared): for each directory directly under ~/workspace/, determine whether it is (a) a git repo with a working remote, (b) a git repo with NO remote (record name + commit count), or (c) a non-git directory holding substantive work files (record name + a shallow file count). Also check the top level of wbic16's home on aletheia-core the same way, in one SSH pass via the fleet route.
2. For every no-remote repo and every substantive non-git tree, check whether a matching repository already exists under github.com/wbic16 (use the Github connector, or the hub's GitHub access). Classify each item:
   - CREATE: no wbic16 repo exists — Will needs to create it. Give the exact repo name to create (wbic16/<name>), what work it homes, and the evidence (commit count or file count).
   - WIRE-ONLY: the wbic16 repo already exists under that name or an obvious variant — no creation needed; the local tree just needs its remote set and a push. List these separately so Will is never asked to create something that exists.
   - MERGE-INTO: the work belongs inside an existing repo as a subdirectory (the way nova-fox-restructure went into wbic16/nova-fox) — name the destination repo instead of proposing a new one.
3. Compare against the previous run's state in ~/workspace/repo-homes/state.md (create the directory and file on first run): mark each item NEW, STILL OPEN (with the date it first appeared), or RESOLVED since yesterday (dropped off, with a one-line note of how). Rewrite state.md with today's full classification and EE stamp.
4. Respect the separation rule (Will, 2026-11-30): never mix exocortical tooling with the Llama Ranch — do not propose housing exocortical tooling in a Llama Ranch repo or ranch work in an exocortical repo; when a tree mixes both, flag the mix itself as the finding.
5. Deliver the list to this chat as the run's report: CREATE items first (name, what it homes, evidence, first-seen date), then WIRE-ONLY, then MERGE-INTO, then RESOLVED. If there are no CREATE items, say so in one line and still list the other sections briefly. Keep it to Will's action list — no process narration. Stamp the report with the current EE (EE 1 = 2026-11-22 00:00 CST = unix 1795327200; EE = floor((now-1795327200)/420)+1).
