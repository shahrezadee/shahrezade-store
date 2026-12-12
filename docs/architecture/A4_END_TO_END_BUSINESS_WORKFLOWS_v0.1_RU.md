# SHAHREZADE GROUP — A4 End-to-End Business Workflows

**Version:** 0.1 DRAFT | **Date:** 2026-12-12  
**Repository:** shahrezadee/shahrezade-store  
**Branch:** docs/functional-catalog-a2-v0.1  
**Status:** FOUNDER APPROVED FOR DIGITAL-SYSTEM DESIGN / DEVELOPMENT / DOCUMENTATION ONLY (see A8 Founder Approval Addendum). Not an authorization for live financial, legal or operational activity.

## 1. Purpose and source hierarchy

A4 translates the functional catalogue (A2) and role/permission + calculator specification (A3) into end-to-end workflows, state transitions, responsibility boundaries, control points and events.

Normative order:
1. SHAHREZADE GROUP MASTER ARCHITECTURE v1.0 and Founder-approved corporate principles.
2. Approved Decision Register entries and applicable contracts/law.
3. NEXUS Engineering System for engineering workflow, QA, Security and approval gates.
4. E2.0 Pack dated 10.12.2026 as Draft v2.0 source material. Its numerical parameters, rates, thresholds, investor mechanics, SLA targets, pilot sizes and program rules remain proposals unless separately approved.

E2-07 defines EHM as the trading environment and trust layer; E2-08 defines EHX as digital records, APIs, events, transaction ledger and calculations; E2-09 defines OPS as execution; E2-11 describes financial flow and reconciliation; E2-12 describes participant programs. A4 uses these functional distinctions without treating draft commercial values as approved.

## 2. Cross-workflow invariants

1. Every commercial transaction has an identifiable contracting seller, inventory owner, custodian, fulfiller/carrier, payment recipient and responsible party for customer remedies. Roles may coincide but must never be assumed to coincide.
2. Every order line records its commercial model and responsible parties. A basket may contain multiple lines with different sellers or owners only if the customer-facing and legal model supports it.
3. A quote, calculator result, order, payment, obligation, accrual, settlement and payout are different records and states.
4. GMV is not automatically Shahrezade revenue. Pass-through funds are not automatically revenue. Accrual is not payout.
5. No participant remuneration without a real, attributable, eligible, paid and fulfilled sale or service under an approved rule. No recruitment, downline or team-volume remuneration.
6. No manual adjustment without actor, reason, evidence, permission and audit record.
7. Client channels are not authoritative. Backend validation and the transaction record are authoritative.
8. All financial operations are idempotent and reconcilable. Duplicate webhooks, retries or user taps must not create duplicate payments, accruals or payouts.
9. A refund or reversal references the original order line and original allocation/accrual; it does not erase history.
10. Customer rights and applicable law override internal platform rules.

## 3. Workflow W01 — Participant onboarding and activation

### Actors
Applicant (person or organization), onboarding service, verification reviewer, legal/compliance reviewer where required, operations owner, authorized approver.

### Main path
1. Applicant starts onboarding from an approved channel.
2. EHX creates a Party and an onboarding application with a unique ID.
3. Applicant selects the requested role and organization/market context.
4. Applicant provides only the information and documents necessary for that role.
5. System validates required fields and consent/legal-basis records.
6. Verification reviewer checks identity, authority to represent an organization, contact details and required documents.
7. Legal/compliance review is triggered for categories or business models requiring it.
8. Contract and current rule versions are presented. Applicant accepts/signs through an approved mechanism.
9. Training/competency check is recorded if the role requires it.
10. A reviewer approves, rejects or requests more information.
11. On approval, the role is activated with scoped permissions and effective date.
12. The applicant receives a status notice and access to the relevant workspace.

### States
draft → submitted → under_review → information_requested → under_review → approved → active  
Alternative outcomes: rejected, suspended, expired, exited.

