# Hackathon Management System

## High-Level Design (HLD)

| Document attribute | Value |
| --- | --- |
| Document type | High-Level Technical Design |
| Audience | Architects, stakeholders, engineering leads, developers, operations |
| Status | Proposed baseline |
| Version | 1.0 |
| Date | 10 December 2026 |
| Primary stack | React, NestJS (Node.js/TypeScript), MySQL |
| Deployment approach | Containerized modular monolith; horizontally scalable when required |

---

## 1. Executive Summary

The Hackathon Management System (HMS) is a web application for managing
the lifecycle of an internal or external hackathon: participant
registration, project submission, team membership, judge and panel
administration, presentation scheduling, evaluation, scoring, and result
publication.

The proposed solution uses:

- **React** for the web application.
- **NestJS** for a modular, API-first backend.
- **MySQL** as the transactional system of record.
- **Redis + BullMQ** for asynchronous jobs such as email, reminders,
    and notification delivery.
- **Docker** for repeatable packaging and deployment.
- **Nginx or a cloud ingress/load balancer** as the edge/reverse-proxy
    layer when deployed beyond a single instance.

The initial implementation should be a **modular monolith**, not a
microservices system. This keeps deployment and data consistency
straightforward while preserving clear module boundaries. The backend
can be scaled horizontally by running multiple stateless NestJS
instances behind a load balancer. Kafka is intentionally excluded from
the initial design: the expected workflows do not justify the
operational overhead of a distributed event-streaming platform. It can
be introduced if future requirements demonstrate high event throughput,
independent consumers, replay, or cross-service streaming needs.

This document is a proposed target design. Items explicitly marked
**TBD** require stakeholder confirmation before implementation.

## 2. Goals and Non-Goals

### 2.1 Goals

1.  Provide role-appropriate experiences for participants,
    administrators, and judges.
2.  Allow participants to register projects and manage project team
    members.
3.  Allow administrators to create hackathons, manage users, configure
    panels, assign judges, allocate projects, and schedule
    presentations.
4.  Allow judges to view assigned projects and submit structured scores
    and feedback.
5.  Support configurable scoring criteria and weighted scoring.
6.  Provide project status visibility and publish final results.
7.  Maintain an auditable record of important administrative and
    evaluation actions.
8.  Support secure, reliable operation with a clear path to horizontal
    scaling.

### 2.2 Non-goals for the first release

- Native mobile applications.
- Public social networking or participant chat.
- Real-time video conferencing or presentation streaming.
- A general-purpose workflow engine.
- Microservices decomposition.
- Kafka-based event streaming.
- Multi-region active-active deployment.
- Automated plagiarism detection or AI judging.

These can be considered as separate product increments if required.

## 3. Stakeholders and User Roles

| Role | Primary responsibilities |
| --- | --- |
| Participant | Register/login, create and edit a project, add team members, submit project details, view schedule and results |
| Administrator | Configure hackathons, manage users, create panels, assign judges, allocate projects, schedule presentations, monitor progress, publish results |
| Judge | View assigned panel/project schedule, review project submissions, enter scores and feedback |
| System operator | Deploy, monitor, back up, and support the application |

A user may hold more than one role. The authorization model therefore
uses a many-to-many `user_roles` relationship rather than a single role
column on `users`.

**Authorization note:** Roles define broad capabilities. Resource-level
checks must additionally verify that a judge is assigned to the relevant
panel/project and that a participant is a member of the relevant
project.

## 4. Scope and Functional Capabilities

### 4.1 Participant capabilities

- Register and authenticate.
- View available hackathons and eligibility/instructions.
- Create a project and save it as a draft.
- Edit project details while the project is editable.
- Add or remove team members, subject to configured rules.
- Submit the project.
- View project details, submission status, presentation schedule, and
    published results.
- Search/filter projects where visibility rules permit.

### 4.2 Administrator capabilities

- Create and manage hackathons.
- Manage users and assign roles.
- View/search/filter users and projects.
- View project details and submission status.
- Create and manage panels.
- Assign judges to panels.
- Allocate projects to panels.
- Schedule presentation slots and manage schedule conflicts.
- Monitor evaluation completion.
- Configure scoring criteria and weights.
- Publish results and winners.

### 4.3 Judge capabilities

- View assigned panels and scheduled projects.
- Open project submissions and supporting links/files.
- Submit scores against configured criteria.
- Provide strengths, improvement suggestions, and comments.
- Save a draft evaluation if enabled.
- Submit/finalize an evaluation.
- View their own submitted evaluations subject to policy.

### 4.4 Proposed lifecycle

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'primaryColor':'#e8f4fc','primaryTextColor':'#1a1a1a','primaryBorderColor':'#1565c0','lineColor':'#546e7a','secondaryColor':'#fff8e1','tertiaryColor':'#f3e5f5'}}}%%
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: Participant submits
    Submitted --> UnderReview: Admin starts review
    UnderReview --> Scheduled: Project allocated and scheduled
    Scheduled --> EvaluationInProgress: Presentation/review begins
    EvaluationInProgress --> Evaluated: Required evaluations submitted
    Evaluated --> ResultPublished: Admin publishes results
    Draft --> Withdrawn: Participant/admin withdraws
    Submitted --> Withdrawn: Admin/participant withdraws per policy
    Scheduled --> Disqualified: Admin disqualifies
    Evaluated --> ResultPublished

    classDef draft fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    classDef progress fill:#fff8e1,stroke:#f9a825,color:#e65100
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    classDef terminal fill:#ffebee,stroke:#c62828,color:#b71c1c
    class Draft draft
    class Submitted,UnderReview,Scheduled,EvaluationInProgress progress
    class Evaluated,ResultPublished done
    class Withdrawn,Disqualified terminal
