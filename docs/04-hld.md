# High-level design

[Documentation](README.md) · [Requirements](02-prd.md) · [Low-level design](05-lld.md) · Revision `18c1d93`

## System boundary

SplitBuys is a phone-first React PWA backed by one Spring Boot application and one relational database per environment. Expenses and settlements are the durable accounting records. The server derives balances and suggested payments from them. A person completes an actual transfer outside the app. SplitBuys has no bank confirmation channel.

```mermaid
flowchart LR
    U[Group member] --> W[React PWA]
    W <--> L[Device cache and expense queue]
    W -->|JSON and bearer token| N[nginx or local API]
    N --> S[Spring Boot API]
    S <--> D[(SQLite or PostgreSQL)]
    S -->|OTP| M[SMTP service]
    S -->|After commit| P[Web Push service]
    P --> SW[Service worker]
    SW --> W
    U -.->|Pays independently| X[Cash or payment app]
    O[Operator] -->|Private backup access| S
    S --> B[PostgreSQL backup files]
```

The database holds shared truth. A device may show cached reads, local pending expenses or a speculative balance while a request completes. Treat every such view as provisional. A notification is a prompt to fetch current data.

## Runtime components and ownership

| Component | Owns | Boundary |
|---|---|---|
| [App and screens](../web/src/App.tsx) | Login/name gates, Groups, Friends, Activity, Profile, invite route, group tabs and expense forms | React Router navigation. Forms collect rupees and convert to paise before sending. |
| [Client data layer](../web/src/lib/) | HTTP deadlines, authenticated requests, query keys, cache, optimistic changes, queued creates | TanStack Query owns server state. User-scoped keys and sign-out cleanup limit accidental reuse. |
| [Service worker](../web/src/sw.ts) | Workbox shell precache, navigation fallback excluding API, push display and click handling | Opening the shell offline does not imply a live balance. Page code drains the expense queue. |
| `common` and `auth` | Request IDs, errors, bearer validation, active-account checks, rate limits, OTP issuance and verification, create replay | Controllers pass authenticated IDs to domain services. Operator credentials have separate scope. |
| `user` and `account` | Identity, name, UPI, closure orchestration | Public user representation excludes UPI. Account closure spans membership, user, code, replay and subscription cleanup. |
| `group` | Membership, invitations, zero-net departure, group summaries and friend projections | Declares `LedgerPort` for aggregate nets and purge. Friends also consumes pure planning math. |
| `ledger` | Expense, share, history, comments, settlement, reminders, activity, spending and balance views | Implements `LedgerPort` through `NetBalances`. Checks membership through `GroupService`. |
| `split` | Allocation and transfer algorithms | Pure Java with no HTTP, persistence, identity lookup or notification dependencies. |
| `push` | Subscription lifecycle, device reachability and asynchronous delivery | Consumes events after commit. Optional per deployment and device. |
| `backup` | PostgreSQL backup creation, listing and controlled restore | Private operator access. Restore is a shell operation. |

### Dependency structure

```mermaid
flowchart TD
    C[REST controllers] --> A[Account orchestration]
    C --> G[Group and friends services]
    C --> L[Ledger services]
    A --> G
    A --> I[User and auth services]
    L --> G
    G --> I
    G --> Port[LedgerPort in group]
    NB[NetBalances in ledger] -. implements .-> Port
    L --> NB
    G --> Math[Pure split package]
    L --> Math
    L --> E[Common events]
    E -. after commit .-> P[Push notifier]
```

The group package can ask whether a member is settled without importing a ledger repository. The reverse implementation dependency keeps package imports acyclic. [ArchitectureTest](../backend/src/test/java/com/splitbuys/backend/ArchitectureTest.java) documents the constraints. Inside features, controllers validate transport input, services own transactions and repositories provide entity access. Keep these boundaries when adding a new planner.

## Primary journeys

### 1. Login and invitation

The browser carries an invite token through authentication. Email OTP verification yields a user profile and bearer token. A signed-in invite preview gives enough information to identify the gathering. Joining changes membership. The next group read identifies the user as a member. Invitation rotation changes future link access while existing memberships remain intact.

### 2. A shared bill

The form sends the selected members, allocation mode, payer and total with an operation key. The server validates membership, allocates shares, persists the bill, records history and stores the replay response in one transaction. After commit the notifier may dispatch alerts. The browser refreshes affected group and personal views. A failed create can appear as pending on that device. Other members see only committed entries.

### 3. Read and settle

The group page requests detail, expenses, payments and balances in parallel. Aggregation runs over all relevant rows, independently of visible pages. The planner receives current member nets, including zeroes. The server enriches transfers with permitted UPI details for the viewer. Recording an external payment adds a row. The next read calculates a fresh plan. A payment does not mark specific bills paid.

Friends calculates a separate plan per shared group and sums edges involving the viewer. Reminders check the current plan before sending. A policy change can therefore alter **who appears to owe whom** on three surfaces even when every group net is unchanged.

### 4. Corrections and closure

