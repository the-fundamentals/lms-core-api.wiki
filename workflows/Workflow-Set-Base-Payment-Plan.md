# Workflow: Set classroom base payment plan

**Kind:** fat endpoint  
**Code:** `ClassroomManagementService`, `ClassroomMemberPaymentPlanService#applyClassroomBaseToActiveStudents`

## Steps

1. Client sets classroom base plan (`type`, `amount`). Omitted type → `PER_SESSION`.
2. Update classroom base fields.
3. **If type or amount changed:** for each ACTIVE `STUDENT` whose current plan still has `fromClassroomBase=true`:
   - Close current open plan (`effectiveTo = now`)
   - Insert new plan copied from classroom base (`fromClassroomBase=true`, `effectiveTo=null`)
4. Unchanged base → no member plan rewrites.

## Related

- [[State-Machine-Payment-Plan]]
- [[Workflow-Add-Members]]
