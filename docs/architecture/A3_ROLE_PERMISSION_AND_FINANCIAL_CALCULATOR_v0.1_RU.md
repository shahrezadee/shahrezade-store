# SHAHREZADE GROUP — A3 Role & Permission Matrix + Financial Calculator Specification

**Version:** 0.1 DRAFT | **Date:** 2026-12-12  
**Repository:** shahrezadee/shahrezade-store  
**Branch:** docs/functional-catalog-a2-v0.1  
**Status:** Engineering draft; Founder Review pending. No commercial rate or financial scheme is approved by this document.

## 1. Purpose and governing rules

A3 defines access boundaries and a calculation capability for Website/PWA, Android app when separately delivered, Telegram Mini App, participant portals and Admin Control Center.

Master Architecture v1.0 and approved corporate principles remain normative. E2.0 (10.12.2026) is Draft v2.0. Its rates, percentages, thresholds, investor mechanics, tax assumptions and example payouts are calculation inputs for scenario testing only—not live tariffs, promises, contractual terms or approved rules.

The system must distinguish:
- simulation from an approved RateCard;
- an approved RateCard from a transaction-specific accrual;
- accrual from settlement and payout;
- GMV from Shahrezade revenue and pass-through funds;
- seller, inventory owner, custodian, fulfiller, payment recipient and legal contracting party.

No recruitment rewards, downline commissions, joining fees, mandatory starter purchases or earnings from another participant's sales are permitted.

## 2. Role model

A person or organization may hold multiple roles. Permissions attach to a role in a specific organization/market and must not be inferred from a display label.

| Role | Own workspace | Customer/order data | Catalog/stock | Finance | Governance |
|---|---|---|---|---|---|
| Founder | Full strategic view | Aggregate and authorized detail | Oversight | Full restricted view; reserved approvals | Reserved Matters and final approvals |
| Group executive | Assigned scope | Operational scope | Oversight | Reports; delegated approvals only | Propose/execute delegated decisions |
| Finance controller | Finance workspace | Minimum required references | Read-only cost/stock inputs | Reconciliation, accrual review, settlement preparation | No Founder-only approvals |
| Operations manager | Assigned operations | Orders needed to fulfil | Receiving, movements, fulfilment | Operational costs; no payout release by default | No policy/rate approval |
| Customer | Own profile | Own orders only | Public catalog/availability | Own payments/refunds | Own consent and support requests |
| Independent seller | Own profile and own sales | Own attributed orders, masked buyer details where possible | Approved assortment; no ownership implied | Own verified accruals and payout status | Accept rules; no access to other sellers |
| Dealer / B2B buyer | Own organization | Own quotes/orders | Contracted catalog and own stock where applicable | Own invoices, balances and settlements | Organization-authorized actions |
| Supplier / manufacturer | Own supplier workspace | Own purchase orders and relevant demand | Own offers, production and consigned stock only if legally approved | Own invoices and reconciliation | Own documents/contracts |
| Warehouse / hub operator | Assigned site | Orders assigned to site | Custody stock and movements, not ownership transfer | Assigned service records | No price/rate edits |
| Courier | Assigned delivery tasks | Minimum delivery data | Handover proof only | Own completed-task remuneration view | No customer-wide access |
| Customer support | Assigned cases | Minimum case/order data | Read-only product details | Refund status, no payout approval | Escalate; cannot change policy |
| Marketing/content | Campaign workspace | Aggregated or consented audience | Published product assets | Campaign budget visibility only | No finance or identity privilege |
| Auditor / legal reviewer | Read-only assigned evidence | Purpose-limited | Read-only | Read-only ledger and evidence | Review/comment; no mutation |
| System service account | Explicit API scopes only | Minimum fields | Explicit service scope | No human approvals | No interactive access |

## 3. Permission principles and separation of duties

1. Deny by default; grant the minimum permission for a role, organization, market and resource.
2. Enforce tenant and row-level boundaries server-side. Hiding a UI control is not authorization.
3. Users cannot approve their own privileged request, payout, refund exception, supplier bank-detail change or RateCard publication.
4. Separate maker and checker for critical financial actions. A second authorized person reviews; Founder-only matters remain Founder-only.
5. Staff/admin status does not imply ownership, Founder authority or unrestricted financial access.
6. Seller can see only own verified sales and own accruals; no other seller's customers, orders, turnover or remuneration.
7. Supplier, dealer and courier access is limited to records necessary for their contract/task.
8. Support can initiate a refund request but cannot independently release funds unless separately delegated and approved.
9. RateCard changes require draft → review → approval → scheduled publication, with version, scope, effective date, author, approver and audit evidence.
10. Export, bulk download, impersonation, role grant, bank-detail change, payout release and deletion require elevated permission and audit.

## 4. Permission action vocabulary

