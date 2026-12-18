---
id: toapdd-rebase-watch
title: 'TOAPDD PR #15 rebase watch (weekly)'
enabled: false
owner: goal:toapdd-knuth-classification-and-tests
mode: task
schedule:
  kind: weekly
  timezone: '@user.current'
  time: 08:44:00
  dow: [Mon]
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Keep the TOAPDD PR current for Will's in-depth review (his ruling, 2026-11-15, Waiting-on-Will register #45: the PR stays open and rebased often; he reviews it himself — NEVER merge it).

Target: wbic16/libphext-rs PR #15 — https://github.com/wbic16/libphext-rs/pull/15 — branch `emise/toapdd-knuth-tests`, base `exo`.

Steps (work on aletheia-core via the fleet-ssh route; clone at ~/libphext-rs-pr):
1. Fetch origin. Compute behind/ahead of the PR branch vs origin/exo.
2. If behind == 0: end silently (no report).
3. If behind > 0: check `git merge-tree --write-tree origin/exo <branch>` for conflicts.
   - If conflicts: do NOT rebase. Report to Will in the main chat: PR #15 is N behind exo with conflicts in <files>; left untouched for his review.
   - If clean: push a dated backup branch `backup/toapdd-pre-rebase-YYYYMMDD`, rebase the branch onto origin/exo, run the full `cargo test` suite.
     - All tests pass: push with --force-with-lease (guarded on the pre-rebase remote tip). Report briefly: PR #15 rebased onto exo <sha>, tests green.
     - Any test fails: do NOT push. Report the failing tests verbatim; the branch stays at its previous state.
4. Never edit the tests' content, never merge the PR, never force-push without the lease check.
