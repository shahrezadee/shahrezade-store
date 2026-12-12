# SHAHREZADE GROUP — A6 System Architecture, API Contracts & Integration Boundaries

**Version:** 0.1 DRAFT | **Date:** 2026-12-12  
**Repository:** shahrezadee/shahrezade-store  
**Branch:** docs/functional-catalog-a2-v0.1  
**Status:** FOUNDER APPROVED AS DEVELOPMENT ARCHITECTURE BASELINE (see A8 Founder Approval Addendum). No production application, database, cloud resource, credential or deployment change is authorized by this status.

## 1. Purpose and evidence boundary

A6 defines the proposed system boundary, application topology, module responsibilities, API conventions and integration contracts needed to implement A2–A5.

### 1.1 Repository inspection (read-only)

The target repository branch was inspected:
- Repository: `shahrezadee/shahrezade-store`.
- Branch: `docs/functional-catalog-a2-v0.1`.
- Existing application source found in the repository: `content-planner/index.html` (single self-contained HTML/JS application).
- Root listing at inspection showed `content-planner/` and `docs/`; no FlexGrid API, Next.js portal, Telegram bot or native Android project was present in that branch.
- `content-planner/index.html` was read from GitHub. Its title is “Shahrezade Контент-план”; it is an existing content-planning app and is outside the scope of this architecture draft. It must not be overwritten or repurposed as the commerce platform.

The separate uploaded archive `Shahrezade_Digital_Ecosystem_Code_Package_v0.1.zip` was inspected as a prior source package. Its README describes:
- FlexGrid API: NestJS modular monolith, PostgreSQL and Prisma;
- Next.js channel apps: website, Telegram Mini App, admin, courier, partner and supplier portals;
- Telegram Bot;
- one shared API as source of truth for orders, stock and catalog;
- no microservices at the initial stage.

Its implementation status document identifies scaffolded order/inventory/procurement/partner/courier features and explicit gaps: no production deployment, no real payment provider/webhook processing, no approved return policy or delivery proof method, incomplete staff MFA/session lifecycle, no full commission settlement/reversal, no full E2E suite, and other TBD decisions.

**Important:** the uploaded source package is not present in the inspected GitHub repository branch. This document does not claim it is integrated, current, fully validated or production-ready.

## 2. Architecture principles

1. Preserve Shahrezade Group → EHE → EHX → EHM and OPS functional boundaries.
2. Use a single authoritative backend for identity, catalog, inventory, orders, financial records and participant entitlements.
3. Keep channel applications thin; they present workflows and call versioned APIs.
4. Start with a modular monolith unless measured scale, team boundaries or reliability needs justify extraction.
5. No microservices, event broker, payment provider or cloud vendor is selected by this draft.
6. All money, inventory and permission decisions are server-authoritative.
7. Simulation, draft configuration and live financial transactions are isolated.
8. Build for multi-market configuration without activating unapproved country/payment/tax behavior.
9. Keep existing content planner separate; integration, if desired, must be a separate bounded application/module.
10. Every Class B technical choice requires an ADR and review; Class C actions require explicit Founder approval.

## 3. Proposed logical topology

```text
Customers / Participants / Staff
    | Web/PWA | Android App | Telegram Bot/Mini App | Role Portals
    v
Channel Applications (presentation, local state, validation hints)
    |
    v
API Gateway / BFF boundary (versioned HTTPS API)
    |
    v
FlexGrid Core — Modular Monolith
    | Identity & Access
    | Governance / Decision Register
    | Catalog & Offers
    | Pricing & Promotions
    | Inventory & WMS
    | OMS & Fulfilment
    | Payments & Transaction Ledger
    | RateCard & Compensation
    | Financial Calculator / Scenario Lab
    | Procurement & Supplier
    | Delivery
    | Support / Returns / Disputes
    | Notifications / Integrations
    | Audit / Reporting
    |
    +--> PostgreSQL (authoritative transactional data)
    +--> Controlled object storage (documents/media; provider TBD)
    +--> Outbox / event delivery (implementation TBD)
    +--> Approved external providers (PSP/bank, messaging, logistics)
```

