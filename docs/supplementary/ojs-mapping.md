# OJS to internal data mapping

All paths are relative to `src/server/`. A reference `file:line` points to the line that reads the value.

## Targeted OJS version

The paper targets **OJS 3.2.1** (NFR01). The code itself has no version check.

> **Warning.** This mapping is fixed to the OJS report column names and REST field names below. A change
> in an OJS report column (name, spelling, spacing) or in a REST API field breaks this mapping. The
> normalizer rejects a report that lacks a required column (`internal/normalizer/csv.go:59`,
> `missingColumnError`), and the client rejects a report without its required header
> (`internal/ojs/reports.go`, `requiredHeaders`). An optional column that disappears gives an empty
> value with no error.

## Data flow

```mermaid
flowchart LR
    subgraph OJS
        A[Articles report<br/>ArticleReportPlugin]
        R[Reviews report<br/>ReviewReportPlugin]
        V[Views report<br/>ViewReportPlugin]
        S[REST GET submissions]
        D[REST GET submissions/id]
        G[Stage participant grid]
        U[REST GET users]
    end
    A --> N[normalizer.NormalizedCycle]
    R --> N
    V --> N
    S --> N
    D -->|enrichment stages| N
    G -->|copyeditor| N
    N --> SN[(snapshots.payload)]
    N --> RC[(recipients)]
    N --> EV[(events)]
    SN --> OS[(ojs_submissions)]
    SN --> EF[(editorial_findings)]
    U --> CE[Editorial summary recipients]
    G -->|associate editors| NT[notification targets]
```

The reports are downloaded from `management/tools/report?pluginName=<plugin>`
(`internal/ojs/reports.go:17-19`, `reportURL`). The REST base is `<context>/api/v1/`
(`internal/ojs/resturl.go:14`). The whole `NormalizedCycle` is stored as the JSON file
`snapshots.payload` (`internal/state/cycle_persist.go`, `recordSucceededCycle`).

## 1. Articles report (`ArticleReportPlugin`) → `normalizer.Submission`

Required columns: `Submission ID`, `Title`, `Abstract`, `Status`, `URL`, `Date submitted`, `Last modified`
(`internal/normalizer/articles.go:9`).

| CSV column | Internal field | Parser | Later use |
|---|---|---|---|
| `Submission ID` | `Submission.OJSSubmissionID` | `internal/normalizer/articles.go:44` | key of `ojs_submissions.ojs_submission_id`, `submission_tracking`, `submission_journal`; `events.entity_key` for submission events |
| `Title` | `Submission.Title` | `internal/normalizer/articles.go:50` | `ojs_submissions.title`; event payload `title` (`internal/state/event_enrichment.go:91`) |
| `Abstract` | `Submission.AbstractText` | `internal/normalizer/articles.go:51` | snapshot only |
| `Status` | `Submission.Status` | `internal/normalizer/articles.go:52` | `ojs_submissions.status`; `Copyediting` check for R16 (`internal/events/copyediting.go`) |
| `URL` | `Submission.URL` | `internal/normalizer/articles.go:53` | event payload `ojs_url` (`internal/state/event_enrichment.go:92`) |
| `DOI` | `Submission.DOI` | `internal/normalizer/articles.go:54` | snapshot only |
| `Date submitted` | `Submission.DateSubmitted` | `internal/normalizer/articles.go:55` | `editorial_findings.date_submitted` |
| `Last modified` | `Submission.LastModified` | `internal/normalizer/articles.go:56` | dashboard evidence |
| `Given Name (Author N)`, `Family Name (Author N)`, `ORCID iD (Author N)`, `Country (Author N)`, `Affiliation (Author N)`, `Email (Author N)`, `Homepage URL (Author N)`, `Bio Statement (e.g., department and rank) (Author N)` | `Submission.Authors[]` | `internal/normalizer/articles.go:70-77` | snapshot only |
| `Given Name (Editor N)`, `Family Name (Editor N)`, `ORCID iD (Editor N)`, `Email (Editor N)` | `Submission.Editors[]` (associate editor) | `internal/normalizer/articles.go:91-94` | `recipients` (name, email, `is_editor`) via `internal/state/recipients.go:19-29` |
| `Editor Decision M  (Editor N)`, `Date decided M  (Editor N)` (two spaces before the parenthesis) | `Editor.Decisions[]` | `internal/normalizer/articles.go:112-113`, column names in `internal/normalizer/articles_columns.go:98-104` | decision history on the dashboard |

