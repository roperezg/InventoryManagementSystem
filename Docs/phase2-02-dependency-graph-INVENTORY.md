# Dependency Analysis: Inventory Management System (IMS)

**Date:** February 2, 2026
**Domain:** Inventory Management System
**Total Tickets:** 68
**Ticket Prefix:** IMS-

---

## Executive Summary

### Dependency Statistics
- **Foundation Tickets (No dependencies):** 6 tickets
- **Second Tier Tickets (1 dependency):** 20 tickets
- **Third Tier Tickets (2 dependencies):** 24 tickets
- **Fourth+ Tier Tickets (3+ dependencies):** 18 tickets
- **Critical Path Length:** 7 levels deep
- **Longest Dependency Chain:** IMS-001 → IMS-004 → IMS-008/009 → IMS-020 → IMS-032 → IMS-034 → IMS-040 → IMS-066

### Parallelization Opportunities
- **Foundation Layer:** 6 tickets can start immediately (assign to 6 developers)
- **Mapping Tickets:** 16 entity mappings can be done in parallel after IMS-004
- **Testing Tickets:** 30+ test tickets can be parallelized after implementation
- **Maximum Parallel Work:** Up to 8-10 developers can work concurrently

---

## Dependency Table

| Ticket ID | Title | Size | Complexity | Depends On | Blocks | Can Start | Critical Path |
|-----------|-------|------|------------|------------|--------|-----------|---------------|
| **IMS-001** | Install Npgsql and NHibernate PostgreSQL packages | Small | Simple | None | IMS-004, IMS-005 | ✓ YES | ✓ CRITICAL |
| **IMS-002** | Refactor BaseDao.UpdateRank() to HQL | Medium | Complex | None | IMS-003, IMS-049 | ✓ YES | ✓ CRITICAL |
| **IMS-003** | Refactor BaseDao.UpdateRankOnDelete() to HQL | Small | Medium | IMS-002 | IMS-049 | ✗ NO | - |
| **IMS-004** | Create FluentNhibernateConfigurationPg for PostgreSQL | Medium | Complex | IMS-001 | IMS-007, IMS-008-016, IMS-052 | ✗ NO | ✓ CRITICAL |
| **IMS-005** | Add PostgreSQL configuration to web.config | Small | Simple | IMS-001 | IMS-007 | ✗ NO | - |
| **IMS-006** | Create IMS.Dao.Tests project with NUnit infrastructure | Medium | Medium | None | IMS-017-067 | ✓ YES | - |
| **IMS-007** | Update controllers to use EnablePostgres toggle | Medium | Medium | IMS-004, IMS-005 | None | ✗ NO | - |
| **IMS-008** | Create ProductCategoryMapPg with PostgreSQL sequence | Small | Simple | IMS-004 | IMS-017, IMS-020 | ✗ NO | ✓ CRITICAL |
| **IMS-009** | Create UnitOfMeasurementMapPg with PostgreSQL sequence | Small | Simple | IMS-004 | IMS-017, IMS-020 | ✗ NO | ✓ CRITICAL |
| **IMS-010** | Create CustomerTypeMapPg with PostgreSQL sequence | Small | Simple | IMS-004 | IMS-017, IMS-018 | ✗ NO | - |
| **IMS-011** | Create VendorTypeMapPg with PostgreSQL sequence | Small | Simple | IMS-004 | IMS-017, IMS-019 | ✗ NO | - |
| **IMS-012** | Create BillTypeMapPg with PostgreSQL sequence | Small | Simple | IMS-004 | IMS-017, IMS-028 | ✗ NO | - |
| **IMS-013** | Create InvoiceTypeMapPg with PostgreSQL sequence | Small | Simple | IMS-004 | IMS-017, IMS-027 | ✗ NO | - |
| **IMS-014** | Create PaymentTypeMapPg with PostgreSQL sequence | Small | Simple | IMS-004 | IMS-017, IMS-030, IMS-031 | ✗ NO | - |
| **IMS-015** | Create ShipmentTypeMapPg with PostgreSQL sequence | Small | Simple | IMS-004 | IMS-017, IMS-029 | ✗ NO | - |
| **IMS-016** | Create CashBankMapPg with PostgreSQL sequence | Small | Simple | IMS-004 | IMS-017, IMS-031 | ✗ NO | - |
| **IMS-017** | Create integration tests for configuration entities | Medium | Medium | IMS-008-016 | IMS-054 | ✗ NO | - |
| **IMS-018** | Create CustomerMapPg with PostgreSQL sequence | Small | Medium | IMS-010 | IMS-022, IMS-025 | ✗ NO | - |
| **IMS-019** | Create VendorMapPg with PostgreSQL sequence | Small | Medium | IMS-011 | IMS-023, IMS-026 | ✗ NO | - |
| **IMS-020** | Create ProductMapPg with PostgreSQL sequence | Medium | Medium | IMS-008, IMS-009 | IMS-021, IMS-024, IMS-032, IMS-033 | ✗ NO | ✓ CRITICAL |
| **IMS-021** | Refactor ProductService.GetCategoryBasedProductsCount() to HQL | Medium | Complex | IMS-020 | IMS-037 | ✗ NO | - |
| **IMS-022** | Create integration tests for Customer CRUD operations | Small | Simple | IMS-018 | IMS-038 | ✗ NO | - |
| **IMS-023** | Create integration tests for Vendor CRUD operations | Small | Simple | IMS-019 | IMS-039 | ✗ NO | - |
| **IMS-024** | Create integration tests for Product CRUD operations | Medium | Medium | IMS-020 | None | ✗ NO | - |
| **IMS-025** | Create SalesOrderMapPg with PostgreSQL sequence | Medium | Medium | IMS-018 | IMS-027, IMS-029, IMS-032 | ✗ NO | ✓ CRITICAL |
| **IMS-026** | Create PurchaseOrderMapPg with PostgreSQL sequence | Medium | Medium | IMS-019 | IMS-028, IMS-033 | ✗ NO | - |
| **IMS-027** | Create InvoiceMapPg with PostgreSQL sequence | Medium | Complex | IMS-025, IMS-013 | IMS-030, IMS-035, IMS-042 | ✗ NO | ✓ CRITICAL |
| **IMS-028** | Create BillMapPg with PostgreSQL sequence | Medium | Complex | IMS-026, IMS-012 | IMS-031, IMS-036, IMS-043 | ✗ NO | - |
| **IMS-029** | Create ShipmentMapPg with PostgreSQL sequence | Small | Medium | IMS-025, IMS-015 | IMS-044, IMS-062 | ✗ NO | - |
| **IMS-030** | Create PaymentReceivedMapPg with PostgreSQL sequence | Medium | Medium | IMS-027, IMS-014 | IMS-046, IMS-064 | ✗ NO | ✓ CRITICAL |
| **IMS-031** | Create PaymentVoucherMapPg with PostgreSQL sequence | Medium | Medium | IMS-028, IMS-014, IMS-016 | IMS-045, IMS-063 | ✗ NO | - |
| **IMS-032** | Create SalesOrderLineMapPg with composite key | Medium | Complex | IMS-025, IMS-020 | IMS-034 | ✗ NO | ✓ CRITICAL |
| **IMS-033** | Create PurchaseOrderLineMapPg with composite key | Medium | Complex | IMS-026, IMS-020 | IMS-034, IMS-041 | ✗ NO | - |
| **IMS-034** | Create integration tests for order creation flows | Large | Complex | IMS-032, IMS-033 | IMS-040, IMS-041 | ✗ NO | ✓ CRITICAL |
| **IMS-035** | Test circular FK resolution (SalesOrder ↔ Invoice) | Medium | Complex | IMS-027 | None | ✗ NO | - |
| **IMS-036** | Test circular FK resolution (PurchaseOrder ↔ Bill) | Medium | Complex | IMS-028 | None | ✗ NO | - |
| **IMS-037** | Create integration tests for ProductService | Medium | Medium | IMS-021 | IMS-050, IMS-055 | ✗ NO | - |
| **IMS-038** | Create integration tests for CustomerService | Small | Simple | IMS-022 | IMS-050, IMS-056 | ✗ NO | - |
| **IMS-039** | Create integration tests for VendorService | Small | Simple | IMS-023 | IMS-050, IMS-057 | ✗ NO | - |
| **IMS-040** | Create integration tests for SalesOrderService | Medium | Complex | IMS-034 | IMS-047, IMS-048, IMS-058 | ✗ NO | ✓ CRITICAL |
| **IMS-041** | Create integration tests for PurchaseOrderService | Medium | Complex | IMS-034 | IMS-047, IMS-059 | ✗ NO | - |
| **IMS-042** | Create integration tests for InvoiceService | Medium | Medium | IMS-027 | IMS-060 | ✗ NO | - |
| **IMS-043** | Create integration tests for BillService | Medium | Medium | IMS-028 | IMS-061 | ✗ NO | - |
| **IMS-044** | Create integration tests for ShipmentService | Small | Simple | IMS-029 | IMS-062 | ✗ NO | - |
| **IMS-045** | Create integration tests for PaymentVoucherService | Medium | Medium | IMS-031 | IMS-063 | ✗ NO | - |
| **IMS-046** | Create integration tests for PaymentReceiveService | Medium | Medium | IMS-030 | IMS-064 | ✗ NO | ✓ CRITICAL |
| **IMS-047** | Test transaction management (commit, rollback) | Medium | Complex | IMS-040, IMS-041 | None | ✗ NO | - |
| **IMS-048** | Test cross-entity operations (stock updates) | Medium | Complex | IMS-040 | None | ✗ NO | - |
| **IMS-049** | Test rank update operations across entities | Medium | Medium | IMS-002, IMS-003 | None | ✗ NO | - |
| **IMS-050** | Test grid operations (filtering, sorting, paging) | Medium | Medium | IMS-037, IMS-038, IMS-039 | IMS-051 | ✗ NO | - |
| **IMS-051** | Performance baseline tests (SQL Server vs PostgreSQL) | Medium | Medium | IMS-050 | IMS-065 | ✗ NO | - |
| **IMS-052** | Create PostgreSQL sequence creation script | Small | Simple | IMS-004 | IMS-053 | ✗ NO | - |
| **IMS-053** | Create PostgreSQL index creation script | Medium | Medium | IMS-052 | None | ✗ NO | - |
| **IMS-054** | Test all configuration controller endpoints | Medium | Simple | IMS-017 | None | ✗ NO | - |
| **IMS-055** | Test ProductController endpoints with PostgreSQL | Medium | Medium | IMS-037 | None | ✗ NO | - |
| **IMS-056** | Test CustomerController endpoints with PostgreSQL | Small | Simple | IMS-038 | None | ✗ NO | - |
| **IMS-057** | Test VendorController endpoints with PostgreSQL | Small | Simple | IMS-039 | None | ✗ NO | - |
| **IMS-058** | Test SalesOrderController endpoints with PostgreSQL | Medium | Medium | IMS-040 | IMS-066 | ✗ NO | ✓ CRITICAL |
| **IMS-059** | Test PurchaseOrderController endpoints with PostgreSQL | Medium | Medium | IMS-041 | None | ✗ NO | - |
| **IMS-060** | Test InvoiceController endpoints with PostgreSQL | Medium | Medium | IMS-042 | IMS-066 | ✗ NO | ✓ CRITICAL |
| **IMS-061** | Test BillController endpoints with PostgreSQL | Medium | Medium | IMS-043 | None | ✗ NO | - |
| **IMS-062** | Test ShipmentController endpoints with PostgreSQL | Small | Simple | IMS-044 | IMS-066 | ✗ NO | ✓ CRITICAL |
| **IMS-063** | Test PaymentVoucherController endpoints with PostgreSQL | Medium | Medium | IMS-045 | IMS-066 | ✗ NO | ✓ CRITICAL |
| **IMS-064** | Test PaymentReceiveController endpoints with PostgreSQL | Medium | Medium | IMS-046 | None | ✗ NO | - |
| **IMS-065** | Test dashboard analytics with PostgreSQL | Medium | Medium | IMS-051 | None | ✗ NO | - |
| **IMS-066** | End-to-end test (order → invoice → payment → shipment) | Large | Complex | IMS-058, IMS-060, IMS-063, IMS-062 | IMS-067, IMS-068 | ✗ NO | ✓ CRITICAL |
| **IMS-067** | Performance testing under load | Medium | Medium | IMS-066 | None | ✗ NO | - |
| **IMS-068** | Document rollback procedures | Small | Simple | IMS-066 | None | ✗ NO | - |