This is a logical proposal, not a deployed topology. A single codebase/deployment can contain multiple modules with clear internal contracts and database ownership boundaries.

## 4. Channel responsibilities

| Channel | Intended users | Responsibility | Must not own |
|---|---|---|---|
| Website/PWA | Customers, public visitors | Catalog, search, cart, checkout, account, order tracking, public calculator | Stock truth, price authority, payment truth |
| Android app/APK | Customers and later participants if approved | Native mobile UX, push/deep links, offline-safe presentation | Separate pricing/commission logic or independent order ledger |
| Telegram Bot | Customers/participants | Entry point, notifications, commands and deep links | Authoritative identity, stock, orders or balances |
| Telegram Mini App | Customers/participants/couriers as authorized | Responsive workflow UI | Trusting client-provided Telegram identity without server verification |
| Admin Control Center | Staff with scoped roles | Moderation, exception queues, procurement, operations and finance workflows | Founder-only authority by default |
| Seller/Partner portal | Approved sellers/dealers | Own profile, assigned catalog/price list, own orders/sales/accruals | Other sellers' data or team/downline earnings |
| Supplier portal | Approved suppliers | Own POs, confirmations, production/shipment and document exchange | Internal margin, other suppliers or customer PII |
| Courier portal | Assigned couriers | Assigned tasks, status and proof capture | Broad order/customer database |
| Content planner | Internal marketing users | Content planning and campaign workflow | Commerce/order/financial source of truth |

The APK scope (native application versus installable PWA or wrapper) remains an ADR and product decision. This draft only defines the shared API boundary.

## 5. Modular monolith boundaries

Each module owns its business rules and writes to its own tables through its service boundary. Other modules call public application services or consume events; they must not mutate another module's tables directly.

### 5.1 Core modules
- Identity & Access: UserAccount, Party, PartyRole, membership, sessions, permissions, verification.
- Governance: DecisionRecord, Approval, Delegation, document/policy versions.
- Catalog: Product, Variant, SKU, Offer, PriceVersion, media and publication.
- Inventory: owner-aware stock, custody, locations, reservation, movement and QC.
- OMS: Cart, Order, OrderLine, lifecycle, cancellation and fulfilment coordination.
- Procurement: suppliers, quotes, purchase orders, receipts, quality and invoice matching.
- Payments: provider-neutral adapter, PaymentIntent, Payment, webhook receipt and reconciliation.
- Finance Ledger: allocations, obligations, ledger entries, refunds and adjustments.
- Compensation: RateCard, accrual eligibility, CommissionAccrual, Settlement and Payout.
- Calculator: formula versions, scenario inputs, calculation runs, result lines and warnings.
- Delivery: tasks, carrier assignment, handover and proof-of-delivery.
- Support: cases, returns, disputes and customer communications.
- Integrations: outbox, inbound webhook validation, notification adapters and partner APIs.
- Analytics: governed KPI definitions, snapshots and reports.
- Audit/Security: audit events, access review and privileged-action evidence.

### 5.2 Module boundary rule
An API controller is not a domain boundary. Controllers validate/authorize requests and call module services. Financial and inventory invariants live in domain/application services and database constraints, not in UI code.

## 6. Proposed API conventions

- Base path: `/api/v1`.
- HTTPS only outside local development.
- JSON request/response; explicit schema versioning for webhooks/events.
- Authentication via short-lived bearer access token or approved session mechanism; refresh/revocation design remains A7/A6 ADR.
- Authorization checked server-side for role, organization, market, resource and action.
- Idempotency keys required for order creation, payment initiation, refund submission, payout submission and other retryable mutations.
- Errors use stable machine code, safe human message, field errors and correlation ID.
- Monetary values use decimal strings plus ISO currency code, not floating-point JSON numbers.
- Dates use ISO 8601 UTC timestamps; effective periods include explicit timezone policy.
- Pagination, filtering and sorting are bounded and permission-aware.
- No sensitive credentials or full payment card data in logs or event payloads.

