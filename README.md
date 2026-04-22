# Service Documenter

Analyzes any microservice codebase and generates comprehensive, structured documentation — regardless of language, framework, or database.

Works with **Node.js, Python, Go, Java, Rust, PHP**, and more. Supports **REST, gRPC, GraphQL**, **PostgreSQL, MongoDB, Redis, DynamoDB**, and any event system like **Kafka, SQS, NATS, or RabbitMQ**.

---

## What It Generates

Running `/service-documenter:document` inside any microservice produces a full `docs/` directory:

| File | Description |
|---|---|
| `docs/overview.md` | Service summary, domain boundary, team ownership, tech stack |
| `docs/architecture.md` | Mermaid component diagrams, data flow, design trade-offs |
| `docs/api.md` | All endpoints/RPCs/queries with request & response schemas |
| `docs/events.md` | Published and consumed events, payload schemas, Mermaid event flow |
| `docs/database.md` | ER diagram, tables/collections, columns, indexes, relationships |
| `docs/runbook.md` | Local setup, test commands, debugging, log locations |
| `docs/deployment.md` | Environment variables, Docker/k8s steps, CI/CD, rollback procedure |
| `docs/troubleshooting.md` | Known failure modes, symptoms, on-call checklist |
| `docs/dependencies.md` | Internal service calls, external APIs, shared libraries, dependency diagram |

Plus Architecture Decision Records under `docs/adr/` — one ADR per significant design choice found in code (database choice, API style, auth mechanism, event system, caching strategy, etc.).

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

### Batch Generation (45+ services)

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

---

## What Gets Detected Automatically

**Languages & Frameworks**
Node.js (Express, Fastify, NestJS), Python (FastAPI, Django, Flask), Go (Gin, Echo, Chi), Java (Spring Boot), Rust (Axum, Actix), PHP (Laravel, Symfony), and more.

**Databases**
PostgreSQL, MySQL, MongoDB, Redis, DynamoDB, Cassandra, Elasticsearch — from migration files, ORM models, schema files, or connection strings.

**API Styles**
REST (from route definitions), gRPC (from `.proto` files), GraphQL (from `schema.graphql` or SDL).

**Event Systems**
Kafka, SQS, SNS, NATS, RabbitMQ, EventBridge — from producer/consumer code and topic constants.

**Infrastructure**
Dockerfile, docker-compose, Kubernetes YAML, Helm charts, Terraform — for deployment docs and environment variable tables.

---

## Output Design Principles

- **Mermaid diagrams** for all architecture, ER, event flow, and dependency visuals — renderable in GitHub, GitLab, Notion, and most AI tools
- **`<!-- TODO: verify -->`** markers on any field the analyzer cannot confirm from source — never silently invented values
- **Machine-readable structure** with consistent headings and code blocks so any LLM or IDE can parse and reason over the docs via MCP

---

## MCP Integration

Once docs are generated, serve them to any AI model or IDE using the bundled MCP server. This enables domain knowledge queries like:

> "What events does the payment service publish?"
> "Show me the database schema for the order service."
> "Which services does the notification service depend on?"

Add to your Claude Code config:

```bash
claude mcp add service-docs --transport stdio \
  --command "node" \
  --args "/path/to/service-documenter/mcp-server/index.js" \
  --env "DOCS_ROOT=/path/to/your/services"
```

Or add to Cursor's `.cursor/mcp.json`:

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

The plugin ships a `.cursor/rules/service-documenter.mdc` file. To use it in Cursor, clone this repo and reference the rule — or copy `skills/service-documenter/SKILL.md` into your own `.cursor/rules/` directory.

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

Team members will be prompted to install the marketplace automatically when they open the project.

---

## Local Development

To test the plugin locally without installing from the marketplace:

```bash
git clone https://github.com/Shipu/service-documenter
cd your-microservice/
claude --plugin-dir ../service-documenter
```

Then run `/service-documenter:document` to try it out. Use `/reload-plugins` after any changes to `SKILL.md`.

To validate the plugin structure:

```bash
claude plugin validate .
```

---

## Repository Structure

```
service-documenter/
├── .claude-plugin/
│   ├── plugin.json           # Plugin identity and metadata
│   └── marketplace.json      # Marketplace catalog
├── skills/
│   └── service-documenter/
│       └── SKILL.md          # Core analysis and generation logic
├── .cursor/
│   └── rules/
│       └── service-documenter.mdc   # Cursor rules (references SKILL.md)
├── mcp-server/               # MCP server for serving docs to AI tools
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
