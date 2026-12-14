# State machines

## (a) The cycle lifecycle

One cycle is one call to `editorial.Coordinator.RunCycle`. Two triggers start it:

- **Scheduled:** the PocketBase cron job `ojs-collection`, on the `OJS_COLLECTION_CRON` expression (`ojs_collection.go`, `main.go`).
- **Manual:** the administrator account creates a `manual_collection_requests` record with `confirmed = true` (`manual_collection.go`).

```mermaid
stateDiagram-v2
    [*] --> Triggered : cron "ojs-collection" (source = scheduled)
    [*] --> Triggered : manual request running (source = manual)
    Triggered --> Conflict : lock is held (TryLock fails)
    Conflict --> [*] : ErrRunConflict
    Triggered --> Collecting : lock acquired
    Collecting --> Aborted : Collect returns error (collector status "failed")
    Collecting --> PreProcessEnrichment : collector status "succeeded"
    PreProcessEnrichment --> Aborted : stage error
    PreProcessEnrichment --> Processing
    Processing --> Aborted : ProcessCycle error
    Processing --> CreatingPending : cycle, snapshot, events and rule matches stored in one transaction
    CreatingPending --> Publishing : error is kept, does not stop the cycle
    state Publishing {
        [*] --> Pruning
        Pruning --> Evaluating : prune error is only logged
        Evaluating --> StoringFindings : Enrichers run, then Evaluator.Evaluate
        StoringFindings --> RefreshingDashboard : ReplaceFindings
        RefreshingDashboard --> SummaryStep : OnFindingsReady
        SummaryStep --> [*] : applySchedule, or forceSummary when send_digest
    }
    Publishing --> Aborted : any step error
    Publishing --> Done
    Done --> [*] : returns CycleID (and the kept pending error, if any)
    Aborted --> [*] : returns error
```

| Transition | Code |
|---|---|
| Cron trigger, conflict ignored in the log | `ojs_collection.go` (`registerCollectionJob`) |
| Manual trigger | `manual_collection.go` (`registerManualCollectionHooks`, `executeManualRequest`) |
| Lock / Conflict | `internal/editorial/coordinator.go` (`RunCycle`, `ErrRunConflict`) |
| Collecting: status `succeeded` / `failed` | `internal/collector/collector.go` (`Run`), `internal/collector/live.go`, `internal/collector/fixtures.go` |
| PreProcessEnrichment (R2, R7/R8 inputs) | `internal/editorial/coordinator.go` (`enrichAndProcess`) |
| Processing | `internal/state/store.go` (`ProcessCycle`), `internal/state/cycle_persist.go`, `internal/state/event_store.go` |
| CreatingPending | `internal/editorial/coordinator.go` (`createPending`) → `internal/notifications/service.go` (`CreatePending`) |
| Pruning, Evaluating, StoringFindings, RefreshingDashboard | `internal/editorial/findings_publish.go` |
| SummaryStep | `internal/editorial/summary_schedule.go`, `summary_schedule_send.go`, `summary_schedule_forced.go` |
| Deliver the editorial summary | `internal/editorial/delivery.go`, `internal/editorial/delivery_pipeline.go` |

**Recorded statuses.**

- `collection_cycles.status` is `succeeded` or `failed` (`internal/collector/collector.go`, `CycleStatusOK`, `CycleStatusFailed`). `state.ProcessCycle` can store a failed cycle without a snapshot (`recordFailedCycle`). But `Coordinator.collectAndProcess` returns as soon as `Collect` returns an error, and the collector always returns an error with a failed status. So on the coordinator path, only succeeded cycles reach `collection_cycles`. A failed collection appears only as the returned error, in the log or in `manual_collection_requests.sanitized_error`.
- A cycle as a whole has no status column. The person who operates the tool sees its outcome through `manual_collection_requests.status` (below).

**Notification email delivery is not part of the cycle.** A separate cron job,
`email-delivery-worker` on `EMAIL_WORKER_CRON`, calls `email.Worker.RunDue` (`main.go`, `email_delivery.go`).

### Summary step (forward-only schedule)

