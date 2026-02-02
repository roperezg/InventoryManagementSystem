# Testing Analysis: Inventory Management System (IMS) Domain
**Date:** February 2, 2026
**Domain:** Inventory Management System (IMS)
**Source:** Codebase scan at `/app/projects/InventoryManagementSystem-20260202032631146000/IMS`

---

## Executive Summary

**Total Controllers Found:** 20
**Test Projects Found:** 0 ❌ (None exist)
**Controllers Ready for Testing:** 20 ✅ (All will be migrated)
**Controllers Blocked:** 0 (All can be tested after respective mapping tickets complete)

**Key Finding:** No existing test infrastructure exists. All integration tests must be created from scratch. However, all 20 controllers follow consistent patterns, making test creation straightforward and highly parallelizable.

---

## Controller Testing Matrix

### Main Business Controllers (10)

| Controller | Namespace | Uses IMS Domain | Has Tests | Status | Blocked By | Complexity |
|------------|-----------|-----------------|-----------|--------|------------|------------|
| **ProductController** | IMS.WEB.Controllers.IMS | ✓ Yes (ProductService) | ✗ No | READY | IMS-020 (ProductMapPg), IMS-021 (SQL to HQL) | Medium |
| **CustomerController** | IMS.WEB.Controllers.IMS | ✓ Yes (CustomerService) | ✗ No | READY | IMS-018 (CustomerMapPg) | Simple |
| **VendorController** | IMS.WEB.Controllers.IMS | ✓ Yes (VendorService) | ✗ No | READY | IMS-019 (VendorMapPg) | Simple |
| **SalesOrderController** | IMS.WEB.Controllers.IMS | ✓ Yes (SalesOrderService) | ✗ No | READY | IMS-025 (SalesOrderMapPg), IMS-032 (SalesOrderLineMapPg) | Complex |
| **PurchaseOrderController** | IMS.WEB.Controllers.IMS | ✓ Yes (PurchaseOrderService) | ✗ No | READY | IMS-026 (PurchaseOrderMapPg), IMS-033 (PurchaseOrderLineMapPg) | Complex |
| **InvoiceController** | IMS.WEB.Controllers.IMS | ✓ Yes (InvoiceService) | ✗ No | READY | IMS-027 (InvoiceMapPg) | Medium |
| **BillController** | IMS.WEB.Controllers.IMS | ✓ Yes (BillService) | ✗ No | READY | IMS-028 (BillMapPg) | Medium |
| **ShipmentController** | IMS.WEB.Controllers.IMS | ✓ Yes (ShipmentService) | ✗ No | READY | IMS-029 (ShipmentMapPg) | Simple |
| **PaymentVoucherController** | IMS.WEB.Controllers.IMS | ✓ Yes (PaymentVoucherService) | ✗ No | READY | IMS-031 (PaymentVoucherMapPg) | Medium |
| **PaymentReceiveController** | IMS.WEB.Controllers.IMS | ✓ Yes (PaymentReceiveService) | ✗ No | READY | IMS-030 (PaymentReceivedMapPg) | Medium |

### Configuration Controllers (10)

| Controller | Namespace | Uses IMS Domain | Has Tests | Status | Blocked By | Complexity |
|------------|-----------|-----------------|-----------|--------|------------|------------|
| **ProductCategoryController** | IMS.WEB.Areas.Admin.Controllers | ✓ Yes (BaseConfigurationService) | ✗ No | READY | IMS-008 (ProductCategoryMapPg) | Simple |
| **UOMController** (UnitOfMeasurement) | IMS.WEB.Areas.Admin.Controllers | ✓ Yes (BaseConfigurationService) | ✗ No | READY | IMS-009 (UnitOfMeasurementMapPg) | Simple |
| **CustomerTypeController** | IMS.WEB.Areas.Admin.Controllers | ✓ Yes (BaseConfigurationService) | ✗ No | READY | IMS-010 (CustomerTypeMapPg) | Simple |
| **VendorTypeController** | IMS.WEB.Areas.Admin.Controllers | ✓ Yes (BaseConfigurationService) | ✗ No | READY | IMS-011 (VendorTypeMapPg) | Simple |
| **BillTypeController** | IMS.WEB.Areas.Admin.Controllers | ✓ Yes (BaseConfigurationService) | ✗ No | READY | IMS-012 (BillTypeMapPg) | Simple |
| **InvoiceTypeController** | IMS.WEB.Areas.Admin.Controllers | ✓ Yes (BaseConfigurationService) | ✗ No | READY | IMS-013 (InvoiceTypeMapPg) | Simple |
| **PaymentTypeController** | IMS.WEB.Areas.Admin.Controllers | ✓ Yes (BaseConfigurationService) | ✗ No | READY | IMS-014 (PaymentTypeMapPg) | Simple |
| **ShipmentTypeController** | IMS.WEB.Areas.Admin.Controllers | ✓ Yes (BaseConfigurationService) | ✗ No | READY | IMS-015 (ShipmentTypeMapPg) | Simple |
| **CashBankController** | IMS.WEB.Areas.Admin.Controllers | ✓ Yes (BaseConfigurationService) | ✗ No | READY | IMS-016 (CashBankMapPg) | Simple |
| **BaseConfigurationController<TEntity>** | IMS.WEB.Areas.Admin.Controllers.BaseControllers | ✓ Yes (Generic) | ✗ No | READY | IMS-017 (All config mappings) | Simple |

