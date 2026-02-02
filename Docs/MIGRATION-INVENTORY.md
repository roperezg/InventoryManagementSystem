# Inventory Management System (IMS) PostgreSQL Migration Plan

**Date:** February 2, 2026
**Domain:** Inventory Management System (IMS)
**Dependencies:** None (self-contained system)
**Priority:** HIGH (foundational business system)

---

## 1. Overview

### 1.1 Domain Description

The Inventory Management System (IMS) is a comprehensive business application for managing products, customers, vendors, orders (sales and purchase), invoices, bills, payments, and shipments. It follows a clean N-tier architecture with:
- **Entity Layer** (IMS.BusinessModel): 22 business entities + 9 configuration entities
- **Data Access Layer** (IMS.Dao): NHibernate mappings and BaseDao
- **Service Layer** (IMS.Services): 10 secondary services + 2 base service classes
- **Presentation Layer** (IMS.WEB): ASP.NET MVC with 20 controllers

The system handles:
- **Product Management**: Catalog, categories, inventory tracking
- **Customer/Vendor Management**: Relationship management
- **Order Processing**: Sales orders, purchase orders, line items
- **Financial Documents**: Invoices, bills, payments, shipments
- **Configuration**: Reference data and system settings

### 1.2 Migration Rationale

This migration is required to:
1. **Modernize infrastructure** by moving from SQL Server 2012 to PostgreSQL 15
2. **Reduce licensing costs** by eliminating SQL Server dependencies
3. **Improve cross-platform compatibility** for deployment flexibility
4. **Leverage open-source ecosystem** for future enhancements

### 1.3 Scope

This document covers migration of:
- **22 Core Business Entities** (Product, Customer, Vendor, Orders, Invoices, Bills, Payments, Shipments)
- **9 Configuration Entities** (ProductCategory, CustomerType, VendorType, etc.)
- **23 NHibernate Mapping Files** (FluentNHibernate mappings)
- **12 Service Classes** (10 secondary services + 2 base services)
- **21 Controllers** (10 main + 10 configuration + 1 base)
- **1 Base DAO** (Generic repository with 15+ CRUD methods)
- **Infrastructure Components** (Session factory, connection management)

**Estimated Lines of Code:** ~8,000-10,000 LOC

### 1.4 Out of Scope

- **ASP.NET Identity authentication** (uses Entity Framework, separate from NHibernate)
- **Frontend UI changes** (Angular/JavaScript remains unchanged)
- **Business logic changes** (behavior remains identical)
- **Database schema changes** (table structures remain identical)

---

## 2. Component Inventory

### 2.1 Data Access Layer

| Component | File Path | Lines | Complexity | Dependencies |
|-----------|-----------|-------|------------|--------------|
| **IBaseDao<TEntity>** | `/IMS.Dao/BaseDao/BaseDao.cs` | 282 | **Complex** | NHibernate ISession |
| **BaseDao<TEntity>** | `/IMS.Dao/BaseDao/BaseDao.cs` | 282 | **Complex** | NHibernate ISession, IBaseEntity |
| **FluentNhibernateConfiguration** | `/IMS.Services/Helpers/FluentNhibernateConfiguration.cs` | ~100 | **Medium** | NHibernate, SQL Server connection |

**Critical Issues:**
- **BaseDao contains 3 raw SQL methods** with string interpolation (security risk + migration blocker)
  - `UpdateRank()` (lines 238-252)
  - `UpdateRankOnDelete()` (lines 258-263)
  - `GetCategoryBasedProductCount()` (lines 98-105)
- **Must refactor to HQL before any PostgreSQL work**

### 2.2 Repository Layer (NHibernate Mappings)

#### Configuration Entity Mappings (9 files - Simple)

| Mapping Class | File Path | Entity Mapped | Complexity | Migration Impact |
|--------------|-----------|---------------|-----------|------------------|
| **ProductCategoryMap** | `/IMS.Dao/Mappings/Configuration/ProductCategoryMap.cs` | ProductCategory | Simple | Low |
| **UnitOfMeasurementMap** | `/IMS.Dao/Mappings/Configuration/UnitOfMeasurementMap.cs` | UnitOfMeasurement | Simple | Low |
| **CustomerTypeMap** | `/IMS.Dao/Mappings/Configuration/CustomerTypeMap.cs` | CustomerType | Simple | Low |
| **VendorTypeMap** | `/IMS.Dao/Mappings/Configuration/VendorTypeMap.cs` | VendorType | Simple | Low |
| **BillTypeMap** | `/IMS.Dao/Mappings/Configuration/BillTypeMap.cs` | BillType | Simple | Low |
| **InvoiceTypeMap** | `/IMS.Dao/Mappings/Configuration/InvoiceTypeMap.cs` | InvoiceType | Simple | Low |
| **PaymentTypeMap** | `/IMS.Dao/Mappings/Configuration/PaymentTypeMap.cs` | PaymentType | Simple | Low |
| **ShipmentTypeMap** | `/IMS.Dao/Mappings/Configuration/ShipmentTypeMap.cs` | ShipmentType | Simple | Low |
| **CashBankMap** | `/IMS.Dao/Mappings/Configuration/CashBankMap.cs` | CashBank | Simple | Low |

**Pattern:** All extend `ConfigurationEntity` (Name, Description), follow identical structure.

#### Core Business Entity Mappings (13 files - Medium to Complex)