```mermaid
stateDiagram-v2
    [*] --> CheckDue : applySchedule
    CheckDue --> ScheduleForward : no stored next_summary_due_at
    CheckDue --> [*] : due date is in the future
    CheckDue --> CheckStale : due date is at or before now
    CheckStale --> ScheduleForward : next occurrence after due is also past (stale)
    CheckStale --> Deliver : otherwise
    Deliver --> ScheduleForward
    ScheduleForward --> [*] : store next occurrence after now
    [*] --> ForcedDeliver : forceSummary (send_digest = true)
    ForcedDeliver --> [*] : now is after this week's scheduled instant
    ForcedDeliver --> ScheduleForward : now is before this week's instant (dismisses it)
```

Code: `internal/editorial/summary_schedule.go` (`applySchedule`), `summary_schedule_send.go`
(`sendIfNotStale`, `scheduleForward`), `summary_schedule_forced.go` (`forceSummary`). The stored value is
`editorial_schedule.next_summary_due_at`.

## (b) The review state machine

### Review assignment states, as read from OJS

The Reviews CSV export gives one row per review assignment (`internal/normalizer/reviews.go`). The key of
an assignment is `SubmissionID|Stage|Round|Email|Date Assigned`. The code does not store a state field. It
derives the state from three columns:

| State (name used in the code's transition strings) | Condition on the normalized row |
|---|---|
| pending | `DateConfirmed` empty, `DateCompleted` empty, `Declined` false |
| accepted | `DateConfirmed` set |
| rejected | `Declined` true |
| submitted | `DateCompleted` set |

The code comments say that the OJS Reviews export sets `Declined: Yes` on every row
(`internal/diff/review_transitions.go`, `internal/ojs/reviewstate.go`). For this reason, only a `Declined`
value that changes from false to true counts.

### Transitions that `diff.Compare` turns into events

`diff.Compare(previous, current)` compares the snapshot of the previous cycle with the current one
(`internal/diff/diff.go`). It only looks at assignments whose key is in both snapshots. `events.Detect`
turns each change into an event with an idempotency key (`internal/events/events.go`).

```mermaid
stateDiagram-v2
    state "Review assignment (entity_type = review)" as RA {
        [*] --> pending
        pending --> accepted : review_invitation_accepted / R1
        pending --> rejected : review_invitation_rejected / R1
        pending --> submitted : review_submitted / R3
        accepted --> submitted : review_submitted / R3
    }
    state "Review round (entity_type = review_round)" as RR {
        [*] --> incomplete
        incomplete --> completed : all_reviews_completed / R4
    }
    state "Submission revision (entity_type = submission)" as SR {
        [*] --> revision_requested
        revision_requested --> revision_submitted : revised_version_hint / R5
    }
```

The transition strings in the code are `pending->accepted`, `pending->rejected`, `pending->submitted`,
`incomplete->completed` and `revision_requested->revision_submitted`. The `submitted` test only checks that
`DateCompleted` changed from empty to set, so it also fires after `accepted`.

| Event type | Guard (previous → current) | Rule | Code |
|---|---|---|---|
| `review_invitation_accepted` | `DateConfirmed` empty → set, and `Declined` did not just turn true | R1 | `internal/diff/review_transitions.go` (`invitationAccepted`) |
| `review_invitation_rejected` | `Declined` false → true | R1 | `internal/diff/review_transitions.go` (`invitationRejected`) |
| `review_submitted` | `DateCompleted` empty → set | R3 | `internal/diff/review_transitions.go` (`reviewSubmitted`) |
| `all_reviews_completed` | Same assignments in the round (`SubmissionID\|Stage\|Round`) in both snapshots; all have `DateCompleted` now, not all had it before | R4 | `internal/diff/completed_group.go`, `internal/diff/group_completion.go` |
| `revised_version_hint` | `RevisionPending` true → false (from the OJS review round `statusId`; 1 or 2 = pending) | R5 | `internal/diff/rn5_hint.go`, `internal/ojs/reviewstate.go` |

Event to rule mapping: `internal/events/events.go` (`eventRules`, `MatchRules`). Each match is stored in
`event_rule_matches` with status `pending` (`internal/state/rule_match.go`).

### Events that do not come from `diff.Compare`

These events come from the current snapshot alone, not from a transition between two snapshots.

| Event type | Transition string | Condition | Rule | Code |
|---|---|---|---|---|
| `review_response_reminder` | `due-2d` | no `DateConfirmed`; now is within 2 days before `ResponseDueDate` | R6 | `internal/events/response_due.go` |
| `review_response_due` | `overdue` | no `DateConfirmed`; now is after `ResponseDueDate`; the round has an OJS assignment with `statusId` 4 | R2 | `internal/events/response_due.go` |
| `review_due_reminder` | `due-2d` | no `DateCompleted`; within 2 days before the `ReviewDueDate` day; window not superseded | R7 | `internal/events/review_due.go` |
| `review_due` | `overdue` | no `DateCompleted`; on or after the `ReviewDueDate` day; window not superseded | R8 | `internal/events/review_due.go` |
| `missing_copyeditor` | `copyeditor_missing` | status `Copyediting`, and copyeditor assignment observed as absent, first seen in this cycle | R16 | `internal/events/copyediting.go` |

`events.Temporal` and `events.Copyediting` are called from `internal/state/event_store.go` (`cycleEvents`).
"Superseded" means that every live OJS assignment with the same round and due date has `statusId` 7, 8, 9 or
10, or that no live assignment matches (`internal/ojs/reviewstate.go`).

## (c) Other lifecycles with explicit statuses

### Manual collection request (`manual_collection_requests.status`)

```mermaid
stateDiagram-v2
    [*] --> Rejected : no administrator auth, or confirmed = false
    Rejected --> [*]
    [*] --> pending : create request hook sets status and operator
    pending --> running : claimManualRequest (status pending and confirmed)
    running --> succeeded : RunCycle returns no error
    running --> failed : RunCycle returns an error (including ErrRunConflict)
    succeeded --> [*]
    failed --> [*]
```

Code: `manual_collection.go` (`checkManualRequest`, `validateManualRequest`, `claimManualRequest`,
`recordRunOutcome`). `Rejected` is not a stored status: the create request fails.

### Editorial summary attempt (`editorial_delivery_attempts.status`)

At most one attempt exists per `collection_cycles` record (unique index on `cycle`).

```mermaid
stateDiagram-v2
    [*] --> NoEmail : no submission has pending work
    NoEmail --> [*]
    [*] --> failed : render failure
    [*] --> blocked : no valid chief editor recipient
    [*] --> sending : claim with a 15 minute lease
    [*] --> ClaimLost : another sender holds the claim (unique conflict)
    ClaimLost --> [*]
    sending --> sent : SMTP send succeeded
    sending --> failed : SMTP send failed
```

Code: `internal/editorial/delivery_pipeline.go` (`deliverCycle`, `sendSummary`, `claimAndSend`,
`sendAndFinish`), `internal/editorial/delivery_attempts.go` (`claimAttempt`, `saveAttempt`, `finishAttempt`).

### Notification email (R1 to R8, R16, welcome email)

The chain is `event_rule_matches` → `notifications` → `notification_targets` → `email_delivery_requests`
→ `email_delivery_claims` → `email_delivery_attempts`. Only the attempt has a status column.

```mermaid
stateDiagram-v2
    [*] --> MatchPending : rule match stored (status pending)
    MatchPending --> Requested : CreatePending creates notification, target and delivery request
    Requested --> Claimed : worker writes the claim (unique per request)
    Requested --> Skipped : an attempt already exists (one attempt per request)
    Skipped --> [*]
    Claimed --> blocked : recipient not in required editor group, or invalid address (recipient_blocked)
    Claimed --> failed : invalid payload or render failure (render_failure)
    Claimed --> failed : SMTP send failed (smtp_permanent_failure)
    Claimed --> sent : SMTP send succeeded (success)
```

Code: `internal/notifications/service.go` (`CreatePending`), `internal/notifications/delivery.go`
(`queueDelivery`), `internal/email/worker.go` (`RunDue`, `runRequest`), `internal/email/claim.go`,
`internal/email/deliver.go`, `internal/email/attempt.go`.

An email recipient with an empty `welcomed_at` gets a welcome notification (`rule_code = WELCOME`, no
`rule_match`) queued before the first triggered notification. Then `welcomed_at` is set
(`internal/notifications/welcome.go`).

`notifications.MatchEmailState` summarizes the chain for one match as `Sent`, `Unsent` or `Unknown`
(`internal/notifications/email_state.go`). This value is computed, not stored.
