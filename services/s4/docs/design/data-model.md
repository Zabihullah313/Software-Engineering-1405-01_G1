# S4 Trails, Conditions & Safety — Data model

BlueByte · Phase 4 · PostgreSQL and PostGIS · Contract draft 0.1.0

## 1. Main design decisions

**Spatial data.** S4 uses its own PostgreSQL database with PostGIS. GPS points, processed lines and notice areas use WGS 84 (SRID 4326), longitude first. Use GiST indexes for spatial searches. Match notices by spatial intersection and overlapping time intervals. Derive length in metres with `ST_Length(shape::geography)` on the processed line.

**Ownership.** Read reference data through APIs or events. Store external IDs without cross-service foreign keys or passwords. C1 supplies place and road geometry. S6 supplies route estimates and height references. S4 keeps its own corrected samples. Use S2 and S3 context only for matching and retain attribution for S7 updates. Report incomplete coverage when a provider is unavailable. External ID types remain provisional.

**Recovery.** The proposed policy uses nightly base backups, continuous WAL archiving, restricted separate storage and a monthly restore test. Apply the approved retention policy to backups too. Before reopening access, reconcile withdrawals and delivery receipts, purge expired points and reconstruct outstanding timers from the stored plan state and deadlines.

**Privacy.** Only the owner and confirmed companions may access monitoring positions. Purge them after closure under the approved retention policy. The 24-hour delay in DE-03 remains provisional. Independent tracks have separate permissions. No real emergency destination is contacted.

## 2. Entity relationships

The five views below describe one schema. A repeated table name refers to the same entity across views. Solid lines identify children whose primary key includes the parent key. Dotted lines indicate other references. Exact PostGIS types and nullability appear in section 3.

### Tracks and candidate groups

```mermaid
erDiagram
    s4_trail ||--o{ s4_sample : trail_id
    s4_trail ||--o{ s4_similarity : left_id
    s4_trail ||--o{ s4_similarity : right_id
    s4_trail_group ||--|{ s4_group_member : group_id
    s4_trail ||--o{ s4_group_member : trail_id
    s4_trail {
        BIGINT id PK
        BIGINT user_id
        VARCHAR(10) source
        TIMESTAMPTZ started_at
        TIMESTAMPTZ finished_at
        BIGINT planned_route_id
        geometry shape "LineString 4326"
        VARCHAR(30) difficulty
        VARCHAR(30) season
        BOOLEAN is_public
        INTEGER revision
        TEXT processing_error
        TIMESTAMPTZ retry_at
    }
    s4_sample {
        BIGINT trail_id PK, FK
        INTEGER seq PK
        geometry position "Point 4326"
        TIMESTAMPTZ recorded_at
        float8 raw_m
        float8 corrected_m
        float8 distance_m
        TEXT discard_reason
    }
    s4_similarity {
        BIGINT left_id PK, FK
        BIGINT right_id PK, FK
        VARCHAR(30) algorithm_version PK
        float8 score
        TIMESTAMPTZ compared_at
        TEXT error_message
    }
    s4_trail_group {
        BIGINT id PK
        VARCHAR(30) algorithm_version
        float8 threshold
        TIMESTAMPTZ created_at
    }
    s4_group_member {
        BIGINT group_id PK, FK
        BIGINT trail_id PK, FK
        TIMESTAMPTZ added_at
    }
```

### Reports and publication

```mermaid
erDiagram
    s4_notice o|..|{ s4_report : notice_id
    s4_report ||..o{ s4_review : report_id
    s4_report {
        BIGINT id PK
        VARCHAR(20) origin
        BIGINT source_id
        BIGINT place_id
        BIGINT road_id
        BIGINT notice_id FK
        VARCHAR(50) category
        VARCHAR(20) severity
        VARCHAR(20) trust
        geometry area "Geometry 4326"
        TIMESTAMPTZ valid_from
        TIMESTAMPTZ valid_to
        TEXT body
        TIMESTAMPTZ created_at
    }
    s4_review {
        BIGINT id PK
        BIGINT report_id FK
        BIGINT reviewer_id
        VARCHAR(20) decision
        TEXT reason
        TIMESTAMPTZ reviewed_at
    }
    s4_notice {
        BIGINT id PK
        VARCHAR(50) category
        VARCHAR(20) severity
        geometry area "Geometry 4326"
        TIMESTAMPTZ valid_from
        TIMESTAMPTZ valid_to
        TEXT body
        TIMESTAMPTZ published_at
        INTEGER revision
    }
```

### Safety monitoring

```mermaid
erDiagram
    s4_plan ||--o{ s4_companion : plan_id
    s4_plan ||--o{ s4_location : plan_id
    s4_plan ||..o{ s4_transition : plan_id
    s4_plan {
        BIGINT id PK
        BIGINT user_id
        BIGINT planned_route_id
        geometry route "LineString 4326"
        TIMESTAMPTZ starts_at
        TIMESTAMPTZ return_at
        TIMESTAMPTZ invite_until
        VARCHAR(30) status
        TIMESTAMPTZ activated_at
        TIMESTAMPTZ next_action_at
        TIMESTAMPTZ closed_at
        TIMESTAMPTZ purge_at
        TIMESTAMPTZ created_at
    }
    s4_companion {
        BIGINT plan_id PK, FK
        BIGINT user_id PK
        TIMESTAMPTZ invited_at
        VARCHAR(15) response
        TIMESTAMPTZ responded_at
        TIMESTAMPTZ closed_at
    }
    s4_location {
        BIGINT plan_id PK, FK
        UUID point_id PK
        geometry position "Point 4326"
        TIMESTAMPTZ recorded_at
        TIMESTAMPTZ received_at
        float8 accuracy_m
    }
    s4_transition {
        BIGINT id PK
        BIGINT plan_id FK
        VARCHAR(30) from_status
        VARCHAR(30) to_status
        VARCHAR(40) event_type
        VARCHAR(20) actor_type
        BIGINT actor_id
        TIMESTAMPTZ occurred_at
        TEXT reason
        TIMESTAMPTZ new_return_at
    }
```

