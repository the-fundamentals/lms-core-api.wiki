# Workflow: Account profile upsert

**Kind:** client chain + fat endpoint  
**Code:** `AccountProfileService`

## Steps

1. *(If setting avatar)* run [[Workflow-Public-File-Upload]] steps 1–2; keep `avatarKey`.
2. Client calls profile update with names + `avatarKey` and Cognito `X-ID-Token`.
3. Endpoint validates ID token `sub` matches access-token user; email from ID token.
4. Insert or update `AccountProfile`.
5. `confirmPublicFileUpload` for `avatarKey` (landing → public).

## Related

- [[Workflow-Public-File-Upload]]
- [[State-Machine-Public-File]]
