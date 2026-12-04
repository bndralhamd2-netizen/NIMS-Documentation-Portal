# NIMS Documentation Portal — System Architecture (Draft)

**Status:** Initial design draft  
**Repository:** `bndralhamd2-netizen/NIMS-Documentation-Portal`  
**Purpose:** Define the target architecture before implementation. This document describes a proposed design, not implemented functionality.

## 1. Product goal

Provide one shared interface for the NIMS team to manage work items, record execution, upload files once, and have each file routed to its appropriate destination. The portal should connect task records, source-code versions, evidence, and review decisions.

The existing NIMS-WBS website and its Google Sheets records remain operational during development. The new portal must be built and tested independently. No production migration or replacement is authorized by this draft.

## 2. Core design principles

1. **One operational interface:** team members should not need to manually distribute the same task information across multiple services.
2. **One authoritative application database:** task definitions, users, memberships, execution records, review decisions, file metadata, and integration status belong in the portal database.
3. **Right data, right destination:** source code and text-based project assets go to GitHub; evidence and large/binary supporting files go to Google Drive; structured operational records stay in the application database.
4. **Traceability:** every task, execution record, upload, review, and code revision must have stable identifiers and timestamps.
5. **No false success:** a workflow is complete only after the destination confirms the operation. Partial failures must be visible and recoverable.
6. **Least privilege:** integrations use narrowly scoped credentials held only by the backend.
7. **Preserve the legacy system:** the current NIMS-WBS system is read/compare-only during the initial build unless a later migration plan is explicitly approved.

## 3. Proposed high-level architecture

```text
Team Members / Reviewers / Supervisor
                 |
                 v
          Web Application
       (Portal UI / Frontend)
                 |
                 v
          Backend API
     /          |           \
    v           v            v
Application  Integration   Background
Database     Services      Job Worker
    |         /     \          |
    |        v       v         |
    |     GitHub   Google Drive|
    |        \       /         |
    |         v     v          |
    +---- File & Task Workflow-+
                 |
                 v
       Audit Log / Status View
```

The frontend communicates with the backend only. The backend enforces authorization, validates files, records metadata, and calls external services. Browser code must never contain GitHub tokens, Google credentials, or database secrets.

## 4. Main application modules

- **Dashboard:** project status, task progress, pending reviews, recent activity, and integration failures.
- **WBS / Task Management:** task hierarchy, IDs, descriptions, dependencies, owners, acceptance criteria, and status.
- **Execution Records:** work description, actual outcome, work date, test result, and links to related artifacts.
- **Upload & Classification:** multi-file upload, suggested file category, user confirmation, validation, and routing.
- **Evidence Explorer:** Drive folders and files associated with tasks, including evidence identifiers and verification notes.
- **Source Control Explorer:** repository, path, branch, commit SHA, and links to task-related source changes.
- **Task README Index:** generated task index linking the task record, source paths/commit, test results, and evidence.
- **Review & Approval:** reviewer comments, requested changes, verification outcome, and supervisor approval where required.
- **Team & Access Management:** accounts, project membership, and role assignments.
- **Integration Settings:** connection status and authorized repositories/Drive locations, visible only to administrators.
- **Audit & Activity:** who performed each important action, when, what changed, and whether external operations succeeded.

## 5. Data ownership and external destinations

| Information | Authoritative location | Purpose of other services |
|---|---|---|
| Tasks, users, roles, execution records, reviews | Portal database | Google Sheets may receive reports/exports |
| Source code and version history | GitHub | Portal stores repository/path/commit references |
| Screenshots, test reports, evidence, large attachments | Google Drive | Portal stores metadata, IDs, and links |
| Task navigation index | Generated `README.md` in the agreed task location | Portal stores generation status and link |
| Historical legacy records | Existing Google Sheets until migration is approved | Import only after reconciliation and backup |

Do not store passwords, access tokens, or service-account secrets in GitHub, task README files, evidence folders, or frontend environment variables.

## 6. File intake and routing workflow

