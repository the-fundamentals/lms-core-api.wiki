# State machine: Public file object (implicit)

**Implicit** — object location in S3 (landing vs permanent public store). No DB status row for the object itself; domain entities hold the `objectKey`.

## States

| Implicit state | Signal |
|---|---|
| **Unissued** | No key yet |
| **Landing** | Key issued; bytes PUT to landing zone; not yet confirmed |
| **Public** | After `confirmPublicFileUpload` (copy to public store; landing delete best-effort) |

## Transitions

```
getPresignedUploadUrl(isPublic) ──► Landing (key reserved)
client PUT ──► Landing (bytes present)
confirmPublicFileUpload ──► Public
```

Confirm is idempotent if already in public store.

## Related workflows

- [[Workflow-Public-File-Upload]]
- [[Workflow-Account-Profile-Upsert]]
- [[Workflow-Classroom-Create]]
- [[Workflow-Classroom-Update]]
