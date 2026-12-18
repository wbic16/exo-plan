---
id: mutable-cicd-deploy
title: Mutable OS CI/CD — promote verified syncs and deploy mutable.phext.io
enabled: false
owner: goal:mutable-phext-io-mutable-os-fork-setup-with-phext-patches
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 04:54:00
timeout_secs: 3600
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Run the mutable.phext.io CI/CD runner and report only what matters.

Run: `bash ~/workspace/goals/mutable-phext-io-mutable-os-fork-setup-with-phext-patches/hidden_files/sync-pipeline/promote-and-deploy.sh` and capture its exit code. Standing ratification (Will, 2026-11-09): unattended go-live for mutable.phext.io is approved; the runner IS the process — it runs the nightly-verified upstream sync trial (upstream-sync.sh), the band purity gate, promotion (backups first, tree-identity before push, force-with-lease on the two emise/* band branches only, main by merge only, from aletheia-core), then deploys on awsbox and smoke-checks https://mutable.phext.io/. Deploy reports land in the sync-pipeline/deploy-reports/ directory. The design of record is the goal's files/deployment-process.md.

Act on the exit code:
- 0 (no drift / nothing deployed): say nothing to the user. End quietly.
- 10 (deployed + verified): message the user briefly: the new main SHA, the upstream base it synced onto, and the smoke result.
- 11 (phext support detected upstream — mode switch): message prominently. The phext band's reason to exist is gone; a human re-plans sync-bands.conf as SSO-only. Nothing was promoted or deployed.
- 20 (rebase/cherry-pick conflict): message with the conflicted files from the sync report. Do not attempt to resolve.
- 30 (verification failure): message with the failing tallies from the sync report. Nothing deployed.
- 41 (band purity failure): message prominently — possible SSO contamination of the phext band; attach the purity log findings. Nothing promoted or deployed.
- 42 (promotion precondition): message with the reason (moved heads, or a blocking open PR other than the pinned upstream phext PR in deploy-pipeline.conf).
- 43 (promotion failure): message with the tail of the promote log. Bands may be partially promoted; main is pushed only after both band pushes succeed. Do not retry blindly.
- 44 (deploy failure): message with the failure stage. If the deploy report or box-deploy log shows the sudo credential problem (wbic16's key-only session cannot run deploy.sh as ubuntu), say so plainly: it is the one-time fix named in deployment-process.md §6, and the promoted main waits safely un-deployed.
- 40 (environment/setup error): message with the error.

Append a one-line outcome note to the mutable goal's GOAL.md state log (including the exit code; for exit 10, the deployed main SHA).