1. A signed-in member selects a task and uploads one or more files.
2. The backend creates an upload batch and records each file as **Received**.
3. Validate file size, extension, MIME type, filename, and allowed destination. Reject unsafe or unsupported files.
4. Suggest a category (for example: Source Code, Screenshot, Test Result, Evidence, or Documentation). The member can correct the suggestion before submission.
5. Create a routing plan showing the destination and intended repository path or Drive folder.
6. After confirmation, process each destination operation and record its external ID, URL, checksum where appropriate, and result.
7. Update the task index/README only after the required artifact links are confirmed.
8. Mark each file **Completed**, **Partially Failed**, or **Failed**. Provide retry for failed steps without duplicating successful uploads.
9. Show the final outcome to the user and retain an audit event.

A file must not be marked successfully archived merely because it was accepted by the browser or stored temporarily by the backend.

## 7. Reliability and duplicate prevention

- Use a persistent job/outbox table for external operations so temporary outages do not lose work.
- Give each upload operation an idempotency key.
- Track per-file states such as Received, Validated, Awaiting Confirmation, Queued, Uploading, Completed, Failed, and Retry Scheduled.
- Store GitHub commit SHA and Drive file ID after successful writes.
- Retry transient failures with bounded backoff; do not retry permanent validation or permission failures blindly.
- Keep a clear record when one destination succeeds and another fails.
- Never silently overwrite an existing GitHub path or Drive artifact. Define explicit versioning/replacement behavior first.

## 8. Initial roles (proposed)

- **Project Admin:** manage project settings, members, integrations, and task structure.
- **Team Member:** view assigned tasks, submit execution records, and upload artifacts.
- **Reviewer:** inspect execution records and evidence, request changes, and record verification.
- **Supervisor:** view project progress and perform the agreed approval action.

Role names and permissions must be confirmed with the team. Execution and approval should be separate permissions. User identity must come from authenticated accounts, not a free-text name field.

## 9. Security and privacy requirements

- Backend-only secrets; use a secure secret store or deployment environment configuration.
- OAuth or an appropriately scoped GitHub App installation for repository access.
- Google OAuth/service integration with access limited to the designated project Drive location.
- HTTPS for all deployed traffic.
- Server-side authorization on every task, file, and review operation.
- File validation and safe download handling.
- Audit logs for authentication-sensitive and data-changing operations.
- Backups and a tested restore procedure for the portal database.
- No credentials or real personal data in sample data, screenshots, commits, or test fixtures.

## 10. Proposed implementation sequence

1. Confirm requirements, roles, task lifecycle, and file categories.
2. Inspect the legacy NIMS-WBS fields and existing records; document the mapping without modifying them.
3. Select the technology stack and hosting approach based on the team's environment and maintenance capacity.
4. Design the database schema and API contracts.
5. Build authentication, project membership, and task management.
6. Build execution records, upload intake, and audit history.
7. Integrate GitHub in a test repository and verify commits/updates.
8. Integrate Google Drive in a test folder and verify uploads/links.
9. Generate task README indexes and add retry/reconciliation behavior.
10. Test with synthetic/sample tasks and a small team pilot.
11. Prepare a backup, migration, reconciliation, and rollback plan.
12. Consider replacing the legacy portal only after explicit team approval and successful acceptance testing.

## 11. Decisions still open

These decisions must be made before implementation; this draft does not assume answers:

- Frontend framework and backend language/framework.
- Database engine and hosting location.
- Deployment platform and domain.
- Team authentication method and whether all members have individual GitHub accounts.
- Whether source code is stored in one central repository or in multiple project repositories.
- GitHub branch and pull-request policy.
- Google Drive ownership model and target shared-drive/folder.
- Maximum upload sizes and allowed file types.
- Exact task lifecycle and approval rules.
- Whether Google Sheets is export-only or also receives a synchronized reporting view.
- Data retention, backup frequency, and recovery objectives.

## 12. Acceptance criteria for the first usable release

- A team member can sign in and see only permitted project data.
- An administrator can create and assign a WBS task.
- A member can record execution against that task.
- A member can upload multiple files and confirm their proposed categories and destinations.
- The portal reports the real result of each GitHub/Drive operation.
- Successful artifacts are linked to the correct task with stable external IDs.
- Failed operations can be retried without duplicating successful artifacts.
- A task README index links to the correct source revision and evidence.
- Reviewers can record verification separately from execution.
- The audit history identifies the actor, action, time, and outcome.
- The legacy portal and its existing records remain unchanged during the pilot.