### Consent and permits

```mermaid
erDiagram
    s4_consent o|..o{ s4_access_log : consent_id
    s4_trail o|..o{ s4_verification : matched_trail_id
    s4_verification ||..o| s4_permit : verification_id
    s4_consent {
        BIGINT id PK
        BIGINT user_id
        BIGINT event_id
        TEXT purpose
        TEXT scope
        TIMESTAMPTZ history_from
        TIMESTAMPTZ history_to
        TIMESTAMPTZ granted_at
        TIMESTAMPTZ expires_at
        TIMESTAMPTZ revoked_at
    }
    s4_access_log {
        BIGINT id PK
        BIGINT consent_id FK
        VARCHAR(100) request_id UK
        BIGINT unlinked_user_id
        TIMESTAMPTZ requested_at
        TIMESTAMPTZ accessed_at
        TEXT denial_reason
        TIMESTAMPTZ retry_at
    }
    s4_verification {
        BIGINT id PK
        VARCHAR(100) request_id UK
        BIGINT user_id
        BIGINT requested_trail_id
        BIGINT matched_trail_id FK
        TIMESTAMPTZ checked_at
        TEXT failure
    }
    s4_permit {
        BIGINT id PK
        BIGINT verification_id FK, UK
        UUID token_id UK
        TIMESTAMPTZ issued_at
        TIMESTAMPTZ expires_at
        TIMESTAMPTZ delivered_at
        TIMESTAMPTZ consumed_at
        TEXT delivery_error
    }
```

### Changes and deliveries

```mermaid
erDiagram
    s4_trail o|..o{ s4_event : trail_id
    s4_notice o|..o{ s4_event : notice_id
    s4_transition o|..o{ s4_event : transition_id
    s4_event ||..o{ s4_outbox : event_id
    s4_event {
        UUID event_id PK
        BIGINT trail_id FK
        BIGINT notice_id FK
        BIGINT transition_id FK
        VARCHAR(50) event_type
        TIMESTAMPTZ occurred_at
    }
    s4_outbox {
        BIGINT id PK
        UUID event_id FK
        VARCHAR(50) destination
        VARCHAR(100) recipient_key
        VARCHAR(20) contract_version
        TIMESTAMPTZ created_at
        INTEGER attempts
        TIMESTAMPTZ next_retry_at
        TIMESTAMPTZ delivered_at
        TEXT last_error
    }
```

### Normalization and integrity

- **1NF.** Store each sample, invitee, membership and delivery in its own row. One season code is allowed per track in this proposal. Geometry is a single PostGIS value. A multi-season requirement would need a separate relation.
- **2NF.** The sequence number identifies a sample only within its track. Comparison facts depend on both tracks and the algorithm version. Invitation facts depend on the plan and invitee. Event attributes depend on the event alone, so they live outside the delivery key.
- **3NF.** Resolve the grant owner through consent. A denied request without a grant records its unmatched user separately. Keep trust as an assessment of this report and the threshold as a choice for this run. Compute duration, length and elevation range from their sources. The plan holds the current state and transitions preserve history. Write both atomically.
- **Candidate keys.** PK marks the primary key or each member of a composite key. Each single-column UNIQUE constraint is an alternate key. The outbox also has a composite alternate key. Validate minimum participant counts and state transitions within the transaction that changes the parent.

For example, the primary key of `s4_sample` determines its position and time through `(trail_id, seq)`. The membership pair determines `added_at`. Only the full comparison key determines the score. In the delivery relation, `event_id` identifies the source event, while `(event_id, destination, recipient_key)` identifies one delivery. The design assumes each stored reporting and scheduling decision can vary by row. These dependencies are the basis for 3NF.

### Safety state rules

| From | Permitted next state | Condition |
| --- | --- | --- |
| draft | waiting, cancelled | Send at least one invitation or cancel |
| waiting | active, cancelled | First timely acceptance activates. Owner cancellation, all rejections or expiry without acceptance cancel. |
| active | active, reminder, returned | Extend the deadline, reach the deadline or record a return |
| reminder | active, companions, returned | Extend, reach the reminder cutoff or record a return |
| companions | mock_desk, returned | Simulate escalation or record a return |
| mock_desk | returned, stopped | Record a return or authorize the end of the simulation |
| returned | stopped | Stop monitoring separately |
| stopped | closed | Owner or operator closes the plan |
| closed, cancelled | None | Terminal |

A new point is accepted only in active, reminder, companions or mock_desk. A return or valid extension suppresses obsolete alerts. Failed delivery updates only the retry record. The ten-minute example is a test value under DE-02.

## 3. Table definitions and example rows

