# SHAHREZADE GROUP — A2 Functional Catalogue

**Version:** 0.1 DRAFT | **Date:** 2026-12-12  
**Target:** shahrezadee/shahrezade-store  
**Status:** FOUNDER APPROVED FOR DIGITAL-SYSTEM DESIGN / DEVELOPMENT / GITHUB / DOCUMENTATION ONLY (see A8 Founder Approval Addendum). This remains a functional design document, not evidence of implementation or approval to launch.

## 1. Source hierarchy and change control

1. SHAHREZADE GROUP MASTER ARCHITECTURE v1.0 and approved corporate principles remain the governing baseline.
2. SHAHREZADE ECOSYSTEM 2.0 PACK (10.12.2026) is Draft v2.0. Its proposed rates, financial allocations, DoA thresholds, investment mechanics and launch choices are not approved by inclusion in this catalogue.
3. Shahrezade Digital Ecosystem Code Package v0.1 is a prior source package, not proof that its code is present in this GitHub repository or production-ready.
4. NEXUS governs repository boundaries, role routing, QA, Security and approvals.

Approved decisions are not changed by this document. All unresolved legal, financial and commercial choices remain GATED.

## 2. Functional architecture

- **Shahrezade Group:** strategy, ownership governance, corporate rules and control.
- **EHE:** business model; commercial roles, transaction models, income, obligations and risk allocation.
- **EHX:** digital infrastructure; identity, data, APIs, events, transaction records and analytics.
- **EHM:** trading environment for customers, sellers, suppliers, manufacturers, dealers and service providers.
- **OPS:** operational execution: procurement, inventory, fulfilment, delivery, support and reconciliation.
- **Shahrezade International:** multi-market capability, not an automatic separate legal entity.

These are functional layers; they do not require a separate legal entity for each name.

## 3. Functional domains

### F01 — Group Governance & Founder Control
- Corporate principles, approved-document register and version history.
- Decision Register with status, rationale, approver and linked evidence.
- Reserved Matters and Delegation of Authority (DoA), only after approval.
- Founder dashboard, audit trail, conflict-of-interest controls.
- Change requests and approval workflow; draft proposals never appear as Approved.

### F02 — Participants, Identity & Access
- User and organization profiles; contact verification and identity/authority checks.
- Multiple roles per user with separate permissions.
- Participant onboarding, review, approval, suspension and exit.
- Contract/rule acceptance with version and timestamp.
- Session management, revocation, re-verification and access history.

### F03 — Customer Commerce
- Storefront, categories, search, filters and product pages.
- Product variants, SKU, size/colour options and availability.
- Cart, price calculation, checkout and order confirmation.
- Order history, tracking, repeat purchase and favourites.
- Cancellation, returns, complaints and product reviews under approved policies.

### F04 — Marketplace & Independent Sellers
- Seller application, verification, agreement and onboarding.
- Seller workspace, approved catalogue and product materials.
- Attribution of seller's own sales only; order status and own-sales history.
- Accrual visibility, documented adjustments and payout status.
- Training, support and exit workflow.
- **Hard restrictions:** no recruitment rewards, downlines, joining fees, mandatory starter packs, income from other sellers or multi-level commissions.

### F05 — B2B, Wholesale & Dealers
- Business/dealer application, authority checks and contract.
- B2B catalogue, assigned price lists and MOQ.
- Wholesale quotation, cart, order and shipment documents.
- Payment terms and credit limits only after separate approval.
- Dealer order history, reconciliation and exit.
- Territory exclusivity only under approved contract and measurable KPIs.

### F06 — Suppliers & Manufacturers
- Supplier onboarding and due-diligence dossier.
- Origin, quality, ownership, compliance and banking-document checks.
- Quotations, comparison, landed-cost calculation and procurement request.
- Purchase orders, MOQ, lead time, production and shipment status.
- Goods receipt, discrepancy claims, supplier performance and secure document vault.
- Consignment/agency workflows only after written legal qualification.

### F07 — Product Information, Range & Quality
- Category, brand, product, variant, SKU and attribute management.
- Media assets, usage rights, size grids and product specifications.
- Origin, labelling and conformity documents.
- Product review and publication approval.
- Incoming QC, quarantine, nonconformance, recall and SKU suspension.
- New-category approval workflow.

### F08 — Order Management (OMS)
- Order creation from every approved channel.
- OrderLine-level seller, inventory owner, custodian, fulfiller and commercial model.
- Price/stock/eligibility validation and reservation where approved.
- Confirmation, picking, packing, dispatch, delivery and completion states.
- Partial fulfilment/payment where permitted; cancellation and stock restoration.
- Idempotency, event history and evidence trail.

