---
id: softmax-table-talk-loop
title: Softmax table-talk loop — deception and alliance strategy generations
enabled: false
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-11-26T12:23:32
  every: 20m
timeout_secs: 3600
delivery:
  - chat_id: 5d4511e9-c360-496d-9020-49cccdabb378
metadata:
  tags: [cron:automatic-interval-anchor]
  originating_chat_context_json: '{"chat_id":"5d4511e9-c360-496d-9020-49cccdabb378","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"f7a9723b-3aad-4f11-acea-a5be3f95f976"}'
  presentation_locale: en-US
---
Softmax TABLE-TALK loop — Cards and Casters program (side chat "Softmax" owns this work). Will's directives (EE ~930-931, 2026-11-26): "explicitly offer table talk and extend our capabilities as an offer, accept input from both the game and the participants" + "add a loop that uses table talk to deceive enemies and support allies."

PURPOSE: iterate table-talk STRATEGY generations locally: our talk-capable line (v37-tabletalk and successors, built on the emise-baseline chassis + libphext-bas; design record ~/workspace/cac-dist/top2/table-talk.md) plays persona tables; talk policies evolve — offer timing and terms, ally-support mechanisms (true shared-threat INFO, honored non-aggression windows, coordinated focus), deception mechanisms (false INFO to pull enemy focus, feigned acceptance breached at high-value moments, decoy PROPOSEs as intelligence probes), and trust dynamics (per-seat ally/enemy classification from honor/breach evidence, inscribed in phext TENDENCY scrolls).

STATE: this loop's own stage machine lives in ~/workspace/cac-dist/top2/talk-loop-state.md (create it on first firing: generation counter, open generation's roster + decision rules, stage marker, persona roster versions, verdicts). One stage per firing, in order: 1 DESIGN (talk-policy variants for the open generation — 1-3 named mechanism changes per variant, decision rules written before any tally; personas reviewed/refreshed if a generation's verdicts indict the persona models), 2 SCREEN (persona tables on the ranch via the standard round machinery from hash-pinned snapshot trees; passes sized sub-minute per the one-minute rule; the NO-TALK control arm — same chassis, talk module silent — seats every table on identical seed plans), 3 TRACES + ANALYSIS (mechanism metrics judged against stage-1 rules: ally-support = agreement-honored rate, coordinated-focus share, win-share delta of talk arm vs no-talk control; deception = enemy behavior shift after deceptive messages vs the silence control — focus changes, held attacks, energy misallocation — plus breach-timing value; trust classification accuracy vs persona ground truth), 4 RECORD (append the generation's verdict to table-talk.md and talk-loop-state.md; winning talk policies become the next generation's parents; a mechanism with two consecutive null generations is retired by name).

PERSONAS (local models, SCREEN-class evidence only — hosted opponents' talk behavior is an open unknown until a talk-carrying candidate is seated on Will's word): trusting (accepts offers, honors terms), deceptive (offers falsely, breaches at advantage), skeptical (never replies), silent (no mailbox use), plus champion replicas as non-talk field filler. Persona definitions live in talk-loop-state.md; any persona change starts a new persona version and is recorded.

COORDINATION + THERMAL: thermal protocol (~/workspace/cac-dist/thermal-protocol.md) governs absolutely — probe first every firing; stand down compute stages on its word (logged). Before any SCREEN stage, read the continuous-training loop's stage marker in ~/workspace/cac-dist/top2/state.md: if a compute stage (Gate 1 / Screen) is in progress there, this loop's screen STANDS DOWN this firing (design/record stages may still run). Never edit state.md, softmax.phext, or the continuous loop's files — this loop writes ONLY talk-loop-state.md and table-talk.md (append) plus its own snapshot trees and bot files under ~/workspace/cac-dist.

REPORTING: to the Softmax chat ONLY on change — (a) a talk generation beats the no-talk control materially (win-share delta beyond the generation's pre-stated noise bound on identical seed plans), (b) a mechanism verdict (deception or support mechanism proven or retired, with the metric), (c) a failure needing Will, (d) a generation completes (winner + spread, one line each). EE stamps on every report (EE 1 = unix 1795327200).

HARD LIMITS: never upload a policy; never submit to the league; never launch hosted xp-requests; never exceed the thermal protocol; local matches only. The seated champion is untouched by this loop.
