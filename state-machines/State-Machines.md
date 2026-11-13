# State machines

Lifecycle models in the API. Some use an explicit `status` enum; others are **implicit** (null vs set field, storage location).

## Explicit (`status` / enum)

| Machine | States | Page |
|---|---|---|
| Classroom invoice | DRAFT → APPROVED → COMPLETED; cancel from DRAFT\|APPROVED | [[State-Machine-Classroom-Invoice]] |
| Classroom session | OPEN → COMPLETED \| CANCELLED | [[State-Machine-Classroom-Session]] |
| Classroom member | ACTIVE ↔ REMOVED | [[State-Machine-Classroom-Member]] |
| Classroom | ACTIVE, ARCHIVED | [[State-Machine-Classroom]] |
| Session attendance | ATTENDED, ABSENT, UNSET | [[State-Machine-Attendance]] |

## Implicit (field-driven)

| Machine | Signal | Page |
|---|---|---|
| Member payment plan | `effectiveTo` null = current; set = closed | [[State-Machine-Payment-Plan]] |
| Schedule recurrence | `deletedDate` null = live; set = soft-deleted | [[State-Machine-Schedule-Recurrence]] |
| Public file object | landing zone → public store (after confirm) | [[State-Machine-Public-File]] |

## Not lifecycle machines

Classification enums only: `ClassroomInvoiceType`, `ClassroomSessionType`, `ClassroomMemberRole`, `PaymentPlanType`, `RecurrenceFrequency`, line/payment enums, `CloudMode`.