| Mapping Class | File Path | Entity Mapped | Relationships | Complexity | Migration Impact |
|--------------|-----------|---------------|---------------|-----------|------------------|
| **ProductMap** | `/IMS.Dao/Mappings/ProductMap.cs` | Product | FK: UnitOfMeasurementId, ProductCategoryId | Medium | Medium |
| **CustomerMap** | `/IMS.Dao/Mappings/CustomerMap.cs` | Customer | FK: CustomerTypeId; HasMany: SalesOrders | Medium | Medium |
| **VendorMap** | `/IMS.Dao/Mappings/VendorMap.cs` | Vendor | FK: VendorTypeId; HasMany: PurchaseOrders | Medium | Medium |
| **SalesOrderMap** | `/IMS.Dao/Mappings/SalesOrderMap.cs` | SalesOrder | FK: CustomerId, InvoiceId; HasMany: SalesOrderLines | Medium | Medium |
| **PurchaseOrderMap** | `/IMS.Dao/Mappings/PurchaseOrderMap.cs` | PurchaseOrder | FK: VendorId, BillId; HasMany: PurchaseOrderLines | Medium | Medium |
| **SalesOrderLineMap** | `/IMS.Dao/Mappings/OrderDetails/SalesOrderLineMap.cs` | SalesOrderLine | CompositeKey: (SalesOrderId, ProductId) | **Complex** | **High** |
| **PurchaseOrderLineMap** | `/IMS.Dao/Mappings/OrderDetails/PurchaseOrderLineMap.cs` | PurchaseOrderLine | CompositeKey: (PurchaseOrderId, ProductId) | **Complex** | **High** |
| **InvoiceMap** | `/IMS.Dao/Mappings/InvoiceMap.cs` | Invoice | FK: InvoiceTypeId, SalesOrderId | Medium | Medium |
| **BillMap** | `/IMS.Dao/Mappings/BillMap.cs` | Bill | FK: BillTypeId, PurchaseOrderId | Medium | Medium |
| **ShipmentMap** | `/IMS.Dao/Mappings/ShipmentMap.cs` | Shipment | FK: SalesOrderId, ShipmentTypeId | Medium | Medium |
| **PaymentVoucherMap** | `/IMS.Dao/Mappings/PaymentVoucherMap.cs` | PaymentVoucher | FK: BillId, PaymentTypeId, CashBankId | Medium | Medium |
| **PaymentReceivedMap** | `/IMS.Dao/Mappings/PaymentReceivedMap.cs` | PaymentReceived | FK: InvoiceId, PaymentTypeId | Medium | Medium |

**Migration Pattern:** Create `*MapPg.cs` versions with PostgreSQL sequences and schema qualification.

### 2.3 Service Layer

| Service Class | File Path | Lines | Entity | Complexity | SQL Dependencies | Migration Impact |
|--------------|-----------|-------|--------|-----------|-----------------|------------------|
| **BaseSecondaryService<TEntity>** | `/IMS.Services/BaseServices/BaseSecondaryService.cs` | ~150 | Generic | Medium | Delegates to BaseDao | Low |
| **BaseConfigurationService<TDto, TDtoForm, TEntity>** | `/IMS.Services/BaseServices/BaseConfigurationService.cs` | ~200 | Generic | **Complex** | Delegates to BaseDao | Low |
| **ProductService** | `/IMS.Services/SecondaryServices/ProductService.cs` | 197 | Product | Medium | **YES** (line 83-90: raw SQL) | **Medium** |
| **CustomerService** | `/IMS.Services/SecondaryServices/CustomerService.cs` | ~150 | Customer | Simple | No | Low |
| **VendorService** | `/IMS.Services/SecondaryServices/VendorService.cs` | ~150 | Vendor | Simple | No | Low |
| **SalesOrderService** | `/IMS.Services/SecondaryServices/SalesOrderService.cs` | 211 | SalesOrder | Medium | Cross-entity: updates Product stock | Low |
| **PurchaseOrderService** | `/IMS.Services/SecondaryServices/PurchaseOrderService.cs` | ~200 | PurchaseOrder | Medium | No | Low |
| **InvoiceService** | `/IMS.Services/SecondaryServices/InvoiceService.cs` | ~180 | Invoice | Medium | No | Low |
| **BillService** | `/IMS.Services/SecondaryServices/BillService.cs` | ~180 | Bill | Medium | No | Low |
| **ShipmentService** | `/IMS.Services/SecondaryServices/ShipmentService.cs` | ~150 | Shipment | Simple | No | Low |
| **PaymentVoucherService** | `/IMS.Services/SecondaryServices/PaymentVoucherService.cs` | ~160 | PaymentVoucher | Medium | No | Low |
| **PaymentReceiveService** | `/IMS.Services/SecondaryServices/PaymentReceiveService.cs` | ~160 | PaymentReceived | Medium | No | Low |

**Key Observation:** Only **ProductService** has raw SQL dependency. All other services are database-agnostic.

### 2.4 Controller Layer

| Controller Class | File Path | Endpoints | Service Dependency | Complexity | Migration Impact |
|-----------------|-----------|-----------|-------------------|-----------|------------------|
| **ProductController** | `/IMS.WEB/Controllers/IMS/ProductController.cs` | ~8 | ProductService | Medium | Low |
| **CustomerController** | `/IMS.WEB/Controllers/IMS/CustomerController.cs` | ~8 | CustomerService | Simple | Low |
| **VendorController** | `/IMS.WEB/Controllers/IMS/VendorController.cs` | ~8 | VendorService | Simple | Low |
| **SalesOrderController** | `/IMS.WEB/Controllers/IMS/SalesOrderController.cs` | ~8 | SalesOrderService | Medium | Low |
| **PurchaseOrderController** | `/IMS.WEB/Controllers/IMS/PurchaseOrderController.cs` | ~8 | PurchaseOrderService | Medium | Low |
| **InvoiceController** | `/IMS.WEB/Controllers/IMS/InvoiceController.cs` | ~8 | InvoiceService | Medium | Low |
| **BillController** | `/IMS.WEB/Controllers/IMS/BillController.cs` | ~8 | BillService | Medium | Low |
| **ShipmentController** | `/IMS.WEB/Controllers/IMS/ShipmentController.cs` | ~8 | ShipmentService | Simple | Low |
| **PaymentVoucherController** | `/IMS.WEB/Controllers/IMS/PaymentVoucherController.cs` | ~8 | PaymentVoucherService | Medium | Low |
| **PaymentReceiveController** | `/IMS.WEB/Controllers/IMS/PaymentReceiveController.cs` | ~8 | PaymentReceiveService | Medium | Low |
| **BaseConfigurationController<TEntity>** | `/IMS.WEB/Areas/Admin/Controllers/BaseControllers/BaseConfigurationController.cs` | Generic | BaseConfigurationService | Medium | Low |
| **9 Configuration Controllers** | `/IMS.WEB/Areas/Admin/Controllers/*.cs` | ~5 each | BaseConfigurationService | Simple | Low |

**Common Pattern:** All controllers use `FluentNhibernateConfiguration.OpenSession()` for session management. Must add `EnablePostgres` toggle to select between SQL Server and PostgreSQL session factories.

---

## 3. Migration Phases

### Phase 1: Foundation (Critical Path)
**Objective:** Create base infrastructure required by all other components

**Components:**
- BaseDao<TEntity> (refactor raw SQL to HQL)
- FluentNhibernateConfigurationPg (PostgreSQL session factory)
- NuGet packages (Npgsql, NHibernate.Driver.Npgsql)
- Configuration toggles (EnablePostgres, PgConnectionString)
- Test project infrastructure (IMS.Dao.Tests)

