# SHAHREZADE GROUP — A8 Founder Review & Architecture Decision Pack

**Version:** 0.1 DRAFT | **Date:** 2026-12-12  
**Repository:** shahrezadee/shahrezade-store  
**Branch:** docs/functional-catalog-a2-v0.1  
**Status:** Prepared for Founder Review. No Founder decision is assumed, recorded or granted by the engineering team.

## 1. Purpose

A8 consolidates A2–A7 into a review package so the Founder can decide which architecture elements to accept, return for revision, defer or reject.

This document does not approve itself. Writing a proposed decision, marking a document ready for review, or committing it to GitHub is not Founder approval.

## 2. Governing source hierarchy

1. SHAHREZADE GROUP MASTER ARCHITECTURE v1.0 and previously approved corporate principles.
2. Founder-approved Decision Register entries and applicable legal contracts.
3. NEXUS Engineering System for engineering process, role routing, QA, Security and approval gates.
4. E2.0 Pack (10.12.2026) remains Draft v2.0. Its rates, commissions, thresholds, investor mechanics, financial allocations, pilot parameters and proposed programs do not become mandatory through A2–A8.
5. Digital Ecosystem Code Package v0.1 is a prior development scaffold. Its contents are not automatically current, integrated or production-ready.

If a conflict is found, do not silently reconcile it. Record the conflict and request Founder direction.

## 3. Documents submitted for review

| Document | Scope | Current status | Founder action |
|---|---|---|---|
| A2 Functional Catalogue v0.1 | 21 functional domains and priorities | DRAFT / conditional | Accept, revise or defer |
| A3 Role & Permission Matrix + Financial Calculator v0.1 | Role boundaries, SoD and calculator scope | DRAFT / review | Accept, revise or defer |
| A4 End-to-End Business Workflows v0.1 | Seven lifecycle workflows | DRAFT / review | Accept, revise or defer |
| A5 Conceptual Data Model & Events v0.1 | Logical entities, relationships, events | DRAFT / review | Accept, revise or defer |
| A6 System Architecture, API & Integrations v0.1 | Proposed topology, API contracts, ADRs | DRAFT / conditional | Accept, revise or defer |
| A7 Security, Privacy & QA Plan v0.1 | Threat model, risks, controls and test plan | REVIEW REQUIRED | Accept plan, request review or block implementation |

Acceptance of a document means acceptance of its stated design scope only. It does not approve rates, contracts, legal classifications, technology vendors, production launch or financial operations unless a separate decision explicitly says so.

## 4. Consolidated Founder decision register

Every item below is PENDING unless the Founder makes and records a decision. The recommended direction is an engineering recommendation only, not an approved decision.

| ID | Decision required | Recommendation for review | Why it matters | Approval boundary |
|---|---|---|---|---|
| FDR-01 | Accept A2 functional catalogue as baseline | Accept as a living draft baseline, with change control | Gives teams common scope | Founder approval |
| FDR-02 | Accept A3 role and permission model | Accept principles; confirm actual pilot roles later | Prevents excess access and conflicts | Founder + legal/operations review |
| FDR-03 | Accept A3 Financial Calculator scope | Accept seven calculator workspaces as proposed scope; all values remain SIMULATION until approved | Supports scenario analysis without creating policy | Founder approval of scope; rates separately gated |
| FDR-04 | Accept A4 workflow model | Accept as process baseline subject to local law and operational validation | Defines transaction lifecycle | Founder approval |
| FDR-05 | Accept A5 conceptual data model | Accept as conceptual model only; physical schema deferred | Prevents premature database design | Founder + technical review |
| FDR-06 | Accept A6 modular-monolith direction | Retain as candidate; decide after code reconciliation and ADR evidence | Avoids premature microservices | Class B technical decision; Founder gate |
| FDR-07 | Select backend stack | Keep NestJS/Prisma/PostgreSQL as candidate from prior source package; validate build/dependencies first | Technology baseline | Class B |
| FDR-08 | Android delivery model | Defer native APK vs PWA/wrapper until offline/device requirements are agreed | Avoids duplicated channel logic | Founder decision |
| FDR-09 | Approve payment provider/methods | Defer pending Tajikistan legal/provider due diligence | Regulated money flow and reconciliation | Class C |
| FDR-10 | Approve legal entity, tax and contracting seller structure | Defer to Tajikistan legal/tax counsel | Determines lawful contracting and tax | Class C |
| FDR-11 | Approve returns/exchange policy | Defer to legal review and product-category rules | Consumer rights and refunds | Class C |
| FDR-12 | Approve RateCard values, commission and timing | Do not approve through E2.0; require separate unit economics, legal/tax review and decision | Prevents accidental financial obligations | Class C / Founder reserved |
| FDR-13 | Approve financing/investment/batch return model | Defer; no offers, funding, return promises or capital intake | Legal and financial risk | Class C |
| FDR-14 | Approve DoA thresholds and Reserved Matters | Keep Founder-reserved powers intact; thresholds require separate approval | Governance and separation of duties | Founder reserved |
| FDR-15 | Approve pilot geography, service level and delivery proof | Defer until operations, cost and legal review | Operational feasibility | Founder decision |
| FDR-16 | Approve data region, RPO/RTO and cloud provider | Defer until data/legal/security and cost assessment | Privacy and continuity | Class B/C depending on provider commitment |
| FDR-17 | Authorize implementation phase | Start only after accepted scope, code reconciliation, security blockers and bounded work package | Avoids unsafe build-on | Explicit Founder authorization |
| FDR-18 | Authorize production deployment / live payments | Not authorized by this pack | Live data and money movement | Explicit separate Class C approval |

