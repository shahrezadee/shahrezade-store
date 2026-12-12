# SHAHREZADE GROUP — A7 Security, Privacy & Quality Assurance Plan

**Version:** 0.1 DRAFT | **Date:** 2026-12-12  
**Repository:** shahrezadee/shahrezade-store  
**Branch:** docs/functional-catalog-a2-v0.1  
**Status:** FOUNDER APPROVED AS SECURITY / PRIVACY / QA DEVELOPMENT BASELINE (see A8 Founder Approval Addendum). This does not represent completed remediation, security certification or production approval.

## 1. Purpose and evidence limits

A7 defines the threat model, privacy/security controls, QA strategy, calculation test vectors and release gates for the proposed Shahrezade digital ecosystem.

Evidence examined:
- NEXUS Security Baseline and Quality Assurance Gate.
- A2–A6 architecture drafts on the target GitHub branch.
- Target repository: `shahrezadee/shahrezade-store`, branch `docs/functional-catalog-a2-v0.1`. Read-only inspection found `content-planner/index.html` plus architecture documentation. This is not the full commerce source package.
- Uploaded `Shahrezade_Digital_Ecosystem_Code_Package_v0.1.zip`: source files and its README/IMPLEMENTATION_STATUS were inspected selectively without installing dependencies or executing code.

The uploaded source package is a development scaffold and is not present in the inspected GitHub branch. Static source inspection is not a penetration test, full code audit, build, typecheck, runtime test or proof of production behavior.

## 2. Security objectives and protected assets

### 2.1 Assets
- Customer and participant personal data, identity/authority evidence and contact details.
- Authentication credentials, Telegram bot token, JWT signing secret, access/refresh sessions.
- Orders, addresses, order lines, prices, discounts and delivery proof.
- Supplier quotations, procurement costs, commercial documents and confidential product/manufacturing data.
- Inventory quantities, ownership, custody, reservations and movements.
- Payments, provider references, refunds, obligations, ledger entries, commission accruals, settlements and payouts.
- RateCards, formula versions, calculator scenarios and internal margin data.
- Founder decisions, reserved matters, approvals, delegation records and corporate documents.
- Application source, dependencies, build pipeline, environment variables, backups and audit logs.

### 2.2 Security objectives
Confidentiality, integrity, availability, traceability, non-repudiation for high-impact approvals, separation of duties, financial reconciliation and continuity.

## 3. Actors and trust boundaries

| Actor / component | Trust level | Required boundary |
|---|---|---|
| Public browser/app | Untrusted | All submitted values revalidated server-side |
| Authenticated customer | Limited | Own profile/orders only |
| Seller/dealer | Limited commercial | Own organization, own sales and assigned terms only |
| Supplier | Limited supplier | Own PO and approved supplier documents only |
| Courier | Highly constrained | Assigned tasks and minimum delivery details only |
| Support/operations staff | Internal but not inherently trusted | Role-, task- and field-scoped access |
| Finance controller | Restricted | Ledger and settlement workflow; no automatic payout authority |
| Administrator | Privileged | Scoped operational administration; not Founder authority |
| Founder | Reserved authority | Explicitly approved reserved matters and strategic controls |
| API/backend | Trusted computing boundary | Validates identity, authorization, state and financial invariants |
| Database/object storage | Critical | Private network/access, encryption, backups, audit |
| PSP/bank/Telegram/logistics provider | External | Authenticated signed callbacks, least data, reconciliation |
| CI/dependencies/build artifacts | Supply-chain boundary | Provenance, pinning, review, secrets isolation |

## 4. Threat model and abuse cases

Severity labels are preliminary engineering triage, not measured exploitability: Critical / High / Medium / Low. Likelihood is not scored until environment, deployment and testing are known.