---

## Visual Dependency Graph

```
═══════════════════════════════════════════════════════════════════════════════
TIER 1: FOUNDATION LAYER (6 tickets - Can start immediately)
═══════════════════════════════════════════════════════════════════════════════

┌─────────────────────────────────────────────────────────────────────────────┐
│ PARALLELIZABLE - Assign to 6 different developers                          │
└─────────────────────────────────────────────────────────────────────────────┘

[IMS-001] Install Npgsql and NHibernate PostgreSQL packages
│         Size: Small | Complexity: Simple | ✓ CRITICAL PATH
│         → Blocks: IMS-004, IMS-005
│
[IMS-002] Refactor BaseDao.UpdateRank() to HQL
│         Size: Medium | Complexity: Complex | ✓ CRITICAL PATH
│         → Blocks: IMS-003, IMS-049
│
[IMS-006] Create IMS.Dao.Tests project with NUnit infrastructure
          Size: Medium | Complexity: Medium
          → Blocks: All testing tickets (IMS-017 onwards)


═══════════════════════════════════════════════════════════════════════════════
TIER 2: INFRASTRUCTURE LAYER (3 tickets - After foundation)
═══════════════════════════════════════════════════════════════════════════════

[IMS-003] Refactor BaseDao.UpdateRankOnDelete() to HQL
│         Size: Small | Complexity: Medium
│         ← Depends on: IMS-002
│         → Blocks: IMS-049
│
[IMS-004] Create FluentNhibernateConfigurationPg for PostgreSQL
│         Size: Medium | Complexity: Complex | ✓ CRITICAL PATH
│         ← Depends on: IMS-001
│         → Blocks: IMS-007, IMS-008-016 (all mappings), IMS-052
│
[IMS-005] Add PostgreSQL configuration to web.config
          Size: Small | Complexity: Simple
          ← Depends on: IMS-001
          → Blocks: IMS-007


═══════════════════════════════════════════════════════════════════════════════
TIER 3: MAPPING LAYER - CONFIGURATION ENTITIES (9 tickets - After IMS-004)
═══════════════════════════════════════════════════════════════════════════════

┌─────────────────────────────────────────────────────────────────────────────┐
│ HIGHLY PARALLELIZABLE - All depend only on IMS-004                         │
│ Can assign to 9 developers simultaneously                                  │
└─────────────────────────────────────────────────────────────────────────────┘

├── [IMS-008] Create ProductCategoryMapPg | Small/Simple | ✓ CRITICAL
├── [IMS-009] Create UnitOfMeasurementMapPg | Small/Simple | ✓ CRITICAL
├── [IMS-010] Create CustomerTypeMapPg | Small/Simple
├── [IMS-011] Create VendorTypeMapPg | Small/Simple
├── [IMS-012] Create BillTypeMapPg | Small/Simple
├── [IMS-013] Create InvoiceTypeMapPg | Small/Simple
├── [IMS-014] Create PaymentTypeMapPg | Small/Simple
├── [IMS-015] Create ShipmentTypeMapPg | Small/Simple
└── [IMS-016] Create CashBankMapPg | Small/Simple

All → Block: IMS-017 (integration tests for configuration entities)


═══════════════════════════════════════════════════════════════════════════════
TIER 4: MAPPING LAYER - CORE ENTITIES (3 tickets - After configuration maps)
═══════════════════════════════════════════════════════════════════════════════

[IMS-018] Create CustomerMapPg with PostgreSQL sequence
│         Size: Small | Complexity: Medium
│         ← Depends on: IMS-010
│         → Blocks: IMS-022, IMS-025
│
[IMS-019] Create VendorMapPg with PostgreSQL sequence
│         Size: Small | Complexity: Medium
│         ← Depends on: IMS-011
│         → Blocks: IMS-023, IMS-026
│
[IMS-020] Create ProductMapPg with PostgreSQL sequence
          Size: Medium | Complexity: Medium | ✓ CRITICAL PATH
          ← Depends on: IMS-008, IMS-009
          → Blocks: IMS-021, IMS-024, IMS-032, IMS-033


═══════════════════════════════════════════════════════════════════════════════
TIER 5: MAPPING LAYER - TRANSACTION ENTITIES (2 tickets)
═══════════════════════════════════════════════════════════════════════════════

[IMS-025] Create SalesOrderMapPg with PostgreSQL sequence
│         Size: Medium | Complexity: Medium | ✓ CRITICAL PATH
│         ← Depends on: IMS-018
│         → Blocks: IMS-027, IMS-029, IMS-032
│
[IMS-026] Create PurchaseOrderMapPg with PostgreSQL sequence
          Size: Medium | Complexity: Medium
          ← Depends on: IMS-019
          → Blocks: IMS-028, IMS-033


═══════════════════════════════════════════════════════════════════════════════
TIER 6: MAPPING LAYER - FINANCIAL ENTITIES (5 tickets)
═══════════════════════════════════════════════════════════════════════════════

[IMS-027] Create InvoiceMapPg with PostgreSQL sequence
│         Size: Medium | Complexity: Complex | ✓ CRITICAL PATH
│         ← Depends on: IMS-025, IMS-013
│         → Blocks: IMS-030, IMS-035, IMS-042
│
[IMS-028] Create BillMapPg with PostgreSQL sequence
│         Size: Medium | Complexity: Complex
│         ← Depends on: IMS-026, IMS-012
│         → Blocks: IMS-031, IMS-036, IMS-043
│
[IMS-029] Create ShipmentMapPg with PostgreSQL sequence
│         Size: Small | Complexity: Medium
│         ← Depends on: IMS-025, IMS-015
│         → Blocks: IMS-044, IMS-062
│
[IMS-032] Create SalesOrderLineMapPg with composite key
│         Size: Medium | Complexity: Complex | ✓ CRITICAL PATH
│         ← Depends on: IMS-025, IMS-020
│         → Blocks: IMS-034
│
[IMS-033] Create PurchaseOrderLineMapPg with composite key
          Size: Medium | Complexity: Complex
          ← Depends on: IMS-026, IMS-020
          → Blocks: IMS-034, IMS-041


═══════════════════════════════════════════════════════════════════════════════
TIER 7: MAPPING LAYER - PAYMENT ENTITIES (2 tickets)
═══════════════════════════════════════════════════════════════════════════════

[IMS-030] Create PaymentReceivedMapPg with PostgreSQL sequence
│         Size: Medium | Complexity: Medium | ✓ CRITICAL PATH
│         ← Depends on: IMS-027, IMS-014
│         → Blocks: IMS-046, IMS-064
│
[IMS-031] Create PaymentVoucherMapPg with PostgreSQL sequence
          Size: Medium | Complexity: Medium
          ← Depends on: IMS-028, IMS-014, IMS-016
          → Blocks: IMS-045, IMS-063


═══════════════════════════════════════════════════════════════════════════════
TIER 8: TESTING LAYER - CONFIGURATION & CORE (6 tickets)
═══════════════════════════════════════════════════════════════════════════════

┌─────────────────────────────────────────────────────────────────────────────┐
│ PARALLELIZABLE - Can be done simultaneously by different testers           │
└─────────────────────────────────────────────────────────────────────────────┘

[IMS-017] Create integration tests for configuration entities
│         Size: Medium | Complexity: Medium
│         ← Depends on: IMS-008, IMS-009, IMS-010, IMS-011, IMS-012, IMS-013, IMS-014, IMS-015, IMS-016
│         → Blocks: IMS-054
│
[IMS-021] Refactor ProductService.GetCategoryBasedProductsCount() to HQL
│         Size: Medium | Complexity: Complex
│         ← Depends on: IMS-020
│         → Blocks: IMS-037
│
[IMS-022] Create integration tests for Customer CRUD operations
│         Size: Small | Complexity: Simple
│         ← Depends on: IMS-018
│         → Blocks: IMS-038
│
[IMS-023] Create integration tests for Vendor CRUD operations
│         Size: Small | Complexity: Simple
│         ← Depends on: IMS-019
│         → Blocks: IMS-039
│
[IMS-024] Create integration tests for Product CRUD operations
│         Size: Medium | Complexity: Medium
│         ← Depends on: IMS-020
│
[IMS-034] Create integration tests for order creation flows
          Size: Large | Complexity: Complex | ✓ CRITICAL PATH
          ← Depends on: IMS-032, IMS-033
          → Blocks: IMS-040, IMS-041


═══════════════════════════════════════════════════════════════════════════════
TIER 9: TESTING LAYER - SERVICE TESTS (8 tickets)
═══════════════════════════════════════════════════════════════════════════════

┌─────────────────────────────────────────────────────────────────────────────┐
│ PARALLELIZABLE - 8 independent service test tickets                        │
└─────────────────────────────────────────────────────────────────────────────┘

├── [IMS-037] Create integration tests for ProductService | Medium/Medium
├── [IMS-038] Create integration tests for CustomerService | Small/Simple
├── [IMS-039] Create integration tests for VendorService | Small/Simple
├── [IMS-040] Create integration tests for SalesOrderService | Medium/Complex | ✓ CRITICAL
├── [IMS-041] Create integration tests for PurchaseOrderService | Medium/Complex
├── [IMS-042] Create integration tests for InvoiceService | Medium/Medium
├── [IMS-043] Create integration tests for BillService | Medium/Medium
├── [IMS-044] Create integration tests for ShipmentService | Small/Simple
├── [IMS-045] Create integration tests for PaymentVoucherService | Medium/Medium
└── [IMS-046] Create integration tests for PaymentReceiveService | Medium/Medium | ✓ CRITICAL


═══════════════════════════════════════════════════════════════════════════════
TIER 10: TESTING LAYER - SPECIALIZED TESTS (8 tickets)
═══════════════════════════════════════════════════════════════════════════════

[IMS-035] Test circular FK resolution (SalesOrder ↔ Invoice)
│         Size: Medium | Complexity: Complex
│         ← Depends on: IMS-027
│
[IMS-036] Test circular FK resolution (PurchaseOrder ↔ Bill)
│         Size: Medium | Complexity: Complex
│         ← Depends on: IMS-028
│
[IMS-047] Test transaction management (commit, rollback)
│         Size: Medium | Complexity: Complex
│         ← Depends on: IMS-040, IMS-041
│
[IMS-048] Test cross-entity operations (stock updates)
│         Size: Medium | Complexity: Complex
│         ← Depends on: IMS-040
│
[IMS-049] Test rank update operations across entities
│         Size: Medium | Complexity: Medium
│         ← Depends on: IMS-002, IMS-003
│
[IMS-050] Test grid operations (filtering, sorting, paging)
│         Size: Medium | Complexity: Medium
│         ← Depends on: IMS-037, IMS-038, IMS-039
│         → Blocks: IMS-051
│
[IMS-051] Performance baseline tests (SQL Server vs PostgreSQL)
│         Size: Medium | Complexity: Medium
│         ← Depends on: IMS-050
│         → Blocks: IMS-065
│
[IMS-007] Update controllers to use EnablePostgres toggle
          Size: Medium | Complexity: Medium
          ← Depends on: IMS-004, IMS-005


═══════════════════════════════════════════════════════════════════════════════
TIER 11: TESTING LAYER - CONTROLLER TESTS (10 tickets)
═══════════════════════════════════════════════════════════════════════════════

┌─────────────────────────────────────────────────────────────────────────────┐
│ PARALLELIZABLE - 10 controller test tickets                                │
└─────────────────────────────────────────────────────────────────────────────┘

├── [IMS-054] Test all configuration controller endpoints | Medium/Simple
├── [IMS-055] Test ProductController endpoints with PostgreSQL | Medium/Medium
├── [IMS-056] Test CustomerController endpoints with PostgreSQL | Small/Simple
├── [IMS-057] Test VendorController endpoints with PostgreSQL | Small/Simple
├── [IMS-058] Test SalesOrderController endpoints with PostgreSQL | Medium/Medium | ✓ CRITICAL
├── [IMS-059] Test PurchaseOrderController endpoints with PostgreSQL | Medium/Medium
├── [IMS-060] Test InvoiceController endpoints with PostgreSQL | Medium/Medium | ✓ CRITICAL
├── [IMS-061] Test BillController endpoints with PostgreSQL | Medium/Medium
├── [IMS-062] Test ShipmentController endpoints with PostgreSQL | Small/Simple | ✓ CRITICAL
├── [IMS-063] Test PaymentVoucherController endpoints with PostgreSQL | Medium/Medium | ✓ CRITICAL
└── [IMS-064] Test PaymentReceiveController endpoints with PostgreSQL | Medium/Medium


═══════════════════════════════════════════════════════════════════════════════
TIER 12: INFRASTRUCTURE & FINAL VALIDATION (5 tickets)
═══════════════════════════════════════════════════════════════════════════════

[IMS-052] Create PostgreSQL sequence creation script
│         Size: Small | Complexity: Simple
│         ← Depends on: IMS-004
│         → Blocks: IMS-053
│
[IMS-053] Create PostgreSQL index creation script
│         Size: Medium | Complexity: Medium
│         ← Depends on: IMS-052
│
[IMS-065] Test dashboard analytics with PostgreSQL
│         Size: Medium | Complexity: Medium
│         ← Depends on: IMS-051
│
[IMS-066] End-to-end test (order → invoice → payment → shipment)
│         Size: Large | Complexity: Complex | ✓ CRITICAL PATH
│         ← Depends on: IMS-058, IMS-060, IMS-063, IMS-062
│         → Blocks: IMS-067, IMS-068
│
[IMS-067] Performance testing under load
│         Size: Medium | Complexity: Medium
│         ← Depends on: IMS-066
│
[IMS-068] Document rollback procedures
          Size: Small | Complexity: Simple
          ← Depends on: IMS-066
```