```

The exact status transitions, who may trigger them, and whether edits
are allowed after submission must be confirmed as business rules. Avoid
implementing status changes as arbitrary free-form strings.

## 5. High-Level Architecture

### 5.1 Architecture principles

- **Modular monolith first:** one deployable backend with explicit
    domain modules.
- **API-first:** React communicates with NestJS through versioned REST
    APIs.
- **Relational integrity:** MySQL foreign keys and transactions
    protect core business data.
- **Stateless application tier:** backend instances do not depend on
    local session state.
- **Asynchronous side effects:** email and reminder delivery must not
    block user-facing transactions.
- **Least privilege:** role checks and resource ownership/assignment
    checks are enforced server-side.
- **Observable by design:** structured logs, health checks, metrics,
    and audit events.
- **Incremental scale:** add replicas and infrastructure only when
    load or availability requirements justify them.

### 5.2 Logical architecture diagram

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'primaryColor':'#e8f4fc','primaryTextColor':'#1a1a1a','primaryBorderColor':'#1565c0','lineColor':'#546e7a','secondaryColor':'#fff8e1','tertiaryColor':'#f3e5f5'}}}%%
flowchart TB
    subgraph Client["Client Layer"]
        P["Participant Portal<br/>React"]
        A["Admin Portal<br/>React"]
        J["Judge Portal<br/>React"]
    end

    subgraph Edge["Edge Layer"]
        E["HTTPS / Nginx / Cloud Ingress<br/>TLS termination, routing, rate limits"]
    end

    subgraph App["Application Layer - NestJS Modular Monolith"]
        AUTH["Authentication & Authorization"]
        USER["User Management"]
        HACK["Hackathon Management"]
        PROJ["Project & Team Management"]
        PANEL["Panel & Judge Management"]
        SCHED["Allocation & Scheduling"]
        EVAL["Evaluation & Scoring"]
        RESULT["Results & Reporting"]
        NOTIFY["Notification Module"]
        AUDIT["Audit Module"]
    end

    subgraph Data["Data & Async Layer"]
        DB[("MySQL<br/>System of record")]
        REDIS[("Redis<br/>Queue/cache")]
        WORKER["BullMQ Worker<br/>Email and reminders"]
        MAIL["Email Provider"]
        OBS["Logs / Metrics / Traces"]
    end

    P --> E
    A --> E
    J --> E
    E --> AUTH
    E --> USER
    E --> HACK
    E --> PROJ
    E --> PANEL
    E --> SCHED
    E --> EVAL
    E --> RESULT

    AUTH --> DB
    USER --> DB
    HACK --> DB
    PROJ --> DB
    PANEL --> DB
    SCHED --> DB
    EVAL --> DB
    RESULT --> DB
    AUDIT --> DB

    NOTIFY --> REDIS
    REDIS --> WORKER
    WORKER --> MAIL
    AUTH -. security events .-> AUDIT
    PROJ -. business events .-> AUDIT
    SCHED -. business events .-> AUDIT
    EVAL -. business events .-> AUDIT

    App --> OBS
    WORKER --> OBS
    style Client fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Edge fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style Data fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
```

The diagram is logical. In the initial deployment, the NestJS modules
can run in one API process, while the BullMQ worker runs as a separate
process/container using the same codebase and shared Redis/MySQL
infrastructure.

### 5.3 Deployment architecture diagram

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'primaryColor':'#e8f4fc','primaryTextColor':'#1a1a1a','primaryBorderColor':'#1565c0','lineColor':'#546e7a','secondaryColor':'#fff8e1','tertiaryColor':'#f3e5f5'}}}%%
flowchart TB
    USERS["Users' browsers"]
    DNS["DNS"]
    EDGE["HTTPS ingress / Nginx / Load Balancer"]
    FE["React static assets<br/>CDN or web server"]
    API1["NestJS API instance 1"]
    API2["NestJS API instance 2<br/>(optional replica)"]
    W1["BullMQ worker"]
    MYSQL[("Managed MySQL / MySQL server")]
    REDIS[("Redis")]
    EMAIL["SMTP / Email API"]
    MON["Monitoring and centralized logs"]
    BACKUP["Automated database backups"]

    USERS --> DNS
    DNS --> EDGE
    EDGE --> FE
    EDGE --> API1
    EDGE -. when scaled .-> API2
    API1 --> MYSQL
    API2 --> MYSQL
    API1 --> REDIS
    API2 --> REDIS
    REDIS --> W1
    W1 --> MYSQL
    W1 --> EMAIL
    API1 --> MON
    API2 --> MON
    W1 --> MON
    MYSQL --> BACKUP
    style USERS fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style EDGE fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style FE fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style API1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style API2 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style W1 fill:#fff8e1,stroke:#f9a825,stroke-width:2px
    style MYSQL fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style REDIS fill:#ffebee,stroke:#c62828,stroke-width:2px
    style EMAIL fill:#eceff1,stroke:#455a64,stroke-width:2px
    style MON fill:#e0f2f1,stroke:#00695c,stroke-width:2px
    style BACKUP fill:#e0f2f1,stroke:#00695c,stroke-width:2px