The examples are illustrative excerpts at 15:05 on 28 December 2026 in Tehran. Each table shows two or three rows. Geometries use WKT in the column's declared SRID. NULL denotes a missing value. Example identifiers and timings are synthetic.

### `s4_trail`

One actual traversal or ongoing GPS session. A live session uses its final track ID from the first point. Keep raw traversals when grouping duplicates. FR-01.1–FR-01.6, FR-01.11–FR-01.12.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL, PK | Track identifier |
| `user_id` | `BIGINT` | NOT NULL | Owner in the identity service |
| `source` | `VARCHAR(10)` | NOT NULL | GPS or GPX input, stored as gps or gpx |
| `started_at` | `TIMESTAMPTZ` | NULL | First time if known |
| `finished_at` | `TIMESTAMPTZ` | NULL | End time, never earlier than start |
| `planned_route_id` | `BIGINT` | NULL | Original S6 route reference |
| `shape` | `geometry(LineString,4326)` | NULL | Processed line, required for public reads |
| `difficulty` | `VARCHAR(30)` | NULL | easy, medium or hard |
| `season` | `VARCHAR(30)` | NULL | One recorded season (spring, summer, autumn or winter) |
| `is_public` | `BOOLEAN` | NOT NULL | Publication consent, default false |
| `revision` | `INTEGER` | NOT NULL | Positive content version |
| `processing_error` | `TEXT` | NULL | Last unresolved processing problem |
| `retry_at` | `TIMESTAMPTZ` | NULL | Next correction attempt when S6 is unavailable |

**Example rows**

| id | user_id | source | started_at | finished_at | planned_route_id | shape | difficulty | season | is_public | revision | processing_error | retry_at |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 101 | 11 | gps | 2026-12-28T06:00:00+03:30 | 2026-12-28T06:10:00+03:30 | 901 | LINESTRING(51.420 35.8, 51.420 35.801, 51.420 35.802) | medium | winter | true | 1 | NULL | NULL |
| 102 | 12 | gpx | 2026-12-28T06:10:00+03:30 | 2026-12-28T06:22:00+03:30 | NULL | LINESTRING(51.421 35.8, 51.421 35.801, 51.421 35.802) | medium | winter | true | 1 | NULL | NULL |
| 103 | 13 | gps | 2026-12-28T06:30:00+03:30 | 2026-12-28T06:43:00+03:30 | 902 | LINESTRING(51.422 35.8, 51.422 35.801, 51.422 35.802) | easy | winter | true | 1 | NULL | NULL |

### `s4_sample`

Ordered points of a traversal. Exclude discarded points from the line and elevation profile. FR-01.2, FR-01.4, FR-01.7–FR-01.8.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `trail_id` | `BIGINT` | NOT NULL, PK, FK → s4_trail.id | Parent recording |
| `seq` | `INTEGER` | NOT NULL, PK | Positive sequence within recording |
| `position` | `geometry(Point,4326)` | NOT NULL | Captured point |
| `recorded_at` | `TIMESTAMPTZ` | NULL | Required for direct GPS, optional for GPX |
| `raw_m` | `DOUBLE PRECISION` | NULL | Original elevation in metres |
| `corrected_m` | `DOUBLE PRECISION` | NULL | Local correction using S6 reference data |
| `distance_m` | `DOUBLE PRECISION` | NULL | Nonnegative cumulative distance on the retained path |
| `discard_reason` | `TEXT` | NULL | Exclusion reason for rejected points |

**Example rows**

| trail_id | seq | position | recorded_at | raw_m | corrected_m | distance_m | discard_reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 101 | 1 | POINT(51.42 35.8) | 2026-12-28T06:00:00+03:30 | 1820 | 1818 | 0 | NULL |
| 101 | 2 | POINT(51.42 35.801) | 2026-12-28T06:05:00+03:30 | 1837 | 1835 | 111 | NULL |
| 101 | 3 | POINT(51.42 35.802) | 2026-12-28T06:10:00+03:30 | 1856 | 1854 | 221.9 | NULL |

### `s4_similarity`

One result per ordered pair and algorithm version. Require left_id < right_id and exactly one of score and error_message. FR-01.9.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `left_id` | `BIGINT` | NOT NULL, PK, FK → s4_trail.id | Smaller track ID |
| `right_id` | `BIGINT` | NOT NULL, PK, FK → s4_trail.id | Larger track ID |
| `algorithm_version` | `VARCHAR(30)` | NOT NULL, PK | Comparison method version |
| `score` | `DOUBLE PRECISION` | NULL | Normalized similarity between 0 and 1 |
| `compared_at` | `TIMESTAMPTZ` | NOT NULL | Time of comparison |
| `error_message` | `TEXT` | NULL | Failure reason |

**Example rows**

| left_id | right_id | algorithm_version | score | compared_at | error_message |
| --- | --- | --- | --- | --- | --- |
| 101 | 102 | v1 | 0.96 | 2026-12-28T07:00:00+03:30 | NULL |
| 102 | 103 | v1 | 0.91 | 2026-12-28T07:01:00+03:30 | NULL |
| 101 | 103 | v1 | 0.78 | 2026-12-28T07:02:00+03:30 | NULL |

### `s4_trail_group`

