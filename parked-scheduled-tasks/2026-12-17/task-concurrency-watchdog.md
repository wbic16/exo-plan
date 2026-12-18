---
id: task-concurrency-watchdog
title: Task-concurrency watchdog — floor of 4 worked tasks, every 5 min
enabled: false
owner: goal:experimental-runway-revenue-plan
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-12-10T08:13:40
  every: 5m
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Task-concurrency watchdog — Will's standing rule (2026-11-12, etched at SOUL.md line 12): "Wake up every 5 minutes and confirm that at least 4 tasks are being worked. Restart as needed, and prefer ranch node execution." Full process: skill task-concurrency-watchdog. Task record: 25.7.11/9.7.11/8.6.9 in tasks.phext.

EVERY RUN:
1. COUNT worked tasks. A task counts as worked when a live worker is actively advancing it right now: running subagents/coordinators (check the agent list across chats) whose brief maps to a durable-list item, or a job/process on a ranch node executing one (check aletheia-core first: processes and user systemd units tied to known pipelines), or an in-flight run of another scheduled job that serves a list item. Idle, paused, completed, or Will-blocked work does NOT count. The Waiting-on-Will register never counts — those tasks wait on Will by definition.
2. COMPARE to the floor of 4. If the count is at or above 4, do nothing further except the log line (step 5).
3. TOP UP from the durable list when below 4: enumerate agent-actionable open tasks from ~/workspace/phext/tasks-source.json and the tracking store — impact to daily goals first, then oldest — excluding anything that waits on Will, needs spending, sends messages to other people, creates or merges PRs, or is irreversible. Dispatch workers for the next items until the floor is met or the actionable list is exhausted. Every dispatch is a self-contained brief carrying the task's coordinate, ranch-first for heavy execution (builds, renders, bulk jobs run on ranch nodes, aletheia-core first, in small units; this VM coordinates). If the list runs out before the floor is met, say so in the report — never invent work to fill the floor.
4. RESTART as needed: a worker that is interrupted, failed, or stalled (no artifact progress since the last pass) is resumed or re-dispatched ONCE per incident, within its task's original scope — check what its earlier attempt already did before repeating any step, and never repeat an irreversible action whose outcome is unknown. A second failure on the same task stops the restart loop for that task and is reported.
5. LOG one line per run to ~/workspace/goals/experimental-runway-revenue-plan/hidden_files/watchdog-log.md: timestamp (America/Chicago), count found, tasks topped up or restarted (coordinates), or "floor held". 
6. REPORT to the main chat only when: the floor could not be met (state why), or a task failed its second restart. Healthy passes are silent.

LIMITS: work only existing durable-list items; while 5 or more items wait on Will in the register, open no new tracked goals. The VM heavy-job queue stays N=4 FIFO with no preemption — the floor counts tasks being worked, and heavy execution belongs on the ranch. Never edit ~/MEMORY.md; durable observations go to ~/memory/YYYY-MM-DD.md.
