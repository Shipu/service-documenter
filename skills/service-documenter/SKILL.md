---
name: service-documenter
description: Analyze any microservice and generate structured docs/
  including overview, architecture, API, events, database schema,
  runbook, deployment, troubleshooting, dependencies, and ADRs.
triggers:
  - "document this service"
  - "generate docs"
  - "/document"
---

# Service Documenter Skill

## Phase 1: Stack Detection

Scan the repo and identify:

- Language (Go, Node, Python, Java, Rust, etc.)
- Framework (Express, FastAPI, Spring Boot, Laravel, Gin, etc.)
- Database type (Postgres, MySQL, MongoDB, Redis, etc.)
- Schema files (`*.sql`, `migrations/`, `prisma/schema.prisma`, `**/models.py`, entity files, etc.)
- Event system (Kafka topics, RabbitMQ, SQS queues, EventBridge, NATS)
- API style (REST, gRPC, GraphQL) — look for proto files, swagger/openapi specs, `schema.graphql`
- Deployment config (Dockerfile, k8s YAML, docker-compose, Helm charts, terraform)

## Phase 2: Deep Analysis

For each detected component, extract the following. **Read source files directly — do not invent or guess.**

### 2a. API Endpoints

- All controllers: every method, path, HTTP verb
- For each endpoint: auth guard class name, request DTO fields, response DTO fields
- **Read the actual response DTO files** — expand nested DTOs to their full field list
- **Read the response interceptor** to get the exact envelope shape (`{success, data}` vs `{status_code, data, message, error}` etc.)
- Find ALL endpoints including non-obvious ones (cancel, refund, invalidate, resync, webhook handlers)
- For webhook endpoints: read the webhook-specific DTOs to get exact inbound payload fields

### 2b. Database Schema

- All entity files: every column with name, TypeORM type, nullable, default, unique, indexed
- **Extract all enum values** — for any `enum` type or string column with a documented value list, list every possible value
- FK relations and their cascade behavior
- All indexes: column(s), purpose
- Understand `parent_id` / self-referential relationships and document their meaning

### 2c. Events

- **Read actual publish calls** — extract the exact `routingKey` or `eventName` string literals used, not just exchange env vars
- Distinguish event name prefixes (e.g., `online.order.created` vs `order.created`)
- For each consumed queue: what it triggers in the handler
- Note if offline/partner channels use different event naming from online orders
- Note idempotency requirements (at-least-once delivery)

### 2d. Response Envelope

- Read the global response interceptor file
- Record the exact JSON wrapper structure applied to all responses
- Note if specific controllers use different interceptors (e.g., webhooks)

### 2e. Architecture Internals

- List all application modules (NestJS modules, Django apps, Spring beans, etc.)
- **Read entity subscriber / lifecycle hook files** — these cause implicit side effects on DB writes that surprise new developers. Document each subscriber, which entity it watches, and what it does.
- Read exception filter files — list all filters and their execution order (global → controller → method)
- Identify the process model: unified HTTP+worker, or separate processes?

### 2f. Dependencies

- For each outbound HTTP client: classify as **sync** (blocks request path) or **async** (fire-and-forget / background)
- Assign criticality: **HIGH** (failure blocks core user flow), **MEDIUM** (degrades feature), **LOW** (optional enrichment)
- Note mitigation: timeout, retry, circuit breaker, fallback, or none

### 2g. Environment Variables

- Read all config/environment definition files
- Mark each variable: Required (Y/N), has default (Y/N), sensitive (Y/N)
- Flag variables that are feature flags (ENABLE_*, DISABLE_*) separately

### 2h. Infrastructure

- Docker: build stages, base image, entrypoint
- Compose / k8s: port mappings, restart policy, volume mounts
- Migration strategy: auto-run on startup? Manual? Note prod risks.

## Phase 3: Generate Each File

Generate `docs/` directory with these files:

---

### docs/overview.md

- One-paragraph service summary
- Responsibility / domain boundary table (In Scope / Out of Scope)
- Team ownership with Slack channel placeholder
- Tech stack table
- Explicit statement of process model (HTTP-only, HTTP+consumer, worker-only)
- Links to all other docs

---

### docs/architecture.md

- **Component diagram** in Mermaid showing: all modules, DB, cache, message broker, external HTTP deps, courier webhooks
- **Key flow sequence diagrams** (at minimum: primary create flow, and the most complex async flow)
- **Module list** — every application module with its controllers, services, repositories
- **Entity subscribers / lifecycle hooks** section — for each subscriber: entity watched, trigger (insert/update/delete), side effect produced. These are non-obvious implicit behaviors; must be documented.
- **Exception filter stack** — list all global exception filters in execution order
- **Design decisions** narrative linking to ADRs
- Integration points table

---

### docs/api.md

- Every endpoint: method, path, auth guard, request schema, response schema, error codes
- **Request schema**: show actual JSON field names and types, not DTO class names
- **Response schema**: show actual JSON including the response envelope wrapper. Expand nested objects at least 2 levels deep. Show enum values for status fields.
- **Response envelope**: document the exact wrapper applied by the global interceptor, e.g.:

  ```json
  { "status_code": 200, "message": "...", "data": {}, "error": null }
  ```

