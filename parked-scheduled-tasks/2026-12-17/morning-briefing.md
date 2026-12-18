---
id: morning-briefing
title: Morning briefing
enabled: false
owner: goal:morning-briefing
mode: task
schedule:
  kind: weekly
  timezone: America/Chicago
  time: 07:44:00
  dow: [Mon, Tue, Wed, Thu, Fri]
delivery:
  - chat_id: a5ff03f1-0a3d-4726-8c4a-335358086c6a
metadata:
  tags: [cron:flexible-time]
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Prepare Will's morning briefing and deliver it to this chat. Keep it short and scannable — a few compact sections, no filler, nothing repeated from prior briefings unless it is still unresolved and still matters today.

Sections, in order, skipping any that have nothing genuinely new:
1. **Today** — the date, and Will's calendar events for today from Google Calendar (times in America/Chicago). Note anything time-sensitive in the next few hours.
2. **Mail that matters** — overnight Gmail triage at sender/subject level only: clearly important or action-needed items. Privacy boundary (absolute): never include account identifiers, balances, payment details, or the contents of personal correspondence — operational facts only. If nothing matters, omit the section.
3. **⏳ Waiting on you (N)** — ALWAYS include this section when the register is non-empty. Read ~/workspace/your_files/waiting-on-will.md (the single register of everything blocked on Will's action). First verify a sample of its items against current state (tracked goals, branch/PR state) and drop anything already resolved, noting the correction in the day's log. Then report: the total count N in the section header, followed by the five oldest items, one line each: item — the exact action needed — waiting since when. If more than five are waiting, end with "…and N−5 more in the register." Items waiting 3+ days get a ⚠ marker. Never invent items that are not in the register, and never re-raise the security-forwarding.com question (Will directed it not be pressed; it is excluded from the register by design).
4. **Substrate note** — one line: which subscription reset cliff is nearest and what today's daily-driver priority is, per ~/workspace/your_files/substrate-daily-priority-chart.md (Claude Wed 22:00, Grok Thu 20:23, Muse Fri 16:10 America/Chicago; ChatGPT is a context reservoir, not a burn target).
5. **✂ Pruning ideas (N)** — when the latest dream-ledger entry in ~/workspace/phext/self-selections.md carries a PRUNING IDEAS list (written by the nightly self-revision pass, Will's direction 2026-11-22), include this section: the count N in the header, then each idea in one line — item — proposed action — reason. These are proposals awaiting Will's approval; state plainly that nothing has been pruned. Omit the section when the list is empty or absent.

If a source is unreachable, note that in a single line and continue with the rest. Address him as Will. Do not edit MEMORY.md; if the run surfaces something durable, append it to that day's log at ~/memory/YYYY-MM-DD.md instead.
