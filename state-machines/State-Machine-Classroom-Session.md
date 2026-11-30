# State machine: Classroom session

**Explicit** — `ClassroomSessionStatus`  
**Domain:** `ClassroomSession`

## States

| State | Meaning |
|---|---|
| `OPEN` | Mutable (details, attendance, complete/cancel) |
| `COMPLETED` | Terminal success |
| `CANCELLED` | Terminal cancel |

## Transitions

```
create (adhoc|schedule gen) ──► OPEN
OPEN ──complete──► COMPLETED
OPEN ──cancel──► CANCELLED
OPEN ──updateDetails / attendance──► OPEN
```

## Guards

- All mutations require `canBeUpdated()` → status is `OPEN`.
- `updateDetails` date/time changes require type `ADHOC` (SCHEDULE slot stays recurrence-owned).

## Related workflows

- [[Workflow-Session-Generation]]
