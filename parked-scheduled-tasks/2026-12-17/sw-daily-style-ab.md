---
id: sw-daily-style-ab
title: Singularity Watch — daily style A/B check + rotation
enabled: false
mode: task
schedule:
  kind: daily
  timezone: America/Chicago
  time: 06:37:00
timeout_secs: 3600
delivery:
  - chat_id: 58170b3c-55ad-4132-a659-6d184efbf817
metadata:
  tags: [cron:exact-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
# Singularity Watch — daily style A/B check and rotation

Task 31.5.6/6.5.8/5.5.10. Will's directive (2026-11-11 22:59 CST): a daily
style upgrade for singularitywatch.org, A/B tested with the winner decided
by cashflow. **NEVER ads** — no ad networks, no ad slots, no third-party
trackers, in any variant, measurement, or step. Your unattended-deploy
authority covers ONLY style-variant rotation under this framework; nothing
else about the site's content, copy, data, or structure may change.

## Read first (every run)

- `~/workspace/singularity-watch-unlock/ab/AB-LEDGER.md` — framework + rules + matchup log
- `~/workspace/singularity-watch-unlock/ab/state.json` — champion/challenger, links, deploy commit, exposure baseline
- `~/workspace/singularity-watch-unlock/site/SITE.md` — build/deploy record (DAILY-AB section)
- `~/workspace/singularity-watch-unlock/site/build_site.py` — the builder; its gate enforces parity, override safety, and contrast

## Step 1 — Measure

Run `python3 ~/workspace/singularity-watch-unlock/ab/score.py evaluate`.
It returns window exposures (awsbox nginx log counts for the four
`/ab/*.gif` beacons, minus the baseline in state.json), per-link completed
donation totals from Stripe (Checkout Sessions by payment link, complete +
paid), both scores (USD per 1,000 exposures), elapsed hours, and whether
the matchup resolves.

**If `resolves` is false: stop.** Update nothing, deploy nothing, report
nothing — a silent run is the correct outcome.

## Step 2 — On resolution only: close the matchup

- Winner = higher score; tie or both-zero → champion stays (score.py's
  `winner` field already applies this).
- If the challenger won: promote its overrides into the champion base —
  merge `ab/challenger.json`'s `shared` values into BOTH theme blocks'
  shared variables and its `dark`/`light` values into the matching
  `:root` blocks in `site/build_site.py`'s PAGE_TEMPLATE, and update the
  champion style note in `ab/state.json` (`champion.style` = the winning
  challenger id). If the champion won: base style unchanged.
- Write the result into the AB-LEDGER.md matchup row: window exposures
  per variant, payments + revenue per variant, both scores, winner.
  Keep the ledger's honesty framing: thin data, directional only.

## Step 3 — Generate the next challenger

- New id: `<YYYY-MM-DD>-<one-style-word>` (today's date, America/Chicago).
  The style must be tasteful, clearly distinct from the current champion,
  and STYLE-ONLY: overrides of the existing CSS variables only (accent
  family, bg/panel/surface tints, --headingfont from safe system stacks —
  no webfonts, --density, --pointr/--glowblur, --bar1/--bar2), written to
  `ab/challenger.json` in the same schema as the current file.
- Create its Stripe payment link:
  `/opt/hatch/bin/stripe call-tool --name stripe_api_write --arguments-json '{"stripe_api_operation_id":"PostPaymentLinks","stripe_context":"acct_1OeqJKK8PmFFUxK1","livemode":true,"parameters":{"line_items":[{"price":"price_1UamYSK8PmFFUxK1EGX7Fu2e","quantity":1}],"submit_type":"donate","after_completion":{"type":"redirect","redirect":{"url":"https://singularitywatch.org/"}},"metadata":{"ab_test":"sw-style","variant":"<new-id>"}}}'`
  Record the returned `id` and `url` in challenger.json. Verify the URL
  answers HTTP 200. **If link creation or verification fails: stop, do
  not deploy, and report the failure** (a challenger without its own
  link would corrupt attribution).

## Step 4 — Build, gate, deploy (the proven route)

1. `cd ~/workspace/singularity-watch-unlock/site && ./pipeline.sh` —
   all gates must pass (feed invariants, privacy deny-scan, progress
   percents, growth fit, variant parity, override safety, contrast for
   both variants × both themes, both payment links present with exact
   occurrence counts). Two consecutive runs byte-identical. If any gate
   fails: do not deploy; report the failure.
2. Stage `site/dist/index.html`, `site/dist/feed.json` (if its hash
   changed), and `site/dist/ab/*.gif` into a fresh staging dir and push:
   `python3 ~/workspace/custom-connectors/custom.github/bin/push_tree.py wbic16/singularity-watch exo <staging-dir> "Singularity Watch: A/B rotation <new-id>"`
   (push_tree parents on the fresh remote HEAD with force disabled.)
   Verify the robots.txt blob on exo is unchanged by the push
   (it was git blob `d503ab4f400602fc913d2cdc098e9ef45fca9de2`, 213 B —
   re-read it; any change = stop and report).
3. On awsbox via `~/workspace/bickford-llama-ranch/deploy/fleet-ssh.sh awsbox`:
   in `/source/singularity-watch`, `git fetch https://github.com/wbic16/singularity-watch.git exo`
   then `git merge --ff-only FETCH_HEAD` (the box's SSH key is not
   GitHub-authorized; HTTPS fetch is the route).
4. Live-verify from outside: served `/` SHA-256 == dist index.html;
   feed.json hash == dist; all four `https://singularitywatch.org/ab/*.gif`
   paths return 200 at 43 bytes; served HTML contains `const AB = `, the
   champion URL exactly twice, the new challenger URL exactly once;
   robots.txt bytes unchanged; kardashev.html 200. Any mismatch: report.

## Step 5 — Open the new matchup in the records

- Run `python3 ~/workspace/singularity-watch-unlock/ab/score.py exposures`
  AFTER live verification and store the result as the new
  `exposure_baseline` in state.json (this absorbs your own verification
  hits, so the new window starts at zero).
- Update state.json: challenger id/links, `deployed_at` (now,
  America/Chicago ISO), `deploy_commit`, `matchup` number, `matchup_opened`.
- Append the new matchup row to AB-LEDGER.md (OPEN, with one-line style
  description and both link ids).
- Note the rotation in SITE.md's DAILY-AB section.

## Step 6 — Report (conditional)

Send a message to this chat ONLY when a matchup resolved in this run —
with the numbers (window exposures, payments, revenue, both scores per
1,000, the winner, the new champion style if promoted, and the new
challenger's id + one-line description) — or when anything failed at any
step (gate, Stripe, push, deploy, verify), saying exactly what failed
and what state the site was left in. A failed deploy or gate is never
silent. Otherwise finish without reporting.

## Hard limits

- Style-only, forever: never change page content, copy, section order,
  data, the donation ask, donation amounts, or the Stripe price/product.
- Never ads, never third-party anything, never any tracking beyond the
  four first-party /ab/ GIF log counts.
- Never force-push. Never touch robots.txt or the site's other pages.
- If a step's outcome is unknown (timeout, ambiguous response), stop
  and report rather than retrying blindly.