- **View:** read allowed fields and records.
- **Create:** submit a new request or record.
- **Edit:** modify a draft or assigned operational record.
- **Submit:** send for review; does not approve.
- **Approve:** authorize within explicit delegated limits.
- **Execute:** perform an approved action.
- **Reconcile:** compare external and internal records; does not itself release money.
- **Publish:** make an approved configuration effective.
- **Export:** retrieve a controlled data extract.
- **Administer:** manage roles/settings within a bounded scope.

All actions must record actor, role, organization, resource, timestamp, before/after values where applicable, reason, correlation ID and approval reference.

## 5. Financial Calculator & Scenario Lab

### 5.1 Product requirement

Provide an interactive calculation module on Website/PWA and Android app, with the same calculation engine and permission model as the Admin Control Center. The interface recalculates immediately when inputs change and explains the result in currency and percentage terms.

The calculator is a decision-support tool. A simulation never changes a live tariff, order, commission accrual, invoice, balance, payout, tax configuration or contractual obligation.

### 5.2 Calculator workspaces

**A. Quick Commission Calculator**
- Inputs: transaction base, commission percentage, currency, optional fixed fee, optional tax/withholding assumption.
- Outputs: commission amount, remaining amount, effective percentage and calculation breakdown.
- Explicitly label the base: retail price, net-of-tax price, margin pool, distributable pool, or service fee. Never assume the base.

**B. Seller Earnings Simulator**
- Inputs: number/value of own verified sales, product/category, scenario RateCard, returns/cancellations assumption and period.
- Outputs: estimated gross remuneration, adjustments, estimated net payable and effective rate.
- Only personal verified sales count. No team/downline volume or recruitment variables.

**C. Unit Economics / Margin Cascade**
- Inputs: retail price, procurement cost or gross margin, inbound/logistics cost, payment cost, returns/loss reserve, tax treatment toggle/rate, founder share assumption and distribution shares.
- Outputs: COGS, gross margin pool, direct costs, distributable pool, allocation by layer, Group residual, margin as amount and percentage, and reconciliation difference.
- Validation: allocations must total 100% of the defined pool; negative or insufficient pool is a warning/blocked scenario, not silently redistributed.

**D. Price & Margin Calculator**
- Inputs: cost, target markup or target gross margin, direct costs, tax assumption and desired contribution.
- Outputs: recommended scenario price, gross margin amount/percentage, contribution after specified costs and sensitivity table.
- Markup and gross margin must be labelled separately.

**E. Order Settlement Preview**
- Inputs: order lines, discounts, delivery charge, payment fee, seller/inventory-owner identity, refunds/adjustments and approved commercial model.
- Outputs: customer total, seller payable, platform fee, pass-through amounts, refund exposure and reconciliation.
- Preview only. Actual ledger entries are generated only by the authorized transaction workflow.

**F. Break-even & Operating Plan**
- Inputs: fixed monthly costs, unit contribution, average order value, units/order and operating days.
- Outputs: break-even units, orders and GMV, plus a sensitivity range.
- Do not describe GMV as revenue or contribution as net profit.

**G. Batch / Capital Scenario Simulator — GATED**
- Inputs: proposed batch size, funded amount, cycle length, sell-through %, unit economics, reserve and scenario return cap.
- Outputs: cash deployed, sell-through, scenario envelope, return sensitivity and unsold stock exposure.
- Disabled for external offers, investor onboarding, promises, contracts or actual funding until legal, tax, governance and Founder gates are cleared. Never display guaranteed returns.

### 5.3 Parameter modes and status labels

Every parameter set has one of these statuses:
- **SIMULATION:** user-entered values; ephemeral unless user explicitly saves a private scenario.
- **DRAFT:** prepared by an authorized staff member; no effect on transactions.
- **UNDER_REVIEW:** submitted for approval.
- **APPROVED_SCHEDULED:** approved, with future effective date.
- **ACTIVE:** effective approved version used for eligible new transactions.
- **RETIRED:** retained for historical audit; cannot be selected for new transactions.

A scenario based on E2.0 must display: “Draft scenario — not an approved Shahrezade tariff or promise.” Example rates from the spreadsheet must never prepopulate an ACTIVE tariff.

### 5.4 Calculation integrity

- Use decimal-safe monetary arithmetic; do not use binary floating-point for ledger amounts.
- Store currency and precision with every amount; round only at documented calculation boundaries.
- Persist formula/version identifier, inputs, outputs, timestamp and source parameter version for reproducibility.
- Display formula and a line-by-line breakdown; support recalculation and comparison of named scenarios.
- Validate ranges, missing inputs, denominator zero, negative values, inconsistent percentages and allocation totals.
- Show warnings for assumptions, tax/legal uncertainty, negative contribution and sensitivity to returns/discounts.
- The backend is authoritative. Client-side instant calculation is a preview; server recalculates before any transaction.
- A changed rate never rewrites historical accruals. Corrections use explicit adjustment/reversal records with audit evidence.

### 5.5 Privacy and access