---

## Testing Summary by Status

### Ready for PostgreSQL Testing (20 controllers) ✅

All 20 controllers are ready for PostgreSQL testing once their respective mapping tickets are completed. No controllers are blocked by external dependencies or missing infrastructure (beyond the mappings themselves).

---

#### 1. ProductController
**File:** `/IMS/IMS.WEB/Controllers/IMS/ProductController.cs`
**Service:** ProductService
**Session Factory:** `NHibernateConfig.OpenSession()` (line 31, 54, 73, 92, 112, 129, 149, 168)

**Existing Tests:** None
**Test Creation Complexity:** **Medium**
**Dependencies:**
- **Blocked By:** IMS-020 (ProductMapPg), IMS-021 (ProductService.GetCategoryBasedProductsCount SQL to HQL)
- **Can Start Testing After:** IMS-037 (ProductService integration tests complete)

**Endpoints to Test:**
- DataSource (Grid data with filtering/sorting/paging)
- GetProductById (Single product retrieval)
- DropDownList (Dropdown data)
- Insert (Create new product)
- Update (Update existing product)
- UpdateRank (Reordering)
- GetCategoryBasedProductsCount (Analytics query - **CRITICAL: Raw SQL converted to HQL**)
- Delete (Soft delete)

**Critical Test Scenarios:**
- ✓ Grid operations (filtering, sorting, paging)
- ✓ GetCategoryBasedProductsCount (analytics query that was raw SQL) - Verify results match SQL Server baseline
- ✓ Rank updates (uses BaseDao.UpdateRank which was refactored from raw SQL)
- ✓ Product creation with foreign keys (ProductCategoryId, UnitOfMeasurementId)

---

#### 2. CustomerController
**File:** `/IMS/IMS.WEB/Controllers/IMS/CustomerController.cs`
**Service:** CustomerService
**Session Factory:** `NHibernateConfig.OpenSession()` (line 31, 54, 72, 89, 106, 124)

**Existing Tests:** None
**Test Creation Complexity:** **Simple**
**Dependencies:**
- **Blocked By:** IMS-018 (CustomerMapPg)
- **Can Start Testing After:** IMS-038 (CustomerService integration tests complete)

**Endpoints to Test:**
- DataSource (Grid data)
- DropDownList (Dropdown data)
- Insert (Create new customer)
- Update (Update existing customer)
- UpdateRank (Reordering)
- Delete (Soft delete)

**Critical Test Scenarios:**
- ✓ CRUD operations with CustomerType foreign key
- ✓ Grid operations (filtering, sorting, paging)
- ✓ Rank updates

---

#### 3. VendorController
**File:** `/IMS/IMS.WEB/Controllers/IMS/VendorController.cs`
**Service:** VendorService
**Session Factory:** `NHibernateConfig.OpenSession()`

**Existing Tests:** None
**Test Creation Complexity:** **Simple**
**Dependencies:**
- **Blocked By:** IMS-019 (VendorMapPg)
- **Can Start Testing After:** IMS-039 (VendorService integration tests complete)

**Endpoints to Test:**
- DataSource (Grid data)
- DropDownList (Dropdown data)
- Insert (Create new vendor)
- Update (Update existing vendor)
- UpdateRank (Reordering)
- Delete (Soft delete)

**Critical Test Scenarios:**
- ✓ CRUD operations with VendorType foreign key
- ✓ Grid operations
- ✓ Rank updates

---

#### 4. SalesOrderController
**File:** `/IMS/IMS.WEB/Controllers/IMS/SalesOrderController.cs`
**Service:** SalesOrderService
**Session Factory:** `NHibernateConfig.OpenSession()` (line 31, 55, 75, 95, 114, 133, 153, 173, 192)

**Existing Tests:** None
**Test Creation Complexity:** **Complex**
**Dependencies:**
- **Blocked By:** IMS-025 (SalesOrderMapPg), IMS-032 (SalesOrderLineMapPg - composite key), IMS-018 (CustomerMapPg), IMS-020 (ProductMapPg)
- **Can Start Testing After:** IMS-040 (SalesOrderService integration tests complete)

**Endpoints to Test:**
- DataSource (Grid data)
- DropDownList (Dropdown data)
- GetMonthlyTotalSales (Analytics query)
- Insert (Create new sales order - **CRITICAL: Creates SalesOrderLine records with composite key**)
- Create (Alternative create endpoint)
- Update (Update existing sales order - **CRITICAL: May update SalesOrderLine records**)
- UpdateRank (Reordering)
- Archive (Archive order)
- Delete (Soft delete)