## 7. Proposed API surface (A6 contracts to refine)

### 7.1 Identity and participant
- `POST /api/v1/auth/session` — authenticate through an approved provider.
- `POST /api/v1/auth/telegram` — Telegram initData verification; server validates signature, freshness and replay controls.
- `POST /api/v1/auth/session/revoke` — revoke current/selected session under policy.
- `GET /api/v1/me` — current Party, active roles and permitted profile.
- `POST /api/v1/participants/applications` — submit role application.
- `GET /api/v1/participants/me` — own application and role status.

### 7.2 Catalog and inventory
- `GET /api/v1/catalog/offers` — published offers only.
- `GET /api/v1/catalog/offers/{offerId}` — customer-safe offer detail.
- `GET /api/v1/inventory/availability?skuId=...` — availability projection only.
- `POST /api/v1/admin/catalog/offers` — restricted offer creation.
- `POST /api/v1/admin/catalog/offers/{offerId}/publish` — approval-gated publication.

### 7.3 Commerce and orders
- `POST /api/v1/carts/quote` — server-side price/availability quote.
- `POST /api/v1/orders` — create order with idempotency key; customer identity from token.
- `GET /api/v1/orders` — current customer's permitted order list.
- `GET /api/v1/orders/{orderId}` — authorized order detail.
- `POST /api/v1/orders/{orderId}/cancel-requests` — request cancellation; decision by workflow.
- `GET /api/v1/fulfilments/{id}` — permitted fulfilment status.

### 7.4 Payment and finance
- `POST /api/v1/payment-intents` — create payment intent through an approved provider.
- `GET /api/v1/payments/{id}` — own/authorized payment status.
- `POST /api/v1/webhooks/payments/{provider}` — signed provider callback; provider-specific adapter.
- `GET /api/v1/finance/obligations/me` — permitted own obligations.
- `GET /api/v1/finance/accruals/me` — participant's own accruals only.
- `GET /api/v1/finance/settlements/me` — own settlement history.
- `POST /api/v1/admin/finance/reconciliation-runs` — restricted finance operation.
- `POST /api/v1/admin/finance/settlements/{id}/approve` — maker-checker and delegated authority.
- `POST /api/v1/admin/finance/payouts/{id}/submit` — restricted execution after approval.

### 7.5 Calculator and RateCard
- `POST /api/v1/calculations/preview` — pure simulation; no ledger/order/payment mutation.
- `POST /api/v1/calculation-scenarios` — save private scenario owned by current user.
- `GET /api/v1/calculation-scenarios/{id}` — owner/role-scoped retrieval.
- `GET /api/v1/calculation-scenarios/{id}/runs` — scenario calculation history.
- `GET /api/v1/admin/rate-cards` — restricted listing by scope/status.
- `POST /api/v1/admin/rate-cards` — create DRAFT only.
- `POST /api/v1/admin/rate-cards/{id}/submit` — submit for review.
- `POST /api/v1/admin/rate-cards/{id}/approve` — approval-gated, never self-approval.
- `POST /api/v1/admin/rate-cards/{id}/activate` — scheduled activation only after approved decision/effective date.

### 7.6 Returns, delivery and support
- `POST /api/v1/orders/{orderId}/lines/{lineId}/returns` — open return request.
- `GET /api/v1/support/cases` — scoped case list.
- `POST /api/v1/admin/support/cases/{id}/decisions` — restricted case decision.
- `GET /api/v1/courier/tasks` — assigned tasks only.
- `PATCH /api/v1/courier/tasks/{id}/status` — assigned courier only; proof requirements enforced.

These are proposed contracts, not a claim that endpoints exist. Exact schemas, response codes, auth scopes and error catalog are A6 implementation deliverables after review.

## 8. Calculator service contract

### Request (illustrative contract shape)
```json
{
  "scenarioType": "COMMISSION_PREVIEW",
  "mode": "SIMULATION",
  "currency": "TJS",
  "inputs": {
    "baseAmount": "1000.00",
    "ratePercent": "12.00",
    "fixedFee": "5.00"
  },
  "formulaVersion": "commission-v1"
}
```

