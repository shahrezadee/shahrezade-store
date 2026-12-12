# SR-04 — P0 Remediation Record v0.2.0

**Scope:** isolated copy of the supplied Shahrezade Digital Ecosystem source package only.  
**GitHub scope:** documentation change on `docs/functional-catalog-a2-v0.1` only. Application source has not been imported into the repository in this step.  
**Production actions:** none.

## 1. P0 issues addressed in the source package

| Finding | Remediation |
|---|---|
| Customer-controlled price list | Removed price-list/channel/currency fields from customer order DTO; customer controller resolves `PUBLIC_RETAIL_PRICE_LIST_CODE` server-side. |
| B2B price entitlement | B2B order controller continues to use the approved partner's assigned active price list server-side. |
| Public price disclosure | Catalogue list and detail now expose only the configured public retail price list; product detail uses an allowlisted DTO. |
| Public stock disclosure | Public availability endpoint returns variant/SKU and boolean availability only; catalogue reduces exact stock to 0/1. |
| Inactive account and stale role claims | AuthGuard checks current active user state and reloads current database roles on protected requests; Telegram login rejects inactive accounts. |
| Controller decorator placement | InventoryController decorator now attaches to the controller class. |

## 2. Source files changed

- `flexgrid-api/.env.example`
- `flexgrid-api/README.md`
- `flexgrid-api/src/modules/auth.guard.ts`
- `flexgrid-api/src/modules/auth.service.ts`
- `flexgrid-api/src/modules/catalog.controller.ts`
- `flexgrid-api/src/modules/inventory.controller.ts`
- `flexgrid-api/src/modules/orders.controller.ts`
- `flexgrid-api/src/modules/orders.dto.ts`
- `flexgrid-api/src/modules/orders.service.ts`
- `flexgrid-api/src/modules/partner.controller.ts`
- Root `README.md`, `IMPLEMENTATION_STATUS.md`, and `P0_REMEDIATION_CHANGELOG_v0.2.0.md` updated/added.

## 3. Validation

- TypeScript parser: 51 source files, zero parse diagnostics.
- Targeted static assertions: 10/10 PASS.
- ZIP integrity test: PASS.
- Full dependency-aware typecheck/build: NOT RUN.
- Prisma validation/migration: NOT RUN.
- Unit/integration/E2E tests: NOT RUN.
- Runtime/API/UI tests: NOT RUN.
- Penetration test: NOT RUN.

## 4. Artifact identity

- File: `Shahrezade_Digital_Ecosystem_Code_Package_v0.2.0_P0_Remediation.zip`
- Archive SHA-256: `89549f09745b7a56d15b98a6dced346a70e0baea36c85888a8526c51a1ff53f6`
- Archive contains 110 files (109 source-package files plus the remediation changelog).

## 5. Remaining release blockers

This is not a production release. Staff MFA, rate limiting, durable session/device revocation, full participant activation lifecycle, delivery proof, payment provider/webhooks/refunds/reconciliation, returns/exchanges, inventory fulfillment reconciliation, QC/manual receipt authority separation, audit completeness, dependency lockfiles, automated test suites, CI, backups, monitoring and deployment hardening remain outstanding.

No database migration, live payment, production deployment, public exposure or real customer data processing was performed.