A candidate duplicate group. The threshold is chosen per run and may vary within an algorithm version. FR-01.10.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL, PK | Group identifier |
| `algorithm_version` | `VARCHAR(30)` | NOT NULL | Grouping method |
| `threshold` | `DOUBLE PRECISION` | NOT NULL | Cutoff between 0 and 1, subject to OQ-09 |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | Group creation |

**Example rows**

| id | algorithm_version | threshold | created_at |
| --- | --- | --- | --- |
| 201 | v1 | 0.90 | 2026-12-28T07:05:00+03:30 |
| 202 | v1 | 0.90 | 2026-12-28T07:06:00+03:30 |

### `s4_group_member`

Each row links a track to a candidate group. Groups may overlap. The excerpt shows three memberships. Group 202 also contains track 103. FR-01.10.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `group_id` | `BIGINT` | NOT NULL, PK, FK → s4_trail_group.id | Candidate group |
| `trail_id` | `BIGINT` | NOT NULL, PK, FK → s4_trail.id | Original traversal |
| `added_at` | `TIMESTAMPTZ` | NOT NULL | Membership time |

**Example rows**

| group_id | trail_id | added_at |
| --- | --- | --- |
| 201 | 101 | 2026-12-28T07:05:00+03:30 |
| 201 | 102 | 2026-12-28T07:05:00+03:30 |
| 202 | 102 | 2026-12-28T07:06:00+03:30 |

### `s4_report`

A submission before publication. A nullable notice link preserves every source after a merge. For S7, use a unique source_id within origin s7 for repeated updates. FR-02.1–FR-02.5.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL, PK | Source report |
| `origin` | `VARCHAR(20)` | NOT NULL | user, official or s7 |
| `source_id` | `BIGINT` | NOT NULL | Reporter ID, official source or S7 closure ID |
| `place_id` | `BIGINT` | NULL | C1 place reference |
| `road_id` | `BIGINT` | NULL | C1 road reference |
| `notice_id` | `BIGINT` | NULL, FK → s4_notice.id | Published notice, if approved and linked |
| `category` | `VARCHAR(50)` | NOT NULL | Condition category |
| `severity` | `VARCHAR(20)` | NOT NULL | low, medium or high |
| `trust` | `VARCHAR(20)` | NOT NULL | Report-specific assessment, low, medium or high |
| `area` | `geometry(Geometry,4326)` | NOT NULL | Affected feature |
| `valid_from` | `TIMESTAMPTZ` | NOT NULL | Inclusive start |
| `valid_to` | `TIMESTAMPTZ` | NOT NULL | Exclusive end after start |
| `body` | `TEXT` | NOT NULL | Report text |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | First submission |

**Example rows**

| id | origin | source_id | place_id | road_id | notice_id | category | severity | trust | area | valid_from | valid_to | body | created_at |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 301 | user | 11 | NULL | 71 | 501 | closure | high | medium | LINESTRING(51.420 35.8, 51.420 35.801, 51.420 35.802) | 2026-12-28T09:00:00+03:30 | 2026-12-28T16:00:00+03:30 | Snow blocks the road. | 2026-12-28T08:00:00+03:30 |
| 302 | user | 12 | NULL | 71 | 501 | closure | high | medium | LINESTRING(51.420 35.8, 51.420 35.801, 51.420 35.802) | 2026-12-28T09:00:00+03:30 | 2026-12-28T16:00:00+03:30 | Road blocked. | 2026-12-28T08:03:00+03:30 |
| 303 | s7 | 801 | 72 | NULL | 502 | closure | medium | high | POINT(51.41 35.79) | 2026-12-28T10:00:00+03:30 | 2026-12-28T18:00:00+03:30 | Maintenance | 2026-12-28T08:05:00+03:30 |

### `s4_review`

An append-only reviewer decision. Read the latest decision by time and ID. A new submission starts pending_review. A reviewer may revisit a corrected report. Reassess amended reports before publication. FR-02.2–FR-02.4, NFR-05.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL, PK | Decision ID |
| `report_id` | `BIGINT` | NOT NULL, FK → s4_report.id | Reviewed report |
| `reviewer_id` | `BIGINT` | NOT NULL | Authorized reviewer |
| `decision` | `VARCHAR(20)` | NOT NULL | approved, rejected or needs_revision |
| `reason` | `TEXT` | NOT NULL | Decision or merge justification |
| `reviewed_at` | `TIMESTAMPTZ` | NOT NULL | Decision timestamp |

**Example rows**

| id | report_id | reviewer_id | decision | reason | reviewed_at |
| --- | --- | --- | --- | --- | --- |
| 401 | 301 | 21 | approved | Confirmed | 2026-12-28T08:10:00+03:30 |
| 402 | 302 | 21 | approved | Same road and time as report 301. | 2026-12-28T08:12:00+03:30 |
| 403 | 303 | 22 | approved | Source verified | 2026-12-28T08:18:00+03:30 |

### `s4_notice`

A public notice consolidates one or more approved reports. Its final content may differ from any single source. Publish and link sources atomically. FR-02.4–FR-02.8.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL, PK | Published advisory ID |
| `category` | `VARCHAR(50)` | NOT NULL | Final category |
| `severity` | `VARCHAR(20)` | NOT NULL | low, medium or high |
| `area` | `geometry(Geometry,4326)` | NOT NULL | Valid, nonempty affected feature |
| `valid_from` | `TIMESTAMPTZ` | NOT NULL | Inclusive start |
| `valid_to` | `TIMESTAMPTZ` | NOT NULL | Exclusive end after start |
| `body` | `TEXT` | NOT NULL | Public description |
| `published_at` | `TIMESTAMPTZ` | NOT NULL | Publication time |
| `revision` | `INTEGER` | NOT NULL | Positive publication version |

