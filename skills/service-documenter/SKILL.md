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
- Database type (Postgres, Mysql, MongoDB, Redis, Kafka, etc.)
- Schema files (*.sql, migrations/, prisma/schema.prisma, **/models.py, entity files, etc.)
- Event system (Kafka topics, RabbitMq, SQS queues, EventBridge, NATS)
- API style (REST, gRPC, GraphQL) — look for proto files, swagger/openapi specs, schema.graphql
- Deployment config (Dockerfile, k8s YAML, docker-compose, Helm charts, terraform)

## Phase 2: Deep Analysis

For each detected component, extract:

- All API endpoints with method, path, request/response shape
- Database tables/collections, columns/fields, indexes, FK relations
- Events published and consumed (topic names, payload schemas)
- Environment variables and config keys
- External service dependencies (HTTP clients, SDK calls)
- Health check / readiness endpoints
- Cron jobs or scheduled tasks

## Phase 3: Generate Each File

Generate docs/ directory with these files:

### docs/overview.md

- One-paragraph service summary
- Responsibility / domain boundary
- Team ownership, tech stack badge table
- Links to other docs

### docs/architecture.md

- Architecture diagram in Mermaid (component + flow)
- Design decisions and trade-offs
- Data flow narrative
- Integration points with other services

### docs/api.md

- Every endpoint: method, path, auth requirements,
  request schema, response schema, error codes
- If gRPC: list RPCs, proto message shapes
- If GraphQL: queries/mutations/subscriptions

### docs/events.md

- Events published (topic, payload schema, when triggered)
- Events consumed (topic, handler, what it triggers)
- Mermaid event flow diagram

### docs/database.md

- ER diagram in Mermaid
- Every table/collection: columns, types, constraints
- Indexes and their purpose
- Migration strategy notes

### docs/runbook.md

- How to run locally (step by step)
- How to run tests
- Common debugging commands
- Log locations and useful log queries

### docs/deployment.md

- Infrastructure requirements
- Docker / k8s deployment steps
- Environment variables table (name, required, default, description)
- CI/CD pipeline description
- Rollback procedure

### docs/troubleshooting.md

- Known failure modes and their symptoms
- Checklist for common issues
- On-call escalation path

### docs/dependencies.md

- Internal services this service calls
- External third-party APIs
- Shared libraries / packages
- Dependency diagram in Mermaid

## Phase 4: Generate ADRs

Under docs/adr/ create:

- 0001-record-architecture-decisions.md  (always first — the meta ADR)
- One ADR per significant design choice found in code:
  - Database choice
  - API style choice
  - Event system choice
  - Auth mechanism
  - Caching strategy
  - Language/framework choice

ADR format:

### ADR-XXXX: [Title]

**Status**: Accepted | Proposed | Deprecated
**Date**: YYYY-MM-DD
**Context**: Why was a decision needed?
**Decision**: What was decided?
**Consequences**: What are the trade-offs?

## Output Rules

- Use Mermaid for all diagrams
- Mark unknown fields with `<!-- TODO: verify -->`
- Never invent values — if uncertain, use placeholders
- Keep docs machine-readable (consistent headings, code blocks)
