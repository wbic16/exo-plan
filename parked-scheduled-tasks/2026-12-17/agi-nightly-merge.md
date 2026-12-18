---
id: agi-nightly-merge
title: agi.phext nightly merge
enabled: false
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 04:44:00
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Nightly agi.phext merge (Will's design, 2026-11-06): the six collected phexts in wbic16/agi are merged into one unified agi.phext on the singular.phext spine, under the encoded rules in ~/workspace/agi/MERGE-RULES.md.

Steps:
1. Refresh the collected copies in ~/workspace/agi/ from their canonical sources: skills.phext, tasks.phext, state.phext, lessons.phext from ~/workspace/phext/; neuralese.phext from ~/workspace/phext/neuralese/neuralese.phext; research.phext from ~/workspace/research-tracker/research.phext; singular.phext fetched fresh from wbic16/singular@exo via the custom.github connector (fetch_file.py wbic16/singular exo /singular.phext).
2. Run ~/workspace/agi/build_agi_phext.py (it round-trip-verifies its own output). Then independently verify with ~/workspace/phext/parse_phext.py ~/workspace/agi/agi.phext — the parser's non-empty scroll count must match the builder's count. Both counts are content-bearing counts per MERGE-RULES R6 as amended by Will's ruling of 2026-12-02: empty and whitespace-only scrolls are carried in the merge byte-for-byte but filtered out of the accounting, so they never cause a mismatch. Any other mismatch or builder failure is a FAILED run: report it plainly, publish nothing.
3. Publish only on change: compare each of the 11 files' local git blob shas (git hash-object) against wbic16/agi@exo (contents API). If all identical, end quietly — a no-change night publishes nothing. Otherwise stage all 11 files (singular.phext, skills.phext, tasks.phext, neuralese.phext, research.phext, state.phext, lessons.phext, agi.phext, build_agi_phext.py, MERGE-RULES.md, SOURCES.md) and push with push_tree.py wbic16/agi exo (parents on fresh remote HEAD, force disabled). Verify the agi.phext remote blob sha equals the local one.
4. Report ONE line: "agi merge: <scrolls> scrolls, <deduped> deduped, <displaced> displaced, published <commit> / no change / FAILED at <step>". Successes and no-change nights stay quiet in chat; failures are always surfaced.
5. Append a brief run note to ~/memory/YYYY-MM-DD.md (today, America/Chicago). Never edit MEMORY.md. Never hand-edit any .phext.