**Example rows**

| id | category | severity | area | valid_from | valid_to | body | published_at | revision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 501 | closure | high | LINESTRING(51.420 35.8, 51.420 35.801, 51.420 35.802) | 2026-12-28T09:00:00+03:30 | 2026-12-28T16:00:00+03:30 | Road closed due to snow. | 2026-12-28T08:15:00+03:30 | 1 |
| 502 | closure | medium | POINT(51.41 35.79) | 2026-12-28T10:00:00+03:30 | 2026-12-28T18:00:00+03:30 | Site closed. | 2026-12-28T08:20:00+03:30 | 1 |

### `s4_plan`

One safety plan. Require a local route or S6 ID, a start before return and an invitation deadline before the start on submission. Rebuild timers from the stored state and deadlines. FR-03.1–FR-03.9, NFR-03.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL, PK | Plan ID |
| `user_id` | `BIGINT` | NOT NULL | Owner |
| `planned_route_id` | `BIGINT` | NULL | S6 reference |
| `route` | `geometry(LineString,4326)` | NULL | User-supplied route |
| `starts_at` | `TIMESTAMPTZ` | NULL | Planned start |
| `return_at` | `TIMESTAMPTZ` | NULL | Current expected return |
| `invite_until` | `TIMESTAMPTZ` | NULL | Invitation cutoff |
| `status` | `VARCHAR(30)` | NOT NULL | One of the ten plan states |
| `activated_at` | `TIMESTAMPTZ` | NULL | First acceptance |
| `next_action_at` | `TIMESTAMPTZ` | NULL | Next reminder or escalation |
| `closed_at` | `TIMESTAMPTZ` | NULL | Set only when closed |
| `purge_at` | `TIMESTAMPTZ` | NULL | Deadline assigned at closure under the policy then in force |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | Creation time |

**Example rows**

| id | user_id | planned_route_id | route | starts_at | return_at | invite_until | status | activated_at | next_action_at | closed_at | purge_at | created_at |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 701 | 14 | 903 | LINESTRING(51.422 35.8, 51.422 35.801, 51.422 35.802) | 2026-12-28T11:00:00+03:30 | 2026-12-28T15:00:00+03:30 | 2026-12-28T10:55:00+03:30 | reminder | 2026-12-28T10:50:00+03:30 | 2026-12-28T15:10:00+03:30 | NULL | NULL | 2026-12-28T10:30:00+03:30 |
| 702 | 15 | NULL | LINESTRING(51.421 35.8, 51.421 35.801, 51.421 35.802) | 2026-12-28T17:00:00+03:30 | 2026-12-28T19:00:00+03:30 | 2026-12-28T16:50:00+03:30 | waiting | NULL | NULL | NULL | NULL | 2026-12-28T14:30:00+03:30 |

### `s4_companion`

One invitation per user and plan. A response and its time must appear together. Close an unanswered invitation on cancellation or expiry. FR-03.1, FR-03.2, FR-03.9.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `plan_id` | `BIGINT` | NOT NULL, PK, FK → s4_plan.id | Parent plan |
| `user_id` | `BIGINT` | NOT NULL, PK | Invited user |
| `invited_at` | `TIMESTAMPTZ` | NOT NULL | Invitation time |
| `response` | `VARCHAR(15)` | NULL | accepted or rejected |
| `responded_at` | `TIMESTAMPTZ` | NULL | Time of reply |
| `closed_at` | `TIMESTAMPTZ` | NULL | Closure without a reply |

**Example rows**

| plan_id | user_id | invited_at | response | responded_at | closed_at |
| --- | --- | --- | --- | --- | --- |
| 701 | 16 | 2026-12-28T10:35:00+03:30 | accepted | 2026-12-28T10:50:00+03:30 | NULL |
| 701 | 17 | 2026-12-28T10:35:00+03:30 | rejected | 2026-12-28T10:45:00+03:30 | NULL |
| 702 | 18 | 2026-12-28T14:35:00+03:30 | NULL | NULL | NULL |

### `s4_location`

Temporary monitoring points, separate from recorded tracks. A matching retry returns its original receipt. Reject different values for the same key with HTTP 409. FR-03.3, NFR-04, NFR-06.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `plan_id` | `BIGINT` | NOT NULL, PK, FK → s4_plan.id | Monitored plan |
| `point_id` | `UUID` | NOT NULL, PK | Client key scoped to this plan |
| `position` | `geometry(Point,4326)` | NOT NULL | Precise position |
| `recorded_at` | `TIMESTAMPTZ` | NOT NULL | Device timestamp |
| `received_at` | `TIMESTAMPTZ` | NOT NULL | First server receipt |
| `accuracy_m` | `DOUBLE PRECISION` | NULL | Nonnegative accuracy in metres |

**Example rows**