| ID | Threat / abuse case | Impact | Required controls | Current evidence/status |
|---|---|---|---|---|
| T-01 | Stolen/forged/replayed Telegram initData or token | Account takeover, impersonation | Server-side signature verification, short freshness window, replay defense, secure session, revocation | Signature and age check present in uploaded scaffold; no replay store/session revocation evidenced; NOT TESTED |
| T-02 | Long-lived or stale JWT role claims after role removal | Former staff retains privilege | Short access lifetime, refresh rotation, revocation/session version, permission re-check for high-risk actions | JWT contains roles; revocation not evidenced; NOT TESTED |
| T-03 | Brute force, credential abuse or API flooding | Account takeover, denial of service, cost | Rate limits, abuse detection, lockout/risk controls, bot protection | No global rate-limit module visible in inspected main.ts; NOT TESTED |
| T-04 | Role escalation or unauthorized staff action | Data theft, price/partner manipulation | Deny-by-default RBAC, scoped roles, maker-checker, MFA, role lifecycle | Role guard exists; full role matrix, MFA and revocation incomplete per package status |
| T-05 | IDOR / cross-tenant record access | Customer/supplier/seller data leakage | Resource-level ownership checks and negative tests on every endpoint | Some own-order and assigned-courier filters visible; full endpoint audit NOT RUN |
| T-06 | Customer/participant manipulates price, seller, quantity, currency or status | Incorrect order or remuneration | Server quote, canonical inputs, transaction invariants, signed provider evidence | Order service recalculates price and reserves stock; full adversarial test NOT RUN |
| T-07 | Duplicate payment callback or forged provider result | Duplicate payment/refund/ledger movement | Signed webhook, timestamp/replay checks, provider event uniqueness, idempotency, reconciliation | Provider adapter contract exists; concrete adapter/webhook processing absent per package status |
| T-08 | Calculator simulation writes to live financial records | Unauthorized payable or tariff activation | Separate endpoint/service, read-only preview, no ledger mutation, active RateCard only in accrual | Calculator not implemented in inspected package; A3/A6 specify boundary |
| T-09 | RateCard author self-approves or publishes draft | Incorrect/unauthorized commission | Immutable versions, approval workflow, dual control, effective date, audit | No RateCard governance implementation evidenced; NOT RUN |
| T-10 | Refund manipulation or reversal without original trace | Financial loss and inaccurate balances | Original transaction link, maker-checker, append-only adjustments, provider evidence | Returns and payment-triggered commission reversal not implemented per package status |
| T-11 | Inventory oversell, reservation race or stock tampering | Lost sales and inaccurate ownership | Atomic reservation, concurrency tests, stock movement ledger, reconciliation | Conditional decrement and transaction in scaffold; concurrency suite NOT RUN |
| T-12 | Supplier/courier accesses other organizations' data | Commercial/privacy breach | Organization-scoped queries, assigned-task filters, field minimization | Some scoping visible; full authorization audit NOT RUN |
| T-13 | Admin/export leaks customer or internal margin data | Privacy and commercial harm | Field-level permissions, export approval/logging, data minimization | Full export controls not evidenced; NOT TESTED |
| T-14 | Secrets leak through repo, logs, artifacts or build | Account/provider compromise | Secret scanning, secret manager, rotation procedure, sanitized logs | .env.example uses placeholders; secret scan NOT RUN |
| T-15 | Vulnerable/dependency-confused package or compromised build | Remote compromise | Lockfile, provenance, pinned versions, SBOM, license and vulnerability review | Dependency review/SBOM NOT RUN |
| T-16 | Backup corruption, ransomware or operator error | Service/data loss | Encrypted backups, isolation, restore drills, RPO/RTO and access controls | Backup/restore not evidenced; NOT RUN |
| T-17 | Telegram/client becomes false source of truth | Forged order/stock/payment state | Backend canonical records, signed auth, server validation | Architecture intends backend source of truth; integration tests NOT RUN |
| T-18 | AI/automation approves payment, access or legal decision | Unauthorized high-impact action | Human approval gates, constrained tools, audit, deny privileged actions | A2/A6 prohibit autonomous approval; implementation NOT RUN |
| T-19 | Public endpoint reveals supplier cost or seller margin | Competitive harm | DTO allowlists, field-level authorization, response schema tests | Full response-field audit NOT RUN |
| T-20 | Malicious/unsafe file upload or document link sharing | Malware, data exposure | Type/size scanning, private storage, short-lived links, content disposition, access audit | Document vault not implemented per package status |

## 5. Static inspection findings from uploaded source package

These are code-review observations, not confirmed exploitable vulnerabilities. They require remediation design and tests before production:

