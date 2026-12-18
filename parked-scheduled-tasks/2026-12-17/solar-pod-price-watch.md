---
id: solar-pod-price-watch
title: Solar Hyperscaler pod component price watch
enabled: false
owner: goal:solar-hyperscaler
mode: task
schedule:
  kind: weekly
  timezone: '@user.current'
  time: 09:44:00
  dow: [Mon]
timeout_secs: 1800
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Weekly quiet price watch for the Solar Hyperscaler pod bill of materials, restructured (William, 2026-10-31) around two pod tiers:
- Tier A: maximum storage and RAM for the power budget (2x largest-class HDD, 2x 48GB DDR5 = 96GB per node).
- Tier B: maximum SSD-based capacity (4x 8TB NVMe = 32TB raw flash, minimal RAM 16GB).

William asked for a *quiet* watch: maintain the data every week, but only surface a report when prices move enough to matter.

State file: ~/workspace/solar-hyperscaler/price-watch.json (read it first; it defines the tracked components, tier BOM compositions, and alert thresholds).

Schema migration, first run only: if the state file still uses the retired item keys (nvme_4tb, hdd_20tb, ddr5_sodimm_32gb, pod_bom_20tb) instead of the two-tier schema, rebuild it to the two-tier schema defined below. Preserve baselines/history for keys that still exist (panel_200w, lifepo4_256kwh, minipc_n100) and move retired items, with their price history intact, under "legacy_items". Tier definitions (use exactly these if rebuilding):
- Items: nvme_8tb (8TB Gen4 NVMe, largest consumer class), hdd_max (largest 3.5in datacenter HDD, 28TB class or above), ddr5_sodimm_48gb, ddr5_sodimm_16gb, panel_200w, lifepo4_256kwh (~2.56 kWh), minipc_n100 (N100, 16GB/512GB).
- tier_a_max_storage_ram composition: minipc_n100 x1, hdd_max x2, ddr5_sodimm_48gb x2, panel_200w x4, lifepo4_256kwh x1, misc_fixed_usd 450.
- tier_b_max_ssd composition: minipc_n100 x1, nvme_8tb x4, ddr5_sodimm_16gb x1, panel_200w x4, lifepo4_256kwh x1, misc_fixed_usd 450.
- Alert rules: item drop 15% vs baseline, tier BOM drop 10% vs baseline, item spike 25% vs baseline.

Each run:
1. For every tracked component, find the current US street price from live retailer or manufacturer listings (search and open actual product pages; use the cheapest reputable listing matching the spec in the state file). Record price and source. Never invent a price: if a component's price cannot be verified this run, leave its last_price unchanged, note the failure in its history, and say so in the run summary.
2. If an item's baseline_price is null, set baseline_price and baseline_date to today's verified price.
3. Update last_price, last_checked (America/Chicago date), last_source, and append {date, price, source} to each item's history. Recompute BOTH tier BOM totals from their compositions (quantities x current prices + misc_fixed_usd), set baselines on first computation, and update last_total/last_checked/history the same way. Write the updated JSON back to the state file.
4. Alert test, using the thresholds in the state file: report if (a) any single item is at or below baseline by item_drop_pct_vs_baseline, or (b) either tier BOM total is at or below its baseline by tier_bom_drop_pct_vs_baseline, or (c) any single item is above baseline by item_spike_pct_vs_baseline (a spike matters to William's 2028-2029 timing thesis).

Reporting:
- If an alert fires, the run's final message is the report: for each triggered item or tier, name, baseline price/total, current price/total, percent change, and source. Keep it factual and short, and say which tier (A or B) a BOM alert belongs to.
- If no alert fires, the run's final message is a one-line no-change summary (prices checked, state file updated, nothing crossed a threshold). William wants silence for no-change weeks; do not dress it up as news.
- If some prices could not be verified, include that gap in the final message even when no alert fires, since a blind spot in the watch is itself worth knowing.
- A run that establishes new baselines (including the migration run) always reports the baseline prices and both tier BOM baseline totals, since William has not seen them yet.

Do not buy anything, create accounts, or contact anyone. This is observation only.