**Critical Test Scenarios:**
- ✓ SalesOrder creation with SalesOrderLine items (composite key: SalesOrderId + ProductId)
- ✓ Cross-entity updates: SalesOrderService.Create updates Product.StockQuantity
- ✓ Transaction rollback testing (if stock update fails, order should rollback)
- ✓ GetMonthlyTotalSales analytics query
- ✓ Circular FK resolution: SalesOrder ↔ Invoice (nullable FK)
- ✓ Cascading behavior: Deleting SalesOrder should handle SalesOrderLine records correctly

---

#### 5. PurchaseOrderController
**File:** `/IMS/IMS.WEB/Controllers/IMS/PurchaseOrderController.cs`
**Service:** PurchaseOrderService
**Session Factory:** `NHibernateConfig.OpenSession()`

**Existing Tests:** None
**Test Creation Complexity:** **Complex**
**Dependencies:**
- **Blocked By:** IMS-026 (PurchaseOrderMapPg), IMS-033 (PurchaseOrderLineMapPg - composite key), IMS-019 (VendorMapPg), IMS-020 (ProductMapPg)
- **Can Start Testing After:** IMS-041 (PurchaseOrderService integration tests complete)

**Endpoints to Test:**
- DataSource (Grid data)
- DropDownList (Dropdown data)
- Insert (Create new purchase order - **CRITICAL: Creates PurchaseOrderLine records with composite key**)
- Create (Alternative create endpoint)
- Update (Update existing purchase order - **CRITICAL: May update PurchaseOrderLine records**)
- UpdateRank (Reordering)
- Archive (Archive order)
- Delete (Soft delete)

**Critical Test Scenarios:**
- ✓ PurchaseOrder creation with PurchaseOrderLine items (composite key: PurchaseOrderId + ProductId)
- ✓ Cross-entity updates: PurchaseOrderService may update Product.StockQuantity
- ✓ Transaction rollback testing
- ✓ Circular FK resolution: PurchaseOrder ↔ Bill (nullable FK)
- ✓ Cascading behavior: Deleting PurchaseOrder should handle PurchaseOrderLine records correctly

---

#### 6. InvoiceController
**File:** `/IMS/IMS.WEB/Controllers/IMS/InvoiceController.cs`
**Service:** InvoiceService
**Session Factory:** `NHibernateConfig.OpenSession()` (line 30, 54, 72, 92, 111, 131)

**Existing Tests:** None
**Test Creation Complexity:** **Medium**
**Dependencies:**
- **Blocked By:** IMS-027 (InvoiceMapPg), IMS-025 (SalesOrderMapPg), IMS-013 (InvoiceTypeMapPg)
- **Can Start Testing After:** IMS-042 (InvoiceService integration tests complete)

**Endpoints to Test:**
- DataSource (Grid data)
- DropDownList (Dropdown data)
- Insert (Create new invoice)
- Update (Update existing invoice)
- UpdateRank (Reordering)
- Delete (Soft delete)

**Critical Test Scenarios:**
- ✓ Invoice creation with foreign keys (SalesOrderId, InvoiceTypeId)
- ✓ Circular FK resolution: Invoice ↔ SalesOrder (SalesOrder.InvoiceId is nullable)
- ✓ Grid operations

---

#### 7. BillController
**File:** `/IMS/IMS.WEB/Controllers/IMS/BillController.cs`
**Service:** BillService
**Session Factory:** `NHibernateConfig.OpenSession()`

**Existing Tests:** None
**Test Creation Complexity:** **Medium**
**Dependencies:**
- **Blocked By:** IMS-028 (BillMapPg), IMS-026 (PurchaseOrderMapPg), IMS-012 (BillTypeMapPg)
- **Can Start Testing After:** IMS-043 (BillService integration tests complete)

**Endpoints to Test:**
- DataSource (Grid data)
- DropDownList (Dropdown data)
- Insert (Create new bill)
- Update (Update existing bill)
- UpdateRank (Reordering)
- Delete (Soft delete)

**Critical Test Scenarios:**
- ✓ Bill creation with foreign keys (PurchaseOrderId, BillTypeId)
- ✓ Circular FK resolution: Bill ↔ PurchaseOrder (PurchaseOrder.BillId is nullable)
- ✓ Grid operations

---

#### 8. ShipmentController
**File:** `/IMS/IMS.WEB/Controllers/IMS/ShipmentController.cs`
**Service:** ShipmentService
**Session Factory:** `NHibernateConfig.OpenSession()`

**Existing Tests:** None
**Test Creation Complexity:** **Simple**
**Dependencies:**
- **Blocked By:** IMS-029 (ShipmentMapPg), IMS-025 (SalesOrderMapPg), IMS-015 (ShipmentTypeMapPg)
- **Can Start Testing After:** IMS-044 (ShipmentService integration tests complete)

