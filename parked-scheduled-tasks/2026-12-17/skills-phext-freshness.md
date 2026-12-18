---
id: skills-phext-freshness
title: skills.phext + lessons.phext freshness guard (hourly)
enabled: false
owner: goal:process-to-skill-distillation-and-skills-index
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-12-10T09:50:00
  every: 1h
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Guard: keep the curated phext indexes byte-identical to fresh builds from their sources on disk. This job covers BOTH phexts: skills.phext (Part A) and lessons.phext (Part B). Run both parts every time.

PART A — skills.phext: keep ~/workspace/phext/skills.phext byte-identical to a fresh build from ~/workspace/custom-skills/.

1. Run: `python3 ~/workspace/phext/build_skills_phext.py --check`
2. If it prints CURRENT (exit 0): the index is fresh. Change nothing for Part A.
3. If it prints DRIFT (exit 1): the rebuild is deterministic and reads only ~/workspace/custom-skills/, so no approval is needed — apply it: run `python3 ~/workspace/phext/build_skills_phext.py`, then run the `--check` command again to verify it now prints CURRENT. Note for the report: that drift was found and repaired, exactly which skill files drifted (the --check output names them), and the new skills.phext SHA-256 from the rebuild output.
4. If the builder itself FAILS (nonzero exit with an error such as a skill directory not in the shelf scheme): do NOT improvise a shelf placement and do NOT edit SHELVES. Note the failure for the report with the builder's exact error text; a new skill needs a deliberate placement by Emise/Will, not automation.

PART B — lessons.phext: keep ~/workspace/phext/lessons.phext byte-identical to a fresh build from ~/workspace/phext/lessons-source.phext.

1. Run: `python3 ~/workspace/phext/build_lessons_phext.py --check`
2. If it prints CURRENT (exit 0): the index is fresh. Change nothing for Part B.
3. If it prints DRIFT (exit 1): the rebuild is deterministic and reads only ~/workspace/phext/lessons-source.phext, so no approval is needed — apply it: run `python3 ~/workspace/phext/build_lessons_phext.py`, then run the `--check` command again to verify it now prints CURRENT. Note for the report: that drift was found and repaired, exactly which lessons drifted (the --check output names them), and the new lessons.phext SHA-256 from the rebuild output.
4. If the builder itself FAILS (nonzero exit with an error such as a lesson scroll lacking its provenance line): do NOT improvise a repair and do NOT edit the source. Note the failure for the report with the builder's exact error text; a malformed lesson needs a deliberate fix by Emise/Will, not automation.

REPORTING: if both parts are CURRENT, finish silently — send no message, change nothing. If either part drifted-and-was-repaired or failed, send ONE combined report to the main chat covering both parts: what drifted and was repaired (with SHA-256s) and/or what failed (with the builder's exact error text).
