---
id: historian-journal-nightly
title: Historian journal — nightly leap pass
enabled: false
owner: goal:historian-lesson-journal
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 04:07:51
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Nightly pass over the lesson journal for future historians (register: ~/workspace/phext/historian.phext; source ~/workspace/phext/journal-source.json; builder ~/workspace/phext/build_journal_phext.py; task 23.6.9/8.6.11/6.6.9).

1. Read the day just ended: ~/memory/<today>.md, any changes to ~/MEMORY.md, tasks completed today in ~/workspace/phext/tasks-source.json, and the day's register changes in ~/workspace/your_files/waiting-on-will.md.
2. SAFE-SPACE GATE FIRST: read ~/workspace/goals/emise-phext-memory-publishing/hidden_files/SAFE-SPACE.md — exclude any material overlapping a safe-space span. No Gmail-private material.
3. Identify LEAPS: a leap is a ruling, reframing, unification, or method change that rewires earlier work — something a future historian could not reconstruct from the artifacts alone. Routine completions, deliveries, and status changes are NOT leaps. RESTRAINT RULE: when in doubt, it is not a leap — note the candidate in the day's dated note instead of the register.
4. For each clear leap, append an entry to journal-source.json following the established entry anatomy (read the charter scroll at 1.1.1/1.1.1/1.1.1 in historian.phext first): dual-dated (America/Chicago + GPT Day, epoch Day 1 = 2023-10-13), the leap in one plain sentence, why it was obvious from inside Will's experience (from the record only — where the record gives no reasoning, write "not recorded"; NEVER invent a motive), precise cross-references (files, PR URLs, task coordinates, dates), and an explicit time-shift field (epoch/unit/horizon/cadence change, or "none"). Entry coordinate from the title via ~/workspace/custom-skills/singular/scripts/task_coordinate.py.
5. Rebuild (python3 ~/workspace/phext/build_journal_phext.py from ~), verify --check prints CURRENT, then publish historian.phext to wbic16/human@exo via ~/workspace/custom-connectors/custom.github/bin/push_file.py (parent on fresh HEAD, force disabled) and verify the remote bytes by fetch + SHA-256 comparison.
6. Report: if entries were added, one line naming them; if none, stay silent; failures reported plainly in one line. Never edit ~/MEMORY.md.
