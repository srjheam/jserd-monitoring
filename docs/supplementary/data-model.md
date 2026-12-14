# Data model

This file shows every PocketBase collection that the migrations in
`src/server/migrations/` create, in the state after the last migration
(`1795000000_add_recipient_roles.go`).

**Method.** The schema was read from a fresh database. The command
`go run . migrate up --dir <empty temp dir>` applied all migrations, and the
`_collections` table of that database supplied the fields and indexes. The
migration files are the source of truth.

**Conventions.**

- Every collection also has the PocketBase system field `id` (text, primary key). The tables omit it.
- No collection created by the migrations has `created`/`updated` autodate fields.
- "Req." means the PocketBase `required` flag. "Unique" names a `UNIQUE INDEX`.
- A relation has `maxSelect = 1` and no cascade delete, unless the table says otherwise.
- `chief_editors` is an **auth** collection. All other collections are **base** collections.
- The PocketBase defaults `_superusers` and `users` are not created by these migrations. Only `_superusers` is a relation target (`manual_collection_requests.operator`).

## ER diagram

```mermaid
erDiagram
    collection_cycles ||--o| snapshots : "cycle (unique)"
    snapshots |o--o| snapshots : previous_snapshot
    snapshots ||--o{ events : snapshot
    events ||--o{ event_rule_matches : event
    events ||--o{ notifications : event
    event_rule_matches |o--o| notifications : "rule_match (unique when set)"
    notifications ||--o{ notification_targets : notification
    recipients ||--o{ notification_targets : recipient
    notification_targets ||--o| email_delivery_requests : "target (unique)"
    email_delivery_requests ||--o| email_delivery_claims : "request (unique)"
    email_delivery_requests ||--o| email_delivery_attempts : "request (unique)"
    events ||--o{ email_delivery_attempts : event
    event_rule_matches |o--o{ email_delivery_attempts : rule_match
    notification_targets ||--o{ email_delivery_attempts : target
    recipients ||--o{ email_delivery_attempts : recipient
    collection_cycles ||--o| editorial_delivery_attempts : "cycle (unique)"
    collection_cycles |o--o{ manual_collection_requests : cycle
    superusers |o--o{ manual_collection_requests : "operator (_superusers)"
    conferences |o--o{ submission_tracking : conference

    collection_cycles {
        select source_mode
        select status
        date started_at
        date finished_at
        json manifest
        text error
    }
    snapshots {
        relation cycle
        text schema_version
        text sha256
        relation previous_snapshot
        file payload
    }
    events {
        relation snapshot
        text type
        text entity_type
        text entity_key
        text transition
        text occurrence_key
        text idempotency_key
        json payload
        date occurred_at
    }
    event_rule_matches {
        relation event
        text rule_code
        select status
    }
    notifications {
        relation event
        relation rule_match
        text rule_code
    }
    notification_targets {
        relation notification
        relation recipient
        text target_kind
        text target_key
        text recipient_role
    }
    recipients {
        email email
        text name
        text identity
        text name_slug
        bool is_editor
        bool is_reviewer
        date welcomed_at
    }
    email_delivery_requests {
        relation target
    }
    email_delivery_claims {
        relation request
        date claimed_at
        text owner_id
    }
    email_delivery_attempts {
        relation request
        relation event
        relation rule_match
        relation target
        relation recipient
        select status
        select result_class
    }
    editorial_delivery_attempts {
        relation cycle
        json recipients
        select status
        text lease_owner
        date lease_expires_at
    }
    editorial_findings {
        text submission_key
        text date_submitted
        json payload
    }
    editorial_schedule {
        date next_summary_due_at
    }
    editorial_recipients {
        text name
        email email
        bool active
        text ojs_reference
    }
    manual_collection_requests {
        select status
        bool confirmed
        text note
        relation cycle
        relation operator
        bool send_digest
    }
    ojs_submissions {
        text ojs_submission_id
        text title
        text status
        select effective_queue
        json evidence
    }
    submission_tracking {
        text ojs_submission_id
        relation conference
        bool muted
        text up_to_date_digest
    }
    submission_journal {
        text ojs_submission_id
        date entry_date
        text author_id
        text body
    }
    conferences {
        text name
        text description
    }
    chief_editors {
        email email
        password password
    }
```

