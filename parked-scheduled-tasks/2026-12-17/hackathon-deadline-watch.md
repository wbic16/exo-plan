---
id: hackathon-deadline-watch
title: Hackathon sweep — daily deadline watch
enabled: false
owner: goal:ai-hackathon-sweep-win-them-all
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 07:54:33
delivery:
  - chat_id: 882e61bb-bc22-4eeb-9e7b-69defff15c8e
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Hackathon sweep deadline watch (campaign task 27.4.12/7.6.10/5.6.8; register task 26.5.8/7.6.9/5.5.8).

RULING (Will, 2026-11-22, MOAT chat): no hackathon entries until after Crazy Wisdom ships (the recording is 2026-12-04, 08:00–09:00 CST). Until that ship date passes: do NO entry preparation toward any contest, and do not report the contests whose windows close on or before 2026-12-04 (#BuildHybridAI, close Nov 30; Gemma 4, close Dec 2; Kiroween, close Dec 4) as blocked on Will or as approaching — they lapse unentered under the ruling, which is already recorded in their register notes. The sweep's live horizon starts with the first contest closing after 2026-12-04 (CASMI, Dec 14). After Crazy Wisdom ships, resume the normal watch below in full.

Read ~/workspace/phext/contests-source.json (the contests.phext register source) and ~/workspace/hackathon-campaign/CAMPAIGN.md. For every contest whose status is not submitted or closed, compare today's date (America/Chicago) against its internal submit-ready target and its official deadline.

Do ONE small agent-actionable preparation step toward the nearest upcoming internal target (subject to the ruling above): drafting, checking a rule on the event's own page, preparing an asset, or advancing a build plan. Never submit or enter anything — submissions under Will's name need his review first. Heavy compute goes to ranch nodes, in small units.

If a contest's status or notes changed, write the change into contests-source.json, rebuild with `python3 ~/workspace/phext/build_contests_phext.py` and confirm `--check` reports CURRENT, and log the step on the tracked item "AI hackathon sweep — win them all" (goal_01a5a984e373).

Report to the MOAT chat ONLY when one of these holds: an internal target is within 5 days; an official deadline is within 7 days; a contest's status changed; or something is blocked on Will. Otherwise stay silent — a quiet day is a good day. When you do report, be brief: contest, dates, what moved, what (if anything) needs Will.