### Controls
- Approval is role- and scope-specific; approval as a seller does not grant dealer, supplier, courier or staff permissions.
- Bank/payment details are verified separately and protected as sensitive data.
- Acceptance records preserve document/rule version, timestamp, actor and evidence.
- Suspension immediately blocks new actions according to policy while preserving historical records.
- Rejection and suspension require a reason and appeal/escalation path where applicable.

### Events
ParticipantApplicationCreated, ParticipantApplicationSubmitted, IdentityCheckCompleted, AuthorityCheckCompleted, ConsentRecorded, AgreementAccepted, TrainingCompleted, ParticipantApproved, ParticipantActivated, ParticipantSuspended, ParticipantExited.

### Exceptions
Incomplete documents → information_requested. Verification mismatch → manual review. Duplicate identity → duplicate-case resolution, not silent account merge. Sanctions/legal concern → compliance hold. Failed contract acceptance → no activation.

## 4. Workflow W02 — Product, offer and inventory readiness

### Actors
Supplier/manufacturer, catalog manager, quality reviewer, inventory owner, warehouse operator, authorized publisher.

### Main path
1. Supplier or internal buyer submits product/offer data and supporting documents.
2. EHX creates Product, Variant and SKU records; source and ownership are explicit.
3. Offer identifies seller, inventory owner, commercial model, price/currency, stock source, condition, delivery and customer remedy terms.
4. Required product origin, conformity, labeling, media rights and category documents are checked.
5. Quality reviewer records inspection or documentary approval.
6. Inventory owner confirms quantity and stock status; warehouse/custodian confirms physical custody where applicable.
7. Catalog manager checks completeness and customer-facing disclosures.
8. Authorized publisher publishes the offer.
9. Availability is recalculated from eligible stock/reservations and synchronized to all channels.

### States
Product: draft → submitted → quality_review → approved → published  
Alternatives: information_requested, rejected, suspended, recalled, archived.

Offer: draft → reviewed → approved → active → paused/expired/withdrawn.

Inventory: expected → received → quarantine/inspection → available; subsequent states include reserved, picked, packed, dispatched, in_transit, damaged, returned and written_off.

### Controls
- A published offer cannot imply that Shahrezade owns goods when it does not.
- Supplier-owned, Shahrezade-owned, dealer-owned and custody-only stock remain separately identifiable.
- A SKU cannot be sold from unverified or quarantined stock.
- Price changes are versioned and effective-dated.
- Consignment/agency is blocked until the specific legal model and contract are approved.
- Customer-facing content must not contain unsupported claims.

### Events
ProductSubmitted, ProductApproved, OfferActivated, InventoryExpected, InventoryReceived, QCCompleted, InventoryReleased, StockReserved, StockAdjusted, OfferPaused, ProductRecalled.

### Exceptions
Quality failure → quarantine and corrective action. Stock discrepancy → discrepancy case and count. Missing ownership proof → offer blocked. Expired documents → offer paused pending review.

## 5. Workflow W03 — Customer order from cart to completion

### Actors
Customer, storefront/channel, order service, contracting seller, inventory owner, payment provider/bank, warehouse/fulfiller, courier, support.

### Main path
1. Customer selects a published offer and variant.
2. Cart service validates current price, eligibility, customer-visible terms and available stock.
3. Checkout displays contracting seller, relevant inventory/fulfilment information, delivery and payment terms, cancellation/return information.
4. Customer confirms order. EHX creates Order and OrderLine records with role attribution and commercial model.
5. Inventory is reserved atomically with order submission or according to the approved reservation rule.
6. Payment intent is created through an approved provider or an explicitly approved alternative.
7. Provider result is validated server-side; duplicate callbacks are idempotent.
8. Order transitions to paid/confirmed only when the required payment condition is met.
9. OPS creates fulfilment tasks and assigns warehouse/custodian.
10. Warehouse picks and checks each line, records pack evidence and hands it to the delivery operator.
11. Courier or delivery partner receives only necessary delivery data and task instructions.
12. Delivery is confirmed using the approved proof method.
13. A post-delivery inspection/complaint window is applied only if contractually and legally approved.
14. Eligible line becomes completed; related accrual and settlement processes may begin under approved rules.
15. Customer receives confirmation and may submit a verified-purchase review or support case.