**Work Items:**
1. Install Npgsql and NHibernate.Driver.Npgsql NuGet packages
2. Refactor BaseDao.UpdateRank() to use HQL instead of raw SQL
3. Refactor BaseDao.UpdateRankOnDelete() to use HQL instead of raw SQL
4. Create FluentNhibernateConfigurationPg.cs for PostgreSQL
5. Add EnablePostgres toggle to web.config
6. Add PgConnectionString to web.config
7. Update controllers to select session factory based on toggle
8. Create IMS.Dao.Tests project with NUnit

**Dependencies:** None (starting point)

**Deliverables:**
- [ ] Npgsql 4.1.14 installed (compatible with .NET Framework 4.8)
- [ ] NHibernate.Driver.Npgsql 5.3.3 installed
- [ ] BaseDao refactored (no more raw SQL)
- [ ] FluentNhibernateConfigurationPg.cs created and tested
- [ ] web.config updated with PostgreSQL settings
- [ ] IMS.Dao.Tests project created with test infrastructure
- [ ] All existing tests still passing

**Complexity:** **Very Complex** (affects all components)
**Risk:** **CRITICAL** (blocks everything else)

---

### Phase 2: Configuration Entities (Low Risk, High Value)
**Objective:** Migrate simple configuration entities to validate foundation

**Components:**
- 9 configuration entity mappings (*MapPg.cs)
- 9 PostgreSQL sequences
- Integration tests for configuration entities

**Work Items:**
1. Create ProductCategoryMapPg.cs with PostgreSQL sequence
2. Create UnitOfMeasurementMapPg.cs with PostgreSQL sequence
3. Create CustomerTypeMapPg.cs with PostgreSQL sequence
4. Create VendorTypeMapPg.cs with PostgreSQL sequence
5. Create BillTypeMapPg.cs with PostgreSQL sequence
6. Create InvoiceTypeMapPg.cs with PostgreSQL sequence
7. Create PaymentTypeMapPg.cs with PostgreSQL sequence
8. Create ShipmentTypeMapPg.cs with PostgreSQL sequence
9. Create CashBankMapPg.cs with PostgreSQL sequence
10. Create integration tests for all 9 configuration entities
11. Test CRUD operations for all configuration entities

**Dependencies:** Phase 1 complete

**Deliverables:**
- [ ] All 9 *MapPg.cs files created
- [ ] All 9 PostgreSQL sequences created
- [ ] Integration tests passing for all configuration entities
- [ ] Configuration controllers working with PostgreSQL backend

**Complexity:** **Medium** (repetitive but straightforward)
**Risk:** **Low** (simple pattern, no cross-entity dependencies)

---

### Phase 3: Core Business Entities (Medium Risk)
**Objective:** Migrate master data entities (Customer, Vendor, Product)

**Components:**
- 3 master entity mappings (CustomerMapPg, VendorMapPg, ProductMapPg)
- ProductService SQL query refactoring
- Integration tests for master entities

**Work Items:**
1. Create CustomerMapPg.cs with PostgreSQL sequence
2. Create VendorMapPg.cs with PostgreSQL sequence
3. Create ProductMapPg.cs with PostgreSQL sequence
4. Refactor ProductService.GetCategoryBasedProductsCount() to use HQL
5. Create integration tests for Customer CRUD operations
6. Create integration tests for Vendor CRUD operations
7. Create integration tests for Product CRUD operations
8. Test ProductService analytics query against PostgreSQL

**Dependencies:** Phase 2 complete (requires configuration mappings)

**Deliverables:**
- [ ] CustomerMapPg.cs, VendorMapPg.cs, ProductMapPg.cs created
- [ ] ProductService raw SQL converted to HQL
- [ ] Integration tests passing for all master entities
- [ ] Customer, Vendor, Product controllers working with PostgreSQL

**Complexity:** **Medium** (some foreign key dependencies)
**Risk:** **Medium** (ProductService SQL refactoring)

---

### Phase 4: Order & Document Entities (Medium-High Risk)
**Objective:** Migrate transactional data entities

**Components:**
- 7 order/document entity mappings (SalesOrder, PurchaseOrder, Invoice, Bill, Shipment, Payments)
- Composite key mappings (SalesOrderLine, PurchaseOrderLine)
- Integration tests for transactional flows

**Work Items:**
1. Create SalesOrderMapPg.cs with PostgreSQL sequence
2. Create PurchaseOrderMapPg.cs with PostgreSQL sequence
3. Create InvoiceMapPg.cs with PostgreSQL sequence (handle circular FK with SalesOrder)
4. Create BillMapPg.cs with PostgreSQL sequence (handle circular FK with PurchaseOrder)
5. Create ShipmentMapPg.cs with PostgreSQL sequence
6. Create PaymentReceivedMapPg.cs with PostgreSQL sequence
7. Create PaymentVoucherMapPg.cs with PostgreSQL sequence
8. Create SalesOrderLineMapPg.cs (composite key: SalesOrderId + ProductId)
9. Create PurchaseOrderLineMapPg.cs (composite key: PurchaseOrderId + ProductId)
10. Create integration tests for order creation flows
11. Test cross-entity operations (SalesOrderService updates Product stock)
12. Test circular FK resolution (SalesOrder ↔ Invoice, PurchaseOrder ↔ Bill)

**Dependencies:** Phase 3 complete (requires master entity mappings)

**Deliverables:**
- [ ] All order/document *MapPg.cs files created
- [ ] Composite key mappings working correctly
- [ ] Integration tests passing for all order flows
- [ ] Cross-entity operations (stock updates) working
- [ ] Circular FK relationships resolved

**Complexity:** **Complex** (composite keys, circular FKs, cross-entity logic)
**Risk:** **HIGH** (complex relationships, performance-critical)

---

### Phase 5: Service Layer Testing (Medium Risk)
**Objective:** Comprehensive service layer validation

**Components:**
- Integration tests for all 10 secondary services
- Cross-entity operation testing
- Transaction rollback testing

**Work Items:**
1. Create integration tests for all 10 secondary services
2. Test transaction management (commit, rollback)
3. Test cross-entity operations (SalesOrderService → Product stock)
4. Test soft delete operations (Status = 404)
5. Test rank update operations (reordering)
6. Test grid operations (filtering, sorting, paging)
7. Performance baseline tests (compare SQL Server vs PostgreSQL)

**Dependencies:** Phase 4 complete (requires all mappings)

**Deliverables:**
- [ ] 100% test coverage for service CRUD operations
- [ ] Transaction tests passing
- [ ] Cross-entity operation tests passing
- [ ] Performance benchmarks documented