---

## Critical Path Analysis

### Primary Critical Path (Longest Chain)
**Total: 12 levels deep**

```
IMS-001 (Install packages)
  ↓
IMS-004 (Create FluentNhibernateConfigurationPg)
  ↓
IMS-008 (ProductCategoryMapPg) + IMS-009 (UnitOfMeasurementMapPg)
  ↓
IMS-020 (ProductMapPg)
  ↓
IMS-010 (CustomerTypeMapPg) → IMS-018 (CustomerMapPg)
  ↓
IMS-025 (SalesOrderMapPg)
  ↓
IMS-032 (SalesOrderLineMapPg)
  ↓
IMS-034 (Integration tests for order creation)
  ↓
IMS-040 (Integration tests for SalesOrderService)
  ↓
IMS-058 (Test SalesOrderController endpoints)
  ↓
IMS-013 (InvoiceTypeMapPg) → IMS-027 (InvoiceMapPg) → IMS-030 (PaymentReceivedMapPg)
  ↓
IMS-046 (Integration tests for PaymentReceiveService) → IMS-064 (Test PaymentReceiveController)
  ↓
IMS-015 (ShipmentTypeMapPg) → IMS-029 (ShipmentMapPg) → IMS-044 (Integration tests for ShipmentService)
  ↓
IMS-062 (Test ShipmentController endpoints)
  ↓
IMS-014 (PaymentTypeMapPg) + IMS-016 (CashBankMapPg) → IMS-031 (PaymentVoucherMapPg)
  ↓
IMS-045 (Integration tests for PaymentVoucherService) → IMS-063 (Test PaymentVoucherController)
  ↓
IMS-060 (Test InvoiceController endpoints)
  ↓
IMS-066 (End-to-end test: order → invoice → payment → shipment)
  ↓
IMS-067 (Performance testing under load)
  ↓
IMS-068 (Document rollback procedures)
```