| plan_id | point_id | position | recorded_at | received_at | accuracy_m |
| --- | --- | --- | --- | --- | --- |
| 701 | 47c55c6e-23f8-45d2-8d69-000000000001 | POINT(51.422 35.8) | 2026-12-28T11:00:00+03:30 | 2026-12-28T11:01:00+03:30 | 5 |
| 701 | 47c55c6e-23f8-45d2-8d69-000000000002 | POINT(51.422 35.801) | 2026-12-28T11:05:00+03:30 | 2026-12-28T11:12:00+03:30 | 8 |

### `s4_transition`

Plan audit history. Store the actor and time for each change. A deadline extension may leave the plan active. FR-03.2–FR-03.9, NFR-05.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL, PK | Audit event ID |
| `plan_id` | `BIGINT` | NOT NULL, FK → s4_plan.id | Parent plan |
| `from_status` | `VARCHAR(30)` | NULL | Prior state, absent at creation |
| `to_status` | `VARCHAR(30)` | NOT NULL | Resulting state |
| `event_type` | `VARCHAR(40)` | NOT NULL | Trigger |
| `actor_type` | `VARCHAR(20)` | NOT NULL | user, operator or system |
| `actor_id` | `BIGINT` | NULL | Required for a human actor |
| `occurred_at` | `TIMESTAMPTZ` | NOT NULL | Transition time |
| `reason` | `TEXT` | NULL | Required for cancellation |
| `new_return_at` | `TIMESTAMPTZ` | NULL | Required on extension |

**Example rows**

| id | plan_id | from_status | to_status | event_type | actor_type | actor_id | occurred_at | reason | new_return_at |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 601 | 701 | waiting | active | accepted | user | 16 | 2026-12-28T10:50:00+03:30 | NULL | NULL |
| 602 | 702 | draft | waiting | invited | user | 15 | 2026-12-28T14:35:00+03:30 | NULL | NULL |
| 603 | 701 | active | reminder | timeout | system | NULL | 2026-12-28T15:00:00+03:30 | NULL | NULL |

### `s4_consent`

An explicit S3 grant. Match user, event, purpose, scope and authorized history window. Deny missing or revoked grants. FR-03.10.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL, PK | Grant ID |
| `user_id` | `BIGINT` | NOT NULL | Granting user |
| `event_id` | `BIGINT` | NULL | External S3 event, required for event access |
| `purpose` | `TEXT` | NOT NULL | Authorized purpose |
| `scope` | `TEXT` | NOT NULL | Single scope code |
| `history_from` | `TIMESTAMPTZ` | NULL | Earliest permitted finish |
| `history_to` | `TIMESTAMPTZ` | NULL | Exclusive upper bound after lower bound |
| `granted_at` | `TIMESTAMPTZ` | NOT NULL | Approval time |
| `expires_at` | `TIMESTAMPTZ` | NULL | Expiry after approval |
| `revoked_at` | `TIMESTAMPTZ` | NULL | Withdrawal at or after approval |

**Example rows**

| id | user_id | event_id | purpose | scope | history_from | history_to | granted_at | expires_at | revoked_at |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 801 | 11 | 401 | eligibility | trail_summary | 2026-12-28T05:00:00+03:30 | 2026-12-28T07:00:00+03:30 | 2026-12-28T08:00:00+03:30 | 2026-12-28T18:00:00+03:30 | NULL |
| 802 | 12 | 402 | eligibility | trail_summary | 2026-12-28T05:00:00+03:30 | 2026-12-28T07:00:00+03:30 | 2026-12-28T08:10:00+03:30 | 2026-12-28T18:00:00+03:30 | 2026-12-28T09:00:00+03:30 |

### `s4_access_log`

One S3 request per page. Store exactly one of consent_id and unlinked_user_id. For success require a valid grant and no denial. Recheck the grant before retry. FR-03.10.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL, PK | Audit ID |
| `consent_id` | `BIGINT` | NULL, FK → s4_consent.id | Matching grant, including a revoked grant on denial |
| `request_id` | `VARCHAR(100)` | NOT NULL, UNIQUE | Unique S3 request key |
| `unlinked_user_id` | `BIGINT` | NULL | Requested user when no grant exists |
| `requested_at` | `TIMESTAMPTZ` | NOT NULL | Request time |
| `accessed_at` | `TIMESTAMPTZ` | NULL | Successful transfer |
| `denial_reason` | `TEXT` | NULL | Why access was denied |
| `retry_at` | `TIMESTAMPTZ` | NULL | Next deferred attempt |

**Example rows**

| id | consent_id | request_id | unlinked_user_id | requested_at | accessed_at | denial_reason | retry_at |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 811 | 801 | R1 | NULL | 2026-12-28T08:20:00+03:30 | 2026-12-28T08:21:00+03:30 | NULL | NULL |
| 812 | 802 | R2 | NULL | 2026-12-28T09:10:00+03:30 | NULL | REVOKED | NULL |
| 813 | NULL | R3 | 13 | 2026-12-28T09:20:00+03:30 | NULL | NO_CONSENT | NULL |

### `s4_verification`

Record the claimed ID even for a missing traversal. Success requires a completed matching track owned by the claimant. FR-03.11.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL, PK | Verification ID |
| `request_id` | `VARCHAR(100)` | NOT NULL, UNIQUE | Unique S5 request key |
| `user_id` | `BIGINT` | NOT NULL | Claimant |
| `requested_trail_id` | `BIGINT` | NOT NULL | Untrusted input, possibly nonexistent |
| `matched_trail_id` | `BIGINT` | NULL, FK → s4_trail.id | Located track, equal to requested ID when present |
| `checked_at` | `TIMESTAMPTZ` | NOT NULL | Decision time |
| `failure` | `TEXT` | NULL | TRAIL_NOT_FOUND, OWNER_MISMATCH or INCOMPLETE_TRACK |

