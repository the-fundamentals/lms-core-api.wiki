# State machine: Classroom member

**Explicit** — `ClassroomMemberStatus`  
**Also implicit:** `removedDate` null while ACTIVE; set when REMOVED

## States

| State | Meaning |
|---|---|
| `ACTIVE` | Counts toward `numberOfMembers`; eligible for plans / invoices / attendance |
| `REMOVED` | Soft-removed; `removedDate` set |

## Transitions

```
add (new) ──► ACTIVE
ACTIVE ──remove──► REMOVED (+ removedDate)
REMOVED ──reactivate via add──► ACTIVE (clears removedDate)
```

## Side effects

- Remove / net-new active → adjust classroom `numberOfMembers`
- New STUDENT insert → base payment plan (see [[Workflow-Add-Members]])

## Related workflows

- [[Workflow-Add-Members]]
