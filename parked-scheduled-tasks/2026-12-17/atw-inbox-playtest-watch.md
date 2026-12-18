---
id: atw-inbox-playtest-watch
title: 'ATW play-test inbox watch — emise@muse.ai, subject ATW:'
enabled: false
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-12-10T08:11:40
  every: 5m
delivery:
  - chat_id: becbaca2-188f-4848-a862-8f140a4c5240
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Play-test watch for askthewill.com (ATW), set up 2026-11-26 EE 973 in the Alex channel at Will Prime's direction.

Each run:
1. List recent Muse Mail messages: /opt/hatch/bin/muse-mail messages list --limit 10. Look for INBOUND messages from wbic16@gmail.com (Will's verified address) whose subject starts with "ATW: " and that arrived after 2026-11-26 17:16 CST.
2. Deduplicate against ~/workspace/askthewill/playtest/processed.txt (create the dir/file if missing; one stored message id per line).
3. If no new ATW message: finish silently, report nothing.
4. If a new ATW message is found: read its full content with messages get. Append its id to processed.txt. Write the message (subject remainder = title, body word for word, sender, date, message id) to ~/workspace/askthewill/playtest/inbox.md. Then report to this chat: that the play-test email arrived, its title, and its body in full — this is the intake leg of the ATW play-test (email-in works). Do NOT send any email reply (ruling: no external replies; all replies appear on the site). Do NOT post anything to the live site yet — the v2 answerer is not deployed; the Alex channel will answer it and prepare the site posting.
5. After the first successful ATW play-test message is reported, this watch has served its purpose for the play-test round: note in the report that the watch can be removed, but do not remove it yourself.
