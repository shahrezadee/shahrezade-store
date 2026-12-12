# SR-03 — Трассировка исходного кода и внутренние пробелы v0.1

**Статус:** статический анализ выполнен по предоставленному архиву.  
**Область:** только `Shahrezade_Digital_Ecosystem_Code_Package_v0.1.zip`. Другие репозитории, ветки и документационные комплекты не использовались.  
**Проверка:** чтение исходников и статический анализ; сборка, запуск, тестирование и миграции не выполнялись.

## 1. Карта компонентов

| Компонент | Основные исходники | Функция |
|---|---|---|
| FlexGrid API | `flexgrid-api/src/main.ts`, `modules/app.module.ts` | HTTP API, middleware, global validation, module composition |
| Auth | `modules/auth.controller.ts`, `auth.service.ts`, `auth.guard.ts` | Telegram initData → JWT |
| Catalog | `modules/catalog.controller.ts` | Публичная выдача опубликованных товаров, вариантов, цен и наличия |
| Orders | `modules/orders.controller.ts`, `orders.service.ts` | Создание заказа, серверный пересчёт, резервирование и idempotency |
| Inventory | `modules/inventory.controller.ts`, `reservation-expiry.service.ts` | Остатки, ручная приёмка, освобождение просроченных резервов |
| Admin | `modules/admin.controller.ts` | Прайс-листы, цены, партнёры, назначение доставки, dashboard |
| Partner | `modules/partner.controller.ts` | Кабинет партнёра, B2B-заказы, собственные продажи/начисления |
| Supplier / Supply | `modules/supplier.controller.ts`, `modules/supply/supply.controller.ts` | Поставщики, PO, приёмка, QC |
| Courier | `modules/delivery.controller.ts` | Назначенные задания и статусы доставки |
| Payments | `modules/payments/payment-adapter.ts`, `payment-adapter.registry.ts` | Provider-neutral contract; не активный платёжный процессинг |
| Customer website | `website/components/storefront.tsx` | Витрина, каталог, локальная корзина; checkout отключён |
| Telegram Mini App | `telegram-miniapp/components/miniapp.tsx`, `lib/api.ts`, `lib/telegram.ts` | Telegram auth, каталог, локальная корзина, чтение своих заказов |
| Bot | `telegram-bot/src/index.ts` | Команды и доступ к каталогу |
| Operational portals | `admin-portal/components/dashboard.tsx`, `courier-portal/components/portal.tsx`, `partner-portal/components/portal.tsx`, `supplier-portal/components/portal.tsx` | Интерфейсы соответствующих ролей |

## 2. API-to-domain traceability

| API group | Controller / service | Основные модели Prisma |
|---|---|---|
| `/auth/telegram` | AuthController / AuthService | User, Customer, Role, UserRole |
| `/catalog/products` | CatalogController | Product, ProductVariant, Price, PriceList, InventoryBalance |
| `/orders` | OrdersController / OrdersService | Order, OrderLine, Reservation, InventoryBalance, StockMovement, AuditEvent |
| `/inventory` | InventoryController / ReservationExpiryService | InventoryBalance, InventoryLocation, StockMovement, Reservation |
| `/admin` | AdminController | PriceList, Price, Partner, UserRole, DeliveryTask, Order, InventoryBalance |
| `/partners` | PartnerController / OrdersService | Partner, PriceList, Order, Commission |
| `/supplier` | SupplierController | Supplier, PurchaseOrder |
| `/supply` | SupplyController | Supplier, PurchaseOrder, PurchaseOrderLine, GoodsReceipt, GoodsReceiptLine, QualityInspection, InventoryBalance |
| `/courier` | DeliveryController | DeliveryTask, Order, AuditEvent |
| Payment domain | Payment adapter / Prisma schema | Payment, PaymentEvent; no provider workflow |

Core Prisma entities in this package include User, Role, UserRole, Customer, Address, Collection, Product, ProductVariant, PriceList, Price, InventoryLocation, InventoryBalance, StockMovement, Order, OrderLine, Reservation, Partner, Commission, Supplier, PurchaseOrder, PurchaseOrderLine, GoodsReceipt, GoodsReceiptLine, QualityInspection, Payment, PaymentEvent, DeliveryTask, AuditEvent and IdempotencyRecord.

## 3. Findings requiring correction or explicit acceptance

### SR03-F01 — Customer can select an arbitrary active price list
**Severity: Critical — commercial integrity / authorization.**

Evidence:
- `orders.dto.ts` accepts caller-supplied `priceListCode`.
- `OrdersController POST /orders` forwards it to OrdersService.
- `OrdersService` only checks that the requested price list exists and is active, then uses it to calculate the order.
- Public `CatalogController GET /products` returns every active current price with its price-list code; product detail includes raw variants, prices and stock.

Impact: an authenticated ordinary customer can potentially submit an order against a B2B/dealer price list if its code is visible. Public catalog responses also disclose non-retail price lists. This is a source-level authorization gap, not a runtime exploit test.

Required correction: determine price-list eligibility on the server from authenticated customer/channel/approved partner context. Public catalog must expose only the intended public price list. Reject any client attempt to choose privileged price lists. Add negative tests for retail users requesting B2B/dealer prices.

### SR03-F02 — Public inventory endpoints expose detailed stock balances
**Severity: High — commercial information disclosure.**

Evidence:
- `InventoryController GET /inventory/availability` has no AuthGuard and returns InventoryBalance records with location and variant relations.
- Public catalog query includes stock records and sums available units; product detail returns raw stock relations.

Impact: unauthenticated callers can obtain location-level and potentially operational inventory data. Public storefront generally needs a controlled availability signal, not all internal balances.

