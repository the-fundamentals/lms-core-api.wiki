# Workflows

Multi-step flows only: either a **client API chain** (several calls in order) or a **fat endpoint/job** that orchestrates multiple side effects.

Simple CRUD and single status flips (approve invoice, cancel session, etc.) live under [[State-Machines]], not here.

| Workflow | Kind | Page |
|---|---|---|
| Public file upload | Client chain | [[Workflow-Public-File-Upload]] |
| Account profile upsert | Chain + fat endpoint | [[Workflow-Account-Profile-Upsert]] |
| Classroom create | Chain + fat endpoint | [[Workflow-Classroom-Create]] |
| Classroom update | Chain + fat endpoint | [[Workflow-Classroom-Update]] |
| Set base payment plan | Fat endpoint | [[Workflow-Set-Base-Payment-Plan]] |
| Add / reactivate members | Fat endpoint | [[Workflow-Add-Members]] |
| Session generation | Fat job / use case | [[Workflow-Session-Generation]] |
| Invoice generation | Fat job / use case | [[Workflow-Invoice-Generation]] |