### F09 — Payments, Financial Records & Settlement
- Payment intent/status and approved provider adapter.
- Signed webhook validation and idempotent processing.
- Payment-to-order allocation; obligations, refunds and reversals.
- Separate platform commission and seller remuneration entries.
- Versioned RateCard; accrual, settlement, payout and reconciliation.
- Manual adjustment with reason, permission and audit.
- **Invariants:** GMV is not Shahrezade revenue; pass-through funds are not automatically revenue; accrual is not payout; no recruitment-based payment.

### F10 — Warehouse & Inventory (WMS)
- Warehouses, zones, receiving, put-away, picking, packing and dispatch.
- Stock states: available, reserved, damaged, quarantine and in-transit.
- Ownership separation: Shahrezade stock, supplier-owned stock, custody stock, dealer stock and transit stock.
- Transfers, stocktakes, discrepancies, write-offs and batch traceability.
- Investor-funded batch/reserve functions only after legal and financial approval.

### F11 — Logistics & Delivery
- Delivery zones, tariffs and routing.
- Courier onboarding, task assignment and courier workspace.
- Handover, status updates and proof-of-delivery method.
- Failed delivery, retry, return logistics and delivery reconciliation.
- Courier remuneration for verified work only.
- COD, OTP/photo/signature and cash handling remain gated pending approval.

### F12 — Customer Support, Returns & Disputes
- Unified case number across channels; CRM queue and assignment.
- Case categories, priority, response target and escalation.
- Knowledge base, response templates and communication history.
- Complaint evidence, dispute decision and corrective action.
- Return/exchange/refund workflow tied to the responsible party on the order line.
- Consumer rights override internal platform rules; category rules require legal review.

### F13 — Marketing, Content & Loyalty
- Approved brand assets, media library and content calendar.
- Campaigns, promotions, coupons and discount rules.
- Consent-based customer messaging and UGC permissions.
- Loyalty based on personal purchases; reward parameters require approval.
- Traffic, conversion, campaign and own-sale attribution analytics.
- No recruitment incentive or unsupported income claim.

### F14 — CRM, ERP & Internal Operations
- Customer and participant records with interaction history.
- Tasks, queues, ownership and operational workflows.
- Employee/department directory and contract register.
- Budgets, purchase requests and expense approvals under approved DoA.
- Finance/operations reporting, incident management and exports.
- CRM/ERP complements, but does not replace, official accounting and legal records.

### F15 — Administrative Control Center
- Operational overview, orders, participants and exception queues.
- Catalogue moderation, onboarding review and role administration.
- Procurement, receiving, fulfilment, delivery and support work queues.
- Restricted finance views and audited privileged actions.
- Maker-checker for critical operations; admin role does not imply Founder authority.

### F16 — APIs, Integrations & Events
- Versioned API and shared identity model.
- Event log, schema versioning, correlation IDs and idempotency.
- Retry/backoff and dead-letter handling.
- Payment, messaging, accounting and logistics integrations after provider approval.
- Import/export and partner API with scoped credentials and rate limits.
- Integration monitoring and error handling.

### F17 — Channels & Applications
- Website/storefront and PWA.
- Telegram Bot and Telegram Mini App.
- Admin, seller, dealer/B2B, supplier and courier portals.
- Native Android/iOS apps as a later, separately scoped decision.
- All channels use common backend services and a single source of truth; Telegram is not authoritative for orders or stock.
- Telegram Mini App initData must be verified server-side; client-supplied identity fields are not trusted.

### F18 — Analytics, KPIs & Reporting
- Separate definitions for GMV, revenue, margin pool and pass-through funds.
- Sales funnel, average order value, fulfilment, returns and disputes.
- Inventory turnover, dead stock and supplier performance.
- Delivery cost, timeliness, financial obligations and reconciliation.
- Participant own-sales and service quality.
- Anti-MLM controls and Founder/auditor reports; every KPI needs formula, source, owner and period.

### F19 — Security, Privacy & Resilience
- Deny-by-default RBAC and least privilege.
- MFA for privileged/staff accounts; session revocation.
- Participant and organization data isolation.
- Encryption in transit and appropriate encryption at rest.
- Secrets outside source control; safe validation and errors.
- Rate limiting, audit trails, data minimization and retention rules.
- Backups, restore tests, monitoring, incident response, dependency/license review and SBOM.

### F20 — AI & Automation
- Permission-aware search over approved corporate knowledge.
- Sales, inventory and demand analysis.
- Support-agent drafting and case classification.
- Anomaly detection for human review.
- Operational summaries and decision-support insights.
- AI cannot autonomously approve payments, contracts, refunds, access, legal conclusions or Reserved Matters.

### F21 — International & Multi-market
- Country/market configuration, languages, currencies and time zones.
- Regional catalogues, availability and localized workflows.
- Local legal/tax configuration after specialist review.
- Cross-border procurement, customs and shipment documents.
- FX source/timestamp, local payment integrations and country-level reporting.
- Multi-currency capability does not itself authorize regulated currency or payment activity.

