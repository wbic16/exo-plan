---
id: perpetual-dashboard-refresh
enabled: false
owner: goal:perpetual-dashboard
execution:
  kind: space_action
  slug: perpetual-dashboard
  action: refreshDashboard
  args: {}
mode: task
schedule:
  kind: interval
  timezone: America/Chicago
  at: 2026-12-10T08:12:20
  every: 5m
metadata:
  originating_chat_context_json: '{"chat_id":"a5ff03f1-0a3d-4726-8c4a-335358086c6a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"fc21d37b-f833-4cc0-8cf7-2052a2723abb"}'
  presentation_locale: en-US
---
Invoke the web artifact's published scheduled action and retain its run history.