1. `AuthService.verifyTelegramInitData` verifies Telegram HMAC and an age window, but default `TELEGRAM_INITDATA_MAX_AGE_SECONDS` is 86400 (24 hours); no one-time replay store is visible in the inspected function. Set a materially shorter approved window and add replay/session controls before production.
2. JWT claims include roles and are verified by AuthGuard. The inspected implementation does not show session revocation or a permission-version check. Role removal may not invalidate already issued tokens until expiry.
3. `main.ts` enables Helmet, CORS allowlist from environment and a global validation pipe. No global rate limiting or abuse-control layer is visible in this file.
4. `admin.controller.ts` uses class-level authentication/roles and method-level role overrides. It contains operational mutations (price changes, partner role provisioning/approval, delivery assignment). The exact business authority and maker-checker requirements need review; role names alone do not establish Founder delegation.
5. `OrderService` calculates prices from server-side active price lists and reserves inventory inside a database transaction. This is a useful baseline, but concurrency, rollback, multi-location and partial-order tests were not run.
6. `OrderLine` in the inspected Prisma model snapshots SKU/product/variant/quantity/price, but the visible model does not yet snapshot the full A5 role set (seller, inventory owner, custodian, fulfiller, commercial model and governing rule versions).
7. The commission model shown in the schema links a partner to an order and ruleVersion and contains no sponsor/downline relationship. The package status states commission settlement and payment-triggered reversal are not implemented.
8. The payment adapter is a provider-neutral interface. The package status confirms no concrete provider or webhook processing. No real payment integration is evidenced.
9. Courier delivery proof is guarded by an environment mode and proof reference, but final proof policy is TBD-10; no real approved method is evidenced.
10. Package README explicitly says no production deployment, no full E2E suite, incomplete staff MFA/session lifecycle, no approved returns rules and no backup/restore proof.

Do not treat these observations as a complete audit. Exact line-level fixes require a separately approved implementation task.

## 6. Privacy and data protection controls

### 6.1 Data classification
- Public: published product content, public price and general service information.
- Internal: operational configuration, non-sensitive work queues and aggregate metrics.
- Confidential: supplier quotations, procurement cost, contracts, participant commercial data and internal margins.
- Restricted: identity evidence, authentication/session secrets, payment references, bank details, sensitive complaints, Founder reserved decisions and privileged audit records.

### 6.2 Required controls
- Define purpose and legal basis before collecting each personal-data category.
- Collect only minimum necessary fields; avoid retaining identity-document images unless legally required.
- Separate public catalog data from customer/supplier/staff private records.
- Enforce tenant, organization, role and resource scope on every request.
- Use private object storage for identity/contract files; short-lived signed access only.
- Encrypt transport and appropriate data at rest; manage keys separately.
- Redact tokens, bank details and sensitive personal data from logs.
- Define retention/deletion/anonymization schedules after local legal review; preserve legally required accounting/audit evidence.
- Record consent and agreement versions with timestamp and withdrawal status.
- Maintain data-subject request and incident response procedures.
- Data residency/cloud region remains open until legal and operational review.

## 7. Security control baseline and release blockers

Before any production use, all applicable controls must be evidenced:
- Staff MFA and privileged account lifecycle, including recovery and revocation.
- Short-lived sessions, refresh-token rotation/revocation or equivalent session invalidation.
- Rate limiting, abuse detection and secure authentication error handling.
- Telegram initData freshness/replay controls.
- Resource-level authorization tests for each customer/seller/dealer/supplier/courier/staff role.
- Payment provider signature, replay protection, idempotency and daily reconciliation.
- Secret scanning and approved secret management.
- Dependency pinning, provenance, vulnerability and license review, SBOM.
- Private storage, file validation and access audit.
- Append-only financial ledger and compensating adjustments.
- Maker-checker for role grants, bank detail changes, refunds, RateCard activation, settlements and payouts.
- Encryption, backup isolation and tested restore.
- Monitoring/alerting, incident runbook and safe error handling.
- Legal approval of privacy notices, contracts, returns, payment and country-specific requirements.

## 8. QA strategy and test matrix

### 8.1 Test levels
- Unit: formulae, state transitions, authorization policies, validators.
- Integration: database transactions, idempotency, payment adapter, event outbox and storage access.
- Contract: API schemas, provider webhooks, Telegram auth and event schema versions.
- End-to-end: customer order, participant own-sale, procurement, fulfilment, return, settlement.
- Security: role/tenant isolation, replay, brute force, IDOR, injection, secret leakage, dependency vulnerabilities.
- Resilience: provider timeout, duplicate callbacks, database restart, event retry, backup restore and reconciliation.
- Accessibility/compatibility: mobile screen sizes, keyboard, localization, slow/offline network.