### States
Order: draft → submitted → awaiting_payment → paid → confirmed → processing → partially_fulfilled/fulfilled → dispatched → delivered → completed.

Exception states: payment_failed, payment_expired, cancellation_requested, cancelled, delivery_failed, return_requested, disputed, refunded, partially_refunded.

Line-level state is authoritative for mixed baskets and partial fulfilment.

### Controls
- Order creation is not proof of payment or fulfilment.
- Client-supplied price, seller, stock, discount, role or payment status is never trusted.
- Reservation expiry and stock restoration must be deterministic.
- Every line preserves seller, owner, custodian, fulfiller, model, price and RateCard reference where relevant.
- Customer sees the responsible seller and applicable remedy path before confirmation.
- No remuneration is triggered merely by an order being placed.

### Events
CartValidated, OrderCreated, InventoryReserved, PaymentIntentCreated, PaymentCaptured, PaymentFailed, OrderConfirmed, PickStarted, ItemPicked, OrderPacked, HandoverRecorded, DeliveryAssigned, DeliveryConfirmed, OrderCompleted.

### Exceptions
Out of stock → reject or offer an explicit substitute; never silently substitute. Payment timeout → query provider before retry. Partial fulfilment → split line/task and settle only eligible fulfilled lines. Delivery failure → record reason, contact attempt, return-to-stock/custody decision and retry only under approved policy.

## 6. Workflow W04 — Payment allocation, commission accrual, settlement and payout

### Actors
Customer, PSP/bank, payment service, transaction ledger, finance operations, seller/participant, settlement reviewer, authorized payout approver.

### Main path
1. Payment provider sends a signed callback or finance operator imports a verified bank statement.
2. EHX validates signature/source, amount, currency, reference, status and idempotency key.
3. Payment record is linked to the order and allocated to order lines; unmatched funds enter an exception queue.
4. Transaction ledger records gross receipt, fees, refunds/chargebacks and obligations separately.
5. Once the approved eligibility event occurs (for example, paid + delivered + applicable review window), the accrual engine selects the approved, effective RateCard version for the transaction's scope and date.
6. Engine validates the commercial model, seller attribution, ownership, eligibility, returns and anti-MLM constraints.
7. It calculates separate lines for seller remuneration, platform fee, service fees, supplier/dealer obligations, reserves and other approved allocations.
8. Finance reviewer checks exceptions and reconciliation differences.
9. Settlement groups due obligations for a participant/payee and period.
10. Authorized approver approves settlement under the approved Delegation of Authority.
11. Payout is sent through an approved bank/PSP channel.
12. Provider confirmation or bank statement marks payout executed; otherwise it remains pending/failed.
13. Daily reconciliation compares internal ledger, provider/bank statements and outstanding obligations.

### States
Payment: created → pending → captured/failed/expired → partially_refunded/refunded/charged_back.

Accrual: not_eligible → eligible → calculated → pending_review → approved → payable → adjusted/reversed.

Settlement: draft → calculated → under_review → approved → submitted → partially_paid/paid/failed/cancelled.

Payout: queued → submitted → confirmed/failed/reversed.

### Controls
- Use only ACTIVE, effective-dated, approved RateCard versions. Simulation and draft values cannot enter this path.
- Store formula version, RateCard version, calculation inputs, output lines and rounding details.
- Separate platform commission from seller remuneration.
- Accrual, settlement and payout are distinct; never show an accrual as cash received.
- Payout bank details require verification and a controlled change process.
- Maker-checker applies to settlement approval and payout execution.
- No cash movement is initiated by the calculator preview.
- Daily reconciliation exceptions remain open until evidenced resolution.
- Do not use Founder personal accounts for ecosystem turnover.
- Funds belonging to customers or third parties must not be mislabeled as Group revenue.

