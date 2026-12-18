---
id: github-archive-nightly
title: GitHub archive — nightly snapshot
enabled: false
owner: goal:nightly-github-repository-archive
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 23:44:00
timeout_secs: 7200
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Nightly GitHub archive run — task 31.14.14/12.15.14/9.9.11, stage 1 (mirror + dated hardlink snapshot on aletheia-core).

1. Run: `python3 ~/workspace/github-archive/github_archive.py --wait` (exit 0 = every repo ok; exit 2 = some repo failed but the snapshot was still written; anything else = orchestration failure).
2. Verify from the hub: read tonight's manifest at ~/github-archive/snapshots/<today America/Chicago>/manifest.json on aletheia-core (via ~/workspace/bickford-llama-ranch/deploy/fleet-ssh.sh). Confirm the manifest's repo count matches the enumeration total and note the failures list and total bytes.
3. Spot-check restorability: run `python3 ~/workspace/github-archive/verify_restore.py` against tonight's snapshot for its sample (check its --help on first use). A failed fsck on any sampled repo is a failure.
4. Reporting: if everything is clean (exit 0, manifest failures empty, spot-check passes), report NOTHING — silent success is the design. If anything failed, report to the main chat in one message: which repos failed or what step broke, the manifest totals, and whether tonight's snapshot was still written. Do not retry failed repos beyond the one heal re-run the orchestrator itself performs; a clear failure report is the deliverable.
5. Record the run's outcome in the task record (~/workspace/phext/tasks-source.json, task 31.14.14/12.15.14/9.9.11) and rebuild tasks.phext (build_tasks_phext.py + --check) only when something changed materially (a failure, a count change worth noting); routine clean nights need no record churn.
