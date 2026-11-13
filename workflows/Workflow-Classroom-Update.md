# Workflow: Classroom update

**Kind:** client chain (optional banner) + fat endpoint  
**Code:** `ClassroomManagementService`

## Steps

1. *(If changing banner)* run [[Workflow-Public-File-Upload]] steps 1–2; keep `bannerKey`.
2. Client updates classroom (`name`, optional `bannerKey`).
3. Persist name (and banner key if provided). Omitting `bannerKey` leaves existing banner and skips storage confirm.
4. If `bannerKey` present → `confirmPublicFileUpload`.

## Related

- [[Workflow-Public-File-Upload]]
- [[Workflow-Classroom-Create]]
