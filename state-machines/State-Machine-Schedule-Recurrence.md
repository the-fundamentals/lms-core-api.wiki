# State machine: Schedule recurrence (implicit)

**Implicit** — soft-delete via `deletedDate` (no status enum).

## States

| Implicit state | Signal |
|---|---|
| **Live** | `deletedDate == null` |
| **Soft-deleted** | `deletedDate` set |

## Transitions

```
create ──► Live
Live ──deleteClassroomScheduleRecurrence──► Soft-deleted
```

## How the system uses it

- [[Workflow-Session-Generation]] loads recurrences “active as of” a date window (excludes soft-deleted / non-overlapping).
- Soft-delete does not remove already-generated sessions.
