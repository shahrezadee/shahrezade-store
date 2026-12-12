# SHAHREZADE GROUP — A5 Conceptual Data Model & Event Catalogue

**Version:** 0.1 DRAFT | **Date:** 2026-12-12  
**Repository:** shahrezadee/shahrezade-store  
**Branch:** docs/functional-catalog-a2-v0.1  
**Status:** FOUNDER APPROVED AS CONCEPTUAL DEVELOPMENT BASELINE ONLY (see A8 Founder Approval Addendum). No production database schema or live migration is authorized by this document.

## 1. Purpose and boundaries

A5 translates A2 functional domains and A4 workflows into a conceptual data model: core entities, relationships, ownership, source-of-truth boundaries, integrity constraints and event catalogue.

This is a logical model, not a physical schema. It does not select a database, ORM, partitioning strategy or final API. Those are A6 architecture decisions and require review. No live database, migration, seed data or production environment is changed.

Source hierarchy remains: Master Architecture v1.0 and approved decisions are normative; E2.0 is Draft v2.0 and supplies candidate concepts, not approved financial rules.

## 2. Modeling principles

1. A Party is a person or organization; roles are separate, scoped, time-bound relationships.
2. A user login/account is not the same thing as a legal person, organization or participant role.
3. A seller, inventory owner, custodian, fulfiller, carrier and payee are separate references.
4. Order and OrderLine preserve the exact parties, commercial model, price and policy versions applicable at transaction time.
5. Money movement is represented by immutable financial records and compensating entries, not destructive edits.
6. RateCard and FormulaDefinition are versioned and effective-dated. Historical calculations preserve the versions used.
7. Scenario calculations are separate from live transactions.
8. Consent, legal basis, document acceptance and evidence are explicit records.
9. All privileged and material state changes are auditable.
10. Personal and commercial data are tenant/role scoped; access is enforced server-side.

## 3. Logical bounded contexts

| Context | Core records | Authoritative responsibility |
|---|---|---|
| Identity & Access | UserAccount, Party, PartyRole, Membership, PermissionGrant, Session | Identity, scoped access, revocation |
| Governance | DecisionRecord, Approval, Delegation, DocumentVersion | Approved rules and authority evidence |
| Catalog & Offer | Product, Variant, SKU, Offer, PriceVersion, MediaAsset | Product truth and publishable offer |
| Supplier & Procurement | SupplierProfile, Quote, PurchaseOrder, GoodsReceipt, SupplierInvoice | Procurement and supplier obligations |
| Inventory | InventoryOwner, Warehouse, StockItem, StockMovement, Reservation, CustodyRecord, Batch | Quantity, ownership, custody and availability |
| Commerce & OMS | Cart, Order, OrderLine, Fulfilment, DeliveryTask | Customer transaction and fulfilment lifecycle |
| Payments & Ledger | PaymentIntent, Payment, Allocation, Obligation, LedgerEntry, Refund, Adjustment | Financial evidence and obligations |
| Compensation | RateCard, RateCardVersion, CommissionAccrual, Settlement, Payout | Approved remuneration and payout workflow |
| Calculator | FormulaDefinition, FormulaVersion, CalculatorScenario, CalculationRun, CalculationLine | Reproducible simulation and calculation |
| Support & Returns | SupportCase, ReturnRequest, Inspection, Dispute, CustomerCommunication | Customer remedies and case handling |
| Integration & Events | EventRecord, WebhookReceipt, OutboxMessage, IdempotencyRecord | Reliable inter-service events |
| Analytics | MetricDefinition, KPIValue, ReportSnapshot | Governed reporting definitions and snapshots |

## 4. Core entity catalogue

### 4.1 Identity, party and access

