# service-documenter

A Claude Code plugin that analyzes any microservice codebase and generates comprehensive, structured documentation — regardless of language, framework, or database.

Works with **Node.js, Python, Go, Java, Rust, PHP**, and more. Supports **REST, gRPC, GraphQL**, **PostgreSQL, MongoDB, Redis, DynamoDB**, and any event system like **Kafka, SQS, NATS, or RabbitMQ**.

---

## What It Generates

Running `/service-documenter:document` inside any microservice produces a full `docs/` directory:

| File | Description |
|---|---|
| `docs/overview.md` | Service summary, domain boundary, team ownership, tech stack |
| `docs/architecture.md` | Mermaid component diagrams, data flow, module list, entity subscribers |
| `docs/api.md` | All endpoints/RPCs/queries with expanded request & response schemas |
| `docs/events.md` | Published and consumed events, payload schemas, Mermaid event flow |
| `docs/database.md` | ER diagram, tables/collections, columns, indexes, enum values |
| `docs/runbook.md` | Local setup, test commands, diagnostic SQL, recovery curl commands |
| `docs/deployment.md` | Environment variables, feature flags, deploy checklist, rollback procedure |
| `docs/troubleshooting.md` | Known failure modes, symptoms, diagnostic checklist, on-call path |
| `docs/dependencies.md` | Internal services, external APIs, key packages, risk summary |

Architecture Decision Records under `docs/adr/` are generated **only when explicitly requested** — see [Generating ADRs](#generating-adrs) below.

---

## Installation

### Prerequisites

- [Claude Code](https://code.claude.com) v1.0.33 or later

### Step 1 — Add the marketplace

```bash
/plugin marketplace add Shipu/service-documenter
```

### Step 2 — Install the plugin

```bash
/plugin install service-documenter@service-documenter
```

### Step 3 — Reload

```bash
/reload-plugins
```

---

## Usage

Navigate to any microservice directory and run:

```bash
/service-documenter:document
```

Claude will scan the codebase, detect the stack, extract API endpoints, database schemas, events, environment variables, and dependencies — then write all docs files in one pass.

If a component is not found (e.g. no event system, no cache), the corresponding file is still generated with a "not applicable" note explaining what was checked — so there's never ambiguity about whether a file was forgotten or intentionally omitted.

---

## Generating ADRs

ADRs are **opt-in**. Append your intent to the command in natural language — the skill detects it automatically:

```bash
# docs/ only (default)
/service-documenter:document

# docs/ + docs/adr/
/service-documenter:document with ADRs
/service-documenter:document include ADRs
/service-documenter:document and create architecture decision records
```

When ADR mode is active, the skill scans the codebase for evidence of substantive design decisions and writes one ADR per decision found — database choice, API style, auth mechanism, event system, caching strategy, process model, and more. It always starts with `docs/adr/001-record-architecture-decisions.md` (the meta ADR), then numbers subsequent ones sequentially.

ADRs are only written when there is real evidence of a decision in the code — the skill does not pad with trivial records.

---

## Batch Generation (45+ Services)

To document an entire microservice fleet at once:

```bash
#!/bin/bash
for service in ./services/*/; do
  echo "Documenting: $service"
  cd "$service"
  claude --print "/service-documenter:document" --dangerously-skip-permissions
  cd -
done
```

With ADRs:

```bash
claude --print "/service-documenter:document with ADRs" --dangerously-skip-permissions
```

---

## What Gets Detected Automatically

**Languages & Frameworks**
Node.js (Express, Fastify, NestJS), Python (FastAPI, Django, Flask), Go (Gin, Echo, Chi), Java (Spring Boot), Rust (Axum, Actix), PHP (Laravel, Symfony), and more.

**Databases**
PostgreSQL, MySQL, MongoDB, Redis, DynamoDB, Cassandra — from migration files, ORM entity definitions, schema files, or connection strings.

**API Styles**
REST (from route/controller definitions), gRPC (from `.proto` files), GraphQL (from `schema.graphql` or SDL).

**Event Systems**
Kafka, SQS, SNS, NATS, RabbitMQ, EventBridge — from producer/consumer code and routing key string literals (not just env var names).

**Infrastructure**
Dockerfile, docker-compose, Kubernetes YAML, Helm charts, Terraform — for deployment docs and environment variable tables including feature flag detection (`ENABLE_*` / `DISABLE_*`).

---

## Output Design Principles

- **Mermaid diagrams** for all architecture, ER, event flow, and dependency visuals — renderable in GitHub, GitLab, Notion, and most AI tools
- **Expanded schemas** — response DTOs are always expanded to actual JSON field names and types, never left as class names
- **Enum values listed** — every status/type column shows all possible values
- **`<!-- TODO: verify -->`** markers on any field the analyzer cannot confirm from source — never silently invented values
- **"Not applicable" files** — if a component doesn't exist, the file is still generated with an explanation of what was checked
- **Machine-readable structure** — consistent headings and fenced code blocks so any LLM or IDE can parse and reason over the docs

---

## MCP Integration

Once docs are generated, serve them to any AI model or IDE using the bundled MCP server. This enables domain knowledge queries like:

> "What events does the payment service publish?"
> "Show me the database schema for the order service."
> "Which services does the notification service depend on?"

Add to Claude Code:

```bash
claude mcp add service-docs --transport stdio \
  --command "node" \
  --args "/path/to/service-documenter/mcp-server/index.js" \
  --env "DOCS_ROOT=/path/to/your/services"
```

Add to Cursor's `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "service-docs": {
      "command": "node",
      "args": ["/path/to/service-documenter/mcp-server/index.js"],
      "env": { "DOCS_ROOT": "/path/to/your/services" }
    }
  }
}
```

---

## Cursor Support

The plugin ships a `.cursor/rules/service-documenter.mdc` file that references the shared `SKILL.md` — one source of truth for the generation logic, consumed by both Claude Code and Cursor.

To use in Cursor, clone this repo and the rule is available automatically. Or copy `skills/service-documenter/SKILL.md` into your own `.cursor/rules/` directory for a standalone setup.

---

## Team Setup

To auto-provision this plugin for your whole team, add it to your project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "service-documenter": {
      "source": {
        "source": "github",
        "repo": "Shipu/service-documenter"
      }
    }
  },
  "enabledPlugins": {
    "service-documenter@service-documenter": true
  }
}
```

Team members are prompted to install the marketplace automatically when they open the project folder in Claude Code.

---

## Local Development

To test the plugin without installing from the marketplace:

```bash
git clone https://github.com/Shipu/service-documenter
cd your-microservice/
claude --plugin-dir ../service-documenter
```

Then run `/service-documenter:document` to try it out. Use `/reload-plugins` after any edits to `SKILL.md` to pick up changes without restarting.

To validate the plugin structure before publishing:

```bash
claude plugin validate .
```

---

## Repository Structure

```
service-documenter/
├── .claude-plugin/
│   ├── plugin.json                          # Plugin identity and metadata
│   └── marketplace.json                     # Marketplace catalog
├── skills/
│   └── service-documenter/
│       └── SKILL.md                         # Core analysis and generation logic
├── .cursor/
│   └── rules/
│       └── service-documenter.mdc           # Cursor rules (references SKILL.md)
├── mcp-server/                              # MCP server for serving docs to AI tools
│   ├── index.ts
│   └── manifest.json
└── README.md
```

---

## Contributing

Issues and PRs are welcome. If you add support for a new language, framework, or database, please include a sample fixture under `tests/fixtures/` so the detection logic can be verified.

---

## License

MIT