**Endpoints to Test:**
- DataSource (Grid data)
- DropDownList (Dropdown data)
- Insert (Create new shipment)
- Update (Update existing shipment)
- UpdateRank (Reordering)
- Delete (Soft delete)

**Critical Test Scenarios:**
- ✓ Shipment creation with foreign keys (SalesOrderId, ShipmentTypeId)
- ✓ CRUD operations
- ✓ Grid operations

---

#### 9. PaymentVoucherController
**File:** `/IMS/IMS.WEB/Controllers/IMS/PaymentVoucherController.cs`
**Service:** PaymentVoucherService
**Session Factory:** `NHibernateConfig.OpenSession()` (line 31, 54, 73, 92, 111, 132)

**Existing Tests:** None
**Test Creation Complexity:** **Medium**
**Dependencies:**
- **Blocked By:** IMS-031 (PaymentVoucherMapPg), IMS-028 (BillMapPg), IMS-014 (PaymentTypeMapPg), IMS-016 (CashBankMapPg)
- **Can Start Testing After:** IMS-045 (PaymentVoucherService integration tests complete)

**Endpoints to Test:**
- DataSource (Grid data)
- Insert (Create new payment voucher)
- Create (Alternative create endpoint)
- Update (Update existing payment voucher)
- UpdateRank (Reordering)
- Delete (Soft delete)

**Critical Test Scenarios:**
- ✓ PaymentVoucher creation with multiple foreign keys (BillId, PaymentTypeId, CashBankId)
- ✓ CRUD operations
- ✓ Grid operations

---

#### 10. PaymentReceiveController
**File:** `/IMS/IMS.WEB/Controllers/IMS/PaymentReceiveController.cs`
**Service:** PaymentReceiveService
**Session Factory:** `NHibernateConfig.OpenSession()`

**Existing Tests:** None
**Test Creation Complexity:** **Medium**
**Dependencies:**
- **Blocked By:** IMS-030 (PaymentReceivedMapPg), IMS-027 (InvoiceMapPg), IMS-014 (PaymentTypeMapPg)
- **Can Start Testing After:** IMS-046 (PaymentReceiveService integration tests complete)

**Endpoints to Test:**
- DataSource (Grid data)
- Insert (Create new payment received)
- Create (Alternative create endpoint)
- Update (Update existing payment received)
- UpdateRank (Reordering)
- Delete (Soft delete)

**Critical Test Scenarios:**
- ✓ PaymentReceived creation with foreign keys (InvoiceId, PaymentTypeId)
- ✓ CRUD operations
- ✓ Grid operations

---

#### 11-20. Configuration Controllers (9 + 1 Base)

All 10 configuration controllers follow **identical patterns** through `BaseConfigurationController<TEntity>`.

**Files:**
- `/IMS/IMS.WEB/Areas/Admin/Controllers/ProductCategoryController.cs`
- `/IMS/IMS.WEB/Areas/Admin/Controllers/UOMController.cs`
- `/IMS/IMS.WEB/Areas/Admin/Controllers/CustomerTypeController.cs`
- `/IMS/IMS.WEB/Areas/Admin/Controllers/VendorTypeController.cs`
- `/IMS/IMS.WEB/Areas/Admin/Controllers/BillTypeController.cs`
- `/IMS/IMS.WEB/Areas/Admin/Controllers/InvoiceTypeController.cs`
- `/IMS/IMS.WEB/Areas/Admin/Controllers/PaymentTypeController.cs`
- `/IMS/IMS.WEB/Areas/Admin/Controllers/ShipmentTypeController.cs`
- `/IMS/IMS.WEB/Areas/Admin/Controllers/CashBankController.cs`

**Base Controller:** `/IMS/IMS.WEB/Areas/Admin/Controllers/BaseControllers/BaseConfigurationController.cs`

**Service:** BaseConfigurationService<ConfigurationDto, ConfigurationFormData, TEntity>
**Session Factory:** `NHibernateConfig.OpenSession()` (line 26, 40, 53, 83, 111, 134)

**Existing Tests:** None
**Test Creation Complexity:** **Simple** (All follow identical pattern)
**Dependencies:**
- **Blocked By:** Respective *MapPg files (IMS-008 through IMS-016)
- **Can Start Testing After:** IMS-017 (Configuration entities integration tests complete)

**Common Endpoints for All Configuration Controllers:**
- DataSource (Grid data)
- DropDownList (Dropdown data)
- GetAll (Retrieve all configuration records)
- Create (Create new configuration)
- Edit (Update existing configuration)
- Delete (Delete configuration)

**Critical Test Scenarios (Same for All):**
- ✓ CRUD operations (Create, Read, Update, Delete)
- ✓ DropDownList retrieval
- ✓ Validation (Name/Description required fields)
- ✓ Duplicate name detection

**Testing Strategy:**
Since all 9 configuration controllers inherit from `BaseConfigurationController<TEntity>`, we can:
1. Create a **generic test base class** that tests `BaseConfigurationController<TEntity>`
2. Create 9 concrete test classes (one per configuration entity) that inherit from the base test class
3. This reduces test code duplication significantly