## 4. Canonical business concepts for A5

Party, Person, Organization, PartyRole, IdentityCheck, Consent, LegalBasis; Product, Variant, SKU, Category, Brand, MediaAsset; Supplier, Manufacturer, Offer, Quote, PurchaseOrder, GoodsReceipt, QCInspection; InventoryOwner, Warehouse, StockMovement, InventoryBalance, CustodyRecord, Batch; Customer, SellerProfile, DealerProfile, CourierProfile; Order, OrderLine, Cart, Reservation, Fulfilment, DeliveryTask, DeliveryProof; PaymentIntent, Payment, Allocation, Obligation, Refund, CommissionAccrual, Settlement, Payout, Reconciliation; RateCard, Contract, PriceList, Discount, LoyaltyAccount; SupportCase, Complaint, Dispute, Review, AuditRecord, Event, Notification; Country, Region, Currency, TaxConfiguration, KPI, Report, Approval, DecisionRecord.

Required distinctions: seller ≠ inventory owner; owner ≠ custodian; custodian ≠ courier; order ≠ payment; accrual ≠ payout; GMV ≠ revenue; participant role ≠ legal entity.

## 5. Shared lifecycle requirements

- Participant: draft → submitted → under_review → approved → active; with suspended/rejected/exited outcomes.
- Product/SKU: draft → submitted → quality_review → approved → published; with suspended/recalled/archived outcomes.
- Order: draft → submitted → confirmed → payment_pending/paid → picking → packed → dispatched → delivered → completed; exception paths include cancelled, delivery_failed, return_requested, refunded and disputed.
- Accrual and payout are separate records and events. Exact accrual trigger, review period, rate and payout schedule remain gated.

Final state transitions and invariants are specified in A4/A5. Creating an order alone must never trigger participant remuneration.

## 6. Priority bands (planning only)

- **P0 — integrity:** decision/version register, identity and roles, catalogue/SKU, order/OrderLine role traceability, ownership-aware inventory, audit/event log, basic support and security.
- **P1 — controlled pilot:** customer storefront, approved own-sales model, procurement, warehouse, delivery, basic finance/reconciliation and approved seller workflow.
- **P2 — ecosystem expansion:** marketplace, B2B/dealer portal, supplier workflows, automated settlements, further integrations and analytics.
- **P3 — international/advanced:** new country configurations, native apps, partner APIs, advanced AI and expanded service/manufacturing workflows.

Priority does not authorize launch. Commercial, legal and operational gates govern activation.

## 7. Decisions explicitly not made by A2

Legal entity and licensing; legal classification of models A–F; payment provider/methods/COD/installments; tax and accounting treatment; returns by category; base currency; RateCard and commission values; investor/financing model; DoA thresholds and Reserved Matters; delivery proof; pilot geography and SLA; final role-permission matrix; personal-data retention; mobile app scope; technology ADRs.

All remain GATED until approved and recorded in the Decision Register.

## 8. NEXUS QA Gate — A2

| Check | Status | Evidence / next action |
|---|---|---|
| Source hierarchy and draft status clear | PASS | v1.0 baseline; E2.0 explicitly Draft |
| Scope and non-goals documented | PASS | Functional design only |
| Functional domains enumerated | PASS | F01–F21 |
| Commercial role distinctions preserved | PASS | Seller/owner/custodian/fulfiller separated |
| Financial invariants preserved | PASS | GMV/revenue and accrual/payout distinguished |
| Anti-MLM constraints included | PASS | No recruitment/downline rewards |
| Gated decisions disclosed | PASS | Section 7 |
| Code-to-catalogue traceability audit | NOT RUN | Separate read-only audit required |
| Automated tests/build | NOT RUN | Documentation-only stage |
| Full threat model | NOT RUN | A7 deliverable |
| Founder approval | APPROVED — DEVELOPMENT SCOPE ONLY | A8 Founder Approval Addendum; launch remains separately gated |

**Gate:** CONDITIONAL / REVIEW. A2 is a working catalogue for A3–A7, not an approved final specification or production authorization.

## 9. Next stages

- **A3:** role/permission matrix and segregation of duties.
- **A4:** end-to-end business workflows, BPMN/sequence diagrams and state-transition tables.
- **A5:** conceptual data model, relationships, source of truth and event catalogue.
- **A6:** system boundaries, API contracts, technical modules and ADRs.
- **A7:** threat model, privacy review, test plan and measurable QA acceptance.
- **A8:** Founder Review and formal decision register updates.

## 10. Change record

- Version 0.1 — first functional catalogue draft.
- No existing approved corporate decision changed.
- No existing application source file modified.
- No production system, live data, credentials or deployment touched.
- Founder approval: APPROVED for digital-system design, development, GitHub and documentation only; production/live financial activity remains gated.