### Response (illustrative contract shape)
```json
{
  "calculationRunId": "run-reference",
  "status": "COMPLETED",
  "mode": "SIMULATION",
  "currency": "TJS",
  "lines": [
    {"code": "PERCENT_FEE", "amount": "120.00"},
    {"code": "FIXED_FEE", "amount": "5.00"},
    {"code": "REMAINDER", "amount": "875.00"}
  ],
  "warnings": ["Scenario only; not an approved tariff or payable."],
  "formulaVersion": "commission-v1"
}
```

This example demonstrates API shape only. It does not set a commission rate or fee policy. All values are strings to preserve decimal precision.

### Mandatory calculator boundary
- Preview endpoint cannot create or modify Order, Payment, Obligation, CommissionAccrual, Settlement or Payout.
- Server validates formula, input type, range, currency, rounding and scope.
- User-supplied formula text or executable expressions are not accepted.
- Active accrual engine uses approved RateCardVersion, not calculator scenario inputs.
- Formula version and parameter provenance are stored with each CalculationRun.

## 9. Integration contracts

### Payment provider / bank
- Provider adapter interface: create intent, query status, verify webhook, refund, payout (only if provider supports and approved).
- Signed webhook validation, timestamp/replay protection, idempotency and provider transaction uniqueness.
- Daily statement reconciliation; unmatched funds enter exception queue.
- Provider remains unselected until legal, commercial and technical due diligence.

### Telegram
- Bot is notification/entry channel; Mini App calls shared API.
- Verify initData on server, reject stale/replayed/invalid signatures and issue a scoped session.
- Never trust client-submitted Party ID, price, role, order state or payment state.

### Logistics / courier
- Delivery provider interface: quote (if supported), create task, status, proof, cancellation.
- Proof method is TBD-10 and remains gated.
- Courier receives only assigned-task and minimum customer delivery information.

### Accounting / ERP
- Export/import contract must distinguish receivable, payable, revenue, pass-through, refund, accrual and payout.
- EHX ledger is operational transaction evidence, not a substitute for statutory accounting/general ledger.
- Accounting system selection remains TBD-04.

### Notifications
- Provider-neutral adapter for SMS/email/push/Telegram.
- Templates are versioned and consent-aware.
- Notifications are not authoritative transaction evidence.

### Object storage / media
- Store document/media bytes in controlled storage; database stores metadata, hash, access policy and reference.
- Signed short-lived access links; no public bucket for identity, supplier or contract documents.
- Provider/region remains a decision gate.

## 10. Reliability and consistency

- Use transactional boundaries for order creation + stock reservation + idempotency record.
- Use outbox pattern for events emitted from committed transactions.
- Consumers must be idempotent; retries use bounded backoff and dead-letter handling.
- Payment and delivery callbacks are verified and deduplicated.
- Financial writes are immutable/append-only with compensating entries.
- Inventory movements are append-only; balance projections can be rebuilt from movement history.
- Concurrency tests must cover oversell, duplicate order submit, webhook replay, partial payment and partial fulfilment.
- Do not introduce distributed transactions across external providers; use explicit pending/confirmed/failed states and reconciliation.

## 11. Security architecture requirements

- Least privilege, deny-by-default RBAC and resource-level authorization.
- Staff MFA, controlled role provisioning, session revocation and recovery before production.
- Separate customer, seller, supplier, courier and staff data scopes.
- Rate limiting and abuse controls on authentication, calculator, order, refund and webhook endpoints.
- Validate and normalize all external inputs; use parameterized database access.
- Secrets only in approved secret manager/environment injection; never commit real tokens.
- Encrypt transport and appropriate data at rest; minimize sensitive payloads.
- Audit role grants, rate changes, bank detail changes, refunds, settlements, payout execution and exports.
- Dependency provenance, license review, vulnerability scanning and SBOM before release.
- Backups, restore tests, incident response and monitoring before production.

## 12. Architecture decisions (ADR register)