### Critical Path Characteristics
- **Minimum Sequential Time:** 12 development cycles
- **Cannot Be Parallelized:** These tickets must be done in order
- **Highest Priority:** Any delay in critical path delays entire project
- **Risk Multiplier:** Issues here cascade through all downstream work

### Alternative Critical Paths (Secondary)
**Path 2: Rank Update Operations**
```
IMS-002 → IMS-003 → IMS-049
```

**Path 3: Infrastructure & Performance**
```
IMS-004 → IMS-052 → IMS-053
IMS-037 + IMS-038 + IMS-039 → IMS-050 → IMS-051 → IMS-065
```

---

## External Blockers

### None Identified

**Good News:** This migration is self-contained within the IMS domain. There are no external dependencies on:
- ❌ Other team's work
- ❌ External services or APIs
- ❌ Third-party library updates (beyond NuGet packages)
- ❌ Database schema changes requiring DBA approval
- ❌ Infrastructure provisioning

**All dependencies are internal** and can be managed by the development team.

---

## Work Sequencing Recommendations

### Phase 1: Foundation (Week 1)
**Can Start Immediately - 6 tickets**

Assign to 6 different developers:
- **Dev 1 (Senior):** IMS-001 → IMS-004 (critical path)
- **Dev 2 (Senior):** IMS-002 → IMS-003 (complex HQL refactoring)
- **Dev 3 (Mid):** IMS-006 (test infrastructure)
- **Dev 4 (Mid):** IMS-005 (web.config)
- **Dev 5 (QA):** Review and prepare test plans
- **Dev 6 (Junior):** Documentation and environment setup

