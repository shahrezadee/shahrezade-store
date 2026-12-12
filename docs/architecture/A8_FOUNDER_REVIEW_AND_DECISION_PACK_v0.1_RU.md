# SHAHREZADE GROUP — A8 Founder Review & Architecture Decision Pack

**Version:** 0.1 DRAFT | **Date:** 2026-12-12  
**Repository:** shahrezadee/shahrezade-store  
**Branch:** docs/functional-catalog-a2-v0.1  
**Status:** FOUNDER APPROVED — DEVELOPMENT / DOCUMENTATION SCOPE ONLY. Founder Approval Addendum dated 2026-12-12 governs any conflicting PENDING wording in the original draft.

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


---

# FOUNDER APPROVAL ADDENDUM — FINAL

**Decision date:** 2026-12-12  
**Approver:** Founder / project owner (explicit instruction in the project conversation)  
**Decision:** APPROVED — ALL FDR-01–FDR-18, strictly within the scope defined below.  
**Effective scope:** Correct, complete and unrestricted further design, documentation, repository work and engineering development of the Shahrezade Digital System, including GitHub artifacts and supporting technical documentation.

## A. Founder decision

The Founder has explicitly approved all 18 decisions in the A8 register for the purpose of developing the digital system and maintaining its GitHub repository and engineering documentation. This approval removes the need to return to the Founder merely to continue the authorized design and development work within this scope.

The approval covers:
- acceptance of A2–A7 as the current working architecture and functional baseline, subject to controlled revision where implementation evidence requires it;
- use of the proposed role, workflow, conceptual data, system architecture, API, integration, security, privacy and QA designs as engineering baselines;
- technical investigation and documentation of the candidate stack and delivery channels;
- design and implementation of non-production functionality, test environments, mock integrations and financial simulations;
- source reconciliation, repository organization, code implementation and engineering documentation on the approved development branch;
- preparation of technical decisions, ADRs, test plans, security remediation and implementation plans needed to complete the digital system.

## B. Interpretation of all FDR decisions

| Decision IDs | Founder status | Authorized interpretation |
|---|---|---|
| FDR-01–FDR-05 | APPROVED | A2–A5 accepted as development baselines within their stated conceptual/design scope. |
| FDR-06–FDR-08 | APPROVED | Proceed with architecture and technology/channel investigation and engineering decisions; record evidence and ADRs. |
| FDR-09–FDR-13 | APPROVED FOR DIGITAL DESIGN ONLY | Design payment, legal/tax, returns, RateCard, commission and financing-related system modules, interfaces, data structures and simulations. No real provider activation, legal conclusion, financial offer, rate publication, capital intake or payment operation is authorized. |
| FDR-14 | APPROVED | Preserve Founder-reserved powers and document DoA/Reserved Matters. No delegation or transfer of Founder authority is implied. |
| FDR-15–FDR-16 | APPROVED FOR DESIGN / TECHNICAL PLANNING | Develop pilot, delivery, data-region, continuity and cloud architecture proposals and assessments. No external commitment, production data transfer or paid provider commitment is implied. |
| FDR-17 | APPROVED | Engineering implementation phase is authorized within this addendum's development-only boundaries. Begin with source reconciliation and proceed through controlled development, testing and documentation. |
| FDR-18 | APPROVED AS A DESIGN REQUIREMENT ONLY | Design and prepare the production-release and live-payment capability, controls, checklists and readiness criteria. This is not authorization to deploy to production, expose a live service, connect live payment processing, accept real payments, migrate production data or commence live financial operations. Those actions require separate explicit authorization. |

## C. Scope boundaries and continuing controls

This approval is broad for digital-system development, but it is not a blanket authorization for real-world commercial or regulated activity.

The following boundaries remain in force:
1. No live payment processing, collection, payout or movement of real funds.
2. No production deployment, public exposure or production database migration.
3. No real customer, supplier, partner or employee sensitive data in an unapproved environment.
4. No external commercial commitments, supplier/customer/partner communications, contracts or legal representations on behalf of Shahrezade.
5. No activation or publication of actual commissions, RateCards, investment terms, batch returns or financial promises. Financial functionality may be implemented in simulation/test mode using clearly labelled non-operative sample data.
6. No purchase of paid services, cloud commitments, provider subscriptions or other expenditure without a separate budget/authority approval where required.
7. No disclosure, creation, transfer or modification of credentials or secrets except through approved secure engineering procedures and explicit access authorization.
8. Do not overwrite or repurpose the existing Content Planner. Preserve it as a separate application/workstream.
9. Do not alter previously approved corporate principles, Founder powers or ownership/governance decisions.
10. Continue to apply NEXUS least-privilege, reversible-change, evidence-first, QA and Security gates. Tests and reviews must be reported only when actually performed.

## D. Development execution authority

The engineering team may proceed without further Founder confirmation for ordinary, reversible work within the approved development scope, including:
- read-only repository and source-package inspection;
- source reconciliation and gap analysis;
- creating and updating documentation, architecture records, diagrams, tests and development-branch code;
- implementing non-production modules and test fixtures;
- running local/static/unit/integration tests in a controlled development environment when dependencies and environment are safe;
- preparing pull requests for review, without merging to the default branch unless separately authorized.

Any action crossing the boundaries in Section C remains gated and must not be inferred from this approval.

## E. Supersession and status correction

This Addendum is the controlling Founder decision record for A8 v0.1. It supersedes statements in the original draft that FDR-01–FDR-18 are wholly PENDING or that implementation cannot begin pending another general Founder approval. Those statements remain relevant only to activities outside the development-only scope defined here.

The approval does not convert unperformed testing, legal review, security certification, production readiness or vendor due diligence into completed work. Their status must remain NOT RUN, REQUIRED, IN PROGRESS or PENDING as evidence dictates.

**Final Founder status:** ALL FDR-01–FDR-18 APPROVED FOR DIGITAL-SYSTEM DESIGN, DEVELOPMENT, GITHUB AND DOCUMENTATION, SUBJECT TO THE EXPLICIT BOUNDARIES ABOVE.

**Next authorized engineering action:** perform read-only reconciliation of the uploaded Digital Ecosystem Code Package v0.1 against the current GitHub repository and branch, preserve the Content Planner, then produce a verified gap matrix and controlled implementation sequence.