An expense change replaces its share allocation. History snapshots retain prior and revised values. A restoration creates a new expense identity. Settlement deletion has a different lifecycle and currently lacks the equivalent change history. Leaving a group requires zero net. A final departure purges group records. Account deletion coordinates departure from all groups in a transaction and retains an anonymized user reference for surviving ledgers.

## Deployment options represented in the repository

| Environment | Traffic and persistence | Operational implications |
|---|---|---|
| Local | Vite on 5555 → API on 8080 → SQLite by default. Local mail can print sign-in codes. | Single connection by default. Use isolated data. Configure JWT secret before launch. |
| [Docker Compose](../docker-compose.yml) | Web nginx on configured web port → internal backend. API is loopback-published for local access. Data volume holds local state. | Same-origin API and public admin path blocked by [web nginx](../web/nginx/default.conf). Production requires TLS and explicit profiles. |
| [Documented hosted topology](../deploy/README.md) | Cloudflare-hosted web build → HTTPS API nginx → loopback systemd Java service → Neon PostgreSQL. | Explicit web origin for CORS, correct public API build URL and trusted forwarding. Verify deployed configuration independently. |

[Flyway migrations](../backend/src/main/resources/db/migration/) evolve the two dialects separately. The PostgreSQL profile enables schema validation and defaults to a five-connection pool. Its migration connection may use a direct endpoint when application traffic uses a pooler. Keep releases compatible across both databases. A frontend rollback can encounter data cached by the newer bundle.

## Privacy and access boundaries

- Use the signed-in identity for authorization on every group operation. Resource IDs, invitation possession and payer selection convey different rights. Return the same missing-group response to outsiders as for a nonexistent group.
- The bearer token, selected query responses and queued expenses live in browser storage. Shared devices and script execution therefore matter. Review persisted fields, including payer-visible UPI, sign-out cleanup, stale cache after removal and exposure on lock screens.
- Development email logging must stay out of production. The `prod` profile checks mail and CORS. Keep secrets outside the web build. Trust proxy-provided client addresses only through the configured proxy chain.
- A group member can change another member's bill or record a payment between others. This is a collaborative ledger with an audit requirement. It cannot establish that funds moved.
- Limit operator access to backup data. The admin token belongs outside browser builds. A database backup contains multiple people's information.

## Consistency, scale and failure behavior

| Condition | Current behavior | Proposed safeguard |
|---|---|---|
| Many expenses | Four grouped aggregate queries for net calculation over requested group IDs. Separate query for spend. Keyset pages for lists. | Profile rows scanned, database time and query plans on both dialects before adding cached totals. |
| Many groups | Friends runs the planner for each group. The greedy cost for k nonzero people is O(k log k). | Benchmark the sum of planning work across a user's groups before enabling exact results. |
| Concurrent changes | Entity versions cover overlapping updates. Group page requests and successive aggregate queries may observe different moments. | Use a consistent read snapshot or revision check. Serialize departure and monetary updates per group. |
| Lost response | Selected creates replay by user and key. Local expense queue retries on reconnect. | Reconcile ambiguous requests after the replay horizon. See [risk B](03-feature-audit.md#b-a-saved-expense-loses-its-response). |
| Push provider unavailable | Bounded in-process delivery queue, best effort after commit. A restart can lose work. | Track queue drops and provider failures. Ledger correctness must remain independent of delivery. |
| Database or mail outage | UI can show cached data. A health response alone gives incomplete evidence because database and mail health indicators are disabled in [defaults](../backend/src/main/resources/application.properties). | Monitor dependency checks separately and measure login and write success. |
| App host lost | Local backup files may share the failed disk. | Copy protected backups off-host and rehearse recovery on an isolated database. |

A single application instance keeps transaction boundaries simple. Before adding instances, coordinate instance-local throttling, scheduled maintenance and backup storage. Horizontal growth alone will not fix database aggregation cost or a slow exact planner.

## Operations and change strategy

Current [CI](../.github/workflows/ci.yml) defines backend Maven verification and coverage, plus frontend install, typecheck, lint, dependency audit, tests and build. [Backend deployment](../.github/workflows/deploy-backend.yml) and the [operator notes](../deploy/README.md) describe release automation. No live release status is assumed.

**Proposed observability.** Correlate error codes and latency by route and request ID. Count invalid balance vectors, replay conflicts, stale writes, pending item age bands, push drops, solver method and compute time. Keep bill text, OTPs, UPI, tokens and raw membership out of metric labels. Alert on any conservation failure. Review p95 against the [PRD](02-prd.md).

**Recovery exercise.** Record the schema version, backup timestamp and expected row counts. Restore into an isolated compatible database with outgoing notifications disabled. Verify sample histories, group totals, zero-sum checks, member access and replay behavior. Record elapsed time and recovered timestamp. Approve any production cutover separately. The [backend notes](../backend/ARCHITECTURE.md) describe the restore controls.

**Proposed planner rollout.** First centralize the existing deterministic planner. Compare exact results in a test environment on synthetic fixtures. Release response metadata and compatible UI before enabling new routes for payments. Select one policy per group across all viewers, invalidate stale plans and revalidate pending payments. Roll back by changing policy, refreshing views and preserving every recorded payment. No ledger rewrite is needed.
