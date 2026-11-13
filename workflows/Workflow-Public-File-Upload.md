# Workflow: Public file upload

**Kind:** client API chain  
**Code:** `StorageService`, `StorageController`

## Steps

1. Client calls `POST /private/storage` with `isPublic: true` → landing-zone presigned `uploadUrl` + `objectKey` (`public/{uuid}`).
2. Client `PUT`s the file bytes to `uploadUrl` (landing bucket).
3. Client submits `objectKey` on a domain write (`avatarKey`, `bannerKey`, …).
4. Domain service calls `confirmPublicFileUpload` → copy landing → permanent public store → best-effort delete landing object.

## Notes

- Confirm is idempotent if the object is already in the public store.
- Confirm must **not** run inside a DB transaction (`Propagation.NEVER`).
- Private confirm is not implemented yet.

## Related

- [[Workflow-Account-Profile-Upsert]]
- [[Workflow-Classroom-Create]]
- [[Workflow-Classroom-Update]]
- [[State-Machine-Public-File]]