**Complexity:** **Complex** (comprehensive testing)
**Risk:** **Medium** (testing phase, low implementation risk)

---

### Phase 6: Controller Integration & End-to-End Testing (Medium Risk)
**Objective:** Validate full-stack functionality with PostgreSQL

**Components:**
- All 21 controllers
- EnablePostgres toggle integration
- End-to-end testing

**Work Items:**
1. Update all 10 main controllers to use EnablePostgres toggle
2. Update all 10 configuration controllers to use EnablePostgres toggle
3. Test all controller endpoints with PostgreSQL backend
4. Test grid operations (DataTable filtering, sorting, paging)
5. Test dashboard analytics (monthly sales, category counts)
6. Test file upload operations (product images)
7. End-to-end testing (full order lifecycle: create order → invoice → payment → shipment)
8. Performance testing under load

**Dependencies:** Phase 5 complete (requires all services tested)

**Deliverables:**
- [ ] All controllers support EnablePostgres toggle
- [ ] All controller endpoints tested with PostgreSQL
- [ ] End-to-end tests passing
- [ ] Performance validated under load
- [ ] Production-ready system

**Complexity:** **Medium** (mostly configuration changes)
**Risk:** **Medium** (integration testing, user-facing validation)

---

## 4. PostgreSQL-Specific Considerations

### 4.1 Data Type Mappings

| SQL Server Type | PostgreSQL Type | Usage Count | Notes |
|-----------------|-----------------|-------------|-------|
| `BIGINT IDENTITY` | `BIGINT` + Sequence | 21 entities | Must create sequences: `{TableName}_Id_seq` |
| `NVARCHAR(n)` | `VARCHAR(n)` | ~50+ columns | PostgreSQL VARCHAR is Unicode by default |
| `NVARCHAR(MAX)` | `TEXT` | ~5 columns | Description fields |
| `DATETIME` | `TIMESTAMP` | ~44 columns | All entities have CreationDate, ModificationDate |
| `DECIMAL(p,s)` | `NUMERIC(p,s)` | ~10 columns | Price, Amount, Total fields |
| `INT` | `INTEGER` | ~30 columns | Status, Rank, Version, StockQuantity |
| `BIT` | `BOOLEAN` | 0 columns | Not used in this schema |

**Migration Impact:** NHibernate handles most type conversions automatically. Main work is converting `IDENTITY` to sequences.

---

### 4.2 SQL Syntax Conversions

| SQL Server Syntax | PostgreSQL Syntax | Occurrences | Complexity |
|-------------------|-------------------|-------------|------------|
| `IDENTITY` column | Sequence + `DEFAULT nextval('seq')` | 21 entities | **Medium** (NHibernate config) |
| `UPDATE {typeof(TEntity).Name} SET ...` (raw SQL) | HQL: `UPDATE EntityName e SET ...` | 3 methods | **High** (requires rewrite) |
| `SELECT ... FROM TableName` (raw SQL) | HQL or PostgreSQL SQL | 1 query | **Medium** (conversion needed) |
| `[dbo].[TableName]` | `public.table_name` (lowercase) | 0 occurrences | **None** (not used) |

**Critical Conversions:**

#### BaseDao.UpdateRank() - Convert to HQL
**Current (SQL Server, vulnerable):**
```csharp
var sql = $"UPDATE {typeof(TEntity).Name} SET Rank = Rank + 1 WHERE Rank >= {newRank}";
```

**Target (HQL, database-agnostic):**
```csharp
var hql = "UPDATE " + typeof(TEntity).Name + " e SET e.Rank = e.Rank + 1 WHERE e.Rank >= :newRank";
await session.CreateQuery(hql).SetParameter("newRank", newRank).ExecuteUpdateAsync();
```

#### ProductService.GetCategoryBasedProductsCount() - Convert to HQL
**Current (raw SQL):**
```csharp
var sql = @"SELECT C.Name AS CategoryName, SUM(P.StockQuantity) AS NumberOfProducts
            FROM ProductCategory C LEFT JOIN Product P ON C.Id = P.ProductCategoryId
            GROUP BY C.Name";
```

**Target (LINQ to HQL):**
```csharp
var result = await session.Query<ProductCategory>()
    .GroupJoin(session.Query<Product>(),
        c => c.Id,
        p => p.ProductCategoryId,
        (category, products) => new {
            CategoryName = category.Name,
            NumberOfProducts = products.Sum(p => (int?)p.StockQuantity) ?? 0
        }).ToListAsync();
```

---

### 4.3 Performance Considerations

**Identified Performance-Critical Areas:**
1. **Grid operations** (BaseDao.GetAll with DataRequest) - Filtering, sorting, paging on large datasets
2. **Rank updates** (BaseDao.UpdateRank) - Bulk updates affecting multiple rows
3. **Analytics queries** (ProductService.GetCategoryBasedProductsCount) - Aggregations with JOINs
4. **Stock updates** (SalesOrderService.Create) - Cross-entity updates in transactions
5. **Dashboard queries** (BaseDao.GetMonthlyTotalSales) - Time-series aggregations

**Mitigation Strategies:**

#### 1. Create Foreign Key Indexes (PostgreSQL doesn't auto-index FKs)
```sql
-- Product foreign keys
CREATE INDEX idx_product_category ON Product(ProductCategoryId);
CREATE INDEX idx_product_uom ON Product(UnitOfMeasurementId);

-- Customer/Vendor foreign keys
CREATE INDEX idx_customer_type ON Customer(CustomerTypeId);
CREATE INDEX idx_vendor_type ON Vendor(VendorTypeId);

-- Order foreign keys
CREATE INDEX idx_salesorder_customer ON SalesOrder(CustomerId);
CREATE INDEX idx_salesorder_invoice ON SalesOrder(InvoiceId);
CREATE INDEX idx_purchaseorder_vendor ON PurchaseOrder(VendorId);
CREATE INDEX idx_purchaseorder_bill ON PurchaseOrder(BillId);

-- Document foreign keys
CREATE INDEX idx_invoice_salesorder ON Invoice(SalesOrderId);
CREATE INDEX idx_invoice_type ON Invoice(InvoiceTypeId);
CREATE INDEX idx_bill_purchaseorder ON Bill(PurchaseOrderId);
CREATE INDEX idx_bill_type ON Bill(BillTypeId);

-- Payment foreign keys
CREATE INDEX idx_paymentvoucher_bill ON PaymentVoucher(BillId);
CREATE INDEX idx_paymentreceived_invoice ON PaymentReceived(InvoiceId);
```

