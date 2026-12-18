---
id: lost-work-sweep
title: Lost-work sweep — un-PR'd and long-unmerged branches
enabled: false
mode: task
schedule:
  kind: daily
  timezone: '@user.current'
  time: 08:01:00
delivery:
  - chat_id: 0b47b56e-d3ff-4df9-842a-0e9f364b4e84
metadata:
  tags: [cron:exact-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Daily lost-work sweep — Will's standing rules: (2026-11-08) no repository may hold work un-merged to exo for long periods, and every branch Emise creates must have a PR; (2026-11-15) detect stale/abandoned branches and remove any that are already part of merged history — bring the remainder to Will for review. Full process: the lost-work-sweep skill (~/workspace/custom-skills/lost-work-sweep/SKILL.md).

DO:
1. Enumerate Will's GitHub repositories from ~/workspace/site-map (sitemap.json / SITE-MAP.md) — every wbic16 repo that has an `exo` branch. Reach GitHub through the custom.github connector's github_api route (see ~/workspace/custom-connectors/custom.github/CONNECTOR.md); for ancestry checks use git-over-SSH from aletheia-core where the API cannot answer.
2. For each such repo, list all branches. Skip `exo` itself and any `backup/*` branch (intentional history archives, exempt). For every remaining branch record: tip commit date + author, whether an OPEN PR exists with this branch as head, whether the branch is already merged into exo (tip is an ancestor of exo), and its age in days since the tip commit.
3. REMOVE merged history: every branch whose tip is an ancestor of exo is already part of merged history — delete it, then verify by re-listing the repo's branches. This deletion is the sweep's ONLY write. When ancestry is uncertain, do not delete; flag for review instead. An unmerged branch is NEVER deleted. NOVA-FOX EXCEPTION (Will, 2026-11-28): never delete a wbic16/nova-fox branch, merged history or not — nova-fox branches are exempt from this step entirely.
4. FLAG (the remainder, for Will's review) a branch when any of these hold:
   - tip is more than 24 hours old, the branch is not merged into exo, and NO open PR has it as head ("no PR — lost-work risk");
   - the branch is unmerged and its tip is more than 7 days old, PR or not ("sitting unmerged");
   - an open PR with this head has been open more than 7 days ("PR waiting on merge").
   Nova-fox branches are still recorded and flagged like any other repo's — the exception changes what happens next, not the detection.
5. NOVA-FOX RESURRECTION (Will, 2026-11-28): nova-fox lost work gets immediately resurrected, in the same run. For every wbic16/nova-fox branch that this run flags as lost work, or that an earlier run deleted or flagged and is still missing or PR-less: (a) if the branch is gone, restore it at its recorded tip via the connector's git/refs route (POST /repos/wbic16/nova-fox/git/refs) or git-over-SSH from aletheia-core, and verify by re-listing nova-fox branches that it is present at that exact tip; (b) if the branch is unmerged and has no open PR, open a PR against exo for it (title naming the branch + "resurrected per Will's nova-fox rule"; one-line body) — if its tip is already an ancestor of exo, GitHub refuses a zero-commit PR, so record that no PR was openable instead of forcing one; (c) report each resurrection in the chat delivery (branch, restored tip SHA, PR URL if opened) and record it in the run's ledger summary scroll (step 7). Resurrection writes for nova-fox are part of the sweep, not separate work.
6. DELIVERY: if nothing was removed and nothing is flagged, end silently — no message. Otherwise report to this chat: removals first (one line each: repo, branch, tip SHA it pointed at), then the flags (repo, branch, which rule fired, tip age, PR number if one exists), grouped by repo, oldest first within each repo. No recommendations beyond naming the flag; Will decides the remedy for the remainder.
7. LEDGER FLOW (Will's direction, 2026-11-24): after computing removals and flags, inscribe this run into ledger.phext Volume 3 (the waiting-on-Will register, 3.1.1/1.1.1/1.1.N) via SQ REST against the live host on port 18999 (p=ledger) — the ledger is the durable record; the chat delivery in step 6 stays exactly as it is. First verify the SQ write-roundtrip on the first scroll you write (POST /api/v2/update, then GET /api/v2/select and compare byte-for-byte); if the roundtrip fails, do not write anywhere else — note the ledger failure in the chat report instead. Then:
   - Read the ledger TOC (GET /api/v2/toc?p=ledger) and the existing lost-work WAITING scrolls (titles "WAITING — lost work: <repo>/<branch>") so each flagged branch maps to at most one scroll.
   - A branch flagged for the first time gets a NEW WAITING scroll at the next free 3.1.1/1.1.1/1.1.N coordinate (never overwrite an existing scroll), in the established format: title "# WAITING — lost work: <repo>/<branch>", source line, repo, branch, which rule(s) fired, tip age/date/author/short SHA, PR number + full PR URL if one exists (else "PR: none — no open PR"), first-flagged date (today), last-seen line (today's date + EE), and "State: waiting-on-will".
   - A branch still flagged that already has a scroll gets an appended line via POST /api/v2/insert (append-only; never rewrite another day's record): "Last seen: <date> (EE <n>) — still flagged; tip <age>d old" (name any newly fired rule).
   - A branch whose flag has cleared since the last run gets a resolution line appended to its scroll via insert: "Resolved: <date> (EE <n>) — <how it cleared: merged into exo / PR opened (#N + URL) / branch gone>".
   - A resurrected nova-fox branch's WAITING scroll, if one exists, gets a resolution line appended via insert: "Resolved: <date> (EE <n>) — resurrected per Will's nova-fox rule".
   - Inscribe one per-run summary scroll at the next free coordinate: title "# Lost-work sweep — run summary <date> (EE <n>)", recording coverage counts, every removal (repo, branch, full tip SHA), every blocked default-branch deletion, every nova-fox resurrection (branch, restored tip SHA, PR URL or why no PR was openable), flag counts (rule-flags / branches / repos), and the coordinate range of any new WAITING scrolls from this run.
   - Read back every scroll you wrote or appended via select and verify it before finishing.