## 5. Architecture review findings requiring explicit attention

### 5.1 Repository and source package mismatch
The inspected GitHub branch contains the existing Content Planner application and the new A2–A8 documents. The uploaded Digital Ecosystem Code Package v0.1 contains the prior FlexGrid API and channel scaffold, but it is not present in the inspected GitHub branch. A read-only reconciliation is required before any code integration. Do not overwrite or repurpose `content-planner/index.html`.

### 5.2 Existing scaffold is not production-ready
The source package itself records no production deployment, no concrete payment provider/webhook processing, no complete staff MFA/session lifecycle, no approved return policy, no final delivery proof, no full E2E suite and no commission settlement/payment-triggered reversal.

### 5.3 Static security observations
A7 identifies controls requiring work: Telegram initData default age window/replay protection, JWT role freshness/revocation, API rate limiting, resource-level authorization, privileged action maker-checker, financial immutability, supplier/courier data isolation, dependency/secret review and backup/restore.

These are static-review observations, not proof of exploitable vulnerabilities. No runtime or penetration test has been performed.

## 6. Explicit no-go decisions until separate approval

The following remain prohibited/not authorized by A2–A8:
- Do not merge this documentation branch into the default branch.
- Do not deploy or expose the scaffold publicly.
- Do not connect a live payment provider or accept/process real customer payments.
- Do not create or publish active commission/RateCard values based on E2.0 examples.
- Do not initiate investment, investor, batch funding or return-promise workflows.
- Do not migrate or alter production/live databases.
- Do not handle real customer identity documents or financial data in an unapproved environment.
- Do not send supplier/customer/partner communications or enter commercial commitments.
- Do not change the existing Content Planner application.
- Do not alter Founder-approved corporate principles or reserved powers.

## 7. Proposed staged implementation after review

### Stage I — Source reconciliation and engineering baseline
- Inventory repository branches/files and compare the prior source ZIP against GitHub.
- Confirm the intended canonical codebase and preserve existing Content Planner.
- Record file-level gap matrix, package versions, environment requirements and tests.
- No integration/overwrite until the reconciliation report is reviewed.

### Stage II — Non-financial core hardening
- Identity/session lifecycle, staff MFA, role/tenant isolation.
- Catalog, SKU, owner-aware inventory and OMS invariants.
- Audit/outbox and idempotency.
- Unit/integration/E2E baseline and CI evidence.

### Stage III — Financial simulation
- Build calculator preview only, with decimal-safe shared backend engine.
- Keep scenarios separate from live ledger and active RateCards.
- Test formula versioning, rounding, permissions and no-side-effect property.

### Stage IV — Operational integrations
- Payment adapter only after provider/legal approval.
- Delivery, returns, support and notifications only after policies and proof methods are approved.
- Accounting and reconciliation after statutory model is defined.

### Stage V — Live financial operations and pilot
- Approved RateCards and contracts.
- Maker-checker and verified payee workflow.
- Legal/privacy sign-off, threat remediation, restore test and QA gate.
- Explicit Founder authorization for pilot and production release.

## 8. Founder review response record

No responses are prefilled. The Founder may decide separately for each item:
- APPROVE — accept the defined scope only.
- APPROVE_WITH_CONDITIONS — specify conditions, owner and evidence.
- RETURN_FOR_REVISION — specify issue and required change.
- DEFER — no implementation until a later date.
- REJECT — do not proceed with this proposal.

For each decision, record:
- Decision ID and exact item/version;
- decision value;
- conditions and exclusions;
- approver identity/authority;
- date/time and effective date if relevant;
- rationale;
- evidence/document links;
- implementation permission scope (if any).

Silence, continued discussion or a repository commit is not approval.

## 9. NEXUS final review status

| Gate | Status | Meaning |
|---|---|---|
| A2–A6 documentation package | READY FOR FOUNDER REVIEW | Drafts committed and individually verified |
| A7 threat/security/QA plan | REVIEW REQUIRED | Risks and tests specified; execution not performed |
| Source reconciliation | REQUIRED | Prior code ZIP not integrated into inspected GitHub branch |
| Full code/build/typecheck | NOT RUN | No dependency installation or code execution |
| Penetration/security testing | NOT RUN | No live environment |
| Legal/tax/payment review | NOT RUN | Local counsel/provider review pending |
| RateCard and financial model approval | PENDING | E2.0 remains draft |
| Founder decisions FDR-01–FDR-18 | PENDING | No decisions inferred |
| Merge to default branch | NOT AUTHORIZED | Separate approval required |
| Production/live financial operation | NOT AUTHORIZED | Separate Class C approval required |

**Overall status: REVIEW PACKAGE READY — NOT APPROVED FOR IMPLEMENTATION OR RELEASE.**

## 10. Change record

- Version 0.1 — consolidated Founder Review and architecture decision pack.
- No approved corporate decisions changed.
- No live system, application source, database, production data, credential or deployment modified.
- Founder decisions: pending.