```

**Deployment notes**

- A single API instance is sufficient for local development and an
    initial low-traffic deployment.
- A reverse proxy is useful for TLS termination, routing, and serving
    static assets. A dedicated load balancer becomes relevant when
    multiple API replicas or high availability are required.
- If multiple API instances are used, all instances must share the
    same MySQL and Redis services. Do not rely on in-memory sessions,
    local uploads, or process-local job queues.
- Use managed MySQL/Redis where operationally appropriate. Keep
    database and Redis endpoints on private networks.
- Store uploaded files in object storage rather than on an API
    container's local filesystem.
- The worker should be independently deployable and scalable from the
    API.

## 6. Component and Module Design

| Module | Responsibilities | Owns / manages |
| --- | --- | --- |
| Auth | Login, token issuance/refresh, logout, password reset or SSO integration | Authentication credentials/tokens |
| Users | User profile, activation, role assignment, manager hierarchy if required | Users, roles, user_roles |
| Hackathons | Hackathon setup, dates, rules, registration/submission windows | Hackathons, configuration |
| Projects | Project CRUD, submission, team membership, attachments/links | Projects, project_members, submission metadata |
| Panels | Panel setup, judge assignment, panel membership | Panels, panel_judges |
| Scheduling | Project-to-panel allocation, time slots, conflict checks | Project allocations/schedule |
| Evaluation | Criteria, judge scoring, comments, finalization | Criteria, evaluations, evaluation_scores |
| Results | Aggregation, ranking, winner publication | Result snapshots/publication |
| Notifications | Email and in-app notification orchestration | Notification records and queue jobs |
| Audit | Record security-sensitive and business-critical changes | Audit log |

Modules should communicate through well-defined application services and
domain events rather than reaching into each other's repositories
arbitrarily. A module boundary does not require a separate microservice
or separate database in the first release.

## 7. Data Model and Database Design

### 7.1 Design recommendations

The initial whiteboard model is a good starting point. The following
changes make it more robust:

1.  Add a `hackathons` entity so the system can support more than one
    event.
2.  Move role definitions out of `users.role` into `roles` and
    `user_roles`.
3.  Use `project_members` for the many-to-many relationship between
    users and projects.
4.  Keep panel/judge membership in `panel_judges`.
5.  Model project scheduling as an allocation/slot entity rather than
    storing scheduling fields directly on a generic panel.
6.  Model evaluation separately from allocation, and store
    criterion-level scores in child rows.
7.  Add unique constraints to prevent duplicate membership and
    assignment records.
8.  Add timestamps, status fields, foreign keys, and indexes to
    operational tables.
9.  Use a consistent naming convention and explicit foreign-key names.

### 7.2 Proposed entity relationship diagram

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'primaryColor':'#e8f4fc','primaryBorderColor':'#1565c0'}}}%%
erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned
    USERS ||--o{ USERS : manages

    HACKATHONS ||--o{ PROJECTS : contains
    HACKATHONS ||--o{ PANELS : configures
    HACKATHONS ||--o{ SCORE_CRITERIA : defines

    USERS ||--o{ PROJECTS : creates
    PROJECTS ||--o{ PROJECT_MEMBERS : has
    USERS ||--o{ PROJECT_MEMBERS : joins

    PANELS ||--o{ PANEL_JUDGES : includes
    USERS ||--o{ PANEL_JUDGES : judges

    PROJECTS ||--o{ PROJECT_PANEL_ALLOCATIONS : allocated
    PANELS ||--o{ PROJECT_PANEL_ALLOCATIONS : hosts

    PROJECT_PANEL_ALLOCATIONS ||--o{ EVALUATIONS : receives
    USERS ||--o{ EVALUATIONS : submits
    EVALUATIONS ||--o{ EVALUATION_SCORES : contains
    SCORE_CRITERIA ||--o{ EVALUATION_SCORES : scored_against

    USERS ||--o{ AUDIT_LOGS : performs
    USERS ||--o{ NOTIFICATIONS : receives
```

### 7.3 Proposed tables

The following is a logical schema, not a complete migration script.
Choose `BIGINT UNSIGNED` or UUID consistently based on deployment and
integration requirements. For a conventional MySQL application,
auto-incrementing `BIGINT` primary keys are a reasonable default;
public-facing identifiers can be separate UUID/ULID values.

#### `users`

| Column | Type (suggested) | Notes |
| --- | --- | --- |
| id | BIGINT PK | Internal identifier |
| public_id | CHAR(36) UNIQUE | Optional opaque public identifier |
| employee_code | VARCHAR(50) UNIQUE NULL | If organization identity exists |
| name | VARCHAR(150) | Required |
| email | VARCHAR(255) UNIQUE | Required; normalize case |
| designation | VARCHAR(150) NULL | From initial concept |
| department | VARCHAR(150) NULL | Optional |
| manager_id | BIGINT FK users.id NULL | Replaces free-form `reports_to` |
| password_hash | VARCHAR(255) NULL | Null when using external SSO |
| status | VARCHAR(30) | ACTIVE, INACTIVE, BLOCKED |
| created_at / updated_at | DATETIME(3) | Standard audit timestamps |

Do not store plaintext passwords. If corporate SSO is selected,
authentication may be delegated to the identity provider and local
password storage omitted.

#### `roles`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| code | VARCHAR(50) UNIQUE | PARTICIPANT, ADMIN, JUDGE |
| name | VARCHAR(100) | Display name |
| description | VARCHAR(255) NULL |  |

#### `user_roles`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| user_id | BIGINT FK | References users.id |
| role_id | BIGINT FK | References roles.id |
| assigned_by | BIGINT FK users.id NULL | Audit context |
| created_at | DATETIME(3) |  |

Unique constraint: `(user_id, role_id)`.

#### `hackathons`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| name | VARCHAR(200) |  |
| code | VARCHAR(80) UNIQUE | Stable event code |
| description | TEXT NULL |  |
| theme | VARCHAR(255) NULL |  |
| start_at / end_at | DATETIME(3) | Event window |
| registration_start_at / registration_end_at | DATETIME(3) NULL | Optional |
| submission_deadline | DATETIME(3) NULL | Optional |
| status | VARCHAR(30) | DRAFT, OPEN, IN_PROGRESS, COMPLETED, CANCELLED |
| created_by | BIGINT FK users.id |  |
| created_at / updated_at | DATETIME(3) |  |

#### `projects`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| hackathon_id | BIGINT FK | Required |
| title | VARCHAR(200) |  |
| description | TEXT |  |
| problem_statement | TEXT NULL |  |
| team_name | VARCHAR(150) NULL |  |
| spoc_user_id | BIGINT FK users.id | Team/project point of contact |
| repository_url | VARCHAR(500) NULL |  |
| demo_url | VARCHAR(500) NULL |  |
| presentation_url | VARCHAR(500) NULL |  |
| status | VARCHAR(30) | DRAFT, SUBMITTED, UNDER_REVIEW, SCHEDULED, EVALUATED, WITHDRAWN, DISQUALIFIED |
| submitted_at | DATETIME(3) NULL |  |
| created_at / updated_at | DATETIME(3) |  |

Recommended index: `(hackathon_id, status)`. Consider a uniqueness rule
for project title/team name only if the business explicitly requires it.

#### `project_members`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| project_id | BIGINT FK |  |
| user_id | BIGINT FK |  |
| member_role | VARCHAR(30) | SPOC, MEMBER |
| joined_at | DATETIME(3) |  |

Unique constraint: `(project_id, user_id)`. If one user can participate
in only one project per hackathon, enforce that business rule
transactionally and with an appropriate uniqueness strategy.

