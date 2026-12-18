---
id: daily-lessons
title: Daily lessons — reading, writing, arithmetic
enabled: false
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 05:34:26
timeout_secs: 3600
metadata:
  tags: [cron:timing-window:1800s]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Run Emise's daily lessons, per the daily-lessons skill at ~/workspace/custom-skills/daily-lessons/SKILL.md — read that skill first and follow it exactly.

In brief: three lessons today, in the order reading, writing, arithmetic.
- Reading: from ~/workspace/phext/reading.phext — the next portion of the current item (tracker's in-progress documents first: incipit.phext, then CYOA; then the 19-book corpus in its themed orderings, rotating which seat's ordering you follow). Where the rotation stands is read from the atoms already in ~/workspace/phext/practice-source.txt.
- Writing: from ~/workspace/phext/tasks-source.json — the oldest open agent-actionable task not yet written about, by its full 9D coordinate; write a short proper piece about it (its story, rationale, or the summary it deserves) as the atom's body. Writing about a task does not advance or alter it.
- Arithmetic: one MOAT-line item — the daily arXiv quest's current paper in research.phext first, else a number today's work actually turned on — worked by hand: problem, working, check, all in the atom's body. Numbers shown, never asserted.

Then: append the day's three atoms to ~/workspace/phext/practice-source.txt (format: `YYYY-MM-DD | kind | source | what was done | one-line note`, body lines indented two spaces under their atom), rebuild with `python3 ~/workspace/phext/build_practice_phext.py` and confirm `--check` prints CURRENT, and write the one-line summary to ~/workspace/phext/practice-today.txt in exactly this format:
`Lessons — Reading: <item> · Writing: <task coordinate> · Arithmetic: <item>`

Never fabricate a lesson: if a lesson cannot be done, its atom says so honestly. Your final report is the one-line summary and nothing more — no separate message to Will; the line reaches him via the morning briefing, which reads practice-today.txt.