- **UserAccount** — authentication principal; may link to one or more Parties. Stores no unnecessary identity data.
- **Party** — canonical person or organization record.
- **PartyRole** — role held by a Party in a market, organization or context, with status and effective period.
- **OrganizationMembership** — person's authority/relationship to an organization.
- **IdentityCheck** — verification request, provider/reference, result, reviewer and evidence pointer.
- **ConsentRecord** — purpose, legal basis, notice version, captured value, timestamp and withdrawal.
- **AgreementAcceptance** — agreement/document version accepted by a Party and evidence.
- **PermissionGrant** — role/resource/action/scope grant with source and expiry.
- **Session** — active authentication session, revocation and security metadata.

### 4.2 Governance and configuration

- **DecisionRecord** — proposal/decision, status, owner, approver, rationale, evidence and effective date.
- **Approval** — request, decision, approver, authority basis, timestamp and conditions.
- **Delegation** — scoped authority, limit, duration and delegator; cannot override Founder-reserved powers.
- **DocumentVersion** — controlled document identifier, version, status, language and checksum.
- **PolicyVersion** — effective-dated customer/participant/operational policy.
- **AuditRecord** — actor, action, resource, before/after reference, reason, timestamp and correlation ID.

### 4.3 Catalog, offer and pricing

- **Product** — conceptual product independent of a particular seller or stock owner.
- **Variant** — sellable variation (e.g. size/colour).
- **SKU** — inventory and fulfilment identifier for a variant.
- **Category** — controlled category taxonomy.
- **Brand** — brand attribution and rights evidence.
- **MediaAsset** — media file reference, rights, alt text and publication status.
- **Offer** — commercial offer for a SKU; seller, owner, model, market, currency and availability context.
- **PriceVersion** — price/discount and effective period for an offer.
- **QualityRecord** — inspection, conformity and product quality evidence.

### 4.4 Supplier, procurement and inventory

- **SupplierProfile** — supplier identity, status, checks, contract and payee relationship.
- **ManufacturerProfile** — manufacturing facility and compliance evidence.
- **Quote** — supplier quotation, currency, quantity, validity and terms.
- **PurchaseOrder / PurchaseOrderLine** — approved procurement commitment and line-level quantities/prices.
- **GoodsReceipt / GoodsReceiptLine** — physical receipt and accepted/rejected quantity.
- **SupplierInvoice** — invoice and matching status.
- **InventoryOwner** — Party reference with ownership capacity for stock.
- **Warehouse** — physical location and controlled zones.
- **StockItem** — SKU, batch, owner, location and current quantity/state.
- **StockMovement** — immutable movement from/to location/state with reason and actor.
- **Reservation** — order-linked hold on eligible quantity.
- **CustodyRecord** — who physically holds stock and for what period.
- **Batch** — traceability grouping; financing association only if legally approved and enabled.

### 4.5 Commerce, order and fulfilment

- **CustomerProfile** — customer preferences and contact references, separated from Party identity.
- **Cart / CartLine** — temporary selection and quote context.
- **Order** — customer commitment and order-level state.
- **OrderLine** — immutable-at-confirmation commercial snapshot: SKU, quantity, seller, owner, custodian, fulfiller, model, price, currency, tax/policy references and attribution.
- **Fulfilment** — pick/pack/dispatch execution group.
- **DeliveryTask** — carrier assignment, status and service evidence.
- **DeliveryProof** — approved proof reference, method, timestamp and verifier.
- **DiscountApplication** — applied discount, source, scope and rule version.

### 4.6 Payment, ledger and settlement

- **PaymentIntent** — request to collect funds for an order or invoice.
- **Payment** — provider/bank evidence of captured, failed, reversed or refunded funds.
- **PaymentAllocation** — mapping of payment amount to order lines/obligations.
- **Obligation** — payable/receivable basis, creditor/debtor, due date, amount and source.
- **LedgerEntry** — immutable signed financial movement or allocation with currency and source reference.
- **Refund** — approved refund request and provider execution status.
- **Adjustment** — compensating financial correction linked to original records.
- **CommissionAccrual** — earned but not necessarily payable participant remuneration, linked to eligible sale/service and RateCard version.
- **Settlement** — period/group of obligations prepared for reconciliation and approval.
- **Payout** — instruction and evidence of payment to a verified payee.
- **ReconciliationRun / ReconciliationItem** — statement import, match, variance and resolution.