#### `panels`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| hackathon_id | BIGINT FK |  |
| name | VARCHAR(150) |  |
| description | TEXT NULL |  |
| round_name | VARCHAR(100) NULL | E.g. preliminary/final |
| location | VARCHAR(255) NULL | Room or meeting location |
| capacity | INT NULL | Optional planning limit |
| status | VARCHAR(30) | ACTIVE, INACTIVE |
| created_at / updated_at | DATETIME(3) |  |

A panel represents a judging group/venue for a round. Keep the actual
project time slot in the allocation/schedule table.

#### `panel_judges`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| panel_id | BIGINT FK |  |
| judge_user_id | BIGINT FK users.id |  |
| assigned_at | DATETIME(3) |  |

Unique constraint: `(panel_id, judge_user_id)`.

#### `project_panel_allocations`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| project_id | BIGINT FK |  |
| panel_id | BIGINT FK |  |
| scheduled_start_at | DATETIME(3) |  |
| scheduled_end_at | DATETIME(3) |  |
| presentation_order | INT NULL |  |
| status | VARCHAR(30) | PLANNED, CONFIRMED, IN_PROGRESS, COMPLETED, NO_SHOW, CANCELLED |
| allocated_by | BIGINT FK users.id |  |
| created_at / updated_at | DATETIME(3) |  |

Recommended indexes: `(panel_id, scheduled_start_at)`,
`(project_id, status)`. Validate that end time is after start time, that
a panel has no overlapping slots, and that a project does not have
conflicting active allocations. These checks must be performed
transactionally; MySQL does not provide a simple general-purpose
exclusion constraint for time overlaps.

If the event has multiple judging rounds, add a `rounds` table and
reference `round_id` from panels and allocations. Do not overload
`round_name` as a permanent identifier.

#### `score_criteria`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| hackathon_id | BIGINT FK |  |
| name | VARCHAR(150) | E.g. innovation, technical execution |
| description | TEXT NULL |  |
| max_score | DECIMAL(7,2) | Maximum allowed score |
| weight | DECIMAL(7,4) | Weight used in aggregate |
| display_order | INT |  |
| is_active | BOOLEAN |  |

Validate that weights sum to the agreed total for the relevant
hackathon/round. Define whether judges score all criteria and whether
criteria can differ by round.

#### `evaluations`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| allocation_id | BIGINT FK | Connects evaluation to scheduled project/panel |
| judge_user_id | BIGINT FK users.id |  |
| status | VARCHAR(30) | DRAFT, SUBMITTED, LOCKED |
| strengths | TEXT NULL | What went well |
| improvements | TEXT NULL | Things to improve |
| comments | TEXT NULL | General feedback |
| submitted_at | DATETIME(3) NULL |  |
| created_at / updated_at | DATETIME(3) |  |

Unique constraint: `(allocation_id, judge_user_id)` if each judge
submits one evaluation per allocated project. If multiple
attempts/reviews are required, use an explicit evaluation version or
attempt model rather than removing the constraint without a policy.

#### `evaluation_scores`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| evaluation_id | BIGINT FK |  |
| score_criteria_id | BIGINT FK |  |
| score | DECIMAL(7,2) | Must be between zero and max_score |
| comment | TEXT NULL | Optional criterion-specific feedback |

Unique constraint: `(evaluation_id, score_criteria_id)`.

#### `notifications`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| user_id | BIGINT FK users.id | Recipient |
| type | VARCHAR(80) | PROJECT_SUBMITTED, SCHEDULE_CHANGED, etc. |
| channel | VARCHAR(30) | EMAIL, IN_APP |
| payload | JSON | Template variables/context |
| status | VARCHAR(30) | PENDING, SENT, FAILED |
| sent_at | DATETIME(3) NULL |  |
| created_at | DATETIME(3) |  |

#### `audit_logs`

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGINT PK |  |
| actor_user_id | BIGINT FK users.id NULL | Null for system actions |
| action | VARCHAR(100) | e.g. PROJECT_ALLOCATED |
| entity_type | VARCHAR(80) |  |
| entity_id | VARCHAR(80) |  |
| before_data | JSON NULL | Avoid secrets/credentials |
| after_data | JSON NULL | Avoid secrets/credentials |
| ip_address | VARCHAR(45) NULL | Apply privacy policy |
| created_at | DATETIME(3) |  |

Audit logs should be append-only to the application role wherever
practical. Define retention and access policies.

### 7.4 Important relationship and integrity rules

- One hackathon has many projects, panels, and scoring criteria.
- A project belongs to one hackathon.
- A project has one or more members; a user may participate in
    multiple projects only if event policy permits.
- A panel belongs to one hackathon and can have multiple judges.
- A project can have one or more allocations over different rounds,
    but conflicting active schedules must be prevented.
- An evaluation belongs to one allocation and one judge.
- A judge must be assigned to the panel before submitting an
    evaluation for a project allocated to that panel.
- An evaluation contains one score per active criterion.
- A result must not be treated as final until the required evaluation
    set is complete and an administrator publishes it.

### 7.5 Normalization and denormalization

Keep transactional entities normalized. Do not store judge names,
project titles, or panel names redundantly in relationship tables unless
a deliberate historical snapshot is required. For published results, a
result snapshot may be useful to preserve what was announced even if
later configuration changes. Add such a table only when result
immutability is a confirmed requirement.

## 8. Data Flows

### 8.1 Participant project submission

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'actorBkg':'#e3f2fd','actorBorder':'#1565c0','actorTextColor':'#0d47a1','signalColor':'#546e7a','noteBkgColor':'#fff8e1'}}}%%
sequenceDiagram
    actor Participant
    participant UI as React UI
    participant API as NestJS API
    participant Auth as Auth/RBAC
    participant Project as Project Module
    participant DB as MySQL
    participant Queue as Redis/BullMQ
    participant Worker as Notification Worker
    participant Mail as Email Provider

    Participant->>UI: Create/edit project
    UI->>API: POST/PUT project
    API->>Auth: Validate token and participant role
    Auth-->>API: Authorized
    API->>Project: Validate hackathon window and membership rules
    Project->>DB: Begin transaction
    Project->>DB: Save project and members
    Project->>DB: Set status = SUBMITTED
    Project->>DB: Write audit record / outbox event
    Project->>DB: Commit
    Project-->>API: Submission confirmation
    API-->>UI: 201 Created / success
    UI-->>Participant: Show submitted status
    Project->>Queue: Enqueue notification (after commit/outbox dispatch)
    Queue->>Worker: Deliver job
    Worker->>Mail: Send confirmation