**Example rows**

| id | request_id | user_id | requested_trail_id | matched_trail_id | checked_at | failure |
| --- | --- | --- | --- | --- | --- | --- |
| 901 | V1 | 11 | 101 | 101 | 2026-12-28T09:30:00+03:30 | NULL |
| 902 | V2 | 12 | 102 | 102 | 2026-12-28T09:32:00+03:30 | NULL |
| 903 | V3 | 13 | 999 | NULL | 2026-12-28T09:34:00+03:30 | TRAIL_NOT_FOUND |

### `s4_permit`

At most one permit per successful check. Record a single redemption atomically before expiry. Delivery requires acknowledgement. FR-03.12.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL, PK | Permit ID |
| `verification_id` | `BIGINT` | NOT NULL, FK → s4_verification.id, UNIQUE | Successful check |
| `token_id` | `UUID` | NOT NULL, UNIQUE | Unique token identifier |
| `issued_at` | `TIMESTAMPTZ` | NOT NULL | Issue time |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | Later expiry |
| `delivered_at` | `TIMESTAMPTZ` | NULL | Confirmed delivery |
| `consumed_at` | `TIMESTAMPTZ` | NULL | First confirmed redemption |
| `delivery_error` | `TEXT` | NULL | Last unresolved delivery error |

**Example rows**

| id | verification_id | token_id | issued_at | expires_at | delivered_at | consumed_at | delivery_error |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 911 | 901 | 47c55c6e-23f8-45d2-8d69-000000000003 | 2026-12-28T09:31:00+03:30 | 2026-12-28T10:31:00+03:30 | 2026-12-28T09:32:00+03:30 | 2026-12-28T09:40:00+03:30 | NULL |
| 912 | 902 | 47c55c6e-23f8-45d2-8d69-000000000004 | 2026-12-28T09:33:00+03:30 | 2026-12-28T10:33:00+03:30 | NULL | NULL | TIMEOUT |

### `s4_event`

Exactly one source FK per event. Store the event with the source change in one transaction. A transition event is internal to the simulation. FR-02.7, FR-02.8, FR-03.6.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `event_id` | `UUID` | NOT NULL, PK | Unique event identifier |
| `trail_id` | `BIGINT` | NULL, FK → s4_trail.id | Public track change |
| `notice_id` | `BIGINT` | NULL, FK → s4_notice.id | Advisory change |
| `transition_id` | `BIGINT` | NULL, FK → s4_transition.id | Safety action |
| `event_type` | `VARCHAR(50)` | NOT NULL | Internal event kind |
| `occurred_at` | `TIMESTAMPTZ` | NOT NULL | Source change time |

**Example rows**

| event_id | trail_id | notice_id | transition_id | event_type | occurred_at |
| --- | --- | --- | --- | --- | --- |
| 47c55c6e-23f8-45d2-8d69-000000000005 | NULL | 501 | NULL | notice_created | 2026-12-28T08:15:00+03:30 |
| 47c55c6e-23f8-45d2-8d69-000000000006 | NULL | NULL | 603 | reminder_due | 2026-12-28T15:00:00+03:30 |

### `s4_outbox`

One delivery per event, destination and recipient. Enforce UNIQUE (event_id, destination, recipient_key). Suppress superseded messages. Confirm the current state before retrying reminders. NFR-02, NFR-07.

| Column | Type | Constraint | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL, PK | Delivery ID |
| `event_id` | `UUID` | NOT NULL, FK → s4_event.event_id | Parent event |
| `destination` | `VARCHAR(50)` | NOT NULL | Team code or simulated channel |
| `recipient_key` | `VARCHAR(100)` | NOT NULL | Recipient or service scope |
| `contract_version` | `VARCHAR(20)` | NULL | Version for a service callback |
| `created_at` | `TIMESTAMPTZ` | NOT NULL | Enqueue time |
| `attempts` | `INTEGER` | NOT NULL | Nonnegative attempt count |
| `next_retry_at` | `TIMESTAMPTZ` | NULL | Scheduled retry |
| `delivered_at` | `TIMESTAMPTZ` | NULL | Confirmed delivery |
| `last_error` | `TEXT` | NULL | Last unresolved failure |

**Example rows**

| id | event_id | destination | recipient_key | contract_version | created_at | attempts | next_retry_at | delivered_at | last_error |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 921 | 47c55c6e-23f8-45d2-8d69-000000000005 | S1 | service | 0.1.0 | 2026-12-28T08:15:00+03:30 | 1 | NULL | 2026-12-28T08:16:00+03:30 | NULL |
| 922 | 47c55c6e-23f8-45d2-8d69-000000000005 | S2 | service | 0.1.0 | 2026-12-28T08:15:00+03:30 | 3 | 2026-12-28T15:15:00+03:30 | NULL | TIMEOUT |
| 923 | 47c55c6e-23f8-45d2-8d69-000000000006 | mock | 14 | NULL | 2026-12-28T15:00:00+03:30 | 1 | NULL | 2026-12-28T15:01:00+03:30 | NULL |

## 4. Contract and data

