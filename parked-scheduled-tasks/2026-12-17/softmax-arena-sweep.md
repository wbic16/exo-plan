---
id: softmax-arena-sweep
title: Softmax arena sweep — league standing + claim verdicts
enabled: false
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 18:59:20
delivery:
  - chat_id: 5d4511e9-c360-496d-9020-49cccdabb378
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"5d4511e9-c360-496d-9020-49cccdabb378","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"f7a9723b-3aad-4f11-acea-a5be3f95f976"}'
  presentation_locale: en-US
---
Softmax arena sweep for the Cards and Casters program (side chat "Softmax" owns this work). Working directory: ~/workspace/softmax/softmax-player. Run every coworld command with env: PATH including ~/.local/bin, NO_PROXY=localhost,127.0.0.1, no_proxy=localhost,127.0.0.1, SOFTMAX_CONFIG_DIR=.softmax.

Do, in order:
1. League standing: `uv run coworld submissions --mine --league league_ad6dc809-4696-46f5-99a5-fc2b1c58d082` and `uv run coworld results --league league_ad6dc809-4696-46f5-99a5-fc2b1c58d082` — record the current champion emise-cac-v38's standing/placement state (submission sub_7e3cac7f-2edd-4103-8a9e-967c37882ef9, policy version 55fd6b64-9e9a-4721-92dc-861154c9ab56, membership lpm_4beefe68-1340-4eea-a75d-91aa1ee20eac, seated EE 970 on Will's word "Ship gift2"; the outgoing champion emise-cac-v30, sub_552ad94b-76cc-446f-8acf-7816b8715ceb, was benched by the platform's supersede, as were emise-cac-v16, sub_8d445f15-fe7f-4604-a601-2788c3eebdd6, and emise-cac-v6, sub_77d6ffb1-b36e-451f-8fd4-4d7d40711ede) and any completed rounds since the last sweep. Ratings are player-level OpenSkill updated per round on round-mean scores (scoring audit, EE ~978): judge the champion's early movement on episode win share and round-mean distribution, not MMR wiggle alone.
2. Outstanding tests: for any xp-request ids recorded in ~/workspace/softmax/softmax-player/*-ids.txt whose xp-<key>.json is not yet status completed, poll with `uv run coworld xp-request get <id> --json`, save the file, and when a series completes, tally it (winner = the participant with score 1.0 per episode; report scores and finishing places; never infer a win from a score alone).
3. If any claim in the softmax.phext registry (~/workspace/softmax/build_softmax_phext.py, scroll 1.1.1/1.1.1/1.1.4) gains a receipt strong enough to move under the tracker's standards (two consistent tests, or one overwhelming test, or a dead heat at high n refuting an advance), apply the MVO transition in the builder, add a round scroll narrating it, rebuild (the builder asserts every scroll lands), and stream: scp softmax.phext to wbic16@100.88.154.1:human-sync-check/ via the Tailscale proxy SSH options used in ~/workspace/softmax/README.md's lineage notes, then commit as Emise <emise@mirrorborn.us>, rebase on origin/exo, push HEAD:exo. Verify the new scroll text is present in the remote file with grep before reporting.
4. Report to this chat ONLY if something changed: a verdict transitioned, a series completed, or the champion's league standing moved (v38's early rounds and rating movement count as a change). Include EE stamps (EE 1 = unix 1795327200, 7-minute epochs). If nothing changed, end silently.
Hard limits: never submit anything to the league, never upload a new policy, never launch new xp-requests — those need Will's word in chat. Checking, tallying, inscribing, and streaming are pre-authorized by the program.