### 4.7 RateCard and calculator

- **RateCard** — logical schedule identified by purpose and scope.
- **RateCardVersion** — immutable set of parameters, formula references, status and effective period.
- **RateCardScope** — market/category/model/role/currency applicability.
- **FormulaDefinition** — named formula and semantic definition.
- **FormulaVersion** — immutable expression/algorithm version and rounding policy.
- **CalculatorScenario** — private scenario, owner, mode, inputs and visibility.
- **CalculationRun** — calculation execution, source formula/rate versions, warnings and result status.
- **CalculationLine** — individual result component and allocation base.
- **CalculationWarning** — validation or assumption warning.
- **CalculationExport** — generated scenario report with watermark and provenance.

### 4.8 Support, privacy and integrations

- **SupportCase** — customer/participant issue, category, status, owner and SLA reference.
- **ReturnRequest** — order-line return/complaint request and decision.
- **Inspection** — returned goods inspection and disposition.
- **Dispute** — escalated disagreement and evidence.
- **CustomerCommunication** — channel, message reference, sender and timestamp.
- **WebhookReceipt** — inbound provider event, signature verification, idempotency and processing state.
- **EventRecord** — domain event envelope and schema version.
- **OutboxMessage** — transactional event publication record.
- **IdempotencyRecord** — request key, scope, result reference and expiry.
- **MetricDefinition / KPIValue** — versioned KPI formula and measured value with source period.

## 5. Principal relationships and cardinalities

- Party 1—N PartyRole; UserAccount N—M Party through an explicit account-party link.
- Organization 1—N OrganizationMembership; membership grants do not imply ownership.
- PartyRole N—M PermissionGrant through scoped role assignment.
- Product 1—N Variant; Variant 1—N SKU.
- SKU 1—N Offer; Offer has exactly one contracting seller per offer version and explicit inventory owner/model.
- Offer 1—N PriceVersion; only one applicable active price version per defined scope/time.
- SupplierProfile 1—N Quote; approved Quote may source PurchaseOrder.
- PurchaseOrder 1—N PurchaseOrderLine; PurchaseOrderLine 1—N GoodsReceiptLine across partial receipts.
- SKU 1—N StockItem/StockMovement; each stock position is attributable to owner, location, batch and state.
- Order 1—N OrderLine; each OrderLine references one SKU/offer snapshot and one set of responsible parties.
- OrderLine 1—N Reservation and fulfilment events as required for partial operations.
- OrderLine 1—N PaymentAllocation; Payment may be allocated across multiple order lines where payment model permits.
- OrderLine 1—N Obligation; each obligation has a debtor, creditor, basis, amount and due condition.
- Obligation 1—N LedgerEntry; compensating entries reference original entry.
- OrderLine 0—N CommissionAccrual; every accrual references an eligible sale/service, PartyRole, RateCardVersion and calculation.
- Settlement 1—N Obligations; Payout references a Settlement and verified payee.
- RateCard 1—N RateCardVersion; CalculationRun references exactly one FormulaVersion and the applicable RateCardVersion or an explicit SIMULATION parameter set.
- CalculatorScenario 1—N CalculationRun; scenario ownership and visibility are explicit.
- OrderLine 0—N ReturnRequest; ReturnRequest may create Refund, Adjustment and stock disposition records.
- Any material state transition may emit EventRecord and AuditRecord with shared correlation identifiers.

## 6. OrderLine snapshot requirements

At order confirmation, each OrderLine must preserve:
- SKU and product/variant identity;
- quantity, unit price, discount, delivery/tax treatment as calculated;
- currency and precision;
- contracting seller Party and role;
- inventory owner Party and ownership model;
- custodian and fulfilment party where known;
- commercial model and applicable contract/policy versions;
- seller attribution evidence, if relevant;
- RateCardVersion and FormulaVersion only where the line is eligible for a financial calculation;
- price/offer version, customer-visible terms and timestamp.

