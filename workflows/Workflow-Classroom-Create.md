# Workflow: Classroom create

**Kind:** client chain (optional banner) + fat endpoint  
**Code:** `ClassroomManagementService`, `ClassroomRecordService`

## Steps

1. *(If setting banner)* run [[Workflow-Public-File-Upload]] steps 1–2; keep `bannerKey`.
2. Client `POST` create classroom (`name`, optional `bannerKey`, optional base payment plan).
3. Insert classroom with status **ACTIVE** (not taken from command).
4. Default base plan if omitted: `PER_SESSION`, amount `0`.
5. If `bannerKey` present → `confirmPublicFileUpload`.

## Related

- [[Workflow-Public-File-Upload]]
- [[Workflow-Set-Base-Payment-Plan]]
- [[State-Machine-Classroom]]