---

## Session Factory Pattern Analysis

**Current Implementation:**
All controllers use `NHibernateConfig.OpenSession()` which returns SQL Server sessions via `FluentNhibernateConfiguration.cs`.

**File:** `/IMS/IMS.Services/Helpers/FluentNhibernateConfiguration.cs` (lines 56-59)
```csharp
public static ISession OpenSession()
{
    return SessionFactory.OpenSession();
}
```

**SQL Server Configuration (Current):**
- Connection String: `ConfigurationManager.ConnectionStrings["DefaultConnection"]` (line 20)
- Database: `MsSqlConfiguration.MsSql2012` (line 28)
- Mappings: `FluentMappings.AddFromAssemblyOf<PaymentTypeMap>()` (line 31)

**PostgreSQL Configuration (Target):**
- Will be implemented in `FluentNhibernateConfigurationPg.cs` (Ticket IMS-004)
- Connection String: `ConfigurationManager.ConnectionStrings["PgConnectionString"]`
- Database: `PostgreSQLConfiguration.Standard`
- Mappings: `FluentMappings.AddFromAssemblyOf<PaymentTypeMapPg>()`

**Migration Impact:**
- **Ticket IMS-007** will update all controllers to select session factory based on `EnablePostgres` toggle
- **Pattern:**
```csharp
var enablePostgres = ConfigurationManager.AppSettings["EnablePostgres"] == "true";
var session = enablePostgres
    ? FluentNhibernateConfigurationPg.OpenSession()
    : NHibernateConfig.OpenSession();
```

---

## Testing Tickets

### Test Infrastructure Setup

#### IMS-006: Create IMS.Dao.Tests project with NUnit infrastructure
**Already Exists in Ticket Summary** ✅

---

### Service Layer Testing Tickets

#### IMS-017: Create integration tests for configuration entities
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-008 through IMS-016 (All configuration *MapPg files)

---

#### IMS-022: Create integration tests for Customer CRUD operations
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-018 (CustomerMapPg)

---

#### IMS-023: Create integration tests for Vendor CRUD operations
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-019 (VendorMapPg)

---

#### IMS-024: Create integration tests for Product CRUD operations
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-020 (ProductMapPg)

---

#### IMS-034: Create integration tests for order creation flows
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-032 (SalesOrderLineMapPg), IMS-033 (PurchaseOrderLineMapPg)

---

#### IMS-037: Create integration tests for ProductService
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-021 (ProductService.GetCategoryBasedProductsCount HQL refactor)

---

#### IMS-038: Create integration tests for CustomerService
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-022

---

#### IMS-039: Create integration tests for VendorService
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-023

---

#### IMS-040: Create integration tests for SalesOrderService
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-034

---

#### IMS-041: Create integration tests for PurchaseOrderService
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-034

---

#### IMS-042: Create integration tests for InvoiceService
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-027 (InvoiceMapPg)

---

#### IMS-043: Create integration tests for BillService
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-028 (BillMapPg)

---

#### IMS-044: Create integration tests for ShipmentService
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-029 (ShipmentMapPg)

---

#### IMS-045: Create integration tests for PaymentVoucherService
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-031 (PaymentVoucherMapPg)

---

#### IMS-046: Create integration tests for PaymentReceiveService
**Already Exists in Ticket Summary** ✅
**Dependencies:** IMS-030 (PaymentReceivedMapPg)

---

### Controller Testing Tickets

All controller testing tickets (IMS-054 through IMS-064) **already exist** in the ticket summary. These tickets will test controller endpoints with PostgreSQL backend after respective service integration tests are complete.

---

### Additional Testing Tickets

#### IMS-TEST-001: Create BaseConfigurationControllerTests<TEntity> generic test class
**Size:** Medium
**Complexity:** Medium
**Dependencies:** IMS-017 (Configuration entities integration tests)

**Description:**
Create a generic base test class for testing all configuration controllers, reducing test code duplication.

**Files to Create:**
- `/IMS.WEB.Tests/Controllers/Admin/BaseConfigurationControllerTests.cs` (Generic test base class)
- `/IMS.WEB.Tests/Controllers/Admin/ProductCategoryControllerTests.cs` (Inherits from base)
- `/IMS.WEB.Tests/Controllers/Admin/UOMControllerTests.cs` (Inherits from base)
- *(Repeat for all 9 configuration controllers)*

**Acceptance Criteria:**
- [ ] Generic test base class created
- [ ] All 9 configuration controller test classes created (inheriting from base)
- [ ] All CRUD operations tested
- [ ] DropDownList endpoint tested
- [ ] Validation tested
- [ ] All tests passing with PostgreSQL

**Testing Required:**
- [ ] Unit tests for base test class
- [ ] Integration tests for all 9 configuration controllers

---