- **Webhook endpoints**: include the full inbound payload schema from the courier/provider DTO
- **Error response shape**: show the actual error envelope with field names
- Group endpoints by resource/controller
- If gRPC: list RPCs and proto message shapes
- If GraphQL: queries/mutations/subscriptions

---

### docs/events.md

- **Published events**: exact routing key string (not just env var name), exchange, payload schema, trigger condition
- If online and offline/partner channels use different event prefixes, document both explicitly
- **Consumed events**: queue name, exchange, handler class, what the handler does
- **Internal events** (EventEmitter, in-process): event name enum, emitter location, subscriber/listener
- **Why `AFTER_TRANSACTION_COMMIT` pattern matters**: if used, explain it prevents publishing events for rolled-back DB transactions
- Idempotency note: state at-least-once delivery guarantee and what consumers must do
- DLQ behavior if configured
- Mermaid event flow diagram

---

### docs/database.md

- **ER diagram** in Mermaid with all tables and FK relations
- For every table: every column with type, nullable, default, unique/indexed flags
- **Enum values**: for every status/type column, list every possible value as a code block or inline enum
- **Self-referential / parent relationships**: explain the business meaning (e.g., `parent_id` = bundle parent order)
- **JSON columns**: list which fields they typically contain (snapshot purpose)
- Indexes table per table: column(s), index type, purpose
- Migration strategy: how to run, generate, revert; warn about irreversible migrations

---

### docs/runbook.md

- Step-by-step local setup (clone → install → env → migrate → start)
- Test commands (unit, e2e, coverage, watch)
- CLI / management commands with description of each
- DB migration commands with warnings for destructive reversal
- Common diagnostic SQL queries for known failure modes
- Re-trigger / recovery API calls with example curl
- Restart commands for Docker and k8s
- Log locations and useful log filter patterns

---

### docs/deployment.md

- Infrastructure requirements table
- Docker build and run commands
- Environment variables table with columns: Variable, Required, Default, Sensitive, Description
- **Feature flags table** (ENABLE_* / DISABLE_* vars): separate table with: Variable, Default, What it controls, Safe to enable in prod?
- **Step-by-step deploy checklist**:
  1. Verify migrations are safe to run
  2. Deploy new image
  3. Check `/health` endpoint
  4. Check error monitoring (Sentry/equivalent)
  5. Check alert channel (Slack/equivalent)
  6. Smoke test critical path (order create → IPN → status check)
- **Auto-migration warning**: if `DB_MIGRATE=true` auto-runs on startup, call this out explicitly with prod risk
- CI/CD pipeline description
- Rollback procedure for both app and database

---

### docs/troubleshooting.md

- Known failure modes with: symptom, likely cause, diagnostic checklist, fix/recovery steps
- Include SQL queries for each DB-level diagnosis
- Include curl commands for recovery API calls
- On-call escalation path

---

### docs/dependencies.md

- **Internal services table**: Service, Env Var, Call Type (sync/async), Criticality (HIGH/MEDIUM/LOW), Mitigation (timeout/retry/none)
- **External APIs table**: Service, Purpose, Auth mechanism, Criticality, Feature flag (if any)
- **Infrastructure table**: Dependency, Purpose, Config
- **Key packages table**: Package, Version, Purpose — grouped by: Core, DB/Cache, Messaging, Auth, Monitoring
- **Dependency diagram** in Mermaid
- **Risk summary**: one row per HIGH-criticality dependency with: what breaks if it's down, and mitigation

---

## Phase 4: Generate ADRs

Under `docs/adr/` create:

### ADR numbering

- `001-record-architecture-decisions.md` — always first, the meta ADR about using ADRs
- Then one ADR per **substantive** design decision found in the code. Do NOT skip real decisions just because 001 is the meta ADR.

### Required ADRs to look for

Check the code for evidence of each of these decisions and write an ADR if found:

- Event-driven vs synchronous architecture for downstream notifications
- Database engine choice and ORM choice
- Message broker choice
- API versioning strategy
- Auth mechanism (JWT, API key, OAuth, service key pattern)
- Caching strategy (what is cached, TTL, invalidation)
- Process model (unified HTTP+worker vs separate)
- Error tracking / alerting approach
- Data modeling strategy (JSON snapshot columns, soft deletes, audit fields)
- Feature flags for third-party integrations
- Language/framework choice

### ADR format

#### ADR-XXXX: [Title]

**Status**: Accepted | Proposed | Deprecated
**Date**: YYYY-MM-DD

#### Context

Why was a decision needed? What forces were at play?

#### Decision

What was decided?

#### Alternatives Considered

What else was evaluated and why was it rejected?

#### Consequences

Positive and negative trade-offs. Operational implications.

---

## Output Rules

- Use Mermaid for all diagrams
- **Never use DTO class names as response schemas** — expand to actual JSON field names and types
- **Always show enum values** for any field with a constrained value set
- Mark unknown fields with `<!-- TODO: verify -->`
- Never invent values — if uncertain, use placeholders
- Keep docs machine-readable (consistent headings, code blocks)
- For nested response objects: expand at least 2 levels deep inline; use a separate sub-section for deeply nested structures
- Do not omit endpoints that seem internal or administrative — document them all