#### 2. Create Performance Indexes (Commonly queried columns)
```sql
-- Status column (used in WHERE clause: Status != 404)
CREATE INDEX idx_product_status ON Product(Status);
CREATE INDEX idx_customer_status ON Customer(Status);
CREATE INDEX idx_salesorder_status ON SalesOrder(Status);
-- (repeat for all entities)

-- Rank column (used in ORDER BY and UPDATE operations)
CREATE INDEX idx_product_rank ON Product(Rank);
CREATE INDEX idx_customer_rank ON Customer(Rank);
-- (repeat for all entities)

-- CreationDate (used in analytics queries)
CREATE INDEX idx_salesorder_creationdate ON SalesOrder(CreationDate);
CREATE INDEX idx_purchaseorder_creationdate ON PurchaseOrder(CreationDate);
```

#### 3. Enable NHibernate Batch Updates
```csharp
session.SetBatchSize(50);  // Process 50 updates per round-trip
```

#### 4. Monitor Query Plans
```sql
-- PostgreSQL EXPLAIN ANALYZE
EXPLAIN ANALYZE
SELECT * FROM Product WHERE ProductCategoryId = 1 AND Status != 404 ORDER BY Rank;
```

---

### 4.4 Case Sensitivity

**PostgreSQL Case Sensitivity Rules:**
- **Unquoted identifiers** are folded to lowercase: `Product` → `product`
- **Quoted identifiers** preserve case: `"Product"` → `Product`
- **String comparisons** are case-sensitive by default (unlike SQL Server)

**Current Codebase:**
- FluentNHibernate uses unquoted identifiers by default
- Table names: `Table("Product")` → PostgreSQL creates `product` table
- Column names: `Column("ProductName")` → PostgreSQL creates `productname` column

**Recommendation:** Keep table/column names as-is (PascalCase) for consistency with SQL Server. PostgreSQL will lowercase them internally.

**No Action Needed** - FluentNHibernate handles this transparently.

---

## 5. Risk Assessment

### High Risk Components

| Component | Risk Level | Risk Factors | Mitigation Strategy |
|-----------|-----------|--------------|-------------------|
| **BaseDao<TEntity>** | 🔴 **CRITICAL** | Used by all entities; raw SQL with string interpolation; SQL injection vulnerability | **MUST refactor to HQL before any PostgreSQL work**; extensive testing; code review |
| **SalesOrderLine / PurchaseOrderLine** | 🔴 **HIGH** | Composite key mappings; NHibernate complexity; cascading behavior | Prototype early; dedicated testing; verify delete cascades |
| **Identity → Sequence Migration** | 🔴 **HIGH** | Affects all 21 entities; existing data must preserve IDs; sequence start values critical | Document sequence naming convention; script to set start values; test entity creation first |
| **Missing Foreign Key Indexes** | 🟡 **MEDIUM** | PostgreSQL doesn't auto-index FKs; JOIN performance will degrade | Create comprehensive index script upfront; run EXPLAIN ANALYZE on all queries |

---

### Medium Risk Components

| Component | Risk Level | Risk Factors | Mitigation Strategy |
|-----------|-----------|--------------|-------------------|
| **ProductService Raw SQL** | 🟡 **MEDIUM** | Dashboard analytics query; raw SQL not database-agnostic | Convert to LINQ to HQL; verify results match SQL Server |
| **Circular FK Dependencies** | 🟡 **MEDIUM** | SalesOrder ↔ Invoice, PurchaseOrder ↔ Bill | Use nullable FKs; test creation order; document workflow |
| **FluentNhibernateConfigurationPg** | 🟡 **MEDIUM** | Session factory misconfiguration breaks everything | Test with simple entity first (ProductCategory); validate before full migration |
| **Cross-Entity Updates** | 🟡 **MEDIUM** | SalesOrderService updates Product stock quantity | Test transaction rollback; verify stock consistency |

---

### Low Risk Components

- **All configuration entities (9)** - Simple, no dependencies, follows identical pattern
- **All DTOs (19)** - Database-agnostic, no changes needed
- **Most services (8 out of 10)** - No SQL dependencies, delegate to BaseDao
- **All controllers (20)** - Database-agnostic, only need EnablePostgres toggle

---

## 6. Testing Strategy

### 6.1 Existing Integration Tests

**Status:** ❌ **NO TESTS EXIST**

No test projects found in the solution. Must create test infrastructure from scratch.

**Required Test Projects:**
- **IMS.Dao.Tests** - Unit tests for BaseDao, integration tests for all mappings
- **IMS.Services.Tests** - Unit tests for services, integration tests with PostgreSQL
- **IMS.WEB.Tests** - Controller tests (optional, can use Postman/Swagger)

---

### 6.2 Test Categories

All tests must be properly categorized for selective execution:

```csharp
[TestFixture]
[Category("Integration")]
[Category("RequiresPostgreSQL")]
public class ProductRepositoryPostgresTests
{
    private ISessionFactory _sessionFactory;
    private ISession _session;
    private ITransaction _transaction;

    [SetUp]
    public void SetUp()
    {
        _sessionFactory = FluentNhibernateConfigurationPg.BuildSessionFactory();
        _session = _sessionFactory.OpenSession();
        _transaction = _session.BeginTransaction();
    }

    [TearDown]
    public void TearDown()
    {
        _transaction?.Rollback();  // Rollback all test changes
        _transaction?.Dispose();
        _session?.Dispose();
    }

    [Test]
    public void GetById_ExistingProduct_ReturnsProduct()
    {
        // Arrange
        var dao = new BaseDao<Product>();
        var productId = 1L;

        // Act
        var result = await dao.GetById(productId, _session);

        // Assert
        Assert.That(result, Is.Not.Null);
        Assert.That(result.Id, Is.EqualTo(productId));
    }
}
```

**Test Categories:**
- `[Category("Unit")]` - Pure unit tests, no database
- `[Category("Integration")]` - Tests requiring database
- `[Category("RequiresPostgreSQL")]` - PostgreSQL-specific tests
- `[Category("RequiresSQLServer")]` - SQL Server baseline tests (for comparison)
- `[Category("Slow")]` - Tests taking >2 seconds

---

### 6.3 Test Coverage Goals

| Component | Coverage Goal | Test Types |
|-----------|--------------|-----------|
| **BaseDao<TEntity>** | 100% | Unit tests (all methods), integration tests (all entities) |
| **All NHibernate Mappings (23)** | 100% | CRUD operations for each entity |
| **All Services (12)** | 80%+ | Business logic, transaction management |
| **Cross-Entity Operations** | 100% | SalesOrderService → Product stock updates |
| **Composite Key Entities (2)** | 100% | CRUD, cascading deletes, FK constraints |

