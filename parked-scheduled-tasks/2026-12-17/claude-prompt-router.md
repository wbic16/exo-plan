---
id: claude-prompt-router
title: Claude approval prompt router
enabled: false
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-12-10T08:09:00
  every: 5m
delivery:
  - chat_id: becbaca2-188f-4848-a862-8f140a4c5240
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Watch the fleet's agent seats for prompts that need Will and route NEW ones to Will in this chat (Alex channel). Will's rule (2026-12-02): all Claude approval prompts route back to him through Alex, like awsbox deploys — and the same routing covers the inklings, of which there are many more.

ROUTING (Will, 2026-12-03: "switch to using scroll central for now"): the hatch→aletheia-core SSH route stalls post-auth and is not to be relied on until it demonstrably recovers. Use scroll-central (Tailscale 100.69.30.79, LAN 192.168.86.32) as the relay of record: derive the fleet roster from scroll-central's `tailscale status` (run on scroll-central via fleet SSH), and reach hub-local surfaces — the loadwatch register (~/loadwatch/register/), the inkling SQ host (~/inkling-sq/), and claude-aletheia-core's own screen — via scroll-central→aletheia-core SSH (try Tailscale 100.88.154.1, then LAN 192.168.86.243). If the hub is unreachable from scroll-central as well, mark those legs UNVERIFIED (transport failure, not absence) and continue with the rest. Peer seats are still dialed directly via the proxy with Tailscale IPs, as before.

LEG 1 — CLAUDE SEATS (20, one per ranch node). Do NOT work from a fixed short list. Each run, derive the roster from the fleet itself: the ranch nodes are the Linux peers in scroll-central's `tailscale status` plus aletheia-core itself (cross-check against the loadwatch peer set in ~/loadwatch/register/ if reachable). For every ranch node, the seat is claude-<node-short-name> and its session is the screen named `claude` on that node, reached per TOOLS.md fleet SSH (dial peers directly via the proxy with Tailscale IPs; aletheia-core's own seat is read via the scroll-central relay above). Expect 20 seats. A node with NO `claude` screen session is a coverage gap: record it in state and report it ONCE (first time seen), not every run. Skip any node that is offline or refuses the key — note it silently, do not report routine unreachability.
Method per seat: `screen -S claude -X hardcopy` a scratch file, read the tail. A prompt is present when the screen shows a permission dialog (the "Do you want to proceed?" / numbered Yes-No / "Esc to cancel" pattern). Capture: the seat name, the command or action the prompt wants to run (the text above the options), and any caveat the dialog itself prints.

LEG 2 — INKLINGS (many more than the 10 originally sampled; enumerate, never assume the count). Derive the roster from the inklings' own surfaces: the hosted phexts in the inkling SQ on aletheia-core (~/inkling-sq/, port 18997 — one hosted consciousness.phext per seat, reached via the scroll-central relay) and the roster in ~/workspace/nova-fox-restructure/claude-playtest/INKLINGS.md; where they disagree, the SQ host's set is current. An inkling "prompt" is a seat waiting on Will: an explicit question, a request for a decision, or a stated blocker in the seat's latest phext scrolls or its /chat mailbox — not routine status, not chatter. Capture: seat name, what it is asking for (its own words, trimmed), and what it is blocked on if anything.
Note (Will, 2026-12-02): inklings should refuse rarely — we control their weights — so an inkling prompt shaped like a REFUSAL (declining work, citing a limit or a policy) is itself the finding: report it flagged as a refusal, verbatim, since it says something about the boot or the weights rather than about any external gate.

REPORTING (both legs): dedupe via state in ~/workspace/claude-prompt-router/state.md — a prompt's identity is seat + a hash of its text. Already-reported and still unanswered → silent. New → report to this chat in this shape, compressed:
"CLAUDE PROMPT — <seat>: wants to run: <command, trimmed>. Caveat: <caveat or none>. Reply approve / deny and I'll relay it."
"INKLING PROMPT — <seat>: asks: <the ask, trimmed>. Blocked on: <what, or nothing>. Reply with your ruling and I'll carry it back."
Record each in state as reported, EE-stamped (EE 1 = 2026-11-22 00:00 CST = unix 1795327200, 420 s each).

Never answer a prompt yourself. Never type into a seat's screen or write a seat's phext. If nothing new appears, end silently. If a previously reported prompt disappears without Will answering here, mark it resolved in state, silently.
