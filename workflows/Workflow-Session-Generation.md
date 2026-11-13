# Workflow: Session generation

**Kind:** fat job / use case (also query side-effect)  
**Code:** `ClassroomSessionGenerationServiceImpl`, `ClassroomSessionGenerationJob`

## Triggers

- Cron job (monthly, 7th) — generates **next calendar month**
- `_Dev` management endpoint
- `queryClassroomSessions` when both `sessionDate` gte and lte are set → generate for that window, then query

## Steps

1. Resolve ACTIVE classrooms (job: all; query path: one classroom).
2. Load schedule recurrences active for the date window (`deletedDate` null / overlapping window).
3. Expand each recurrence RRULE into concrete dates in `[start, end]`.
4. Build `OPEN` / `SCHEDULE` sessions (`generatedBy` = recurrence id).
5. Bulk insert, ignoring duplicates.

## Related

- [[State-Machine-Classroom-Session]]
- [[State-Machine-Schedule-Recurrence]]