- Public/customer calculator: only generic price, discount or shipping estimates; no internal margin, supplier cost, seller economics or Group residual.
- Seller workspace: only that seller's own verified-sale estimates and actual accruals.
- Dealer/supplier workspace: only contractually relevant quote, price and settlement calculations.
- Finance/admin: restricted internal scenarios according to role.
- Founder: full scenario and governance view.
- No scenario or calculation input may expose another participant's personal or commercial data.

### 5.6 User experience

- Responsive interface for phone, tablet and desktop; accessible numeric inputs and currency selection.
- Recalculate on input change; show loading/error state only when server calculation is needed.
- Clear “Simulation” watermark and “Save private scenario” action.
- Export/share as a clearly marked scenario report; never as a tariff/offer/contract unless separately approved.
- Show “What changed?” comparison between two scenarios.
- The APK and web app must call the same versioned backend calculation contract to prevent divergent results.

## 6. Formula catalogue — calculation definitions, not approved values

1. Commission = explicitly defined base × entered commission rate +/− explicitly specified fixed adjustments.
2. Gross margin amount = selling price excluding applicable tax − cost of goods sold.
3. Gross margin % = gross margin amount ÷ selling price excluding applicable tax.
4. Markup % = (selling price − cost) ÷ cost. Display separately from gross margin %.
5. Distributable pool = margin pool − eligible direct costs − any separately approved priority allocation.
6. Layer allocation = distributable pool × scenario allocation share.
7. Break-even units = fixed operating costs ÷ contribution per unit, only where contribution per unit > 0.
8. Estimated batch proceeds = actual scenario sales and approved scenario allocation; never a guaranteed yield.

The E2.0 spreadsheet's example parameters (e.g. price 130 TJS, margin scenarios 50/65/80%, inbound costs 12%, payment fees 2%, returns reserve 6%, founder share 5–10%, investor cap 4% per 45-day cycle, fixed monthly costs 30,000 TJS and allocation shares) are source examples only. They must be editable in SIMULATION mode, visibly marked unapproved, and must not be inserted into ACTIVE configuration by default.

## 7. Data and API concepts for A5/A6

- CalculatorScenario, ScenarioInput, ScenarioResult, FormulaDefinition, FormulaVersion.
- RateCard, RateCardVersion, RateCardScope, RateCardApproval, EffectivePeriod.
- CalculationRun, CalculationLine, CalculationWarning, CalculationExport.
- CommissionAccrual, Settlement, Payout and Adjustment remain distinct transaction records.

Suggested API boundary:
- POST /v1/calculations/preview — validate and calculate an ephemeral scenario.
- POST /v1/calculation-scenarios — save a private scenario for an authorized user.
- GET /v1/calculation-scenarios/{id} — retrieve only if owner/role permits.
- RateCard management endpoints are restricted and must not be exposed to public clients.
- Live transaction services independently recalculate and validate approved RateCard versions.

API names are proposals for A6, not existing endpoints.

## 8. QA acceptance criteria

- Same input + same formula version + same parameter version yields the same result.
- Allocation totals are checked; reconciliation difference is displayed and must be zero within the documented precision.
- Tests cover 0%, 100%, decimal rates, large values, negative/zero denominators, refunds, rounding, tax included/excluded and multi-currency rejection/conversion boundaries.
- No calculator simulation creates an order, accrual, payable, payout, tax filing or investor commitment.
- Unauthorized users cannot read internal costs, scenarios, other sellers' data or RateCards.
- Changing a draft parameter does not affect active or historical records.
- Backend and frontend results match within the documented currency precision.
- QA, Security and Founder gates remain mandatory before any live financial activation.

## 9. NEXUS gate and status

| Check | Status | Evidence / next action |
|---|---|---|
| Role catalogue and least-privilege rules | DRAFT | Founder and legal review |
| Segregation of duties | DRAFT | Define actual staff roles and DoA after approval |
| Financial calculator scope | DRAFT | Scenario-only design; no tariff values approved |
| E2.0 assumptions segregated from live rates | PASS | Explicit simulation-only treatment |
| API/source implementation audit | NOT RUN | Read-only repository audit required |
| Threat model and privacy review | NOT RUN | A7 |
| Calculation test suite | NOT RUN | A7/A6 implementation stage |
| Founder approval | PENDING | No policy or tariff activation |

**Gate:** REVIEW. This document is a draft specification. It authorizes no code deployment, payment action, live tariff, investor offer, financial commitment or policy change.

## 10. Next engineering steps

- A4: workflows for order-to-settlement, refund/reversal, seller accrual and RateCard approval.
- A5: data model and event catalogue for roles, permissions, scenarios, formulas and financial records.
- A6: API contracts and shared calculation engine for web/mobile.
- A7: threat model, privacy controls, calculation test vectors and QA plan.
- Founder Review: confirm which roles exist in the pilot and whether the proposed calculator scope is accepted.