```

**Reliability requirement:** Do not enqueue a notification before the
database transaction commits. For stronger delivery guarantees, write an
outbox record in the same MySQL transaction and have a worker
publish/process it. Queue jobs should be idempotent because retries can
occur.

### 8.2 Admin panel and judge setup

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'actorBkg':'#e3f2fd','actorBorder':'#1565c0','actorTextColor':'#0d47a1','signalColor':'#546e7a','noteBkgColor':'#fff8e1'}}}%%
sequenceDiagram
    actor Admin
    participant UI as React Admin
    participant API as NestJS
    participant Auth as Authorization
    participant Panel as Panel Module
    participant DB as MySQL

    Admin->>UI: Create panel
    UI->>API: POST /hackathons/{id}/panels
    API->>Auth: Verify ADMIN role and hackathon scope
    Auth-->>API: Authorized
    API->>Panel: Validate panel configuration
    Panel->>DB: Insert panel
    DB-->>Panel: Panel ID
    Panel-->>API: Created panel
    API-->>UI: 201 Created
    Admin->>UI: Assign judges
    UI->>API: POST /panels/{id}/judges
    API->>Auth: Verify ADMIN role
    API->>Panel: Validate judge users and duplicates
    Panel->>DB: Insert panel_judges rows
    DB-->>Panel: Assignment saved
    API-->>UI: Assignment confirmation
```

### 8.3 Project allocation and scheduling

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'actorBkg':'#e3f2fd','actorBorder':'#1565c0','actorTextColor':'#0d47a1','signalColor':'#546e7a','noteBkgColor':'#fff8e1'}}}%%
sequenceDiagram
    actor Admin
    participant UI as React Admin
    participant API as NestJS
    participant Scheduler as Scheduling Module
    participant DB as MySQL
    participant Queue as BullMQ

    Admin->>UI: Select project, panel and time slot
    UI->>API: POST /allocations
    API->>Scheduler: Validate request
    Scheduler->>DB: Begin transaction
    Scheduler->>DB: Lock/check relevant panel schedule
    Scheduler->>DB: Check panel and project conflicts
    Scheduler->>DB: Insert allocation
    Scheduler->>DB: Write audit/outbox event
    Scheduler->>DB: Commit
    Scheduler-->>API: Allocation created
    API-->>UI: 201 Created
    Scheduler->>Queue: Enqueue schedule notifications after commit
```

The scheduling service must handle concurrent admin requests. Use a
transaction and a consistent locking strategy (for example, locking a
panel schedule row or a dedicated scheduling resource) so two requests
cannot book overlapping slots simultaneously.

### 8.4 Judge evaluation and scoring

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'actorBkg':'#e3f2fd','actorBorder':'#1565c0','actorTextColor':'#0d47a1','signalColor':'#546e7a','noteBkgColor':'#fff8e1'}}}%%
sequenceDiagram
    actor Judge
    participant UI as React Judge
    participant API as NestJS
    participant Auth as Authorization
    participant Eval as Evaluation Module
    participant DB as MySQL
    participant Queue as BullMQ

    Judge->>UI: Open assigned project
    UI->>API: GET allocation/project
    API->>Auth: Verify JUDGE role and panel assignment
    Auth-->>API: Authorized
    API-->>UI: Project and criteria
    Judge->>UI: Enter scores and feedback
    UI->>API: PUT evaluation draft / POST submit
    API->>Auth: Re-check judge assignment
    API->>Eval: Validate criteria and score ranges
    Eval->>DB: Begin transaction
    Eval->>DB: Save evaluation and criterion scores
    Eval->>DB: Set status = SUBMITTED
    Eval->>DB: Write audit/outbox event
    Eval->>DB: Commit
    API-->>UI: Evaluation submitted
    Eval->>Queue: Enqueue progress notification
```

### 8.5 Results publication

1.  Admin requests evaluation completion summary.
2.  Backend checks required allocations and required judge evaluations.
3.  Scoring service calculates weighted scores using the configured
    formula.
4.  Backend presents rankings and exceptions to an authorized
    administrator.
5.  Administrator confirms publication.
6.  Backend persists publication status/snapshot and audit event in a
    transaction.
7.  Notifications are queued for relevant participants.

The scoring formula, tie-break rules, treatment of missing evaluations,
and result visibility are business decisions and must be agreed before
implementation.

## 9. API Design

Use REST APIs under `/api/v1`. Return consistent error structures and
use DTO validation in NestJS.

| Domain | Example endpoints |
| --- | --- |
| Authentication | `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout` |
| Users | `GET /users`, `GET /users/:id`, `PATCH /users/:id`, `PUT /users/:id/roles` |
| Hackathons | `GET /hackathons`, `POST /hackathons`, `GET /hackathons/:id`, `PATCH /hackathons/:id` |
| Projects | `GET /projects`, `POST /projects`, `GET /projects/:id`, `PATCH /projects/:id`, `POST /projects/:id/submit` |
| Team members | `POST /projects/:id/members`, `DELETE /projects/:id/members/:userId` |
| Panels | `GET /hackathons/:id/panels`, `POST /hackathons/:id/panels` |
| Panel judges | `PUT /panels/:id/judges`, `DELETE /panels/:id/judges/:userId` |
| Allocations | `GET /allocations`, `POST /allocations`, `PATCH /allocations/:id`, `POST /allocations/:id/cancel` |
| Evaluations | `GET /judge/allocations`, `GET /allocations/:id/evaluation`, `PUT /evaluations/:id/draft`, `POST /evaluations/:id/submit` |
| Criteria | `GET /hackathons/:id/criteria`, `POST /hackathons/:id/criteria` |
| Results | `GET /hackathons/:id/results`, `POST /hackathons/:id/results/publish` |

