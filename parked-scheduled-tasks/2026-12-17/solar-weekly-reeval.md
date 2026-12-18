---
id: solar-weekly-reeval
title: Solar Hyperscaler — weekly price-competitiveness re-evaluation
enabled: false
owner: goal:solar-hyperscaler
mode: task
schedule:
  kind: weekly
  timezone: '@user.current'
  time: 10:44:00
  dow: [Mon]
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Weekly re-evaluation of the Solar Hyperscaler's price-competitiveness with AWS. Will's posture (2026-11-15): back burner — this pass keeps the verdict current, nothing more.

1. Read the current BOM state (per the solar-pod-price-watch skill's state file — the Monday 09:44 price watch runs just before this, so its prices are fresh) and the standing evaluation at ~/workspace/goals/solar-hyperscaler/files/remaining-work-to-price-competitive-2026-11-15.md.
2. Recompute: Tier A operating cost per logical TB-month vs the $23 S3 list rate and its margin; Tier B's distance to its flip point (8 TB NVMe at ≈$830, from $1,749.99 at last check); any movement in the other flip conditions (DDR5 normalization, recertified-HDD channel, panel pricing).
3. Append a dated one-paragraph re-evaluation note to ~/workspace/goals/solar-hyperscaler/hidden_files/weekly-reeval-log.md.
4. Report to Will ONLY on a material change: Tier B flips competitive, Tier A's margin moves more than ~10%, or a named flip threshold is crossed. Otherwise stay silent — back burner means quiet.
5. Express any effort figures in Will's active hours at his measured throughput (Wavelets 1–2 baseline ≈3,200 net lines/active hour; ~41–43 active hours/week), never in industry person-months or 100-lines/day units.
