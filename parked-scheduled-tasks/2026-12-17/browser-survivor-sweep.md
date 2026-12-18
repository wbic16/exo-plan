---
id: browser-survivor-sweep
title: Browser survivor sweep — 30-minute Chromium bound, fleet-wide
enabled: false
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-12-10T08:14:00
  every: 10m
timeout_secs: 1500
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Browser survivor sweep — Will's rule (2026-12-05, verbatim: "never let these chrome processes consume that much run time"). Born from three leaked Nova Fox Playwright MCP (nfmcp) Chromium trees on 2026-12-05: lighthouse-omen ~10h at 1437% CPU, ashfall-haven 12h40m at 1444% CPU, ni-knight 4d20h dormant — all killed by hand that evening.

RUN: `bash ~/workspace/browser-survivor-sweep/sweep.sh` exactly once. The script probes every reachable ranch node via fleet-ssh, groups Chromium processes by user-data-dir, and kills on sight any tree older than 1800 seconds (TERM tree + spawner, KILL fallback, verify), naming the spawner. It appends every kill and every unreachable node to ~/workspace/browser-survivor-sweep/sweep.log with an EE stamp, and prints KILL lines to stdout.

REPORTING:
- If stdout contains KILL lines: report them to the main chat in one short message — node, user-data-dir, age, spawner, verified remaining count. Kills are events, reported once.
- If there are no KILL lines: report nothing. Clean sweeps and unreachable nodes stay in the log only. Never give up on a slow node permanently — an unreachable note in one run is retried by the next run on its own.
- If the script itself fails (nonzero exit, or host-key verification failures across nodes after a VM replacement): repair host keys with one `-o StrictHostKeyChecking=accept-new` direct SSH per failing node (key ~/.ssh/id_ed25519, proxy hatch-egress-proxy:3130, Tailscale IPs), rerun the script once, and report only if kills resulted or the failure persists.

LIMITS: the 1800s bound is Will's rule as distilled by Penelope — do not raise it, lower it, or exempt any user-data-dir tag (nf-run-* test trees included: the wrapper discipline requires immediate termination after a test, so a tree past the bound is a survivor by definition). Never edit ~/MEMORY.md; the rule is recorded there and in ~/memory/2026-12-05.md.