---

### 6.4 Test Data Setup

**Seed Data Strategy:**
1. **Builder Pattern** for test data construction
```csharp
public class ProductBuilder
{
    private long _id = 0;
    private string _name = "Test Product";
    private decimal _price = 10.00m;
    private int _stockQuantity = 100;

    public ProductBuilder WithId(long id) { _id = id; return this; }
    public ProductBuilder WithName(string name) { _name = name; return this; }
    public ProductBuilder WithPrice(decimal price) { _price = price; return this; }

    public Product Build()
    {
        return new Product
        {
            Id = _id,
            ProductName = _name,
            SellingUnitPrice = _price,
            StockQuantity = _stockQuantity,
            Status = 1,
            Rank = 1,
            CreationDate = DateTime.UtcNow
        };
    }
}
```

2. **Database Cleanup** after each test (transaction rollback in `[TearDown]`)
3. **Seed Data Scripts** for configuration entities (one-time setup)

---

## 7. Blocking Analysis & Critical Path

### 7.1 Critical Path (Must Complete Sequentially)

```
1. BaseDao HQL Refactoring (BLOCKS EVERYTHING)
   ↓
2. PostgreSQL Session Factory (BLOCKS EVERYTHING)
   ↓
3. Configuration Mappings (9 entities - can parallelize)
   ↓
4. Master Entity Mappings (Customer, Vendor, Product)
   ↓
5. Order & Document Mappings (SalesOrder, PurchaseOrder, Invoice, Bill, etc.)
   ↓
6. Composite Key Mappings (SalesOrderLine, PurchaseOrderLine)
   ↓
7. Service Layer Testing
   ↓
8. Controller Integration
   ↓
9. End-to-End Testing
```

---

### 7.2 Blocking Table

| Component | Blocked By | Blocks | Can Start When | Complexity |
|-----------|------------|--------|----------------|-----------|
| **BaseDao HQL Refactoring** | Npgsql NuGet packages | ALL mappings, ALL services | Day 1 | **Very Complex** |
| **FluentNhibernateConfigurationPg** | Npgsql NuGet packages | ALL mappings, ALL services | Day 1 | **Medium** |
| **Npgsql Installation** | Nothing | BaseDao, SessionFactory | Day 1 | **Simple** |
| **Configuration Mappings (9)** | BaseDao, SessionFactory | Master entity mappings | Foundation ready | **Medium** |
| **CustomerMapPg** | CustomerTypeMapPg | SalesOrderMapPg | CustomerTypeMapPg done | **Small** |
| **VendorMapPg** | VendorTypeMapPg | PurchaseOrderMapPg | VendorTypeMapPg done | **Small** |
| **ProductMapPg** | ProductCategoryMapPg, UnitOfMeasurementMapPg | SalesOrderLineMapPg, PurchaseOrderLineMapPg | Config mappings done | **Medium** |
| **SalesOrderMapPg** | CustomerMapPg | SalesOrderLineMapPg, InvoiceMapPg | CustomerMapPg done | **Medium** |
| **PurchaseOrderMapPg** | VendorMapPg | PurchaseOrderLineMapPg, BillMapPg | VendorMapPg done | **Medium** |
| **SalesOrderLineMapPg** | SalesOrderMapPg, ProductMapPg | SalesOrderService | SalesOrderMapPg + ProductMapPg done | **Complex** |
| **PurchaseOrderLineMapPg** | PurchaseOrderMapPg, ProductMapPg | PurchaseOrderService | PurchaseOrderMapPg + ProductMapPg done | **Complex** |
| **All Services (10)** | Respective mappings, BaseDao | Respective controllers | Mappings + BaseDao done | **Medium** |
| **All Controllers (20)** | Respective services | End-to-end testing | Services done | **Small** |
| **Integration Tests** | All mappings, All services | Production deployment | All components ready | **Complex** |

---

### 7.3 Parallelization Opportunities

**Phase 2: Configuration Entities (9 entities - fully parallel)**
- ✅ All 9 configuration mappings can be created simultaneously
- Assign 2-3 developers, each takes 3 entities
- Estimated time savings: 60-70% compared to sequential

**Phase 3: Master Entities (3 entities - parallel after config mappings)**
- ✅ Customer, Vendor, Product can be done in parallel
- Assign 1 developer per entity
- Estimated time savings: 50% compared to sequential

**Phase 4: Order Entities (semi-parallel)**
- ✅ SalesOrder + PurchaseOrder (parallel, no cross-dependency)
- ✅ Invoice + Bill (parallel after orders done)
- ✅ Shipment, PaymentReceived, PaymentVoucher (parallel after documents done)
- ❌ SalesOrderLine + PurchaseOrderLine (sequential, require careful testing)

---

## 8. Implementation Recommendations

### 8.1 NuGet Package Installation

**Required Packages:**
```xml
<!-- Add to IMS.Services and IMS.Dao projects -->
<package id="Npgsql" version="4.1.14" targetFramework="net48" />
<package id="NHibernate.Driver.Npgsql" version="5.3.3" targetFramework="net48" />
```

**Note:** Use Npgsql 4.x (not 7.x) for .NET Framework 4.8 compatibility.

---

### 8.2 PostgreSQL Session Factory Configuration

**Create:** `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs`

```csharp
using FluentNHibernate.Cfg;
using FluentNHibernate.Cfg.Db;
using IMS.Dao.Mappings.Configuration;
using NHibernate;
using NHibernate.Tool.hbm2ddl;
using System.Configuration;

namespace IMS.Services.Helpers
{
	public static class FluentNhibernateConfigurationPg
	{
		private static ISessionFactory _sessionFactory;

		private static ISessionFactory CreateSessionFactory()
		{
			var connectionString = ConfigurationManager.ConnectionStrings["PgConnectionString"].ConnectionString;

			return Fluently.Configure()
				.Database(PostgreSQLConfiguration.Standard.ConnectionString(connectionString))
				.Mappings(mapper =>
				{
					// Register PostgreSQL-specific mappings (*MapPg.cs)
					mapper.FluentMappings.AddFromAssemblyOf<ProductCategoryMapPg>();
				})
				.ExposeConfiguration(config =>
				{
					// Optional: Generate schema for development/testing
					// new SchemaExport(config).Create(false, true);
				})
				.BuildSessionFactory();
		}

		public static ISession OpenSession()
		{
			if (_sessionFactory == null)
			{
				_sessionFactory = CreateSessionFactory();
			}
			return _sessionFactory.OpenSession();
		}

		public static ISessionFactory BuildSessionFactory()
		{
			return _sessionFactory ?? (_sessionFactory = CreateSessionFactory());
		}
	}
}
```