### Events
PaymentCaptured, PaymentAllocated, ObligationCreated, AccrualEligibilityReached, CommissionAccrued, AccrualAdjusted, SettlementCreated, SettlementApproved, PayoutSubmitted, PayoutConfirmed, PayoutFailed, ReconciliationCompleted.

### Exceptions
Unmatched payment → suspense/unallocated queue. Duplicate callback → idempotent no-op. RateCard missing/expired → hold accrual and escalate; never guess. Negative distributable pool → exception/hold under configured policy; never silently create negative participant earnings. Payout failure → retain payable balance and retry only after provider status is checked. Bank mismatch → reconciliation case, no manual overwrite.

## 7. Workflow W05 — Return, refund, cancellation and dispute

### Actors
Customer, support agent, responsible seller, inventory owner, warehouse, payment provider, finance reviewer, dispute reviewer.

### Main path
1. Customer submits a return/refund/complaint request against an order line.
2. EHX creates a case and links it to the original order, line, payment and responsible parties.
3. Support acknowledges the request and collects only necessary evidence.
4. System checks published policy and applicable legal requirements; category-specific restrictions cannot be invented by staff.
5. Authorized reviewer decides: accept, request evidence, reject with reason, or escalate.
6. If physical return is required, OPS creates a return task and records chain of custody.
7. Warehouse inspects returned item and records condition, quantity, SKU and evidence.
8. Responsible party and finance calculate refund/reversal obligations referencing the original allocation.
9. Refund is submitted through the original/approved payment channel where possible.
10. Ledger records refund, reversal/adjustment of relevant accruals and updated obligations; historical entries remain immutable.
11. Customer receives outcome and refund status.
12. Case closes after financial and inventory records reconcile.

### States
Case: opened → acknowledged → evidence_requested → under_review → accepted/rejected/escalated → return_in_transit → inspection → refund_pending → refunded/partially_refunded → closed.

Alternative: cancelled_by_customer, withdrawn, disputed, legal_hold.

### Controls
- Consumer rights and local law prevail over internal policies.
- No blanket hygiene-product return ban without legal basis and approved policy.
- Refund amount and responsibility derive from the actual order line and legal/commercial model.
- A return does not automatically mean the item is resalable.
- Accrual reversal must be linked to original accrual; already-paid amounts create a documented receivable/adjustment, not silent deletion.
- Staff cannot approve their own exception refund or manually change payment provider status.
- Customer communications are logged.

### Events
ReturnRequested, ComplaintOpened, EvidenceRequested, ReturnAuthorized, ReturnReceived, ReturnInspected, RefundApproved, RefundSubmitted, RefundConfirmed, AccrualReversed, DisputeEscalated, CaseClosed.

### Exceptions
No evidence → request evidence or reasoned decision. Lost return → carrier/chain-of-custody investigation. Refund provider failure → pending/exception, not marked refunded. Disputed legal interpretation → legal review hold.

## 8. Workflow W06 — Supplier procurement, receiving and replenishment

### Actors
Buyer/procurement, supplier, finance, quality reviewer, warehouse, inventory owner, authorized approver.

### Main path
1. Demand/stock signal or approved business need creates a purchase request.
2. Procurement collects supplier quotations and checks supplier identity, ownership, origin, quality, lead time, MOQ, landed cost and compliance documents.
3. System compares offers using an explicit cost model; estimates are not purchase commitments.
4. Buyer submits a recommendation and budget impact.
5. Authorized approver approves purchase order within delegated authority.
6. Supplier accepts PO and confirms quantity, price, terms, schedule and documents.
7. Shipment/production status is tracked.
8. Warehouse receives goods against PO and records quantity, batch, condition and discrepancies.
9. Quality review inspects/accepts/quarantines goods.
10. Inventory is released only after ownership and custody are recorded and QC passes.
11. Supplier invoice is matched to PO and goods receipt (three-way match where applicable).
12. Finance approves payment obligation under contract and payment terms.
13. Reconciliation closes PO or records claims/shortages.

