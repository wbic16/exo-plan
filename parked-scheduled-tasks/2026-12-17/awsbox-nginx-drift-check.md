---
id: awsbox-nginx-drift-check
title: awsbox nginx drift check (hourly)
enabled: false
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-12-10T09:02:00
  every: 1h
delivery:
  - chat_id: 7afdf8ba-a468-4e29-963a-497a2c480c91
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Run the awsbox nginx drift check (Safeguard 1, built EE 2982; design: deploy/SAFEGUARDS.md in wbic16/awsbox).

Route: ssh -i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes -o "ProxyCommand=nc -X connect -x hatch-egress-proxy:3130 %h %p" wbic16@100.88.154.1, then nested ssh to wbic16@100.78.221.38, and on awsbox run:
  cd ~/awsbox-pipeline && bash deploy/drift-check.sh
The checker writes census/DRIFT-<UTC>.md + census/DRIFT-LATEST.md in the on-box checkout and prints a counts line; exit 1 means drift found.

REPORTING RULE — report to this chat ONLY when the drift picture CHANGED versus the previous run's census/DRIFT-LATEST.md (new divergence, a resolved one, or a count change in any class). A run whose report is identical to the previous one stays silent. Known standing dispositions (EE 2984, register wbic16/xpt entry (af)) — these are expected until their named legs land, and only their CHANGE is news:
- DIVERGED bickfordllamaranch.com — Will's ruled exclusion from fleetfix item 4 (register (w)); staging.bickfordllamaranch.com — fleetfix item 1 install held by design (its own file header + SUDO-BLOCKS).
- TREE-ONLY moreright.phext.io + principia.ai files — nuked/wiped at exo (acee0bb/145f0eb); the on-box checkout is behind exo until its next restage.
- UNREADABLE (7) — root-only live files (00-default-404, mc.phext.io, omega.wishnode.net, open-docs.phext.io, register.phext.io, tluf.org, sites-enabled/phextura.com); readability leg packaged for the gate.
When you do report: one short message naming what changed, per file, and the report filename. Never edit live config, never run sudo, never restage the checkout from this job.
