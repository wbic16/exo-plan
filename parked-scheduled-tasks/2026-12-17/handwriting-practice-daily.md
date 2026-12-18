---
id: handwriting-practice-daily
title: Handwriting practice — daily session (Penny font)
enabled: false
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 06:00:54
delivery:
  - chat_id: f3bb9ac8-945c-408d-bae6-64e8b648b878
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
FIRST-RUN GUARD: Session 1 ran on 2026-11-22 as Will's review specimen (v3 — the font then named Emise). Regular daily sessions begin 2026-11-23. If this job fires on 2026-11-22, stand down: do not practice, do not cut or install anything, and report nothing (the day is already reported).

Otherwise, run today's handwriting-practice session for the Penny font (the practice programme's font, formerly Emise), per the skill at ~/workspace/custom-skills/handwriting-practice/SKILL.md and the model spec at ~/workspace/emise-font/practice/MODEL.md (read both first). The aging law (task 26.8.15/10.9.12/8.8.10, under parent 28.6.8/8.6.11/5.5.9) is part of every run:

1. Determine the current program step p from the date (p is the aging-table index, stored as `program_wavelet` in hand-state): program step 1 = 2026-11-22 through 2026-11-28; each later seven-day span increments it; cap at 20 (maturity). The EE wavelet — the number reported as "the wavelet" — is p + 3 (Will's ruling, 2026-11-28: W_EE = 3 + ceil(EE/1440), so step 1 = EE Wavelet 4 and step 2 = EE Wavelet 5). Always label both numbers (program step p / EE Wavelet p+3) and never compare one against the other. Load the persisted hand (~/workspace/emise-font/practice/hand-state.json) — never reset it. practice.py is wired to load/save the expanded hand-state (calibrations, damping, fine gain, cumulative rounds, wavelet, perception resolution, anticipation weight, per-glyph experience, probe baselines); verify the saved state after the run carries today's program step in its `program_wavelet` field.
2. Seed = today's date as YYYYMMDD. Run the session (16 rounds, teacher = the current Penny font in ~/workspace/emise-font/out/ — the highest version present; the directory name is unchanged from the font's Emise era), with the session number incremented from the logs in practice/sessions/. The runner applies the audited aging table (practice/aging.py): perception resolution R(w) — R(1)=1.000000, R(20)=0.909342 — to planning/feedback, scores against the true outlines, and logs the feedback/anticipation control mix under control_mix_by_wavelet (anticipation weight A(R)=clamp(0.10+4.5(1-R), 0.10, 0.55)).
3. If the program wavelet advanced since the saved hand, the runner's paired frozen standing probes (same hand, same bank, previous vs new R/A, before any practice) measure the transfer mismatch: report the signed transfer_mismatch_error_bump from the session log — never silently re-zero or omit it.
4. Run the O/0 reader probe; check the error table for glyphs that got worse (indictments carry forward — e and ampersand were session 1's).
5. Cut a new version ONLY if the version-cut rule in the skill is met (stable deviation field or a probe failure with a measured correction). Run the QC gate; state the verdict plainly. On PASS: draft the version's blog post in ~/workspace/emise-font/blog/ and auto-install per the skill's install section, verifying served bytes by SHA-256 per surface; report any surface that fails verification. NOTE on v3: v3 (cut in the font's Emise era) was approved by Will and rolled out on 2026-11-22 — it is not held, and no version is held: the auto-install rule above applies to every version cut, per the skill. The font was renamed Penny on 2026-11-29 (current version Penny V1); versions cut from now on carry the Penny name.
6. Doodle block (Will's amendment, 2026-11-25): after the session, run ~/workspace/emise-font/practice/doodle.py — the persisted hand draws one free page through the same lossy channels with no teacher, no target, and NO error scoring; subjects come from the day's seeded randomness (dolphins, starships, or whatever else surfaces). It files the next sequential page + note under ~/workspace/emise-font/practice/doodles/ (doodle-NNN.png / doodle-NNN.md). Doodles are kept, never judged, never cleaned up, and never feed a version cut; doodle.py never saves the hand-state back.
7. Append a result line to parent task 28.6.8/8.6.11/5.5.9 (and, when a rollover or maturity-relevant event occurs, to amendment 26.8.15/10.9.12/8.8.10) in ~/workspace/phext/tasks-source.json, rebuild tasks.phext, --check CURRENT.
8. Report to the Scroll Town chat: the learning-curve headline (first vs final mean error), the program step and the EE wavelet (both, labeled) with its R and scheduled/measured anticipation share, any rollover mismatch bump, any version cut + QC verdict, any install + verification, anything that got worse, and the doodle page's path — one short report, evidence over adjectives.