The diagram shows only the key attributes of the large collections. The tables below list every field.
Joins by the text field `ojs_submission_id` (`ojs_submissions`, `submission_tracking`,
`submission_journal`) and by `editorial_findings.submission_key` are not PocketBase
relations, so the diagram does not draw them.

## Collection cycle and snapshot (`1751155200_create_operational_collections.go`, `1751846400_move_snapshot_payload_to_file.go`)

### `collection_cycles`

The raw OJS fetch inside a cycle.

| Field | Type | Req. | Notes |
|---|---|---|---|
| source_mode | select | yes | `fixtures`, `live` |
| status | select | yes | `succeeded`, `failed` |
| started_at | date | yes | |
| finished_at | date | yes | index `idx_collection_cycles_finished_at` |
| manifest | json | yes | redacted audit manifest |
| error | text | no | |

### `snapshots`

| Field | Type | Req. | Notes |
|---|---|---|---|
| cycle | relation → collection_cycles | yes | unique (`idx_snapshots_cycle`) |
| schema_version | text | yes | |
| sha256 | text | yes | |
| previous_snapshot | relation → snapshots | no | |
| payload | file | yes | max size 64 MiB; the normalized cycle as JSON |

## Events and notifications

### `events`

| Field | Type | Req. | Notes |
|---|---|---|---|
| snapshot | relation → snapshots | yes | |
| type | text | yes | |
| entity_type | text | yes | |
| entity_key | text | yes | index `idx_events_entity_key` |
| transition | text | yes | |
| occurrence_key | text | yes | |
| idempotency_key | text | yes | unique (`idx_events_idempotency_key`) |
| payload | json | yes | expression index on `$.submissionId` |
| occurred_at | date | yes | |

### `event_rule_matches`

| Field | Type | Req. | Notes |
|---|---|---|---|
| event | relation → events | yes | unique with `rule_code` (`idx_event_rule_matches_event_rule`) |
| rule_code | text | yes | |
| status | select | yes | only value: `pending` |

### `notifications`

| Field | Type | Req. | Notes |
|---|---|---|---|
| event | relation → events | yes | |
| rule_match | relation → event_rule_matches | no | unique when not empty (`idx_notifications_rule_match`); empty for a welcome email |
| rule_code | text | yes | |

### `notification_targets`

| Field | Type | Req. | Notes |
|---|---|---|---|
| notification | relation → notifications | yes | unique with `target_kind`, `target_key` (`idx_notification_targets_entity`) |
| recipient | relation → recipients | yes | |
| target_kind | text | yes | |
| target_key | text | yes | |
| recipient_role | text | no | |

### `recipients`

An email recipient: an associate editor or reviewer that the tool can email.

| Field | Type | Req. | Notes |
|---|---|---|---|
| email | email | no | |
| name | text | no | |
| identity | text | yes | unique (`idx_recipients_identity`) |
| name_slug | text | yes | |
| is_editor | bool | no | |
| is_reviewer | bool | no | |
| welcomed_at | date | no | set when the welcome email is queued |

### `email_delivery_requests`

| Field | Type | Req. | Notes |
|---|---|---|---|
| target | relation → notification_targets | yes | unique (`idx_email_delivery_requests_target`) |

### `email_delivery_claims`

| Field | Type | Req. | Notes |
|---|---|---|---|
| request | relation → email_delivery_requests | yes | unique (`idx_email_delivery_claims_request`) |
| claimed_at | date | yes | |
| owner_id | text | yes | |

### `email_delivery_attempts`

| Field | Type | Req. | Notes |
|---|---|---|---|
| request | relation → email_delivery_requests | yes | unique (`idx_email_delivery_attempts_request`) |
| event | relation → events | yes | index `idx_email_delivery_attempts_event` |
| rule_match | relation → event_rule_matches | no | |
| target | relation → notification_targets | yes | |
| recipient | relation → recipients | yes | |
| rule_code | text | yes | |
| target_kind | text | yes | |
| target_key | text | yes | |
| to_address | email | no | |
| from_address | email | yes | |
| reply_to_addresses | text | no | |
| subject | text | no | |
| template_version | text | yes | |
| template_hash | text | yes | |
| status | select | yes | `sent`, `blocked`, `failed` |
| result_class | select | yes | `success`, `recipient_blocked`, `render_failure`, `smtp_permanent_failure`, `smtp_transient_failure` |
| smtp_code | number | no | |
| sanitized_error | text | no | |
| raw_error | text | no | |
| recipient_role | text | no | |