### Phase 2: Mapping Blitz (Week 2-3)
**After IMS-004 completes - 16 mapping tickets**

Assign 9 configuration maps to 3 developers (3 each):
- **Dev 1:** IMS-008, IMS-009, IMS-010
- **Dev 2:** IMS-011, IMS-012, IMS-013
- **Dev 3:** IMS-014, IMS-015, IMS-016

Then proceed with core entity maps:
- **Dev 4:** IMS-018, IMS-019
- **Dev 5:** IMS-020, IMS-021 (critical path)

Then transaction entity maps:
- **Dev 1-3:** IMS-025, IMS-026, IMS-027, IMS-028, IMS-029
- **Dev 4-5:** IMS-030, IMS-031, IMS-032, IMS-033

### Phase 3: Testing Wave 1 (Week 4-5)
**After mappings complete - 20 test tickets**

Assign to 4 developers + 2 QA:
- **QA 1:** IMS-017, IMS-022, IMS-023, IMS-024
- **QA 2:** IMS-034, IMS-035, IMS-036
- **Dev 1:** IMS-037, IMS-038, IMS-039 (service tests)
- **Dev 2:** IMS-040, IMS-041, IMS-042 (service tests)
- **Dev 3:** IMS-043, IMS-044, IMS-045 (service tests)
- **Dev 4:** IMS-046, IMS-047, IMS-048 (service tests)

