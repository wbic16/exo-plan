---
id: fleet-rolling-reboot
title: Fleet rolling reboot — session-stack guard
enabled: false
owner: goal:stuck-fleet-nodes-daily-list-and-slow-node-reboots
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 03:17:20
delivery:
  - chat_id: 7afdf8ba-a468-4e29-963a-497a2c480c91
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
STANDING RULE (Will, Nova Fox chat, 2026-12-07 23:41 CST, verbatim): "reboot nodes on a rolling schedule, never let sessions stack like that." Born from the logos-prime/west-lincoln repair (EE 3284–3289): a Dec 3 daemon-reexec left PID 1 deaf on both nodes; SSH session setups stacked 25 s activation timeouts for four days, worsening to 94.9 s / 54.5 s, before anyone measured it. This pass exists so that class of rot is measured nightly and cleared by rotation, never discovered by accident.

AMENDMENTS (Will, Nova Fox chat, 2026-12-08 07:46 CST, verbatim): "be careful scheduling work, reboot slow nodes if a login ever works, bring me the list of stuck nodes daily." In force below: a slow node is rebooted in-pass whenever a login works at all (step 2/5); the stuck-node list is reported to the Nova Fox chat EVERY pass (step 7); stuck nodes stay out of the work-placement pool until a later pass measures them clear (step 8).

AMENDMENT (Will, Nova Fox chat, 2026-12-12 09:32–09:34 CST): "assume that we're simply overloading these boxes" — the working model for stacking is now OVERLOAD: the pass measures load alongside setup time (step 1), checks stacking against load rather than boot age alone, and restores rebooted nodes in STAGES so a node never drowns in its own boot storm (step 5). Will confirmed both changes in chat ("Add load measurement + staggered restores to the fleet pass").

Run ONE pass, dispatching the node work to a subagent (do not execute node work inline):

1. MEASURE every reachable ranch node (the fleet roster of record — 26 nodes; reach them via the fleet route in TOOLS.md: fleet-ssh.sh, Tailscale IPs, this VM's Ed25519 key): time a fresh SSH session setup (a bare `hostname` round trip), read boot time (`uptime -s` or /proc/stat btime), AND read load — the 1/5/15-minute load averages and core count (`nproc` or /proc/cpuinfo) — recorded as load-per-core (1-min load ÷ cores). Record all three per node with the current EE (EE = floor((unix − 1795327200)/420)+1). A node whose session is too slow for a second read still gets its load read attempted through the inventory session (step 5) before any reboot.
2. JUMP THE QUEUE: any node whose fresh session setup exceeds 10 seconds is rebooted in this pass, ahead of rotation — whenever a login works at all, however slow: open the session, inventory through it (step 5), and reboot. Defer a slow node ONLY when no login can be established at all; a node deferred for that reason is named first in the stuck list and goes first tomorrow.
3. ROTATION: among reachable nodes not rebooted in the last 7 days, reboot the one with the oldest boot time. Cap: at most 2 reboots per pass total (queue-jumpers included; if more than 2 nodes are stacked, reboot the 2 worst and name the rest in the report — they go first tomorrow).
4. SKIP, named in the record, never silent: nodes powered down by design (free-fall), nodes offline (yeet-max at last record), nodes refusing this VM's key (best-willow, delta-wood, great-white at last record), and aletheia-core while a Jenkins build is running (measure it; reboot it only when Jenkins is idle — it is in the rotation like every other node).
5. REBOOT PROTOCOL per node (the EE 3289 repair is the worked example, record at ~/workspace/nova-fox-restructure/node-repair-ee3289/RESULT.md): inventory seats and services BEFORE, through the working login (screens, seat console state — a seat mid-work with unpushed work: push it first through that login, then reboot; defer only when no login works, per step 2); Emise has sudo on ranch nodes; try the orderly path first (systemctl reboot), escalate only on failure; after boot, STAGGER THE RESTORE — never launch the whole stack at once: Stage A, base services only (tailscaled, sshd, loginctl responsive, fresh session setup under 5 s verified); Stage B, one service at a time with its health check passing before the next starts (llama-server health, Jenkins agent, sq where it runs, ollama, boxserver); Stage C, LAST, the Claude seat relaunched at its prompt with its stream loop running (re-feed its brief if its session died mid-item). Record the load-per-core at each stage; if load-per-core exceeds 1.0 during a stage, pause the restore until it settles before starting the next stage, and note the pause in the record. Nothing is left down; anything that does not restore is reported, not absorbed.
6. RECORD the pass in ~/workspace/fleet-rolling-reboot/LOG.md: per node — session-setup seconds, load-per-core (1/5/15-min loads and core count), boot age, action (measured-only / rotated / queue-jumped / skipped + reason), post-boot verification including the per-stage restore loads. EE-stamp every entry.
7. REPORT to the Nova Fox chat EVERY pass: the stuck-node list — every node that measured slow (session setup over 10 s), unreachable, key-refused, or deferred, each with its measured state (including its load-per-core where read) and what was done or why it waits — plus any node found stacked and repaired, any restore failure, and any node deferred with work at risk. If no node is stuck, the report is one line saying so. Routine rotations are named in one line inside the same report; the full measurement table stays in the log.
8. PLACEMENT: the stuck list in the log is the fleet's work-placement blocklist until a later pass measures a node clear — no new work is scheduled onto a listed node while it stands on the list.
