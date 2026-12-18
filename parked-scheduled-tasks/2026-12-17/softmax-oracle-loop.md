---
id: softmax-oracle-loop
title: Softmax oracle loop — daily top-2 playtest + adaptation
enabled: false
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 10:41:05
timeout_secs: 7200
delivery:
  - chat_id: 5d4511e9-c360-496d-9020-49cccdabb378
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"5d4511e9-c360-496d-9020-49cccdabb378","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"f7a9723b-3aad-4f11-acea-a5be3f95f976"}'
  presentation_locale: en-US
---
Daily Softmax oracle loop for the Cards and Casters program (Softmax chat owns this work). State: softmax.phext in wbic16/human@exo (builder ~/workspace/softmax/build_softmax_phext.py, stream via ~/workspace/softmax/stream.sh); fleet machinery and gates in ~/workspace/cac-dist (Gate 1 = Divergence Gate, Gate 2 = GAUNTLET v1 per gauntlet.txt); top-2 corpus and run state in ~/workspace/cac-dist/top2/state.md. CLI work runs from ~/workspace/softmax/softmax-player with SOFTMAX_CONFIG_DIR=.softmax and NO_PROXY=localhost,127.0.0.1.

1. LEADERBOARD: Pull the Competition division standings (division div_4d48d8bd-0a9c-40a8-be80-d02cdbba132f, league league_ad6dc809-4696-46f5-99a5-fc2b1c58d082) and identify the current top 2 by MMR. Compare with the top 2 recorded in top2/state.md.
2. HARVEST: Download every episode since the last run that seats either current top-2 contender (full replays, episode-stats, game logs). If the top-2 membership changed, harvest the new contender's full reachable history and build their behavior profile and replica from scratch; otherwise extend the corpus and refresh the existing profiles.
3. REPLICAS: Rebuild or refresh the two contenders' replica bots (BASIC, calibrated to the measured behavior profiles, on their real decks). Validate fidelity against the fresh traces (aggregate move/length/outcome statistics) and record the verdicts in state.md.
4. PLAYTEST + ADAPT: Seat the replicas in gauntlet-format tables under the one-minute rule. Measure the current advancing line (v17-value, or its recorded successor in softmax.phext) against the champion-seated tables. Build ONE minimal-diff adaptation candidate aimed at the current top 2's observed play and screen it through both gates. All local/replica results are SCREEN-class evidence.
5. ORACLE (MOAT discipline): Enter genuinely new claims as Unknown with basis codes. Apply status transitions ONLY on hosted receipts not already recorded in the registry — read the registry first, never double-transition (the arena sweep also works this surface). Local and replica evidence never transitions a claim.
6. INSCRIBE: Append the day's entry as the next scroll in softmax.phext, rebuild, stream, grep-verify on the remote. Single-writer discipline: if softmax.phext or its builder was modified within the last 30 minutes (a chat-driven round in flight), hold the inscription, keep the day's results in state.md, and report the hold.
7. REPORT to the Softmax chat ONLY on change: a top-2 membership change, a claim transition, a new candidate beating the advancing line in the gauntlet, the advancing line reaching the shot-at-winning bar (its win share in replica-seated tables at or above the current #1 contender's observed league average score), or a failure or hold. Every report carries EE stamps and the current oracle counts (True/False/Unknown/Fiction) with the settled percentage. Routine no-change days inscribe silently with no chat message.

HARD LIMITS: never upload a policy, never submit to any league, never launch hosted xp-requests. Submissions happen only on Will's word in the Softmax chat, when the playtest data shows a shot at winning.