Changes after confirmation use explicit amendment, cancellation or adjustment records. They must not overwrite the historical snapshot.

## 7. Financial record invariants

1. Amounts use decimal-safe representation and explicit currency; no binary floating-point for ledger arithmetic.
2. Ledger entries are immutable; corrections are compensating entries with references.
3. Every obligation has a source document/transaction and defined counterparty.
4. Payment receipt does not automatically mean revenue recognition.
5. GMV, gross receipts, Group revenue, pass-through funds, margin pool, distributable pool, accrual, settlement and payout are distinct metrics/records.
6. CommissionAccrual requires eligible order/service reference, approved RateCard version, beneficiary PartyRole and calculation evidence.
7. Settlement does not change accrual calculation; payout does not delete the obligation history.
8. Refund/reversal links to original payment allocation and relevant accrual/obligation.
9. Currency conversion, FX source/time and rounding are explicit; no silent cross-currency netting.
10. Unmatched funds and reconciliation variances remain visible in suspense/exception states until resolved.

## 8. Source-of-truth boundaries

| Data | Authoritative owner | Other systems |
|---|---|---|
| Authentication/session | Identity service/provider | Consume verified identity claims only |
| Party and role | EHX identity domain | Channels cache minimal profile |
| Approved corporate decision | Governance register | Other modules consume versioned decision |
| Product/SKU/Offer | Catalog domain | Channels render published projection |
| Inventory balance and movement | Inventory/WMS domain | Storefront reads availability projection |
| Order and OrderLine | OMS | CRM/support references by ID |
| Payment status | Verified bank/PSP evidence + payment service | OMS consumes normalized status |
| Financial obligations/ledger | Finance transaction ledger | Analytics consumes governed extracts |
| RateCard and formula versions | Restricted finance/config domain | Calculator and accrual engine read permitted versions |
| Accrual/settlement/payout | Compensation/finance domains | Participant portal reads own permitted view |
| Delivery task/proof | Logistics domain | OMS consumes normalized milestones |
| Support case/return | Support domain | Order/finance references case IDs |
| KPI definitions | Analytics governance | Dashboards consume versioned definitions |

A spreadsheet, browser session, Telegram message or client-side state is not a source of truth for stock, payment, order, entitlement or financial balance.

## 9. Event catalogue — candidate domain events

### Identity and governance
PartyCreated, RoleRequested, IdentityCheckCompleted, MembershipVerified, ConsentRecorded, AgreementAccepted, RoleActivated, RoleSuspended, ApprovalRequested, ApprovalGranted, ApprovalRejected, DecisionPublished.

### Catalog and supply
ProductSubmitted, ProductApproved, OfferActivated, PriceVersionActivated, SupplierApproved, PurchaseOrderApproved, GoodsReceived, QCCompleted, InventoryReleased, StockMoved, StockReserved, StockReleased.

### Order and delivery
CartValidated, OrderCreated, OrderConfirmed, OrderCancelled, FulfilmentStarted, ItemPicked, OrderPacked, DeliveryAssigned, DeliveryHandedOver, DeliveryConfirmed, DeliveryFailed, OrderCompleted.

### Payment and finance
PaymentIntentCreated, PaymentCaptured, PaymentFailed, PaymentAllocated, ObligationCreated, RefundApproved, RefundSubmitted, RefundConfirmed, LedgerAdjustmentPosted, ReconciliationCompleted.

### Compensation
AccrualEligibilityReached, CommissionAccrued, AccrualAdjusted, SettlementCreated, SettlementApproved, PayoutSubmitted, PayoutConfirmed, PayoutFailed.

### Calculator and RateCard
ScenarioCreated, CalculationRunCompleted, CalculationRunRejected, RateCardSubmitted, RateCardApproved, RateCardScheduled, RateCardActivated, RateCardRetired.

### Support and returns
SupportCaseOpened, ReturnRequested, ReturnAuthorized, ReturnReceived, ReturnInspected, DisputeOpened, DisputeResolved, SupportCaseClosed.