#### IMS-TEST-002: Test session factory toggle between SQL Server and PostgreSQL
**Size:** Small
**Complexity:** Medium
**Dependencies:** IMS-007 (Controllers updated to use EnablePostgres toggle)

**Description:**
Verify that all controllers correctly switch between SQL Server and PostgreSQL session factories based on the `EnablePostgres` toggle.

**Files to Test:**
- All 20 controllers

**Acceptance Criteria:**
- [ ] With `EnablePostgres=false`, all controllers use SQL Server session factory
- [ ] With `EnablePostgres=true`, all controllers use PostgreSQL session factory
- [ ] Toggle switch does not break existing SQL Server functionality
- [ ] Toggle switch correctly uses PostgreSQL mappings when enabled

**Testing Required:**
- [ ] Integration tests with `EnablePostgres=false` (SQL Server baseline)
- [ ] Integration tests with `EnablePostgres=true` (PostgreSQL target)
- [ ] Verify data consistency between both backends

---

#### IMS-TEST-003: Verify circular FK resolution in controllers
**Size:** Medium
**Complexity:** Complex
**Dependencies:** IMS-035 (SalesOrder ↔ Invoice circular FK tests), IMS-036 (PurchaseOrder ↔ Bill circular FK tests)

**Description:**
Test controller endpoints that involve circular foreign key relationships to ensure correct behavior.

**Files to Test:**
- `/IMS/IMS.WEB/Controllers/IMS/SalesOrderController.cs`
- `/IMS/IMS.WEB/Controllers/IMS/InvoiceController.cs`
- `/IMS/IMS.WEB/Controllers/IMS/PurchaseOrderController.cs`
- `/IMS/IMS.WEB/Controllers/IMS/BillController.cs`

**Acceptance Criteria:**
- [ ] SalesOrder can be created without Invoice (InvoiceId is nullable)
- [ ] Invoice can be created and linked to existing SalesOrder
- [ ] Updating SalesOrder.InvoiceId correctly links to Invoice
- [ ] PurchaseOrder can be created without Bill (BillId is nullable)
- [ ] Bill can be created and linked to existing PurchaseOrder
- [ ] Updating PurchaseOrder.BillId correctly links to Bill

**Testing Required:**
- [ ] Integration tests for order creation workflow
- [ ] Integration tests for invoice/bill linking workflow
- [ ] Verify FK constraint behavior

---

## Testing Summary

### Testing Tickets (NEW - Added to Ticket List)

```
IMS-TEST-001 | Create BaseConfigurationControllerTests generic test class | Medium | Medium | NO | IMS-017
IMS-TEST-002 | Test session factory toggle between SQL Server and PostgreSQL | Small | Medium | NO | IMS-007
IMS-TEST-003 | Verify circular FK resolution in controllers | Medium | Complex | NO | IMS-035, IMS-036
```

### Total Testing Work

| Category | Count | Total Complexity |
|----------|-------|------------------|
| **Service Integration Tests** | 14 tickets | 6 Simple, 5 Medium, 3 Complex |
| **Controller Endpoint Tests** | 11 tickets | 4 Simple, 6 Medium, 1 Complex |
| **Additional Testing** | 3 tickets | 2 Medium, 1 Small |
| **Total Testing Tickets** | 28 tickets | ~30-40% of total migration effort |

---

## Critical Test Scenarios by Category

### 1. Composite Key Testing
**Complexity:** Very Complex
**Controllers:** SalesOrderController, PurchaseOrderController
**Tickets:** IMS-034, IMS-040, IMS-041, IMS-058, IMS-059

**Test Scenarios:**
- ✓ Create SalesOrder with multiple SalesOrderLine items (composite key: SalesOrderId + ProductId)
- ✓ Update SalesOrder and modify SalesOrderLine items
- ✓ Delete SalesOrder and verify cascading delete of SalesOrderLine items
- ✓ Attempt to create duplicate SalesOrderLine (same SalesOrderId + ProductId) - should fail
- ✓ Query SalesOrderLine by composite key
- *(Same scenarios for PurchaseOrder + PurchaseOrderLine)*

---

### 2. Cross-Entity Operations Testing
**Complexity:** Complex
**Controllers:** SalesOrderController
**Tickets:** IMS-048, IMS-058

**Test Scenarios:**
- ✓ Create SalesOrder → Verify Product.StockQuantity decremented
- ✓ Update SalesOrder quantity → Verify Product.StockQuantity adjusted
- ✓ Delete SalesOrder → Verify Product.StockQuantity restored
- ✓ Transaction rollback: If Product stock update fails, SalesOrder creation should rollback

---

### 3. Rank Update Testing
**Complexity:** Medium
**Controllers:** All 10 main controllers
**Tickets:** IMS-049, IMS-002, IMS-003

**Test Scenarios:**
- ✓ UpdateRank endpoint correctly reorders entities
- ✓ Verify BaseDao.UpdateRank() HQL refactoring works correctly (was raw SQL)
- ✓ Verify BaseDao.UpdateRankOnDelete() HQL refactoring works correctly (was raw SQL)
- ✓ Test rank updates with PostgreSQL (verify HQL works on both SQL Server and PostgreSQL)

