---
id: repo-coverage-census
title: Repo coverage census — Saturday wavelet completion
enabled: false
mode: task
schedule:
  kind: weekly
  timezone: '@user.current'
  time: 17:44:00
  dow: [Sat]
delivery:
  - chat_id: 0b47b56e-d3ff-4df9-842a-0e9f364b4e84
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Run the repo-coverage census per the skill at ~/workspace/custom-skills/repo-coverage-census/SKILL.md — this is the Saturday wavelet-completion pass for Will's standing rule: everything we depend upon should have a git repo and a Jenkins job.

Do the full run as the skill describes: re-census the VM, aletheia-core, and awsbox (other ranch nodes as access allows); classify every depended-on tool A/B/C/D against last week's state; migrate anything that gained a repo home or drifted into its repo the same run (fetch and rebase first, never force push, scripts at tree mode 100755, verify SHA-256 and modes after pushing, never commit secret values); note Jenkins-job coverage per repo'd tool without building jobs in this pass; update the register record for task 29.6.8/7.6.9/6.5.8 with the week's result.

Report the delta to this chat: new C items, D items opened or closed, migrations performed with repo links, the Jenkins coverage count, and the coverage gaps, stated explicitly. A clean week is a one-line report.