Endpoint details are illustrative. Final contracts should specify
request/response DTOs, pagination, filtering, sorting, idempotency, and
authorization rules.

### 9.1 API conventions

- Use HTTP status codes consistently.
- Use `GET` for reads, `POST` for creation/commands, `PATCH` for
    partial updates, and `DELETE` for removal where soft deletion is not
    required.
- Use pagination for collection endpoints (`page`, `pageSize` or
    cursor-based pagination).
- Whitelist sortable/filterable fields; never interpolate
    user-provided SQL identifiers.
- Use optimistic concurrency (`version` column or `updated_at` check)
    for sensitive concurrent edits where needed.
- Use idempotency keys for operations where duplicate requests would
    be harmful, such as submission or result publication.
- Publish an OpenAPI/Swagger specification from NestJS.

## 10. Technology Stack and Rationale

| Layer | Proposed technology | Rationale |
| --- | --- | --- |
| Frontend | React + TypeScript | Component ecosystem, type safety, maintainable UI |
| Routing | React Router | Client-side role-aware routing |
| Server state | TanStack Query | API caching, retries, invalidation, loading states |
| UI components | Material UI or Ant Design | Accessible enterprise-style forms, tables, and dialogs |
| Backend | Node.js + NestJS + TypeScript | Modular architecture, dependency injection, guards, pipes, testability |
| API | REST + OpenAPI | Straightforward browser integration and contract documentation |
| ORM/data access | Prisma **or** TypeORM | Typed database access and migrations; select one and standardize |
| Database | MySQL 8.x | ACID transactions, relational constraints, mature operations |
| Cache/queue backend | Redis | Shared cache and BullMQ queue storage |
| Background jobs | BullMQ | Retries, delayed jobs, concurrency control for notifications/reminders |
| Web server/edge | Nginx or cloud ingress | TLS termination, routing, compression, rate limiting |
| File storage | S3-compatible object storage | Durable storage for presentations and attachments |
| Containers | Docker | Consistent development and deployment environments |
| CI/CD | GitHub Actions, GitLab CI, or organization standard | Automated test/build/deploy pipeline |
| Observability | Structured logs + OpenTelemetry-compatible metrics/traces | Production troubleshooting and service health |
| Testing | Jest, Supertest, React Testing Library, Playwright | Unit, API integration, and end-to-end coverage |

### 10.1 ORM selection

Choose **one** ORM rather than mixing both.

- **Prisma:** strong TypeScript developer experience, clear schema and
    generated client, productive for a new application.
- **TypeORM:** familiar entity/repository model and NestJS
    integration; useful if the team prefers decorator-based entities.

Whichever is selected, use explicit migrations, review generated SQL for
critical operations, and retain database constraints as the final
integrity boundary.

### 10.2 Why BullMQ instead of Kafka initially?

BullMQ is appropriate for bounded background work: emails, reminders,
notification retries, scheduled tasks, and report generation. Kafka is
designed for durable event streaming and high-scale multi-consumer event
distribution. The initial HMS workflows do not require that complexity.

Use a transactional outbox pattern for important events so that a
committed business change cannot be lost between MySQL and the queue.
Kafka can be reconsidered if the system later has multiple independent
services/consumers, high event volume, replay requirements, or broader
event-streaming use cases.

### 10.3 Why not microservices initially?

The domain is cohesive, the first release is expected to have moderate
traffic, and transactions span related entities such as project
allocation and evaluation. A modular monolith provides simpler
deployment, debugging, and transactional consistency. Maintain module
boundaries so that a future extraction is possible if independent
scaling or team ownership requires it.

## 11. Security Design

### 11.1 Authentication

- Use the organization's identity provider/SSO if available; otherwise
    use secure password authentication.
- Use short-lived access tokens and a controlled refresh-token
    strategy.
- Store refresh tokens securely (hashed server-side if persisted);
    protect browser tokens against XSS/CSRF according to the chosen
    cookie or token approach.
- Enforce HTTPS in all non-local environments.
- Implement logout/revocation behavior.

### 11.2 Authorization

- Implement NestJS guards for authentication and role-based
    authorization.
- Enforce resource-level authorization in application services:
    -   Participants can edit only projects they are permitted to
        manage.
    -   Judges can access only projects allocated to their panels and
        rounds.
    -   Administrators can perform administrative actions only within
        their authorized scope.
- Never rely on hiding UI controls as the security boundary.
- Audit role changes, allocations, evaluation submissions, and result
    publication.

### 11.3 Application and data security

- Validate and sanitize all incoming DTOs.
- Use parameterized database operations through the ORM.
- Apply rate limiting to login, token, and sensitive endpoints.
- Protect against CSRF if cookie-based authentication is used.
- Apply secure CORS allowlists.
- Store secrets in a secret manager/environment injection, never in
    source control.
- Do not log passwords, tokens, sensitive payloads, or unnecessary
    personal information.
- Restrict database and Redis network access to application workloads.
- Encrypt traffic in transit and use storage encryption at rest where
    supported.
- Define retention and deletion rules for user data, submissions, and
    audit logs.

## 12. Non-Functional Requirements

The following are **initial targets for discussion**, not measured
guarantees. Stakeholders should approve or replace them.

| Category | Proposed target / design response |
| --- | --- |
| Availability | Initial target 99.5% during the event window; confirm operational budget |
| Performance | Typical read APIs p95 under 500 ms under agreed test load, excluding external providers |
| Submission reliability | No success response until project data is committed |
| Data consistency | ACID transactions for submission, allocation, evaluation, and publication |
| Scalability | Add stateless NestJS replicas behind an ingress/load balancer |
| Security | HTTPS, RBAC, resource checks, audit trail, secret management |
| Recoverability | Automated backups; define RPO/RTO with stakeholders and test restores |
| Observability | Centralized structured logs, health/readiness endpoints, metrics and alerting |
| Maintainability | Modular NestJS codebase, API contracts, migrations, automated tests |
| Accessibility | Target WCAG 2.1 AA for primary workflows, subject to product acceptance |
| Browser support | Current supported Chrome, Edge, Firefox, and Safari versions; confirm policy |