## 2. Reviews report (`ReviewReportPlugin`) → `normalizer.ReviewAssignment`

Required columns: `Stage`, `Round`, `Submission ID`, `Reviewer`, `Date Assigned`
(`internal/normalizer/reviews.go:9`). Key: `Submission ID|Stage|Round|Email|Date Assigned`
(`internal/normalizer/reviews.go:72`).

| CSV column | Internal field | Parser | Later use |
|---|---|---|---|
| `Submission ID` | `SubmissionID` | `internal/normalizer/reviews.go:45` | review round key in `diff` |
| `Stage` | `Stage` | `internal/normalizer/reviews.go:50` | assignment key, review round key |
| `Round` | `Round` | `internal/normalizer/reviews.go:51` | assignment key, review round key; joins with REST `round` |
| `Submission Title` | `SubmissionTitle` | `internal/normalizer/reviews.go:52` | event payload `title` (`internal/state/event_enrichment.go:76`) |
| `Reviewer` | `ReviewerUsername` | `internal/normalizer/reviews.go:54` | Reviewer identity in `recipients`; `target_key` of reviewer events |
| `Given Name` | `ReviewerGivenName` | `internal/normalizer/reviews.go:55` | `recipients.name` |
| `Family Name` | `ReviewerFamilyName` | `internal/normalizer/reviews.go:56` | `recipients.name` |
| `Email` | `ReviewerEmail` | `internal/normalizer/reviews.go:57` | `recipients.email`; assignment key |
| `Date Assigned` | `DateAssigned` | `internal/normalizer/reviews.go:58` | assignment key |
| `Date Notified` | `DateNotified` | `internal/normalizer/reviews.go:59` | snapshot only |
| `Date Confirmed` | `DateConfirmed` | `internal/normalizer/reviews.go:60` | R1 accepted; R2/R6 guard |
| `Date Completed` | `DateCompleted` | `internal/normalizer/reviews.go:61` | R3, R4; R7/R8 guard |
| `Date Acknowledged` | `DateAcknowledged` | `internal/normalizer/reviews.go:62` | snapshot only |
| `Date Reminded` | `DateReminded` | `internal/normalizer/reviews.go:63` | snapshot only |
| `Response Due Date` | `ResponseDueDate` | `internal/normalizer/reviews.go:64` | R2, R6 |
| `Response Overdue Days` | `ResponseOverdueDays` | `internal/normalizer/reviews.go:65` | snapshot only |
| `Review Due Date` | `ReviewDueDate` | `internal/normalizer/reviews.go:66` | R7, R8 |
| `Review Overdue Days` | `ReviewOverdueDays` | `internal/normalizer/reviews.go:67` | snapshot only |
| `Declined` (`Yes` = true) | `Declined` | `internal/normalizer/reviews.go:68` | R1 rejected (only a false → true change counts) |
| `Unconsidered` (`Yes` = true) | `Unconsidered` | `internal/normalizer/reviews.go:69` | snapshot only |

The code does not copy `Recommendation`, `Comments On Submission`, `ORCID iD`, `Country` or `Affiliation`
from this report (comment at `internal/normalizer/reviews.go:41-43`).

## 3. Views report (`ViewReportPlugin`) → `normalizer.ViewMetric`

Required columns: `Article ID`, `Article Title`, `Issue`, `Date Published`, `Abstract Views`,
`Total Galley Views` (`internal/normalizer/views.go:9`).