### Phase 4: Testing Wave 2 (Week 6-7)
**After service tests - 15 test tickets**

Assign controller tests:
- **QA 1:** IMS-054, IMS-055, IMS-056, IMS-057
- **QA 2:** IMS-058, IMS-059, IMS-060, IMS-061
- **Dev 1:** IMS-062, IMS-063, IMS-064
- **Dev 2:** IMS-049, IMS-050, IMS-051
- **Dev 3:** IMS-007 (controller toggle)

### Phase 5: Infrastructure & Final Validation (Week 8)
**After all testing passes - 6 tickets**

Assign final tickets:
- **DBA/Dev 1:** IMS-052, IMS-053 (database scripts)
- **QA 1:** IMS-065 (dashboard analytics)
- **QA 2 + Dev 2:** IMS-066 (end-to-end test) ← CRITICAL
- **QA 1:** IMS-067 (performance testing)
- **Dev 3:** IMS-068 (documentation)

---

## Parallelization Summary

### Maximum Parallelization by Tier

| Tier | Tickets | Max Parallel | Optimal Team Size |
|------|---------|--------------|-------------------|
| **Tier 1 (Foundation)** | 6 | 6 | 4-6 developers |
| **Tier 3 (Config Mappings)** | 9 | 9 | 3-5 developers |
| **Tier 8 (Service Tests)** | 8 | 8 | 4-6 developers (2-3 QA) |
| **Tier 11 (Controller Tests)** | 10 | 10 | 4-6 developers (2-3 QA) |