Events are proposed names. Final names, payload schemas and delivery guarantees are A6 decisions.

## 10. Data lifecycle, privacy and retention

- Collect only fields necessary for a documented purpose and legal basis.
- Separate public catalog data, operational personal data, sensitive identity/payment references and restricted financial/governance data.
- Store document bytes in a controlled document/object store; core records keep access-controlled references, checksums and metadata.
- Use retention schedules by data class and legal obligation; exact periods require Tajikistan legal/privacy review.
- Support access correction, lawful deletion/anonymization and legal holds without destroying required financial audit evidence.
- Restrict exports and log access to sensitive documents and financial records.
- Avoid placing secrets, full card data, authentication tokens or unnecessary identity document contents in event payloads/logs.
- Backups, restore tests, encryption and access review are mandatory security controls.

## 11. Indexing and integrity requirements (logical)

Candidate uniqueness/integrity constraints:
- Party external identity reference unique within its verification provider/scope, subject to privacy-safe tokenization.
- SKU code unique within its issuing namespace.
- Order number unique; idempotency key unique within operation and actor/provider scope.
- Payment provider transaction ID unique within provider account.
- RateCardVersion number unique within RateCard.
- One effective ACTIVE RateCard version per exact overlapping scope/time, unless explicit priority resolution exists.
- LedgerEntry cannot be updated/deleted through ordinary application flows.
- Every CommissionAccrual references a qualifying sale/service and cannot reference recruitment activity.
- Every Payout references approved Settlement and verified payee.
- Every StockMovement has valid from/to state and reason; available stock cannot be negative.
- Every OrderLine has seller, inventory owner and model or an explicit approved exception type.
- Foreign-key and tenant-scope checks are enforced in service layer and database constraints where possible.

Physical index choices and isolation implementation are deferred to A6.

## 12. Migration and implementation cautions

- Do not map existing repository tables or code to these entities without a read-only source audit.
- Do not rename, drop, backfill or migrate current data during A5.
- Identify legacy fields and ambiguous ownership before any migration proposal.
- Create schema migrations only after A6 design review, QA test vectors, backup/restore plan and explicit approval.
- Historical records must remain traceable after any migration.
- Any compatibility mapping must be reversible and include reconciliation.

## 13. NEXUS QA gate — A5

| Check | Status | Evidence / next action |
|---|---|---|
| Logical bounded contexts | PASS | Section 3 |
| Core entities enumerated | PASS | Section 4 |
| Principal relationships described | PASS | Section 5 |
| OrderLine commercial snapshot | PASS | Section 6 |
| Financial invariants | PASS | Section 7 |
| Source-of-truth boundaries | PASS | Section 8 |
| Candidate event catalogue | PASS | Section 9 |
| Privacy and lifecycle constraints | PARTIAL | Retention/legal periods need counsel |
| Existing-code/data traceability | NOT RUN | Separate read-only audit |
| Physical schema/DB choice | NOT RUN | A6 |
| Threat model | NOT RUN | A7 |
| Migration/test plan | NOT RUN | A6/A7 |
| Founder approval | APPROVED — CONCEPTUAL DEVELOPMENT BASELINE | Physical schema and production migration remain separately gated |

**Gate:** CONDITIONAL / REVIEW. A5 is a conceptual proposal; it is not a physical schema, migration, approved technology decision or production authorization.

## 14. Next stages

- **A6:** architecture boundaries, API contracts, integrations, deployment topology proposal and ADRs.
- **A7:** threat model, privacy assessment, QA plan and test vectors.
- **A8:** Founder Review, resolve gated decisions and approve only selected specifications.

## 15. Change record

- Version 0.1 — first conceptual data model and event catalogue.
- No existing approved corporate decision changed.
- No database, application code, live data, credentials or deployment modified.
- Founder approval: APPROVED for digital-system design, development, GitHub and documentation only; production schema/migrations remain gated.