| ADR | Decision topic | Current status | Required evidence |
|---|---|---|---|
| ADR-001 | Modular monolith vs services | Candidate: modular monolith | Team, scale, reliability and ops comparison |
| ADR-002 | Backend framework and ORM | Candidate: NestJS + Prisma from prior package | Dependency/typecheck/build, maintainability and security review |
| ADR-003 | Database | Candidate: PostgreSQL | Data integrity, backup/restore, hosting and cost review |
| ADR-004 | Web channel framework | Candidate: Next.js from prior package | Existing source audit and product UX requirements |
| ADR-005 | Android delivery model | OPEN: native APK vs PWA/wrapper | Offline, notifications, device APIs, maintenance and distribution |
| ADR-006 | API authentication/session lifecycle | OPEN | Threat model, MFA, recovery, revocation and token storage |
| ADR-007 | Payment provider and settlement | OPEN | Legal review, provider due diligence, fees, webhook and refund support |
| ADR-008 | Event/outbox implementation | OPEN | Reliability and operational complexity |
| ADR-009 | File/object storage and region | OPEN | Data location, privacy, access and cost |
| ADR-010 | Accounting/ERP integration | OPEN | Statutory requirements and reconciliation needs |
| ADR-011 | Observability, RPO/RTO and hosting | OPEN | Workload, budget, region and operational owner |
| ADR-012 | Calculation engine precision/versioning | Candidate: shared server engine + decimal arithmetic | Test vectors, rounding and audit review |

Candidate values are not final selections. ADR approval is required before implementation of consequential architecture choices.

## 13. Implementation sequence proposal

1. Read-only inventory of all existing code, package versions, schema and tests.
2. Reconcile prior Digital Ecosystem Code Package against A2–A5; create a gap register without copying files blindly.
3. Approve ADRs and migration strategy.
4. Stabilize identity, access, catalog, inventory and OMS invariants.
5. Implement payment adapter only after provider/legal approval.
6. Implement financial ledger, RateCard governance and calculator simulation separately.
7. Implement accrual/settlement/payout only after approved rates, contracts and legal/tax review.
8. Complete returns, delivery proof, support and operational controls.
9. Complete E2E, security, load, backup/restore and recovery tests.
10. Release only after NEXUS QA and Security gates plus explicit Founder authorization.

## 14. NEXUS QA gate — A6

| Check | Status | Evidence / next action |
|---|---|---|
| Current GitHub branch inspected read-only | PASS | Only content-planner app and docs found |
| Existing content planner protected | PASS | No modification proposed |
| Prior source package inspected | PASS | README, status, API README, package manifest, schema model names and app module read |
| Repository/package mismatch documented | PASS | Prior package not integrated in inspected branch |
| Logical topology proposed | PASS | Sections 2–5 |
| API boundaries and calculator isolation | PASS | Sections 6–9 |
| Integration/security boundaries stated | PASS | Sections 9–11 |
| ADR topics registered | PASS | Section 12 |
| Full code-level source audit | PARTIAL | Target repo app inspected; prior ZIP inspected selectively, no execution |
| Build/typecheck/migration/runtime tests | NOT RUN | No dependency install or execution authorized/performed |
| Provider/legal validation | NOT RUN | Provider and legal choices remain open |
| Founder approval | APPROVED — DEVELOPMENT SCOPE ONLY | Production topology, migrations and live provider activation remain gated |

**Gate:** CONDITIONAL / REVIEW. This document is not a final technology selection, API implementation, production topology, deployment plan approval or permission to run migrations.

## 15. Next stages

- **A7:** threat model, privacy review, security control mapping, test strategy and calculation test vectors.
- **A8:** Founder Review and decision record for the architecture and gated commercial/legal matters.
- After A8 approval: implementation planning by bounded work package, followed by small reversible changes and NEXUS QA.

## 16. Change record

- Version 0.1 — first system architecture and API contract proposal.
- Existing approved corporate decisions not changed.
- No application source, database, live data, cloud resource, credential or deployment modified.
- Founder approval: APPROVED for digital-system design, development, GitHub and documentation only; production deployment/live integrations remain gated.
