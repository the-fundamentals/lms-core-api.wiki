# State machine: Classroom invoice

**Explicit** — `ClassroomInvoiceStatus`  
**Domain:** `ClassroomInvoice`

## States

| State | Meaning |
|---|---|
| `DRAFT` | Editable; created by generation or adhoc |
| `APPROVED` | Locked for payment capture; `approvedAt` set |
| `COMPLETED` | Paid; `paidAt` + payment fields set |
| `CANCELLED` | Terminal; frees member+period for generated regen |

## Transitions

```
create (generated|adhoc) ──► DRAFT
DRAFT ──approve──► APPROVED
APPROVED ──complete──► COMPLETED
DRAFT|APPROVED ──cancel──► CANCELLED
DRAFT ──replaceDraftLines──► DRAFT  (lines + totalAmount)
```

## Guards

- Update / replace lines: only `DRAFT`
- Approve: only `DRAFT`
- Complete: only `APPROVED`
- Cancel: `DRAFT` or `APPROVED`

## Related workflows

- [[Workflow-Invoice-Generation]]
