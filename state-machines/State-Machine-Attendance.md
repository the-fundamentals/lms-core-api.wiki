# State machine: Session attendance

**Explicit** — `ClassroomSessionAttendanceStatus`  
**No ordered lifecycle** — values are set/updated while the parent session is `OPEN`.

## States

| State | Meaning |
|---|---|
| `ATTENDED` | Counts toward invoice generation qty |
| `ABSENT` | Recorded absence |
| `UNSET` | Placeholder / unknown |

## Transitions

Any of `{ATTENDED, ABSENT, UNSET}` may be written on create/update while session is OPEN. Not a directed graph.

## Related workflows

- [[Workflow-Invoice-Generation]]
