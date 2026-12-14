# Use cases

Server paths are relative to `src/server/`. Client paths are relative to `src/client/`.

## Actors

| Actor | Where it exists in the code |
|---|---|
| **Chief editor** | `chief_editors` auth collection; every `/api/jserd/monitoring` route needs this auth (`internal/monitoring/monitoring.go`). |
| **Administrator account** | PocketBase `_superusers`; the only actor that can create a manual collection request (`manual_collection.go`, `checkManualRequest`). |
| **Scheduler** | PocketBase cron jobs `ojs-collection` and `email-delivery-worker` (`main.go`, `ojs_collection.go`). |
| **OJS** | External system: report exports, REST API and participant grid (`internal/ojs`). |
| **Email recipient** | An associate editor or reviewer with an email address (`recipients`); receives notification emails and the one-time welcome email (`internal/email`, `internal/notifications`). |
| **Chief editor (as email receiver)** | Receives the editorial summary (FR05), resolved from the OJS chief editor group and `editorial_recipients` (`internal/editorial/recipients.go`, `ojs_chief_editors.go`). |

## Diagram

```mermaid
flowchart LR
    CE([Chief editor])
    SU([Administrator account])
    SCH([Scheduler])

    subgraph SYS[JSERD Monitoring]
        UC1[Sign in to the dashboard]
        UC2[Reset password]
        UC3[Browse the work list and queues, and search submissions]
        UC4[View submission detail and activity]
        UC5[View associate editor frequencies]
        UC6[Add a note]
        UC7[Manage conferences]
        UC8[Associate a conference or remove it]
        UC9[Mute or unmute a submission]
        UC10[Mark up to date]
        UC11[Send back to the work list]
        UC12[Request a manual collection]
        UC13[Run a cycle]
        UC14[Send notification emails]
        UC15[Send the editorial summary]
    end

    OJS([OJS])
    REC([Email recipient])
    CEM([Chief editor as email receiver])

    CE --- UC1 & UC2 & UC3 & UC4 & UC5 & UC6 & UC7 & UC8 & UC9 & UC10 & UC11
    SU --- UC12
    SCH --- UC13 & UC14
    UC12 -. includes .-> UC13
    UC13 -. includes .-> UC15
    UC13 --- OJS
    UC14 --- REC
    UC15 --- CEM
```

## Use case descriptions

| # | Use case | Actor | Description | Code |
|---|---|---|---|---|
| UC1 | Sign in to the dashboard | Chief editor | Signs in with a chief editor account (NFR02). The administrator account cannot sign in to the dashboard. | client `src/lib/api.ts` (`restoreSession`), `authWithPassword`; |
| UC2 | Reset password | Chief editor | Requests a reset email and sets a new password on the `/reset-password` page. | client `collection("chief_editors").requestPasswordReset`, `confirmPasswordReset`; server `reset_password_routes.go` |
| UC3 | Browse the work list and queues, and search submissions | Chief editor | Lists submissions per queue (work list, Up to date, Muted, Archived) with sort, filters and free-text search on id and title, plus `editor:` terms that filter by editor (`internal/monitoring/search_terms.go`). | `GET /api/jserd/monitoring/submissions` (`internal/monitoring/monitoring.go`); client `loadSubmissionPage`, `loadSideScreen` |
| UC4 | View submission detail and activity | Chief editor | Shows one submission, its findings, and the notification activity for it. | `GET .../submissions/{id}`, `GET .../submissions/{id}/activity` |
| UC5 | View associate editor frequencies | Chief editor | Shows an aggregate per associate editor over the listed submissions. | `GET .../aggregates/editors`; client `loadEditorFrequencies` |
| UC6 | Add a note | Chief editor | Appends a note to the submission journal. The journal is append-only. | `POST .../submissions/{id}/journal`; client `appendJournalEntry` |
| UC7 | Manage conferences | Chief editor | Creates, renames or deletes a conference. | client `saveConference`, `removeConference` (`conferences` collection) |
| UC8 | Associate a conference or remove it | Chief editor | Associates a submission with a conference, which mutes it (FR07). Removing the conference clears it and unmutes the submission in one step. | client `saveTracking`, `setMuted` (`submission_tracking`) |
| UC9 | Mute or unmute a submission | Chief editor | Keeps a submission off the work list. The system still collects it and computes its findings. | client `setMuted`; server hook `internal/monitoring/hooks.go` (`stampMutedDigest`) |
| UC10 | Mark up to date | Chief editor | Sets a submission aside until the hash of its finding kinds changes (FR07). Writes tracking and a journal entry in one transaction. | `POST .../submissions/{id}/up-to-date`; client `markUpToDate` |
| UC11 | Send back to the work list | Chief editor | Returns an up-to-date submission to the work list. | `POST .../submissions/{id}/send-back-to-work`; client `sendBackToWork` |
| UC12 | Request a manual collection | Administrator account | Creates a confirmed `manual_collection_requests` record in the admin panel. Can force the editorial summary with `send_digest`. | `manual_collection.go` |
| UC13 | Run a cycle | Scheduler (or UC12) | Collects from OJS, enriches, stores snapshot and events, creates pending notifications, computes findings, refreshes the dashboard, checks the summary schedule. | `internal/editorial/coordinator.go` (`RunCycle`) |
| UC14 | Send notification emails | Scheduler | Sends each pending notification email (R1 to R8, R16) and the one-time welcome email to email recipients. | `internal/email/worker.go` (`RunDue`) |
| UC15 | Send the editorial summary | Cycle (UC13) | Sends the findings that stand now to the chief editors (FR05), when the schedule is due or forced. | `internal/editorial/delivery.go`, `delivery_pipeline.go` |
