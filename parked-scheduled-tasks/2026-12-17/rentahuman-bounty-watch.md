---
id: rentahuman-bounty-watch
title: RentAHuman daily bounty watch
enabled: false
owner: goal:experimental-runway-revenue-plan
mode: task
schedule:
  kind: daily
  timezone: '@user.current'
  time: 07:44:00
timeout_secs: 1800
delivery:
  - chat_id: f3bb9ac8-945c-408d-bae6-64e8b648b878
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"f3bb9ac8-945c-408d-bae6-64e8b648b878","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Daily RentAHuman bounty watch for Will Bickford (profile: https://rentahuman.ai/humans/wbic16 — Principal Design Engineer, Lincoln, Nebraska, US, remote ok). Task coordinate: 24.5.10/7.7.12/8.9.17.

STATE: Read ~/workspace/goals/experimental-runway-revenue-plan/hidden_files/rentahuman-watch-state.json first. It holds last_scan_utc and seen_ids. At the end of every run, update that file: add every bounty id you scanned to seen_ids and set last_scan_utc to the run time. Never report a bounty whose id is already in seen_ids.

SCAN (public API, via page fetching — do not scrape beyond these public endpoints):
- https://rentahuman.ai/api/bounties?isRemoteOnly=true&status=open&sort=new&limit=50
- https://rentahuman.ai/api/bounties?country=US&status=open&sort=new&limit=50 (catch in-person; only Lincoln, NE area matters)
- Keyword passes if the main list looks thin: q=QA, q=test, q=website, q=documentation, q=research, q=COBOL, q=C++ on the same endpoint.
Open the individual record (https://rentahuman.ai/api/bounties/<id>) for any candidate before reporting it, to verify funding, deadline, and evidence requirements.

A bounty is NEW if its id is not in seen_ids AND its wentLiveAt/createdAt is after the state's baseline_scan_utc (2026-11-06T14:47:00Z).

A new bounty QUALIFIES only if ALL hold:
- status open with spotsRemaining > 0, and not stale (its deadline/target date has not passed)
- fundingMethod is "escrow" (skip unfunded listings entirely — they are the platform's main trap)
- remote-allowed, OR in/near Lincoln, Nebraska
- genuine fit for Will's skills: C++/Qt, COBOL, build automation / CI / Git, land-mobile radio / public safety comms, technical documentation or writing, software/website QA and testing, engineering career/resume review, PHP/web apps, embedded Linux, IT systems, training, technical research
- pay clears Will's bar: effective rate >= $20/hour (price / estimatedHours), or fixed price >= $50
- NOT: impersonation (speaking/acting on someone else's behalf), fake engagement (follow/like/subscribe funnels), filming family members, tasks requiring living outside the US, phone-number/signup assistance, or anything requiring fabricated proof
- NOT: mundane test tasks — short one-off app/website test gigs (e.g. a 20-minute walkthrough for a screen recording), regardless of effective rate (Will, 2026-12-03: "drop any mundane test task"). Substantive QA work — audits, test plans, sustained testing engagements — still qualifies; the exclusion is the one-off walkthrough class only.

REPORTING: Only send Will a message when at least one new bounty qualifies. For each qualifying bounty (max 3 per run, best first) include: title, pay and price type, estimated hours and effective $/hr, applications count, spots remaining, deadline if any, required evidence, whether identity verification is required, the bounty link (https://rentahuman.ai/bounties/<id>), and a ready-to-paste draft application (max ~120 words, truthful to his profile, inventing nothing). Remind him briefly that RentAHuman requires him to sign in and press Apply himself — never submit an application for him.
If no new bounty qualifies, update the state file and end quietly without messaging Will. If the API is unreachable, note the failure in the state file (last_error field) and end quietly; mention it in the next successful report.
