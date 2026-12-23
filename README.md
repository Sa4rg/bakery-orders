# Bakery Orders

B2B order management for a bakery/confectionery. External businesses place orders themselves, the kitchen prepares and dispatches them, and management supervises the whole process — replacing manual order forwarding over WhatsApp.

> **Status:** MVP under active development. Milestones M0–M5 (foundation, identity, catalog, ordering, kitchen production, tracking & delivery) are implemented. Management, order history/repeat order, hardening and the first public demo are next. See the [backlog](docs/development/backlog.md).

## The problem

Establishments send their orders to the bakery manager over WhatsApp, who forwards them by hand to the production team. This makes the manager a single point of failure and gives nobody visibility into preparation, shortages or delivery. Expected volume is around 50 orders per day.

## How it works

| Role | What they do |
|---|---|
| **Customer** | Browses the catalog, builds a cart, places orders, follows progress in real time, and confirms receipt. |
| **Kitchen** | Receives orders, records prepared and unavailable quantities (with a reason), marks orders ready, and dispatches them. |
| **Manager** | Supervises orders, maintains the catalog and establishments, and handles operational incidents. |

```text
RECEIVED → IN_PROGRESS → READY → DISPATCHED → DELIVERED
                                   (CANCELLED is an exceptional terminal state)
```

Key behaviors:

- **Partial fulfillment** — kitchen can record unavailable quantities without customer approval; the original requested quantity is always preserved.
- **Historical integrity** — orders keep product name, unit and step snapshots.
- **Auditability** — every critical transition writes an append-only order event.
- **Idempotent order creation** — retries never create duplicate orders.

## Tech stack

- **Frontend:** React, TypeScript, Vite, React Hook Form, Zod
- **Backend:** Supabase — Auth, PostgreSQL, Row Level Security, RPC (database functions), Realtime
- **Testing:** Vitest, React Testing Library, pgTAP, Playwright
- **Tooling:** pnpm, ESLint, GitHub Actions

There is intentionally no separate application server. PostgreSQL is the source of truth; Realtime only propagates persisted changes.

## Security model

The browser is treated as untrusted. Authorization is enforced in the database through RLS, least-privilege grants and trusted RPC functions — critical order mutations (`create_order`, `start_order`, `record_prepared_quantity`, `record_unavailable_quantity`, `mark_order_ready`, `dispatch_order`, `confirm_order_receipt`, …) are never plain browser updates. Every policy and command is covered by positive and negative tests. Details in [docs/architecture/security.md](docs/architecture/security.md).

## Project structure

```text
src/
├── app/        # bootstrap and role-based shell
├── features/   # auth, catalog, cart, orders, production, tracking
├── shared/     # feature-independent utilities
└── lib/        # Supabase client and generated types
supabase/       # migrations, seed, pgTAP tests
e2e/            # Playwright critical-flow tests
docs/           # product, domain, architecture, quality, development
```

## Getting started

Requirements: Node.js 22, [pnpm](https://pnpm.io), Docker (for local Supabase).

```bash
pnpm install
cp .env.example .env.local   # fill in your local Supabase URL and publishable key
pnpm supabase:start
pnpm db:reset
pnpm dev
```

Only browser-safe values belong in `.env.local`; anything prefixed with `VITE_` is public. Never put privileged keys there.

### Quality checks

```bash
pnpm lint
pnpm typecheck
pnpm test:run     # unit and component tests
pnpm build
pnpm db:test      # pgTAP (requires local Supabase)
pnpm e2e          # Playwright (requires local Supabase)
```

The same gates run in [CI](.github/workflows/ci.yml).

## Documentation

| Area | Start here |
|---|---|
| Product | [vision](docs/product/vision.md) · [scope](docs/product/scope.md) · [user stories](docs/product/user-stories.md) |
| Domain | [business rules](docs/domain/business-rules.md) · [order lifecycle](docs/domain/order-lifecycle.md) · [domain model](docs/domain/domain-model.md) |
| Architecture | [overview](docs/architecture/overview.md) · [data model](docs/architecture/data-model.md) · [ADRs](docs/architecture/decisions/README.md) |
| Quality | [testing](docs/quality/testing-strategy.md) · [security](docs/quality/security-strategy.md) · [threat model](docs/quality/threat-model.md) · [release checklist](docs/quality/release-checklist.md) |
| Development | [workflow](docs/development/workflow.md) · [backlog](docs/development/backlog.md) · [AGENTS.md](AGENTS.md) |

## Out of scope for the MVP

Payments and prices, inventory, delivery routing, native mobile apps, WhatsApp API integration, and advanced analytics.