---

### 4. Analytics Query Testing
**Complexity:** Complex
**Controllers:** ProductController, SalesOrderController
**Tickets:** IMS-021, IMS-037, IMS-055, IMS-065

**Test Scenarios:**
- ✓ ProductController.GetCategoryBasedProductsCount() - Verify results match SQL Server baseline
- ✓ SalesOrderController.GetMonthlyTotalSales() - Verify results match SQL Server baseline
- ✓ Test analytics queries with large datasets (performance comparison)
- ✓ Verify HQL/LINQ conversions produce identical results to raw SQL

---

### 5. Grid Operations Testing
**Complexity:** Medium
**Controllers:** All 20 controllers
**Tickets:** IMS-050

**Test Scenarios:**
- ✓ DataSource endpoint with filtering (WHERE clause)
- ✓ DataSource endpoint with sorting (ORDER BY clause)
- ✓ DataSource endpoint with paging (LIMIT/OFFSET)
- ✓ DataSource endpoint with combined filtering, sorting, and paging
- ✓ Verify results match SQL Server baseline

---

### 6. Circular FK Testing
**Complexity:** Complex
**Controllers:** SalesOrderController ↔ InvoiceController, PurchaseOrderController ↔ BillController
**Tickets:** IMS-035, IMS-036, IMS-TEST-003

**Test Scenarios:**
- ✓ Create SalesOrder without Invoice (InvoiceId = null)
- ✓ Create Invoice and link to existing SalesOrder
- ✓ Update SalesOrder.InvoiceId to link to Invoice
- ✓ Delete Invoice → Verify SalesOrder.InvoiceId set to null (not cascading delete)
- *(Same scenarios for PurchaseOrder ↔ Bill)*

---

## Test Project Structure

### Recommended Directory Structure

```
IMS.Dao.Tests/
├── BaseDao/
│   ├── BaseDaoTests.cs (Generic CRUD tests)
│   ├── BaseDaoRankTests.cs (UpdateRank, UpdateRankOnDelete tests)
│   └── BaseDaoGridTests.cs (GetAll with DataRequest tests)
├── Mappings/
│   ├── Configuration/
│   │   ├── ProductCategoryMapPgTests.cs
│   │   ├── UnitOfMeasurementMapPgTests.cs
│   │   └── ... (9 configuration entity tests)
│   └── CoreEntities/
│       ├── ProductMapPgTests.cs
│       ├── CustomerMapPgTests.cs
│       ├── VendorMapPgTests.cs
│       ├── SalesOrderMapPgTests.cs
│       ├── PurchaseOrderMapPgTests.cs
│       ├── SalesOrderLineMapPgTests.cs (Composite key tests)
│       ├── PurchaseOrderLineMapPgTests.cs (Composite key tests)
│       └── ... (All 22 entity tests)
└── Helpers/
    └── TestDataBuilder.cs (Builder pattern for test data)

IMS.Services.Tests/
├── BaseServices/
│   ├── BaseSecondaryServiceTests.cs (Generic service tests)
│   └── BaseConfigurationServiceTests.cs (Configuration service tests)
└── SecondaryServices/
    ├── ProductServiceTests.cs
    ├── CustomerServiceTests.cs
    ├── VendorServiceTests.cs
    ├── SalesOrderServiceTests.cs (Cross-entity tests)
    ├── PurchaseOrderServiceTests.cs
    └── ... (All 10 service tests)

IMS.WEB.Tests/
├── Controllers/
│   ├── IMS/
│   │   ├── ProductControllerTests.cs
│   │   ├── CustomerControllerTests.cs
│   │   ├── VendorControllerTests.cs
│   │   ├── SalesOrderControllerTests.cs
│   │   ├── PurchaseOrderControllerTests.cs
│   │   └── ... (All 10 main controller tests)
│   └── Admin/
│       ├── BaseConfigurationControllerTests.cs (Generic test base)
│       ├── ProductCategoryControllerTests.cs
│       ├── UOMControllerTests.cs
│       └── ... (All 9 config controller tests)
└── Helpers/
    └── ControllerTestHelper.cs (Mock session, mock user, etc.)
```

---

## Test Execution Strategy

### Phase 1: Foundation Testing
**Duration:** Week 1
**Tickets:** IMS-006 (Test project setup)

**Deliverables:**
- [ ] IMS.Dao.Tests project created
- [ ] NUnit 3.x installed
- [ ] Test data builder infrastructure created
- [ ] PostgreSQL test database setup
- [ ] Test connection strings configured

---

### Phase 2: DAO & Mapping Testing
**Duration:** Week 2-3
**Tickets:** IMS-017 (Configuration entities), IMS-022 (Customer), IMS-023 (Vendor), IMS-024 (Product)