Required correction: expose an allowlisted public DTO (e.g. available / unavailable or a deliberate stock band), aggregate across authorized locations, and never serialize reserved/QC/damaged/written-off balances or internal location metadata to public channels.

### SR03-F03 — Disabled user state is not enforced by Telegram login/JWT guard
**Severity: High — identity lifecycle.**

Evidence:
- User model has `isActive`.
- Telegram login upserts the user and issues a JWT without checking `isActive`.
- AuthGuard validates the JWT but does not reload user state or check revocation/version.

Impact: a deactivated account may still authenticate or continue using an already-issued token until expiry. Revocation and staff lifecycle are already marked incomplete in package README.

Required correction: reject inactive users at login; implement session revocation or token-version/session lookup for protected requests; add tests for disable/re-enable/revocation.

### SR03-F04 — Partner role grant precedes partner approval
**Severity: High — role lifecycle.**

Evidence:
- AdminController partner creation adds the role to UserRole while creating Partner with status PENDING.
- Partner catalog/order/sales routes perform explicit approval checks, but Courier routes rely on COURIER role and do not check a linked partner approval state.

Impact: role possession and commercial approval are separate, but the package does not fully define this distinction for all role types. In particular, COURIER access can exist before Partner status is APPROVED if a COURIER partner record is created.

Required correction: separate role provisioning from activation; define activation checks per participant type; ensure courier task access requires an explicitly active courier identity. Add lifecycle tests.

### SR03-F05 — Delivery completion does not close inventory/payment lifecycle
**Severity: High — transaction consistency.**

Evidence:
- OrdersService reserves stock and increments InventoryBalance.reserved.
- DeliveryController changes DeliveryTask to DELIVERED and Order to DELIVERED.
- In the same path there is no reservation consumption, reserved-stock decrement, SALE stock movement, payment-success check or payment reconciliation.

Impact: the order can be marked delivered while stock remains in reserved state and no successful payment is evidenced. Payment processing is not implemented, so this must remain non-production.

Required correction: design a single verified fulfillment transition that checks required payment state, consumes reservations, records stock movements and audit events, and handles failure/return paths idempotently.

### SR03-F06 — Manual inventory receipt bypasses supplier QC hold
**Severity: High — inventory control.**

Evidence:
- `InventoryController POST /inventory/receipts` directly increments `available` and records a RECEIPT movement.
- Supplier goods receipt in SupplyController correctly places received quantity into `qcHold`.

Impact: the general receipt endpoint can introduce stock directly into available inventory without the QC workflow. This may be intentional for approved manual adjustments, but its semantics and authority are not differentiated.

Required correction: split manual stock adjustment from supplier receipt; require explicit reason/category and stronger permission/approval for direct availability changes; preserve QC hold for supplier-origin goods unless an approved exception exists.

### SR03-F07 — Audit coverage is inconsistent across privileged state changes
**Severity: Medium/High — accountability.**

Evidence:
- Price list and price changes create audit events.
- Goods receipt, QC inspection and supplier PO acknowledgement create some audit events.
- Partner creation/approval, supplier activation, several PO transitions and supplier production/shipped transitions do not consistently write audit events in their visible controller paths.

Impact: reconstruction of who changed participant status or procurement lifecycle may be incomplete.

Required correction: define mandatory audit events for role/partner/supplier activation, PO approval/send/acknowledge/production/shipped/cancel, delivery assignment and privileged inventory adjustments. Add actor, previous/new state and reason metadata.

## 4. Workflow completeness map

| Workflow | Source coverage | Current limitation |
|---|---|---|
| Telegram authentication | Implemented scaffold | No full revocation, MFA or inactive-user enforcement |
| Public catalogue | Implemented | Price-list and stock disclosure must be constrained |
| Customer order | Core implemented | Client-selected price list must be removed; payment and delivery policy incomplete |
| Stock reservation | Implemented scaffold | Expiry disabled by default; settlement/release integration incomplete |
| Partner / Dealer | Partial | Role activation lifecycle and commercial entitlement require hardening |
| Supplier procurement | Partial | PO/QC base exists; supplier docs, production milestones and logistics missing |
| Courier | Partial | Proof-of-delivery unresolved; delivery completion not reconciled with stock/payment |
| Payment | Contract/schema only | No live provider, webhooks, refund or reconciliation |
| Returns / exchanges | Not implemented | No workflow or policy |
| BI / notifications / POS | Not implemented | Not included in current operational flow |

## 5. NEXUS implementation priority

1. **P0 — Pricing authorization:** server-side price-list resolution and public price response filtering.
2. **P0 — Inventory disclosure:** public stock DTO and removal of internal stock/location leakage.
3. **P0 — Identity lifecycle:** inactive-user enforcement and session revocation design.
4. **P1 — Participant activation:** role grant/approval lifecycle, especially courier.
5. **P1 — Inventory and fulfillment consistency:** reservation consumption, payment prerequisite, sale movement and idempotent completion.
6. **P1 — Receipt/QC controls:** distinguish supplier QC receipt from authorized manual adjustment.
7. **P1 — Audit completeness:** record privileged state transitions.

## 6. Stage result

SR-03 identifies material code-to-workflow gaps inside the supplied source package. The most urgent issue is the ability for an ordinary authenticated customer to choose an active price list in the order payload while catalog endpoints disclose all price-list prices. This must be corrected before any customer checkout is enabled.

No source code was modified in SR-03. No database schema was migrated. No test result is claimed. The next safe action is a focused P0 remediation proposal and then small reversible code changes on the existing authorized development branch, with negative tests and QA review.
