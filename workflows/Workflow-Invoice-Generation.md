# Workflow: Invoice generation

**Kind:** fat job / use case  
**Code:** `ClassroomInvoiceGenerationServiceImpl`, `ClassroomInvoiceGenerationJob`

## Triggers

- Cron job (1st of month) — prior-month window
- `_Dev` management endpoint

## Steps

1. Load ACTIVE classrooms.
2. Load ACTIVE `STUDENT` members in those classrooms.
3. Load `ATTENDED` attendance rows in the billing window; group by member.
4. Resolve each member’s **current** payment plan (`effectiveTo` null).
5. Build one `DRAFT` / `GENERATED` invoice per member (qty from attendance; zero-attendance still yields qty `0`).
6. Bulk insert, skipping existing non-cancelled generated invoices for same member + period.

## Related

- [[State-Machine-Classroom-Invoice]]
- [[State-Machine-Attendance]]
- [[State-Machine-Payment-Plan]]