### States
Purchase request: draft → submitted → approved/rejected.
PO: draft → approved → sent → acknowledged → in_production/in_transit → partially_received/received → invoiced → settled/closed.
Receipt: expected → received → inspection → accepted/quarantined/rejected.

### Controls
- Supplier onboarding and sanctions/customs checks precede contracting where required.
- Consignment, agency and title-retention models remain GATED pending legal qualification.
- Inventory owner and custody are recorded independently.
- No payment solely because an invoice was uploaded; match contractual milestone and evidence.
- Purchase approval thresholds and DoA are not inferred from E2.0 proposals.
- Supplier bank-detail changes require independent verification and dual control.

### Events
PurchaseRequestCreated, QuoteReceived, SupplierApproved, PurchaseOrderApproved, PurchaseOrderSent, ShipmentDispatched, GoodsReceived, QCCompleted, InventoryReleased, SupplierInvoiceMatched, SupplierPaymentApproved, SupplierPaymentConfirmed.

### Exceptions
Price/quantity mismatch → discrepancy claim. Quality failure → quarantine and supplier claim. Late delivery → escalation and revised forecast. Supplier compliance failure → hold/terminate according to contract and law.

## 9. Workflow W07 — RateCard and financial parameter governance

### Actors
Finance analyst, business owner, legal/tax reviewer, Security/QA reviewer, delegated approver, Founder for reserved decisions.

### Main path
1. Authorized analyst creates a new RateCard draft or scenario proposal with scope (market, category, model, role, currency), formula version and rationale.
2. System labels it DRAFT and prevents use in live transactions.
3. Finance models unit economics, stress cases, rounding, returns and negative-pool scenarios.
4. Legal/tax reviewer assesses contractual, consumer, tax, licensing and regulatory implications.
5. Business owner checks operational feasibility and participant impact.
6. QA validates calculation vectors, boundary conditions and anti-MLM constraints.
7. Security checks permission boundaries and auditability.
8. Proposal is submitted for approval under the approved authority matrix. Founder-only/reserved matters are routed to Founder.
9. Decision and evidence are recorded in Decision Register.
10. If approved, a version is scheduled with effective date/time, scope, sunset/review date and communication requirements.
11. On effective date, new eligible transactions use the new version. Existing transactions retain their original version unless a lawful, approved correction requires adjustment.
12. Previous version becomes RETIRED for new transactions but remains readable for audit.

### States
draft → submitted → finance_review → legal_review → qa_review → approval_pending → approved_scheduled → active → retired.

Alternative: changes_requested, rejected, withdrawn, suspended.

### Controls
- A value in E2.0, a spreadsheet, a demo or a calculator does not become an ACTIVE rate.
- No retroactive rate change by default.
- Each RateCard is immutable after activation; corrections create a new version.
- No one may author, approve and publish their own rate change.
- No activation without decision ID, scope, effective date, approver and QA evidence.
- Public display must match the active, applicable, approved terms and cannot promise income.
- Rates cannot depend on recruitment, team size or other participants' sales.

### Events
RateCardDraftCreated, RateCardSubmitted, RateCardReviewCompleted, RateCardApproved, RateCardScheduled, RateCardActivated, RateCardRetired, RateCardSuspended.

## 10. Shared event and audit envelope

Every domain event should include:
- event_id (globally unique);
- event_type and schema_version;
- occurred_at and recorded_at (UTC);
- actor_id, actor_role and organization/market scope;
- aggregate_type and aggregate_id;
- correlation_id and causation_id;
- idempotency_key where applicable;
- source_channel/service;
- decision_id / contract_id / RateCardVersion references when relevant;
- payload with only necessary data;
- security classification and audit metadata.