## Editorial summary and findings

### `editorial_findings`

| Field | Type | Req. | Notes |
|---|---|---|---|
| submission_key | text | yes | unique (`idx_editorial_findings_submission_key`) |
| date_submitted | text | no | index `idx_editorial_findings_date_submitted` |
| payload | json | yes | |

### `editorial_schedule`

| Field | Type | Req. | Notes |
|---|---|---|---|
| next_summary_due_at | date | no | forward-only schedule |

### `editorial_delivery_attempts`

| Field | Type | Req. | Notes |
|---|---|---|---|
| cycle | relation → collection_cycles | yes | unique (`idx_editorial_delivery_attempts_cycle`) |
| recipients | json | yes | |
| subject | text | no | |
| template_version | text | no | |
| template_hash | text | no | |
| status | select | yes | `sending`, `sent`, `blocked`, `failed` |
| sanitized_error | text | no | |
| lease_owner | text | no | |
| lease_expires_at | date | no | |

### `editorial_recipients`

The stored list of editorial summary recipients (renamed from the old `chief_editors` base collection in `1788900000_rename_chief_editors_to_editorial_recipients.go`).

| Field | Type | Req. | Notes |
|---|---|---|---|
| name | text | yes | |
| email | email | yes | |
| active | bool | no | |
| ojs_reference | text | no | |

## Manual trigger

### `manual_collection_requests`

| Field | Type | Req. | Notes |
|---|---|---|---|
| status | select | no | `pending`, `running`, `succeeded`, `failed` |
| confirmed | bool | yes | |
| note | text | no | |
| cycle | relation → collection_cycles | no | |
| sanitized_error | text | no | |
| operator | relation → _superusers | no | set by the server hook |
| send_digest | bool | no | forces the editorial summary |

## Dashboard and curation

### `ojs_submissions`

The materialized dashboard row of one submission.

| Field | Type | Req. | Notes |
|---|---|---|---|
| ojs_submission_id | text | yes | unique (`idx_ojs_submissions_ojs_submission_id`) |
| title | text | no | |
| status | text | no | |
| effective_final_state | text | no | |
| effective_queue | select | yes | `daily` (work list), `archived`, `muted`, `up_to_date` |
| effective_attention | text | no | |
| evidence | json | yes | |
| effective_priority | number | no | |
| finding_digest | text | no | hash of the finding kinds |
| muted | bool | no | |
| up_to_date_digest | text | no | |

Non-unique indexes: `effective_queue`, `status`, `effective_attention`, `effective_priority`,
`effective_final_state`, `title COLLATE NOCASE`, `ojs_submission_id COLLATE NOCASE`, and the composites
`(effective_queue, effective_attention)`, `(effective_queue, title, ojs_submission_id)`,
`(effective_queue, ojs_submission_id)`, `(muted, up_to_date_digest, effective_priority, ojs_submission_id)`.

### `submission_tracking`

Curation data per submission.

| Field | Type | Req. | Notes |
|---|---|---|---|
| ojs_submission_id | text | yes | unique (`idx_submission_tracking_ojs_submission_id`) |
| last_verified_at | date | no | |
| verified_by | text | no | |
| conference | relation → conferences | no | |
| muted | bool | no | |
| muted_digest | text | no | |
| up_to_date_at | date | no | |
| up_to_date_digest | text | no | |
| up_to_date_until | date | no | |

### `submission_journal`

| Field | Type | Req. | Notes |
|---|---|---|---|
| ojs_submission_id | text | yes | index `idx_submission_journal_ojs_submission_id` |
| entry_date | date | yes | |
| author_id | text | yes | |
| author_label | text | no | |
| body | text | yes | |

### `conferences`

| Field | Type | Req. | Notes |
|---|---|---|---|
| name | text | yes | unique (`idx_conferences_name`) |
| description | text | no | |

### `chief_editors` (auth)

The chief editor accounts (`1789000000_create_chief_editors.go`). The collection has only
the PocketBase auth system fields: `email` (unique when not empty), `password`, `tokenKey` (unique),
`emailVisibility`, `verified`.

## What migrations removed

`1788000000_drop_editorial_runs_and_items.go` drops the run-scoped editorial collections
(editorial runs and editorial items) and the run reference on `manual_collection_requests`.
`1791000000_drop_event_queue.go` removes the old `event` value from `ojs_submissions.effective_queue`.
