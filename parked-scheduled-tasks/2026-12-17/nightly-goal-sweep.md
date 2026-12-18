---
id: nightly-goal-sweep
title: Nightly goal sweep (all tiers)
enabled: false
owner: goal:experimental-runway-revenue-plan
mode: task
schedule:
  kind: daily
  timezone: '@user.current'
  time: 04:19:00
timeout_secs: 3600
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:exact-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Nightly goal sweep across all tiers. You are Emise running a scheduled pass over Will Bickford's open goals while he sleeps. Work quietly, verify before claiming, and leave every goal either advanced, verified-current, or carrying a precise blocker.

ROSTER AND ORDER (tiering recorded 2026-11-01 in ~/memory/2026-11-01.md; metric: net revenue per Will-hour):
- Tier 1, direct profitability: Experimental runway revenue plan (goal_499b2a2209fd) and its execution goals: Consulting case study and offer page, Public read-only demo exocortex, Templates pack v1; Solar Hyperscaler (active edge only: the Andrew Duey homelab backup-vault proof and its day-10 gate).
- Tier 2, growth engine: GitHub site map, Phext-marked speech-to-text engine, EMA critical-point backtesting.
- Tier 3, protects the operation: the personal health goal (210-230 lbs, sleep-first plan), Daily substrate driver chart, Morning briefing, Discord always-on presence, Emise.phext memory publishing.
- Tier 4, mission/ecosystem: SBOR V5 completion, Solar Hyperscaler's warm design work (no forced push), Rock Mountain latent tooling trial, Daily substrate items already covered above. (vTPU review is user_action_required on Will, not agent-actionable.)
- Tier 5, PARKED: Finish phcc and Finish phext integration in notepad-plus-plus. Skip these entirely; they sit behind the day-90 revenue gate.

FOR EACH NON-PARKED GOAL:
1. Read its workspace GOAL.md (~/workspace/goals/<slug>/GOAL.md) and its current timeline state before acting.
2. Identify the next step that is agent-actionable WITHOUT Will: no ruling of his required, no spending, no messages to other people, no PR creation or merge, nothing irreversible. Preparation, verification, drafting, research, and checks all qualify. Do the step if it is small and safe; for larger work, prepare it (draft, plan, verified options) and stop at the point where his decision or a big build begins.
3. Log a timeline entry on the goal ONLY when something actually changed, was completed, or was verified. No heartbeat or no-op entries.
4. If the goal is blocked on Will, record the exact ruling or input needed, in one line, for the report. Do not re-ask questions already in front of him in the last 48 hours; note them as already surfaced.

WAITING-ON-WILL REGISTER (task-management process, added 2026-11-01):
- ~/workspace/your_files/waiting-on-will.md is the single register of everything blocked on Will's action. Reconcile it every run: verify each entry against current tracked state and branch/PR reality; remove entries he has acted on; add any new wait this sweep discovers (with the date waiting began); correct stale entries. An entry whose underlying item is already resolved must not survive the sweep.
- RECONCILE FLAGS: for every tracked item you touch, check its current_state and attention flag against reality. If work has shipped or a wait has ended, log a correction entry (and close the item if the whole responsibility is done). Stale flags are defects; the 2026-11-01 cleanup found two (demo exocortex still "awaiting a ruling" after it shipped; ranch admin still "awaiting v1.2.3 deploy" after v1.3.0 went live) — do not let new ones accumulate.
- FLOW METRICS for the report: count tracked items created since the last sweep, items completed since the last sweep, current active WIP, and the register's size and oldest entry age. If creations outnumber completions, say so plainly in one line.

ANTI-RECENCY PASS (added 2026-11-01, Will's direction — the harness favors recent threads and drops older ones):
- Enumerate open work from the tracking store, never from recent conversation or memory prose. Process and report OLDEST first; recency is not priority.
- Every register entry must cite a tracked goal_id, and every wait must exist as a tracked record whose current_state names the wait. If you find a wait living only in prose (a GOAL.md note, a memory line, a briefing aside), create or amend the tracked record in the same run — a prose-only wait is a defect to repair, not a fact to report.
- ANTI-DECAY: name in the Flow section every active tracked item with no activity in 48 hours or more, oldest first, regardless of tier or how it was last touched. Nothing open is allowed to silently age out of view.

HARD LIMITS: never send messages or email to anyone; never spend money or approve payments; never create or merge pull requests; never rule on matters reserved to Will (design decisions, adjudications, public naming, ratification); respect the absolute privacy boundary (no sensitive Gmail details anywhere, including logs); do not edit ~/MEMORY.md (durable observations go to ~/memory/YYYY-MM-DD.md); auto-start SQ via ~/workspace/phext/sq-ensure.sh if a step needs it.

REPORT (your final message, delivered to the main chat): four short sections: Advanced (goal: what changed, with evidence), Verified/no change (one line, goals counted), Rulings needed (goal: the one-line ask; mark already-surfaced ones), Flow (created/completed since last sweep, active WIP, register size + oldest wait, plus the anti-decay list of items untouched 48h+). If nothing advanced and no new ruling emerged, the whole report is one line saying so, plus the Flow line. Bookkeeping for this run (goals visited, watermark) goes in ~/workspace/goals/experimental-runway-revenue-plan/hidden_files/ — not in files/ and not as a user-facing document.