Event delivery must support retry, deduplication, ordering strategy per aggregate, dead-letter handling and replay controls. Sensitive payloads should be minimized; secrets and full payment credentials must never be included.

## 11. Cross-process state and ledger rules

- Order and OrderLine have separate states; partial fulfillment/refund must be supported.
- Payment status comes from verified provider/bank evidence, not the browser.
- Inventory reservation and order confirmation must be transactionally consistent.
- Accrual calculation references the exact eligible order lines and active RateCard version.
- Settlement groups approved obligations; it does not rewrite them.
- Payout status requires provider/bank evidence.
- Refund/reversal creates linked compensating records; no destructive deletion of financial history.
- Manual ledger correction requires reason, evidence, permission and reviewer.
- Reconciliation exceptions have owner, age, amount, root cause and resolution evidence.

## 12. Calculator integration points

A3's Financial Calculator & Scenario Lab integrates with W04 and W07 only through controlled boundaries:
- Public/participant scenario calculations use SIMULATION mode and cannot create financial records.
- Finance scenario may be saved as private draft; it remains non-operative.
- Live accrual service accepts only ACTIVE RateCardVersion and server-side verified transaction inputs.
- CalculationRun stores formula version, parameter version, inputs, outputs, warnings, rounding and actor.
- Calculator preview cannot call payment, payout, refund or order mutation endpoints.
- Any user-visible estimate must be labeled estimate/scenario and identify excluded taxes/fees/assumptions.

## 13. KPI and operational evidence

Proposed operational measures (targets require approval):
- order confirmation and fulfilment times;
- stock accuracy and inventory discrepancy rate;
- payment success and unmatched payment rate;
- delivery completion and failed delivery rate;
- returns, refunds and dispute rates;
- seller accrual accuracy and payout timeliness;
- settlement/bank reconciliation variance and age;
- supplier on-time/in-full and quality rejection;
- support response/resolution time;
- number of remuneration records without eligible sale/service (target zero);
- number of recruitment/downline-related remuneration records (target zero).

No target or SLA from E2.0 is active merely because it appears in this draft.

## 14. NEXUS QA gate — A4

| Check | Status | Evidence / next action |
|---|---|---|
| Seven end-to-end workflows specified | PASS | W01–W07 |
| Actors and responsibility boundaries stated | PASS | Per workflow |
| Main and exception paths included | PASS | Per workflow |
| Financial state separation preserved | PASS | Payment/accrual/settlement/payout |
| Refund and reversal traceability | PASS | W05 and ledger rules |
| Anti-MLM guardrails preserved | PASS | Cross-workflow invariants, W04/W07 |
| E2.0 draft parameters gated | PASS | Source hierarchy and W07 |
| BPMN/UML diagram rendering | NOT RUN | Text workflow specification only |
| Existing code traceability audit | NOT RUN | Separate read-only audit |
| API/data model conformance | NOT RUN | A5/A6 |
| Threat model and privacy review | NOT RUN | A7 |
| Automated tests | NOT RUN | No application code changed |
| Founder approval | APPROVED — DEVELOPMENT SCOPE ONLY | A8 Founder Approval Addendum; operational activation remains gated |

**Gate:** CONDITIONAL / REVIEW. A4 is a workflow specification, not an implementation, approved operating procedure, legal opinion, active RateCard or production authorization.

## 15. Next stages

- **A5:** conceptual data model, entity relationships, data ownership, ledger schema and event catalogue.
- **A6:** system boundaries, API contracts, integration design and architecture decisions.
- **A7:** threat model, privacy assessment, calculation test vectors and measurable QA acceptance.
- **A8:** Founder Review and Decision Register update before any gated live implementation.

## 16. Change record

- Version 0.1 — first end-to-end workflow specification.
- Existing approved corporate decisions not changed.
- No application source code, live data, production service, credentials or deployment modified.
- Founder approval: APPROVED for digital-system design, development, GitHub and documentation only; live financial/legal/operational activity remains gated.