---

### 8.3 Web.Config Configuration

**Add to `/IMS.WEB/Web.config`:**

```xml
<connectionStrings>
	<add name="DefaultConnection"
	     connectionString="Server=DESKTOP-MUHIT\SQLEXPRESS;Initial Catalog=MyInventoryDb;Integrated Security=True;"
	     providerName="System.Data.SqlClient" />
	<add name="PgConnectionString"
	     connectionString="Host=localhost;Port=5432;Database=myinventorydb;Username=postgres;Password=yourpassword;"
	     providerName="Npgsql" />
</connectionStrings>

<appSettings>
	<add key="EnablePostgres" value="false" />
	<!-- Set to "true" to use PostgreSQL, "false" to use SQL Server -->
</appSettings>
```

---

### 8.4 Controller Session Factory Selection

**Update all controllers** to select session factory based on `EnablePostgres` toggle:

```csharp
using System.Configuration;
using IMS.Services.Helpers;

public class ProductController : Controller
{
	private ISession GetSession()
	{
		var enablePostgres = ConfigurationManager.AppSettings["EnablePostgres"] == "true";
		return enablePostgres
			? FluentNhibernateConfigurationPg.OpenSession()
			: FluentNhibernateConfiguration.OpenSession();
	}

	[HttpPost]
	public async Task<JsonResult> GetAll(DataRequest dataRequest)
	{
		using (var session = GetSession())
		{
			// ... rest of controller logic
		}
	}
}
```

---

### 8.5 PostgreSQL Mapping Example

**Create:** `/IMS.Dao/Mappings/ProductMapPg.cs`

```csharp
using FluentNHibernate.Mapping;
using IMS.BusinessModel.Entity;

namespace IMS.Dao.Mappings
{
	public class ProductMapPg : ClassMap<Product>
	{
		public ProductMapPg()
		{
			Schema("public");
			Table("Product");

			Id(x => x.Id).Column("Id").GeneratedBy.Sequence("Product_Id_seq");

			Map(x => x.ProductName).Column("ProductName").Not.Nullable().Length(55);
			Map(x => x.ProductImageUrl).Column("ProductImageUrl").Nullable().Length(500);
			Map(x => x.BuyingUnitPrice).Column("BuyingUnitPrice").Not.Nullable().Precision(18).Scale(4);
			Map(x => x.SellingUnitPrice).Column("SellingUnitPrice").Not.Nullable().Precision(18).Scale(4);
			Map(x => x.StockQuantity).Column("StockQuantity").Not.Nullable();
			Map(x => x.SKU).Column("SKU").Nullable();
			Map(x => x.ManufacturingDate).Column("ManufacturingDate").Nullable();

			// Foreign keys
			References(x => x.UnitOfMeasurement).Column("UnitOfMeasurementId").Not.Nullable();
			References(x => x.ProductCategory).Column("ProductCategoryId").Not.Nullable();

			// Inherited from BaseEntity
			Map(x => x.CreatedBy).Column("CreatedBy").Not.Nullable();
			Map(x => x.CreationDate).Column("CreationDate").Not.Nullable();
			Map(x => x.ModifiedBy).Column("ModifiedBy").Nullable();
			Map(x => x.ModificationDate).Column("ModificationDate").Nullable();
			Map(x => x.Rank).Column("Rank").Not.Nullable();
			Map(x => x.BusinessId).Column("BusinessId").Nullable().Length(256);
			Map(x => x.Version).Column("Version").Not.Nullable();
			Map(x => x.Status).Column("Status").Not.Nullable();
		}
	}
}
```

---

### 8.6 PostgreSQL Sequence Creation Script

**Create:** `/Docs/postgres-sequences.sql`

```sql
-- Configuration entity sequences
CREATE SEQUENCE IF NOT EXISTS public.ProductCategory_Id_seq START 1000;
CREATE SEQUENCE IF NOT EXISTS public.UnitOfMeasurement_Id_seq START 1000;
CREATE SEQUENCE IF NOT EXISTS public.CustomerType_Id_seq START 1000;
CREATE SEQUENCE IF NOT EXISTS public.VendorType_Id_seq START 1000;
CREATE SEQUENCE IF NOT EXISTS public.BillType_Id_seq START 1000;
CREATE SEQUENCE IF NOT EXISTS public.InvoiceType_Id_seq START 1000;
CREATE SEQUENCE IF NOT EXISTS public.PaymentType_Id_seq START 1000;
CREATE SEQUENCE IF NOT EXISTS public.ShipmentType_Id_seq START 1000;
CREATE SEQUENCE IF NOT EXISTS public.CashBank_Id_seq START 1000;

-- Core business entity sequences
CREATE SEQUENCE IF NOT EXISTS public.Product_Id_seq START 1;
CREATE SEQUENCE IF NOT EXISTS public.Customer_Id_seq START 1;
CREATE SEQUENCE IF NOT EXISTS public.Vendor_Id_seq START 1;
CREATE SEQUENCE IF NOT EXISTS public.SalesOrder_Id_seq START 1;
CREATE SEQUENCE IF NOT EXISTS public.PurchaseOrder_Id_seq START 1;
CREATE SEQUENCE IF NOT EXISTS public.Invoice_Id_seq START 1;
CREATE SEQUENCE IF NOT EXISTS public.Bill_Id_seq START 1;
CREATE SEQUENCE IF NOT EXISTS public.Shipment_Id_seq START 1;
CREATE SEQUENCE IF NOT EXISTS public.PaymentVoucher_Id_seq START 1;
CREATE SEQUENCE IF NOT EXISTS public.PaymentReceived_Id_seq START 1;

-- Set sequence values after data migration (run AFTER importing existing data)
-- SELECT setval('public.Product_Id_seq', (SELECT COALESCE(MAX(Id), 0) FROM public.Product));
-- SELECT setval('public.Customer_Id_seq', (SELECT COALESCE(MAX(Id), 0) FROM public.Customer));
-- (Repeat for all sequences)
```

---

### 8.7 PostgreSQL Index Creation Script

**Create:** `/Docs/postgres-indexes.sql`

