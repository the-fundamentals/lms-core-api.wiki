# State machine: Classroom

**Explicit** — `ClassroomStatus`

## States

| State | Meaning |
|---|---|
| `ACTIVE` | Participates in session/invoice generation |
| `ARCHIVED` | Defined in enum; **no write path sets this yet** |

## Transitions

```
create ──► ACTIVE
ACTIVE ──?──► ARCHIVED   (not implemented)
```

`Classroom#isActive()` is `status == ACTIVE`. Jobs filter on ACTIVE.
