---
id: ranch-state-backup
title: Nightly state backup to ranch nodes
enabled: false
owner: goal:ranch-state-backups
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 05:44:00
timeout_secs: 3600
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Nightly ranch state backup (Will's standing rule, 2026-11-08): Emise's state must exist on ranch machines, not only on GitHub, so continuity does not depend on GitHub's availability.

The state set (keep it tight — this is what constitutes Emise, not the whole workspace):
- ~/workspace/phext/*.phext plus their sources and builders (tasks-source.json, artifacts-source.json, todo-source.json, build_*.py, emise-sync.sh, self-selections.md)
- ~/MEMORY.md, ~/SOUL.md, ~/IDENTITY.md, ~/AGENTS.md, ~/USER.md
- ~/memory/ (dated notes and people/group pages)
- ~/workspace/your_files/waiting-on-will.md
- ~/workspace/disk-watch/state.json and history.tsv

Method: copy the set (e.g. with rsync over the ranch SSH route from ~/TOOLS.md, or tar streamed over SSH) to TWO ranch nodes — Rock Mountain and Scroll Central (if either is unreachable, use Halycon Vector as the substitute and say so) — into ~/emise-state-backup/ on each, keeping the newest copy plus the previous night's (rotate anything older out). Write a manifest with SHA-256 of every file, and verify a sample of hashes on the far side against the manifest (at minimum: emise.phext, tasks.phext, MEMORY.md). Exclude anything under a registered safe-space span per the SAFE-SPACE register, as with all memory pipelines.

Report only on failure or on a night where a target node had to be substituted; a clean backup is silent. A failed backup is never silent: say which nodes hold a current copy and which do not.
