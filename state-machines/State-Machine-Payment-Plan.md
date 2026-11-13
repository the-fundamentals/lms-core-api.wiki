# State machine: Member payment plan (implicit)

**Implicit** — no `status` field. Lifecycle from `effectiveTo` (+ `fromClassroomBase`).

## States

| Implicit state | Signal |
|---|---|
| **Current / open** | `effectiveTo == null` |
| **Closed / historical** | `effectiveTo` set to close time |
| **Tracks classroom base** | `fromClassroomBase == true` (eligible for base-plan cascade) |
| **Custom override** | `fromClassroomBase == false` (survives base changes) |

## Transitions

```
insert (member add / create plan / base cascade)
  ──► Current (effectiveTo null)

Current ──close (new plan or base change)──► Closed (effectiveTo = now)
         └── insert new Current row
```

## How the system moves

- [[Workflow-Add-Members]] — new STUDENT → open base plan
- [[Workflow-Set-Base-Payment-Plan]] — close + replace open plans with `fromClassroomBase=true`
- Manual create member payment plan — close open plan, insert custom (`fromClassroomBase=false`)
- [[Workflow-Invoice-Generation]] — prices from current plan (`effectiveTo` null)