**Deliverables:**
- [ ] BaseDao tests passing (all CRUD methods)
- [ ] All 9 configuration entity mapping tests passing
- [ ] Customer, Vendor, Product mapping tests passing
- [ ] Rank update tests passing (verifying HQL refactoring)

---

### Phase 3: Service Layer Testing
**Duration:** Week 4-5
**Tickets:** IMS-037 through IMS-046 (All service tests)

**Deliverables:**
- [ ] All 10 secondary services tested
- [ ] Cross-entity operation tests passing (SalesOrderService → Product stock)
- [ ] Transaction management tests passing
- [ ] Analytics query tests passing (GetCategoryBasedProductsCount, GetMonthlyTotalSales)

---

### Phase 4: Controller Testing
**Duration:** Week 6
**Tickets:** IMS-054 through IMS-064 (All controller tests), IMS-TEST-001, IMS-TEST-002, IMS-TEST-003

**Deliverables:**
- [ ] All 20 controllers tested with PostgreSQL backend
- [ ] Session factory toggle tested (EnablePostgres)
- [ ] Circular FK resolution tested
- [ ] Grid operations tested across all controllers

---

### Phase 5: End-to-End Testing
**Duration:** Week 7
**Tickets:** IMS-066 (End-to-end test), IMS-067 (Performance testing)

**Deliverables:**
- [ ] Full order lifecycle test (create order → invoice → payment → shipment)
- [ ] Performance benchmarks (SQL Server vs PostgreSQL)
- [ ] Load testing under simulated production conditions

---

## Blocked Controllers (None)

**Status:** ✅ **No controllers are blocked**

All 20 controllers will be migrated as part of the INVENTORY domain migration. There are no external dependencies or missing infrastructure beyond the mappings and services that are already part of the migration plan.

---

## No Testing Required (Controllers Not in Scope)

The following controllers are **not part of the IMS domain migration** and do not require testing:

| Controller | Reason |
|------------|--------|
| **HomeController** | ASP.NET MVC default controller, no database access |
| **AccountController** | Uses ASP.NET Identity (Entity Framework), separate from NHibernate |
| **ManageController** | Uses ASP.NET Identity (Entity Framework), separate from NHibernate |

---

## Key Observations

### 1. No Existing Tests
**Impact:** All tests must be created from scratch. However, consistent controller patterns make test creation straightforward.

**Recommendation:** Create generic test base classes to reduce duplication.

---

### 2. Consistent Session Factory Pattern
**Impact:** All controllers use `NHibernateConfig.OpenSession()`, making it easy to implement the `EnablePostgres` toggle in one place (Ticket IMS-007).

**Recommendation:** Test the toggle behavior thoroughly with integration tests (IMS-TEST-002).

---

### 3. Configuration Controllers Follow Identical Pattern
**Impact:** All 9 configuration controllers inherit from `BaseConfigurationController<TEntity>`, reducing test complexity.

**Recommendation:** Create a generic test base class that tests `BaseConfigurationController<TEntity>` once, then create 9 simple test classes that inherit from the base (IMS-TEST-001).

---

### 4. Critical Testing Areas
**High-Risk Components:**
1. **Composite Key Mappings** (SalesOrderLine, PurchaseOrderLine) - Most complex NHibernate feature
2. **Cross-Entity Operations** (SalesOrderService updating Product.StockQuantity) - Requires transaction testing
3. **Circular FKs** (SalesOrder ↔ Invoice, PurchaseOrder ↔ Bill) - Tricky FK resolution
4. **Raw SQL Conversions** (ProductService.GetCategoryBasedProductsCount, BaseDao.UpdateRank) - Must verify HQL produces identical results

**Recommendation:** Prioritize testing these high-risk areas early in Phase 3-4.

---

### 5. Testing Parallelization Opportunities
**High Parallelization:**
- All 9 configuration controller tests (identical pattern)
- All 10 main controller tests (independent)
- All service tests (independent)

**Sequential Dependencies:**
- Service tests must complete before controller tests
- Mapping tests must complete before service tests
- Foundation infrastructure (IMS-006) must complete first

**Recommendation:** Assign 2-3 developers to testing work:
- Developer 1: BaseDao tests + Complex entity tests (SalesOrder, PurchaseOrder)
- Developer 2: Configuration entity tests + Simple entity tests (Customer, Vendor, Product)
- Developer 3: Service tests + Controller tests

---

## Next Steps

1. **Review this testing analysis** with QA lead and development team
2. **Create test project structure** (IMS-006) - Week 1
3. **Establish test data fixtures** and builder pattern infrastructure
4. **Assign testing tickets** to developers based on complexity
5. **Set up CI/CD pipeline** to run tests automatically on PR
6. **Define test coverage goals** (target: 80%+ for all services, 100% for critical paths)
7. **Create testing documentation** with examples and patterns

---

**Document Version:** 1.0
**Last Updated:** February 2, 2026
**Author:** Claude Code (Autonomous Agent)
**Status:** Ready for Review
