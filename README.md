---
status: current
owner: MLAI engineering
last_verified: 2026-11-24
review_interval_days: 90
---

# MLAI engineering: start here

This repository is the entry point for engineers and AI coding agents working
across MLAI's software repositories. It explains which repository owns each
part of the platform, how services relate, and where authoritative development
and operational instructions live.

It does not contain application code, production credentials, or copies of
service-specific runbooks.

## How to contribute

1. **Create or find a ticket in Plane.** Use the `MLAI_TECH` project. For a
   larger project, group related tickets in a module inside `MLAI_TECH`.
2. **Build and test the change.** Follow the repository’s instructions, check
   the affected workflow and ask an AI agent to review the diff if possible.
3. **Open a pull request (PR).** Link the ticket, explain what you tested and
   send the PR link to Callum, Sam or Alan on Slack for review and merge.

[Download the one-page guide (PDF)](mlai-tech-contribution-guide.pdf) ·
[Read the engineering workflow](ENGINEERING_WORKFLOW.md)

Explore the [eight engineering skills](SKILLS.md) or copy a
[bug ticket](templates/bug-ticket.md) or [feature ticket](templates/feature-ticket.md)
into Plane. The templates work with or without a coding assistant.

## First hour

1. Read [`SYSTEM_MAP.md`](SYSTEM_MAP.md) to identify the owning repository.
2. Read [`ARCHITECTURE.md`](ARCHITECTURE.md) for service relationships and
   trust boundaries.
3. Clone only the repositories needed for the task.
4. Read the target repository's `README.md` and `AGENTS.md` completely.
5. Follow [`ACCESS_AND_ENVIRONMENTS.md`](ACCESS_AND_ENVIRONMENTS.md) before
   requesting credentials.
6. Use [`LOCAL_DEVELOPMENT.md`](LOCAL_DEVELOPMENT.md) for safe setup paths.
7. Follow [`ENGINEERING_WORKFLOW.md`](ENGINEERING_WORKFLOW.md) for branches,
   validation, and pull requests.

## Active repositories

| Repository | Primary responsibility | Runtime |
| --- | --- | --- |
| [`mlai-au`](https://github.com/MLAI-AUS-Inc/mlai-au) | Public website and browser applications | React Router on Cloudflare Workers |
| [`mlai-backend`](https://github.com/MLAI-AUS-Inc/mlai-backend) | Django APIs, identity, persistent data, integrations, jobs, and workers | Python/Django containers |
| [`roo`](https://github.com/MLAI-AUS-Inc/roo) | Slack-facing public and administrative AI agent services | Python/FastAPI containers |
| [`mlai-chat`](https://github.com/MLAI-AUS-Inc/mlai-chat) | Member clients, conversations and article publishing | Rust services and web/native clients |
| [`platform`](https://github.com/MLAI-AUS-Inc/platform) | Backend, Roo and Chat project trees, plus shared staging deployment for backend and Roo | Monorepo and GitHub Actions |

For a feature PR involving a project present in both checkouts, follow the
[checkout guidance](SYSTEM_MAP.md#choosing-a-checkout).

## Plane staging

[`mlai-plane`](https://github.com/MLAI-AUS-Inc/mlai-plane) owns the Plane fork.
[`mlai-plane-edge`](https://github.com/MLAI-AUS-Inc/mlai-plane-edge) owns the
gateway and its staging runbook. Consult these repositories for Plane-specific
work. Production cutover status is unconfirmed.

See [`machine/repositories.yaml`](machine/repositories.yaml) for a compact,
machine-readable version of this inventory.

## Non-negotiable safety rule

> Never create, run, or apply a database migration without explicit approval
> for that specific migration.

This includes migrations invoked indirectly by setup scripts, tests, container
startup, or deployment commands. Inspecting a migration plan does not grant
permission to apply it.

## Documentation authority

Use this order when documents overlap:

1. Explicit instructions from the user for the current task
2. The target repository's `AGENTS.md`
3. The target repository's current README, architecture, and runbook
4. This cross-repository guide
5. Dated audits, implementation plans, and archived material

The repository that owns a service also owns its detailed setup, configuration,
API contract, deployment, and incident documentation. This central repository
owns only cross-repository architecture and onboarding.

## Documentation map

- [`SYSTEM_MAP.md`](SYSTEM_MAP.md): repository and product ownership
- [`ARCHITECTURE.md`](ARCHITECTURE.md): end-to-end request paths and trust boundaries
- [`LOCAL_DEVELOPMENT.md`](LOCAL_DEVELOPMENT.md): safe setup and multi-repo workflows
- [`ENGINEERING_WORKFLOW.md`](ENGINEERING_WORKFLOW.md): contribution lifecycle
- [`ACCESS_AND_ENVIRONMENTS.md`](ACCESS_AND_ENVIRONMENTS.md): access and credential model
- [`RUNBOOK_INDEX.md`](RUNBOOK_INDEX.md): links to service-owned operations guides
- [`AGENTS.md`](AGENTS.md): instructions for AI coding agents

## Keeping this current

Update this repository when a repository is created, renamed, archived, changes
ownership, gains a production surface, or changes a trust boundary. Update the
owning repository when implementation details or commands change.

`last_verified` means the document was checked against current repositories; it
is not merely the date of the last wording change.