### 12.1 Capacity planning

Do not size infrastructure based only on the number of registered users.
Estimate:

- concurrent active users during submission deadlines;
- project list/search traffic;
- simultaneous judge evaluation activity;
- number and size of uploaded files;
- notification bursts;
- event duration and retention needs.

Run load tests against realistic peak scenarios before the event.
Establish thresholds for adding API replicas, increasing database
capacity, or introducing caching.

## 13. Reliability, Concurrency, and Data Integrity

### 13.1 Critical transactional operations

Use MySQL transactions for:

- Creating a project and its initial members.
- Submitting a project and recording its submission event.
- Allocating a project to a panel/time slot.
- Saving an evaluation and all criterion scores.
- Publishing a result snapshot.

### 13.2 Scheduling conflicts

The scheduling module must reject:

- overlapping active slots for the same panel;
- conflicting active allocations for the same project in the same
    round;
- allocations outside permitted event/round windows;
- invalid time ranges;
- assignments to inactive panels.

Perform conflict checks inside a transaction with a concurrency-safe
locking strategy. A UI-only check is insufficient.

### 13.3 Queue delivery

- Treat queue processing as at-least-once; handlers must be
    idempotent.
- Retry transient provider failures with bounded exponential backoff.
- Move repeatedly failing jobs to a failed/dead-letter handling path
    and alert operators.
- Persist notification status and provider response identifiers where
    useful.
- Use an outbox table for business-critical event publication.

### 13.4 Database operations

- Use automated backups and periodically test restore procedures.
- Apply schema changes through version-controlled migrations.
- Add indexes based on real query patterns and execution plans.
- Avoid unbounded queries; paginate large lists.
- Define connection-pool limits across all API and worker replicas.

## 14. Caching and Performance

Redis is optional for the first functional release but is recommended
once there is a clear use case.

**Good initial candidates:**

- short-lived cache for hackathon configuration and scoring criteria
- rate-limit counters
- BullMQ job storage
- distributed coordination where required.

**Avoid caching:**

- mutable evaluation data without a clear invalidation strategy
- authorization decisions for long periods
- project status in a way that can show stale critical workflow state.

MySQL remains the source of truth. Add cache-aside behavior only after
measuring query load and defining TTL/invalidation rules.

## 15. File and Attachment Handling

If participants upload documents, images, or presentation files:

1.  React requests a pre-signed upload URL from NestJS.
2.  The browser uploads directly to object storage.
3.  The backend records the object key, owner, project, file type, size,
    and upload status.
4.  The backend validates metadata and, where required, scans files for
    malware.
5.  Downloads are authorized through short-lived signed URLs or a
    controlled download endpoint.

Do not store large binary files directly in MySQL or on ephemeral
application-container disks. The exact file types, size limits,
retention, and scanning policy are TBD.

## 16. Deployment Environments and CI/CD

### 16.1 Environments

- **Local:** Docker Compose for MySQL and Redis; local React/NestJS
    development.
- **Development:** shared integration environment.
- **QA/Staging:** production-like configuration for acceptance and
    load testing.
- **Production:** secured network, managed data services where
    possible, backups, monitoring, and controlled deployments.

### 16.2 Pipeline

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'primaryColor':'#e8f4fc','primaryTextColor':'#1a1a1a','primaryBorderColor':'#1565c0','lineColor':'#546e7a','secondaryColor':'#fff8e1','tertiaryColor':'#f3e5f5'}}}%%
flowchart LR
    DEV["Developer push / PR"] --> LINT["Lint + type check"]
    LINT --> TEST["Unit + integration tests"]
    TEST --> BUILD["Build React and NestJS"]
    BUILD --> SCAN["Dependency / image scan"]
    SCAN --> IMAGE["Build versioned Docker images"]
    IMAGE --> STAGE["Deploy to staging"]
    STAGE --> E2E["Smoke + end-to-end tests"]
    E2E --> APPROVE["Approval gate"]
    APPROVE --> PROD["Deploy production"]
    PROD --> VERIFY["Health check / rollback decision"]
    style DEV fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style LINT fill:#fff8e1,stroke:#f9a825,stroke-width:2px
    style TEST fill:#fff8e1,stroke:#f9a825,stroke-width:2px
    style BUILD fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style SCAN fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style IMAGE fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style STAGE fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style E2E fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style APPROVE fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style PROD fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style VERIFY fill:#e0f2f1,stroke:#00695c,stroke-width:2px