### 8.2 Mandatory test scenarios
- Customer A cannot read Customer B's order, address or support case.
- Seller A cannot read Seller B's orders, customers, accruals or scenarios.
- Supplier A cannot read Supplier B's POs or confidential documents.
- Courier A cannot view or update Courier B's task.
- Revoked staff role is denied after the approved revocation propagation interval.
- Expired/replayed Telegram initData is rejected.
- Invalid JWT signature/expiry/issuer/audience is rejected according to approved configuration.
- Client-supplied price, currency, owner, seller, order state and payment status are ignored or rejected.
- Duplicate order request with same key and same body returns same order; changed body with same key is rejected.
- Concurrent purchase attempts cannot oversell stock.
- Duplicate/forged/out-of-order payment webhooks cannot duplicate financial records.
- Payment amount/currency mismatch is quarantined for review.
- Simulation never creates a payment, obligation, accrual, settlement or payout.
- Draft/retired RateCard cannot be used by live accrual.
- RateCard activation requires independent authorized approval and effective date.
- Refund/reversal links to original payment/allocation/accrual and preserves history.
- Payout requires approved settlement and verified payee.
- No remuneration can be created from recruitment, downline or another seller's sale.
- Export and sensitive-field access are denied to unauthorized roles and audited when allowed.
- Backup restoration meets approved RPO/RTO and reconciliation checks.

## 9. Financial Calculator test vectors (illustrative only)

These are pure arithmetic test cases, not approved tariffs:
1. Base 1000.00, rate 12.00%, fixed fee 5.00 → percent fee 120.00; total fee 125.00; remainder 875.00.
2. Base 1000.00, rate 0% → percent fee 0.00.
3. Base 1000.00, rate 100% → percent fee 1000.00; remainder 0.00 before other fees.
4. Negative base, rate below 0 or above 100 (unless formula explicitly allows), missing currency or unknown formula version → reject with validation error.
5. Base 0 and break-even contribution per unit 0 → division-by-zero prevented; no infinite result.
6. Allocation shares 40% + 35% + 25% = 100% → accepted; 101% or 99% → warning/error per approved policy, never silent normalization.
7. Gross margin and markup use different denominators and must return distinct labeled values.
8. Refund example must reverse only eligible original allocations, preserve original accrual and create linked compensating records.
9. TJS decimal arithmetic must use decimal-safe representation and documented rounding boundary.
10. Multi-currency conversion requires explicit FX rate, source, timestamp and rounding; absent FX → reject, not assume.

## 10. Acceptance criteria and release gate

A release candidate is not eligible for production until:
- All critical customer and participant workflows pass E2E.
- No unresolved Critical/High security findings remain unless explicitly risk-accepted by authorized Founder decision with compensating controls and expiry.
- All authorization negative tests pass.
- Financial invariants and reconciliation tests pass.
- Payment provider and legal prerequisites are approved.
- Returns, delivery proof, privacy and terms are approved.
- Staff MFA/session revocation, rate limiting and secret management are complete.
- SBOM, dependency/license/vulnerability review are recorded.
- Backup restore and incident response are exercised.
- Monitoring, rollback and operational ownership are documented.
- NEXUS QA and Security sign-offs are recorded.
- Founder gives explicit production authorization in a separate decision.

## 11. NEXUS QA gate — A7

| Check | Status | Evidence / next action |
|---|---|---|
| Assets, actors and trust boundaries | PASS | Sections 2–3 |
| Threat and abuse-case register | PASS | 20 cases in Section 4 |
| Static source observations | PARTIAL | Selective source review only |
| Privacy classification and controls | PASS | Section 6 |
| Security blockers defined | PASS | Section 7 |
| Test strategy and negative cases | PASS | Section 8 |
| Calculator test vectors | PASS | Section 9 |
| Runtime/security tests | NOT RUN | No code executed |
| Dependency/SBOM/secret scan | NOT RUN | No install or scanning |
| Penetration test | NOT RUN | No live environment or authorization |
| Legal/privacy counsel review | NOT RUN | Local specialist review required |
| Backup/restore exercise | NOT RUN | No environment accessed |
| Founder approval | APPROVED — PLAN / DEVELOPMENT SCOPE ONLY | Runtime tests, counsel review and release gates remain open |

**Gate:** NOT ASSESSED FOR RELEASE / REVIEW REQUIRED. A7 is a plan and static risk review, not security certification or production approval.

## 12. Change record

- Version 0.1 — threat model, static observations, privacy baseline and QA plan.
- No application code, database, production system, live data or credentials changed.
- Founder approval: APPROVED for security/privacy/QA design and development only; security certification and production release remain gated.