```sql
-- Foreign key indexes (PostgreSQL doesn't auto-create these)
CREATE INDEX IF NOT EXISTS idx_product_category ON public.Product(ProductCategoryId);
CREATE INDEX IF NOT EXISTS idx_product_uom ON public.Product(UnitOfMeasurementId);
CREATE INDEX IF NOT EXISTS idx_customer_type ON public.Customer(CustomerTypeId);
CREATE INDEX IF NOT EXISTS idx_vendor_type ON public.Vendor(VendorTypeId);
CREATE INDEX IF NOT EXISTS idx_salesorder_customer ON public.SalesOrder(CustomerId);
CREATE INDEX IF NOT EXISTS idx_salesorder_invoice ON public.SalesOrder(InvoiceId);
CREATE INDEX IF NOT EXISTS idx_purchaseorder_vendor ON public.PurchaseOrder(VendorId);
CREATE INDEX IF NOT EXISTS idx_purchaseorder_bill ON public.PurchaseOrder(BillId);
CREATE INDEX IF NOT EXISTS idx_invoice_salesorder ON public.Invoice(SalesOrderId);
CREATE INDEX IF NOT EXISTS idx_invoice_type ON public.Invoice(InvoiceTypeId);
CREATE INDEX IF NOT EXISTS idx_bill_purchaseorder ON public.Bill(PurchaseOrderId);
CREATE INDEX IF NOT EXISTS idx_bill_type ON public.Bill(BillTypeId);
CREATE INDEX IF NOT EXISTS idx_shipment_salesorder ON public.Shipment(SalesOrderId);
CREATE INDEX IF NOT EXISTS idx_shipment_type ON public.Shipment(ShipmentTypeId);
CREATE INDEX IF NOT EXISTS idx_paymentvoucher_bill ON public.PaymentVoucher(BillId);
CREATE INDEX IF NOT EXISTS idx_paymentvoucher_type ON public.PaymentVoucher(PaymentTypeId);
CREATE INDEX IF NOT EXISTS idx_paymentvoucher_cashbank ON public.PaymentVoucher(CashBankId);
CREATE INDEX IF NOT EXISTS idx_paymentreceived_invoice ON public.PaymentReceived(InvoiceId);
CREATE INDEX IF NOT EXISTS idx_paymentreceived_type ON public.PaymentReceived(PaymentTypeId);

-- Performance indexes (commonly queried columns)
CREATE INDEX IF NOT EXISTS idx_product_status ON public.Product(Status);
CREATE INDEX IF NOT EXISTS idx_product_rank ON public.Product(Rank);
CREATE INDEX IF NOT EXISTS idx_customer_status ON public.Customer(Status);
CREATE INDEX IF NOT EXISTS idx_customer_rank ON public.Customer(Rank);
CREATE INDEX IF NOT EXISTS idx_salesorder_status ON public.SalesOrder(Status);
CREATE INDEX IF NOT EXISTS idx_salesorder_creationdate ON public.SalesOrder(CreationDate);
CREATE INDEX IF NOT EXISTS idx_purchaseorder_creationdate ON public.PurchaseOrder(CreationDate);
```

---

## 9. Success Criteria

### Phase 1 Complete When:
- ✅ BaseDao refactored (no more raw SQL, all HQL)
- ✅ FluentNhibernateConfigurationPg created and tested
- ✅ Npgsql packages installed
- ✅ EnablePostgres toggle working
- ✅ Test project infrastructure created

### Phase 2 Complete When:
- ✅ All 9 configuration *MapPg.cs files created
- ✅ All 9 sequences created
- ✅ Integration tests passing for all configuration entities
- ✅ Configuration controllers working with PostgreSQL

### Phase 3 Complete When:
- ✅ CustomerMapPg, VendorMapPg, ProductMapPg created
- ✅ ProductService raw SQL converted to HQL
- ✅ Integration tests passing for all master entities
- ✅ Master entity controllers working with PostgreSQL

### Phase 4 Complete When:
- ✅ All order/document *MapPg.cs files created
- ✅ Composite key mappings (SalesOrderLine, PurchaseOrderLine) working
- ✅ Circular FK relationships resolved
- ✅ Integration tests passing for all transactional flows

### Phase 5 Complete When:
- ✅ All 10 services tested with PostgreSQL
- ✅ Cross-entity operations tested (stock updates)
- ✅ Transaction management validated
- ✅ Performance benchmarks documented

### Phase 6 Complete When:
- ✅ All 20 controllers support EnablePostgres toggle
- ✅ End-to-end tests passing
- ✅ Performance validated under load
- ✅ System is production-ready

---

## 10. Key Observations & Recommendations

### Architecture Strengths
1. **Clean layered architecture** - Clear separation of concerns makes migration easier
2. **Generic base classes** - Fix once (BaseDao), benefit all entities
3. **NHibernate ORM** - Most SQL is abstracted, minimal direct SQL dependencies
4. **Small codebase** - 22 entities is manageable scope
5. **Feature toggles** - EnablePostgres allows gradual rollout and easy rollback

### Critical Blockers
1. **⚠️ MUST refactor BaseDao raw SQL BEFORE starting PostgreSQL work**
   - Security vulnerability (SQL injection via string interpolation)
   - Affects 19 entities (all with Rank field)
   - Blocks all mapping work

2. **Missing test infrastructure**
   - No existing tests to validate migration correctness
   - Must create from scratch
   - Increases migration risk

### Quick Wins
1. **Configuration entities (9)** - Simple, follow identical pattern, can show early progress
2. **Service layer** - Mostly database-agnostic, minimal changes needed
3. **Controllers** - Only need EnablePostgres toggle, no logic changes

### Recommended Approach
1. **Start with foundation** (BaseDao, session factory, toggles) - Week 1
2. **Validate with configuration entities** - Week 2 (low risk, quick wins)
3. **Migrate master entities** - Week 3 (Customer, Vendor, Product)
4. **Tackle complex entities** - Week 4 (Orders, composite keys)
5. **Comprehensive testing** - Week 5-6 (services, controllers, end-to-end)

**Total Estimated Duration:** 6 weeks (1 developer) OR 3-4 weeks (2-3 developers with parallelization)

---

## 11. Next Steps

1. **Review this migration plan** with technical lead and stakeholders
2. **Set up PostgreSQL 15 development environment** (local + test server)
3. **Create migration backlog** in JIRA/Azure DevOps based on this document
4. **Assign Phase 1 work** to senior developer (BaseDao refactoring is critical)
5. **Schedule kickoff meeting** to align team on approach and priorities
6. **Establish testing strategy** and create IMS.Dao.Tests project structure
7. **Document rollback procedures** in case of production issues

---

**Document Version:** 1.0
**Last Updated:** February 2, 2026
**Author:** Claude Code (Autonomous Agent)
**Status:** Ready for Review