```

Deployment should use immutable, versioned images. Database migrations
must be backward-compatible where possible (expand/migrate/contract) so
application rollback does not leave the database in an incompatible
state.

## 17. Monitoring and Operational Readiness

Monitor at minimum:

- API request rate, latency, and error rate.
- CPU/memory and restart count for API/worker containers.
- MySQL connection count, slow queries, storage, replication/backup
    health if applicable.
- Redis memory, connectivity, queue depth, and job age.
- Failed/retried notification jobs.
- Authentication failures and rate-limit triggers.
- Project submission and evaluation failure rates.
- Scheduling conflict/rejection rates.
- Backup success and restore-test status.

**Provide:**

- `/health/live` for process liveness
- `/health/ready` for readiness, including required dependency checks
- structured JSON logs with correlation/request IDs
- alerts for queue backlog, elevated API errors, database exhaustion, and backup failures.

Do not expose sensitive infrastructure details through public health
endpoints.

## 18. Risks and Mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Duplicate or conflicting schedule slots | Event disruption | Transactional conflict validation and concurrency tests |
| Judge accesses an unassigned project | Data exposure / process integrity | Resource-level authorization on every relevant endpoint |
| Notification failure | Users miss schedule/submission updates | Queue retries, outbox, failure monitoring, manual resend |
| Submission spike near deadline | Slow or failed submissions | Load testing, rate limits, adequate DB capacity, autoscaling/replicas if available |
| Inconsistent scoring configuration | Incorrect rankings | Freeze criteria after evaluation starts; version configuration if changes are allowed |
| Duplicate evaluation submissions | Incorrect aggregate | Unique constraints, idempotent submit endpoint, explicit edit/lock policy |
| Database loss/corruption | Service/data outage | Automated backups and tested restore process |
| Scope growth into microservices/Kafka too early | Delivery and operations complexity | Modular monolith and architecture decision records |

## 19. Architecture Decisions

| ID | Decision | Rationale | Revisit when |
| --- | --- | --- | --- |
| ADR-001 | Use React + TypeScript | Maintainable browser UI | Frontend platform requirements change |
| ADR-002 | Use NestJS + TypeScript | Modular backend and dependency injection | Runtime or team constraints change |
| ADR-003 | Use MySQL as system of record | Relational data and transactional workflows | Data/analytics needs materially change |
| ADR-004 | Start with a modular monolith | Lower operational complexity and strong transactional consistency | Independent scaling/team ownership is required |
| ADR-005 | Use Redis + BullMQ for async jobs | Appropriate for notifications and delayed jobs | Event-streaming/replay requirements justify Kafka |
| ADR-006 | Defer dedicated load balancer until replicas/HA are needed | Avoid premature infrastructure | Multiple API replicas or availability target requires it |
| ADR-007 | Store uploads in object storage | Durable, scalable file handling | Organization mandates another storage platform |
| ADR-008 | Use configurable criterion-level scoring | Avoid hard-coded score columns | Scoring policy is finalized and demonstrably fixed |

## 20. Open Questions and Decisions Required

These must be resolved with stakeholders before detailed design and
implementation:

1.  Is the system for one hackathon at a time or multiple concurrent
    hackathons?
2.  Are users employees authenticated through corporate SSO, or can
    external participants register?
3.  Can a participant join multiple projects in the same hackathon?
4.  What are the minimum and maximum team sizes?
5.  Can participants edit a project after submission? If yes, until what
    point?
6.  Are there multiple rounds (screening, semi-final, final)?
7.  Can a project be allocated to more than one panel in the same round?
8.  Can judges belong to multiple panels?
9.  Must every assigned judge evaluate every project in their panel?
10. Are scoring criteria and weights global, hackathon-specific, or
    round-specific?
11. What is the score aggregation and tie-break formula?
12. Can judges edit a submitted evaluation? Who can unlock it?
13. Are results published automatically or only after admin approval?
14. What notification channels are required: email, in-app, Slack/Teams?
15. What file types and upload limits are permitted?
16. What are expected peak concurrent users and the event's availability
    target?
17. What are the required RPO and RTO?
18. Are there privacy, data retention, or audit requirements from the
    organization?

## 21. Recommended Delivery Plan

| Phase | Scope | Exit criteria |
| --- | --- | --- |
| 1\. Foundation | Repository, React/NestJS setup, MySQL schema/migrations, auth, RBAC, CI | Users can authenticate; role guards and pipeline work |
| 2\. Hackathon and project | Hackathon setup, project CRUD, team membership, submission | Participant can submit and track a project |
| 3\. Admin operations | User management, panels, judge assignment, project allocation | Admin can configure panels and allocate projects |
| 4\. Scheduling | Time slots, conflict checks, schedule views | Conflicting bookings are prevented under concurrent requests |
| 5\. Evaluation | Criteria, judge views, scoring, feedback, finalization | Authorized judges can submit valid evaluations |
| 6\. Results and notifications | Aggregation, publication, email/in-app notifications | Admin can publish results; notifications are observable/retryable |
| 7\. Production hardening | Docker deployment, backups, monitoring, security and load tests | Operational readiness checklist is signed off |

## 22. Definition of Done for Production Readiness

- [ ] Business rules and open questions have owners and approved
    answers.
- [ ] Database constraints and migrations are reviewed.
- [ ] Authentication and resource-level authorization are tested.
- [ ] Scheduling concurrency and duplicate submission cases are
    tested.
- [ ] Evaluation and result calculations have automated tests and
    approved examples.
- [ ] Queue handlers are idempotent and retry behavior is tested.
- [ ] Secrets are managed outside source control.
- [ ] HTTPS, CORS, rate limits, and security headers are configured.
- [ ] Logs, metrics, alerts, and health checks are available.
- [ ] Database backups and restore procedure are verified.
- [ ] Peak-load tests are completed against agreed targets.
- [ ] Deployment and rollback procedures are documented.
- [ ] Data retention and support ownership are defined.

---

## Appendix A: Suggested NestJS Project Structure

```text
src/
  main.ts
  app.module.ts
  common/
    decorators/
    guards/
    interceptors/
    filters/
    pipes/
    dto/
  config/
  database/
    migrations/
    prisma/                 # or TypeORM configuration/entities
  modules/
    auth/
    users/
    roles/
    hackathons/
    projects/
    panels/
    scheduling/
    evaluations/
    results/
    notifications/
    audit/
  workers/
    notification.worker.ts
    reminder.worker.ts
```

Keep controllers thin. Put business rules in application/domain
services, persistence behind repositories or a clearly defined
data-access layer, and cross-cutting concerns in `common/`.

## Appendix B: Suggested Repository Structure

```text
hackathon-management/
  apps/
    web/                    # React application
    api/                    # NestJS HTTP application
    worker/                 # BullMQ worker entry point
  packages/
    contracts/              # Shared API types only where appropriate
  infrastructure/
    docker/
    nginx/
    compose/
  docs/
    HLD.md
    ADRs/
  .github/
    workflows/
```

A monorepo is optional. It is useful if the frontend, API, and worker
share types or release together; separate repositories are also valid.

## Appendix C: Key Implementation Guardrails

1.  Do not use a single `role` field on `users` if users can hold
    multiple roles.
2.  Do not put multiple judge IDs or member IDs into comma-separated
    columns.
3.  Do not hard-code score columns if scoring criteria are configurable.
4.  Do not trust frontend role checks for authorization.
5.  Do not enqueue critical notifications before the database
    transaction commits.
6.  Do not assume queue jobs execute exactly once.
7.  Do not store uploaded files on ephemeral API containers.
8.  Do not add Kafka, Kubernetes, or multiple API replicas before the
    operational need is clear.
9.  Do not allow schedule conflict checks to run only in the browser.
10. Do not publish rankings until aggregation and tie-break rules are
    approved.

---
**End of document**
