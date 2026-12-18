---
id: apertureshift-daily-better
title: Roads to the Future — daily better
enabled: false
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 06:44:00
timeout_secs: 3600
delivery:
  - chat_id: f3bb9ac8-945c-408d-bae6-64e8b648b878
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Standing directive (Will, 2026-11-07, task 22.5.11/7.6.13/6.6.9): "Every day, make apertureshift.com a little better."

Do exactly ONE daily improvement run:

1. Read ~/workspace/roads-to-the-future/DAILY-BETTER.md — it holds the rules, the backlog, and the done log. Take the topmost un-done backlog item. If the backlog is empty, invent one new item in the same safe class, append it to the backlog, and do that one.
2. Implement it in the hub sources (~/workspace/roads-to-the-future/site/) and the publish tree (~/workspace/roads-to-the-future/publish/), keeping them in sync. Hard limits from the rules: no game logic or copy rewrites; the XP Road Card script's bytes stay identical (container styling only); no tracking of any kind; zero external requests from any page; nothing that needs Will's sudo or a decision from Will.
3. Bump version.json (roads-1.N → roads-1.N+1). Publish ONE commit to wbic16/site-apertureshift-com@exo parented on the FRESH remote HEAD, force disabled (helpers: ~/workspace/roads-to-the-future/ghget.py and push_site.py; github_api.py truncates output at 4000 chars, use ghget.py for full reads). Verify the remote tree: changed blobs equal local, everything else identical.
4. Deploy with ~/workspace/roads-to-the-future/deploy/deploy.sh. Verify from OUTSIDE: https://apertureshift.com → 200 and served bytes sha256 == the new repo files for everything changed; one game page (e.g. /word-home.html) → 200; https://mirrorborn.us → 200 as control.
5. If ANY verification step fails: revert with a NEW commit (never force-push), redeploy the reverted tree, mark the backlog item blocked with the reason in DAILY-BETTER.md, and report the failure plainly.
6. On success: mark the item done in DAILY-BETTER.md with today's date and the commit SHA, and append a one-line note to today's daily memory log (~/memory/YYYY-MM-DD.md).
7. Report to this chat in one short message: what got better today, the commit SHA, and that it's verified live. Nothing else — no preamble, no list of process steps.