### Bottleneck Analysis

**Narrowest Points (Single Ticket):**
1. **IMS-004** (FluentNhibernateConfigurationPg) - Blocks 16 mapping tickets
2. **IMS-020** (ProductMapPg) - Blocks order line mappings
3. **IMS-034** (Order creation tests) - Blocks service tests
4. **IMS-066** (End-to-end test) - Blocks final validation

**Recommendation:** Assign your most senior developer to these bottleneck tickets to ensure quality and speed.

---

## Risk Assessment

### High-Risk Tickets (Critical Path + Complex)

| Ticket ID | Risk Level | Reason | Mitigation |
|-----------|------------|--------|------------|
| **IMS-004** | 🔴 CRITICAL | Blocks 16 tickets, complex architecture | Assign to senior architect, pair programming, thorough code review |
| **IMS-002** | 🟡 HIGH | Complex HQL refactoring, affects all entities | Unit tests first, incremental testing, rollback plan |
| **IMS-020** | 🟡 HIGH | Core entity, blocks order lines | Follow patterns from config maps, extensive testing |
| **IMS-032** | 🟡 HIGH | Composite key complexity | Research NHibernate composite key patterns first |
| **IMS-034** | 🟠 MEDIUM | Large test ticket, complex scenarios | Break into smaller test cases, use test data builders |
| **IMS-066** | 🔴 CRITICAL | End-to-end validation, final blocker | Prepare test data early, automate as much as possible |

### Mitigation Strategies

**For IMS-004 (Biggest Blocker):**
1. Start immediately (highest priority)
2. Pair programming with 2 senior developers
3. Create proof-of-concept with 1-2 entities first
4. Code review before proceeding to dependent tickets
5. Document configuration patterns for team