| CSV column | Internal field | Parser |
|---|---|---|
| `Article ID` | `ArticleID` | `internal/normalizer/views.go:38` |
| `Article Title` | `Title` | `internal/normalizer/views.go:44` |
| `Issue` | `Issue` | `internal/normalizer/views.go:45` |
| `Date Published` | `DatePublished` | `internal/normalizer/views.go:46` |
| `Abstract Views` | `AbstractViews` | `internal/normalizer/views.go:47` |
| `Total Galley Views` | `TotalGalleyViews` | `internal/normalizer/views.go:48` |
| every column after `Total Galley Views` | `GalleyViews[column]` | `internal/normalizer/views.go:52-53` (`discoverGalleyColumns`) |

The view metrics are stored in the snapshot. No rule reads them.

## 4. REST API fields

| Endpoint | JSON field | Internal field | Parser |
|---|---|---|---|
| `GET submissions?count&offset` | `items[].id` | `Submission.OJSSubmissionID` (join key) | `internal/ojs/submissions.go:71`, `:86` |
| | `items[].submissionProgress` | `Submission.SubmissionProgress` (R16 needs 0) | `internal/ojs/submissions.go:72`; applied at `internal/collector/live_submissions.go:99` |
| | `items[].dateLastActivity` | `Submission.DateLastActivity` | `internal/ojs/submissions.go:73`; applied at `internal/collector/live_submissions.go:110` |
| | `itemsMax` | paging | `internal/ojs/submissions.go:75` |
| `GET submissions/{id}` | `stageId`, `status` | copyediting check (stage 4, status 1) | `internal/ojs/submission_detail.go:16-17`, `:29` |
| | `reviewRounds[].round`, `reviewRounds[].statusId` | `Submission.RevisionPending` (statusId 1 or 2 = pending; R5) | `internal/ojs/reviewstate.go:36-37`, `:61`; set at `internal/editorial/enrichment.go:38` |
| | `reviewAssignments[].statusId`, `.round` | `ReviewAssignment.RoundHasOverdueResponse` (statusId 4; R2) | `internal/ojs/reviewstate.go:18-19`, `:88`; set at `internal/editorial/response_overdue_enrichment.go:41` |
| | `reviewAssignments[].statusId`, `.round`, `.due` | `ReviewAssignment.ReviewDueWindowSuperseded` (statusId 7 to 10 = resolved; R7/R8) | `internal/ojs/reviewstate.go:18-20`, `:125`; set at `internal/editorial/review_due_enrichment.go:43` |
| | `reviewAssignments[].statusId`, `.round` | `Submission.ActiveReviewers` (excludes statusId 1, 4, 10) | `internal/ojs/active_reviewers.go:12`; set at `internal/editorial/active_reviewers_enrichment.go:28` |
| `GET users?count&offset` | `items[].fullName`, `items[].email`, `items[].groups[].id`, `items[].groups[].name`, `itemsMax` | chief editor recipients of the editorial summary (matched by `OJS_CHIEF_EDITOR_GROUP_ID` or `_NAME`) | `internal/ojs/users.go:9-23`; used at `internal/editorial/ojs_chief_editors.go:34-65` |

## 5. Stage participant grid (HTML inside JSON)

| Endpoint | Field | Internal field | Parser |
|---|---|---|---|
| `$$$call$$$/grid/users/stage-participant/stage-participant-grid/fetch-grid` | JSON `status`, `content` (HTML) | grid markup | `internal/ojs/copyediting.go:13-16`, `:44-48` |
| same, stage 4 | category label `copyeditor` or `editor de texto` with participants | `Submission.CopyeditorAssigned` (R16) | `internal/ojs/copyediting_grid.go:29`, `:56-57`; set at `internal/editorial/copyediting_enrichment.go:30` |
| same, any stage | participant names in the configured group | associate editor keys for notification targets | `internal/ojs/assigned_editors.go:13-25`; used at `internal/notifications/editor_roles.go:39` |
