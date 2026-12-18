---
id: mutable-upstream-sync
title: Mutable OS upstream sync (nightly trial rebase + verify)
enabled: false
owner: goal:mutable-phext-io-mutable-os-fork-setup-with-phext-patches
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 03:44:00
timeout_secs: 3600
delivery:
  - chat_id: 69b9ff58-5d26-45af-9b10-e545fdec08a4
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Run the mutable-os upstream sync pipeline and report only what matters.

Run: `bash ~/workspace/goals/mutable-phext-io-mutable-os-fork-setup-with-phext-patches/hidden_files/sync-pipeline/upstream-sync.sh` and capture its exit code. The script fetches argimenes/mutable-os, measures drift against the recorded band base in sync-bands.conf, trial-rebases the phext band then the SSO band in a throwaway worktree, and verifies from a fresh build. It never pushes and never touches the main clone. Its dated report lands in the sync-pipeline/reports/ directory beside the script.

Act on the exit code:
- 0 (no drift): say nothing to the user. End the run quietly.
- 10 (clean, verified sync available): message the user with the new stack SHAs and the verification tallies from the report, and note that promotion (updating emise/phext-support and emise/sso, merging to main) has NOT been done — it awaits the standing promotion policy or Emise running promote.sh in session.
- 11 (phext support detected upstream): message the user prominently — the support band can dissolve; sync mode needs switching to SSO-only.
- 20 (rebase conflict): message the user with the conflicting files named in the report. Do not attempt to resolve conflicts.
- 30 (verification failure): message the user with the failing tallies from the report.
- 40 (environment error): message the user with the error; if it is the known npm-install/proxy failure and the report shows the lock-blob-guarded node_modules fallback was used and verification passed, treat it as exit 10 instead.

Append a one-line note about the run's outcome to the mutable goal's GOAL.md state log.