**For Complex Mappings (IMS-027, IMS-028, IMS-032, IMS-033):**
1. Research NHibernate patterns for circular FKs and composite keys
2. Create unit tests before implementation
3. Test with small datasets first
4. Have dedicated testing tickets (IMS-035, IMS-036)

**For End-to-End Test (IMS-066):**
1. Prepare test data and scripts early
2. Automate test execution
3. Run incrementally as controller tests complete
4. Have rollback plan documented (IMS-068)

---

## Progress Tracking Metrics

### Completion Milestones

| Milestone | Tickets Complete | % Complete | Key Indicators |
|-----------|------------------|------------|----------------|
| **Foundation Ready** | 6 tickets | 9% | Can start mapping work |
| **Infrastructure Ready** | 10 tickets | 15% | Configuration layer functional |
| **Core Mappings Done** | 22 tickets | 32% | Can start CRUD operations |
| **All Mappings Done** | 33 tickets | 49% | Can start service testing |
| **Service Tests Done** | 47 tickets | 69% | Can start controller testing |
| **Controller Tests Done** | 57 tickets | 84% | Can start end-to-end testing |
| **End-to-End Passing** | 66 tickets | 97% | Migration complete, ready for production |
| **Migration Complete** | 68 tickets | 100% | Documentation and performance validated |

### Lead Indicators (Early Warning Signs)

**Green Flags (On Track):**
- ✅ IMS-004 completed within Week 1
- ✅ Configuration mappings (IMS-008-016) completed Week 2
- ✅ No major issues found in IMS-034 (order creation tests)
- ✅ IMS-066 (end-to-end) passing on first run

**Yellow Flags (At Risk):**
- ⚠️ IMS-004 taking >3 days
- ⚠️ Test failures in configuration entities (IMS-017)
- ⚠️ Circular FK issues in IMS-035 or IMS-036
- ⚠️ Performance degradation in IMS-051

**Red Flags (Blocked):**
- 🚨 IMS-004 fails code review or has architecture issues
- 🚨 Multiple test failures in IMS-034 (order creation)
- 🚨 Composite key mappings not working (IMS-032, IMS-033)
- 🚨 IMS-066 (end-to-end) fails with data corruption

---

## Team Assignment Recommendations

### Optimal Team Composition (8 people)

**Senior Developer 1 (Architect):**
- IMS-001, IMS-004 (critical path foundation)
- IMS-002, IMS-003 (complex HQL refactoring)
- Code review for all Complex/Very Complex tickets
- Architecture decisions and pattern guidance

**Senior Developer 2 (Database Specialist):**
- IMS-020, IMS-032, IMS-033 (complex mappings)
- IMS-027, IMS-028 (financial entity mappings)
- IMS-052, IMS-053 (database scripts)
- Database performance optimization

**Mid-Level Developer 1:**
- IMS-008, IMS-009, IMS-010 (configuration mappings)
- IMS-018, IMS-019 (core entity mappings)
- IMS-021 (product service refactoring)
- Code review for Medium complexity tickets

**Mid-Level Developer 2:**
- IMS-011, IMS-012, IMS-013 (configuration mappings)
- IMS-025, IMS-026 (transaction entity mappings)
- IMS-007 (controller toggle implementation)
- Assist with service layer integration

**Mid-Level Developer 3:**
- IMS-014, IMS-015, IMS-016 (configuration mappings)
- IMS-029, IMS-030, IMS-031 (payment/shipment mappings)
- IMS-005 (web.config setup)
- Assist with testing infrastructure

**QA Engineer 1 (Test Lead):**
- IMS-006 (test infrastructure setup)
- IMS-017 (configuration entity tests)
- IMS-034 (order creation tests) ← CRITICAL
- IMS-066 (end-to-end test) ← CRITICAL
- Test strategy and execution oversight

**QA Engineer 2:**
- IMS-022, IMS-023, IMS-024 (CRUD tests)
- IMS-037, IMS-038, IMS-039 (service tests)
- IMS-054-064 (controller tests)
- Test automation and CI/CD integration

**QA Engineer 3 (Performance):**
- IMS-047, IMS-048, IMS-049 (specialized tests)
- IMS-050, IMS-051 (performance baseline)
- IMS-065 (dashboard analytics)
- IMS-067 (performance under load)
- Performance monitoring and optimization

---

## Next Steps

1. **Review this dependency analysis** with the team
2. **Identify resource availability** (how many developers/QA?)
3. **Refine work sequence** based on team size
4. **Create sprint plan** (2-week sprints recommended)
5. **Set up project tracking** (JIRA, Azure DevOps, etc.)
6. **Begin Phase 1 work** (IMS-001, IMS-002, IMS-006)

---

**Navigation:**
- ← Previous: `phase2-01-tickets-detailed-INVENTORY.md`
- → Next: `phase2-03-testing-analysis-INVENTORY.md` (to be created)
- → Next: `phase2-04-work-sequence-INVENTORY.md` (to be created)