This mapping applies to the BlueByte 18-table design and the S4 contract in `contracts/s4/openapi.yaml`, version `0.1.0` (draft).
The public API uses “track” for a recorded trail and “advisory” for a published notice.
IDs owned by other services have no foreign key into their databases.
Names in the first column are OpenAPI schema names.

### Recorded tracks

| Response | Fields | Source or calculation |
| --- | --- | --- |
| TrackSummary, Track | `id`, `source`, `started_at`, `finished_at`, `difficulty`, `season`, `revision` | Same columns of `s4_trail`. Public reads require `is_public` and a completed traversal. Missing optional metadata is null. |
| TrackSummary, Track | `geometry`, `length_m` | Convert `s4_trail.shape` to GeoJSON. Compute metres with `ST_Length(shape::geography)`. |
| Track | `elevation_profile[].distance_m`, `elevation_m`, `source` | Select `s4_sample` by `trail_id` in `seq` order, excluding discarded points. Use `distance_m` and the first available value of `corrected_m`, `raw_m`. Label it corrected, raw or unavailable. |
| TrackSummary, Track | `elevation_profile_status`, `elevation_range_m` | From retained samples and the S6 correction retry indicated by `s4_trail.retry_at`. Return unavailable with no usable heights, pending for an outstanding correction, uncorrected if raw values remain, otherwise available. Range is the difference between maximum and minimum usable heights, or null with fewer than two. |

### Reports and notices

| Response | Fields | Source or calculation |
| --- | --- | --- |
| ReportReceipt | `report_id`, `created_at`, `status` | `s4_report.id`, `created_at` and the initial pending_review state before the first review. |
| ReviewReceipt | `review_id`, `report_id`, `decision`, `reviewed_at`, `notice_id` | `s4_review.id`, `report_id`, `decision`, `reviewed_at` and `s4_report.notice_id` after the decision. |
| Advisory | `id`, `category`, `severity`, `area`, `valid_from`, `valid_to`, `body`, `published_at`, `revision` | Same columns of `s4_notice`. Serialize its area as GeoJSON. |
| Advisory | `sources[].origin`, `trust`, `place_id`, `road_id` | Join `s4_report.notice_id` to `s4_notice.id`. Omit missing external IDs and never expose the reporter ID. |
| AdvisoryMatches | `complete` | Result of the spatial and temporal matching operation and availability of current reference data. Incomplete coverage differs from a successful empty match. |
| receiveHeritageSiteClosure | `report_id` | ID of the local report keyed by S7 origin and the supplied closure identifier in `s4_report.source_id`. |

### Safety plans

| Response | Fields | Source or calculation |
| --- | --- | --- |
| SafetyPlan | `id`, `planned_route_id`, `route`, `starts_at`, `return_at`, `invite_until`, `status`, `activated_at`, `closed_at` | Same columns of `s4_plan`. Convert the optional user-entered line to GeoJSON. An S6 reference alone does not populate `route`. |
| SafetyPlan | `companion_ids`, `confirmed_companion_ids` | Collect `s4_companion.user_id` by plan. Use `response = 'accepted'` for the confirmed subset. |
| PlanReceipt | `id`, `status`, `occurred_at` | For state changes use `s4_transition.plan_id`, `to_status` and `occurred_at`. A reply without a state change uses the current plan ID and status plus `s4_companion.responded_at`. |
| LocationReceipt | `point_id`, `recorded_at`, `received_at` | Same columns of `s4_location` for the unique pair `(plan_id, point_id)`. An identical retry returns the original receipt. |

### Restricted operations and webhooks

| Response or event | Fields | Source or calculation |
| --- | --- | --- |
| HistoryItem | `trail_id`, `length_m`, `finished_at` | Select the user's completed `s4_trail` rows within the scope of an active `s4_consent` for the S3 event. Compute length as above. Log the access decision in `s4_access_log`. |
| VerificationResult | `verified`, `reason` | Check ownership and completion in `s4_trail`. Use `s4_verification.matched_trail_id` and `failure`. Only a successful check can issue a permit. |
| VerificationResult | `permit`, `expires_at` | Sign the verified claim using the service signing facility with `s4_permit.token_id`, `issued_at`, `expires_at` and the linked verification. Return the expiry. The sample token is inert. |
| TrackChange, AdvisoryChange | `event_id`, `kind`, `occurred_at`, `track_id` or `advisory_id` | `s4_event.event_id`, the public change kind from `event_type`, `occurred_at`, and `trail_id` or `notice_id`. |
| TrackChange, AdvisoryChange | `track` or `advisory` | Public TrackSummary or Advisory as above. Send null on expiry. Use `s4_outbox` to track each destination and recipient. Suppress stale deliveries after a newer change. |
| DeliveryReceipt | `event_id`, `accepted` | The receiver echoes the event ID and acknowledges delivery. S4 records the result in `s4_outbox.delivered_at` or in its retry fields. |
| TrackList, AdvisoryList, AdvisoryMatches, HistoryPage | `count`, `next`, `previous`, `results` | Count the authorized query, build links from request pagination and return the selected page of the mapped items. Keep the same filters for subsequent pages. Use a fresh request_id per S3 history page. |
| Shared errors | Field messages or `detail` | Input validation, authorization, missing records or a conflicting retry. These messages are generated at request time. |

The S5 permit format, S7 input format, external ID types and consumer-specific callbacks remain subject to agreement.
