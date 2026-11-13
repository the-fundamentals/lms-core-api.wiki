# Workflow: Add / reactivate classroom members

**Kind:** fat endpoint  
**Code:** `ClassroomMemberServiceImpl#createClassroomMembers`

## Steps

1. Client submits batch of `{ accountId, role }` for a classroom.
2. Reject duplicate account IDs in the request; require all accounts to exist.
3. Per account:
   - **Existing + REMOVED** → reactivate (`ACTIVE`, clear `removedDate`), refresh snapshot fields from profile
   - **Existing + ACTIVE** → update role / snapshot fields
   - **New** → insert `ACTIVE` member (email/name/avatar copied from profile at write time)
4. For **newly inserted STUDENT**s only → insert base payment plan from classroom (`fromClassroomBase=true`).
5. Bump classroom `numberOfMembers` by net newly-active count.

## Notes

- Avatar on member is a create/upsert-time copy; not kept in sync when profile avatar changes later.
- Reactivated students do **not** automatically get a new base plan in this path (only fresh inserts).

## Related

- [[State-Machine-Classroom-Member]]
- [[State-Machine-Payment-Plan]]
- [[Workflow-Set-Base-Payment-Plan]]
