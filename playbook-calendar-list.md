# Playbook: calendar/list

Read playbook that returns the full `calendar_view` widget envelope
for a given trip.  The SPA calls it on widget mount and after each
`playbook.completed` signal on the NoETL SSE channel that indicates
the itinerary-planner may have written new calendar events.

Source:
[`playbooks/catalog/calendar/list.yaml`](https://github.com/noetl/travel/blob/main/playbooks/catalog/calendar/list.yaml)
(~160 lines).

## Purpose

The playbook reads all calendar-event documents for a trip from
Firestore and returns a pre-rendered `calendar_view` widget envelope.
It is the read-side counterpart to the calendar-event writes that
the itinerary-planner performs in `persist_render_docs_atomically`.

This playbook is used by:

- `src/api/calendarSubscription.ts` — calls it on widget mount and
  on each `playbook.completed` SSE signal.

It is not exposed in the NoETL catalog UI (`exposed_in_ui: false`)
and is not an MCP server (`agent: false`).

## Workload contract

```yaml
trip_id:      required  # the trip identifier
thread_path:  required when user_uid is null
              # e.g. "chat_threads/<id>"
user_uid:     optional  # authenticated user UID; null for anonymous threads
```

All other fields (`gcp_auth`, `gcp_project`, `firestore_database`)
have defaults in the playbook's `workload:` block and do not need to
be supplied by the caller.

### When each field is used

| Field | Authenticated thread | Anonymous thread |
|---|---|---|
| `user_uid` | required (non-null, non-empty) | null / absent |
| `trip_id` | required | required |
| `thread_path` | optional (ignored) | required |

If `user_uid` is absent or null the playbook falls back to
`thread_path`; if both are absent it raises a validation error.

## Output

The playbook's final step (`render_calendar_widget`) emits:

```json
{
  "display_events": [ /* CalendarEvent[] sorted by start_at */ ],
  "event_count": 4,
  "envelope": {
    "widget_type": "calendar_view",
    "variant": "full",
    "schema_version": 1,
    "payload": {
      "trip_id": "<trip_id>",
      "display_events": [ /* same as above */ ],
      "editable": true,
      "empty_state_text": "No events yet. Confirm a flight or hotel to populate the schedule."
    }
  }
}
```

The `envelope.payload` shape matches `CalendarViewPayload` in
[`src/contracts/widgets.ts`](https://github.com/noetl/travel/blob/main/src/contracts/widgets.ts).
See [Widget contract](widget-contract) for the full schema.

## Dispatch chain

```
SPA (calendarSubscription.ts)
  └─ executePlaybook("travel/playbooks/catalog/calendar/list", workload)
       └─ NoETL gateway (GraphQL executePlaybook mutation)
            └─ NoETL worker: step resolve_collection_path (python)
            └─ NoETL worker: step query_calendar_events
                 └─ agent → automation/agents/mcp/firestore
                      └─ firestore_mcp.query_collection
            └─ NoETL worker: step render_calendar_widget (python)
```

The MCP server at `automation/agents/mcp/firestore` is a playbook in
the `noetl/ops` catalog.  The `query_collection` tool reads the
derived Firestore collection path and returns documents sorted by
`start_at` ascending.

## Collection-path derivation

`resolve_collection_path` (step 1) derives the path from the workload:

```python
if user_uid:          # authenticated thread
    collection_path = f"users/{user_uid}/trips/{trip_id}/events"
else:                 # anonymous thread
    collection_path = f"{thread_path}/trip/current/events"
```

This mirrors the logic in
[`itinerary-planner.yaml`](https://github.com/noetl/travel/blob/main/playbooks/itinerary-planner.yaml)
around line 1066–1069 so both the orchestrator and the read playbook
always resolve to the same Firestore path.

## Source link

[`playbooks/catalog/calendar/list.yaml`](https://github.com/noetl/travel/blob/main/playbooks/catalog/calendar/list.yaml)

## Related

- [Playbook: itinerary-planner](playbook-itinerary-planner) — the
  orchestrator that writes calendar events and emits
  `calendar.event.touched` after each write.
- [Business data via playbooks](business-data-via-playbooks) — the
  pattern view: this read playbook is the SPA's only path to
  calendar data; documents the full read + write + live-update
  loop end-to-end.
- [Widget contract](widget-contract) — the `calendar_view` schema this
  playbook's output must conform to.
- [Gateway integration](gateway-integration) — how `executePlaybook`
  reaches the NoETL worker via the gateway.
