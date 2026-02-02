# Dependency Analysis: Inventory Management System (IMS) Domain

**Date:** 2026-02-02
**Domain:** Inventory Management System (IMS)
**Source:** phase1-02-component-inventory-INVENTORY.md
**Analysis Type:** Internal and External Dependencies, Blocking Analysis

---

## Executive Summary

This dependency analysis maps all internal and external dependencies within the IMS domain for the NHibernate PostgreSQL migration. The analysis reveals:

- **Foundation Layer (BaseDao)** is the critical bottleneck - all other components depend on it
- **No external domain dependencies** - IMS is a self-contained application
- **Infrastructure dependencies** include NHibernate session factory configuration and raw SQL utilities
- **Composite key entities** (SalesOrderLine, PurchaseOrderLine) have special dependencies on Product entity
- **Opportunity for parallelization** - After foundation work, 9 configuration entities can be migrated in parallel

**Critical Path:** BaseDao → Configuration Mappings → Core Entity Mappings → Services → Controllers

---

## 1. DEPENDENCY GRAPH

### 1.1 Foundation Infrastructure

```
Foundation Layer (CRITICAL - Blocks everything else)
├── BaseDao<TEntity>
│   ├── IBaseDao<TEntity> interface
│   ├── NHibernate session (ISession) - provided by session factory
│   ├── Raw SQL methods (UpdateRank, UpdateRankOnDelete, ExecuteRawSqlQuery)
│   └── GetCategoryBasedProductCount (SQL Server-specific)
│
├── FluentNhibernateConfiguration
│   ├── SQL Server 2012 dialect
│   ├── Connection string: "DefaultConnection"
│   ├── Mapping assembly: IMS.Dao
│   └── Session factory configuration
│
└── NuGet Dependencies
    ├── NHibernate 5.3.3
    ├── FluentNHibernate 3.2.1
    ├── Npgsql (MISSING - must install)
    └── NHibernate.Driver.Npgsql (MISSING - must install)
```

**Migration Requirements:**
1. **FluentNhibernateConfigurationPg.cs** (NEW) - PostgreSQL session factory
   - PostgreSQL dialect
   - Connection string: "PgConnectionString"
   - Mapping assembly: IMS.Dao (include *MapPg classes)

2. **BaseDao refactoring** (MODIFY)
   - Replace raw SQL with HQL or PostgreSQL-compatible queries
   - Remove `typeof(TEntity).Name` string interpolation

3. **NuGet packages** (ADD)
   - Install Npgsql 7.0.0
   - Install NHibernate.Driver.Npgsql 5.3.3

---

### 1.2 External Domain Dependencies

**Status:** ✅ **NONE**

This is a self-contained Inventory Management System with no dependencies on other domains or external systems (e.g., Member, Identity, Communication, File Storage).

**Authentication:** Uses ASP.NET Identity (Entity Framework-based), which is separate from the NHibernate data layer. No migration required for authentication.

---

### 1.3 Internal Dependency Hierarchy

```
IMS Domain Structure:

┌─────────────────────────────────────────────────────────────────┐
│ FOUNDATION LAYER (Level 0 - CRITICAL PATH)                      │
├─────────────────────────────────────────────────────────────────┤
│ • BaseDao<TEntity> (Complex)                                     │
│ • FluentNhibernateConfiguration (Medium)                         │
│ • IBaseEntity, BaseEntity, ConfigurationEntity (Simple)          │
└─────────────────────────────────────────────────────────────────┘
                              ↓ depends on
┌─────────────────────────────────────────────────────────────────┐
│ ENTITY LAYER (Level 1 - No dependencies except base entities)   │
├─────────────────────────────────────────────────────────────────┤
│ Configuration Entities (9) - All independent:                    │
│ • ProductCategory                                                │
│ • UnitOfMeasurement                                              │
│ • CustomerType, VendorType                                       │
│ • BillType, InvoiceType, PaymentType, ShipmentType              │
│ • CashBank                                                       │
│                                                                  │
│ Master Entities (3) - Independent:                               │
│ • Customer                                                       │
│ • Vendor                                                         │
│ • Product → depends on: ProductCategory, UnitOfMeasurement       │
└─────────────────────────────────────────────────────────────────┘
                              ↓ depends on
┌─────────────────────────────────────────────────────────────────┐
│ MAPPING LAYER (Level 2 - Depends on entities + BaseDao)         │
├─────────────────────────────────────────────────────────────────┤
│ Configuration Mappings (9) - Can be done in parallel:            │
│ • ProductCategoryMap → ProductCategory                           │
│ • UnitOfMeasurementMap → UnitOfMeasurement                       │
│ • CustomerTypeMap → CustomerType                                 │
│ • VendorTypeMap → VendorType                                     │
│ • BillTypeMap → BillType                                         │
│ • InvoiceTypeMap → InvoiceType                                   │
│ • PaymentTypeMap → PaymentType                                   │
│ • ShipmentTypeMap → ShipmentType                                 │
│ • CashBankMap → CashBank                                         │
│                                                                  │
│ Master Entity Mappings (3):                                      │
│ • CustomerMap → Customer, CustomerType                           │
│ • VendorMap → Vendor, VendorType                                 │
│ • ProductMap → Product, ProductCategory, UnitOfMeasurement       │
└─────────────────────────────────────────────────────────────────┘
                              ↓ depends on
┌─────────────────────────────────────────────────────────────────┐
│ ORDER & DOCUMENT LAYER (Level 3 - Depends on master entities)   │
├─────────────────────────────────────────────────────────────────┤
│ Order Entities & Mappings:                                       │
│ • SalesOrder, SalesOrderMap → Customer, Invoice                  │
│ • PurchaseOrder, PurchaseOrderMap → Vendor, Bill                 │
│                                                                  │
│ Order Line Items (COMPLEX - Composite Keys):                     │
│ • SalesOrderLine, SalesOrderLineMap → SalesOrder, Product        │
│ • PurchaseOrderLine, PurchaseOrderLineMap → PurchaseOrder, Product│
│                                                                  │
│ Document Entities & Mappings:                                    │
│ • Invoice, InvoiceMap → InvoiceType, SalesOrder                  │
│ • Bill, BillMap → BillType, PurchaseOrder                        │
│ • Shipment, ShipmentMap → SalesOrder, ShipmentType               │
│                                                                  │
│ Payment Entities & Mappings:                                     │
│ • PaymentReceived, PaymentReceivedMap → Invoice, PaymentType     │
│ • PaymentVoucher, PaymentVoucherMap → Bill, PaymentType, CashBank│
└─────────────────────────────────────────────────────────────────┘
                              ↓ depends on
┌─────────────────────────────────────────────────────────────────┐
│ SERVICE LAYER (Level 4 - Depends on BaseDao + Mappings)         │
├─────────────────────────────────────────────────────────────────┤
│ Base Services (2):                                               │
│ • BaseSecondaryService<TEntity> → BaseDao<TEntity>               │
│ • BaseConfigurationService<TDto, TDtoForm, TEntity> → BaseDao    │
│                                                                  │
│ Secondary Services (10):                                         │
│ • ProductService → BaseDao<Product>                              │
│ • CustomerService → BaseDao<Customer>                            │
│ • VendorService → BaseDao<Vendor>                                │
│ • SalesOrderService → BaseDao<SalesOrder>, BaseDao<Product>      │
│ • PurchaseOrderService → BaseDao<PurchaseOrder>                  │
│ • InvoiceService → BaseDao<Invoice>                              │
│ • BillService → BaseDao<Bill>                                    │
│ • ShipmentService → BaseDao<Shipment>                            │
│ • PaymentVoucherService → BaseDao<PaymentVoucher>                │
│ • PaymentReceiveService → BaseDao<PaymentReceived>               │
└─────────────────────────────────────────────────────────────────┘
                              ↓ depends on
┌─────────────────────────────────────────────────────────────────┐
│ CONTROLLER LAYER (Level 5 - Depends on Services)                │
├─────────────────────────────────────────────────────────────────┤
│ Main Controllers (10):                                           │
│ • ProductController → ProductService                             │
│ • CustomerController → CustomerService                           │
│ • VendorController → VendorService                               │
│ • SalesOrderController → SalesOrderService                       │
│ • PurchaseOrderController → PurchaseOrderService                 │
│ • InvoiceController → InvoiceService                             │
│ • BillController → BillService                                   │
│ • ShipmentController → ShipmentService                           │
│ • PaymentVoucherController → PaymentVoucherService               │
│ • PaymentReceiveController → PaymentReceiveService               │
│                                                                  │
│ Configuration Controllers (10):                                  │
│ • ProductCategoryController → BaseConfigurationService           │
│ • UOMController → BaseConfigurationService                       │
│ • CustomerTypeController → BaseConfigurationService              │
│ • VendorTypeController → BaseConfigurationService                │
│ • BillTypeController → BaseConfigurationService                  │
│ • InvoiceTypeController → BaseConfigurationService               │
│ • PaymentTypeController → BaseConfigurationService               │
│ • ShipmentTypeController → BaseConfigurationService              │
│ • CashBankController → BaseConfigurationService                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. DETAILED INTERNAL DEPENDENCIES

### 2.1 Data Access Layer Dependencies

| Component | Depends On | Blocks | Complexity | Critical Path? |
|-----------|------------|--------|-----------|---------------|
| **BaseDao<TEntity>** | NHibernate ISession, IBaseEntity | ALL mappings, ALL services | **Complex** | ✅ **YES** |
| **FluentNhibernateConfiguration** | NHibernate, SQL Server connection | BaseDao, ALL services | **Medium** | ✅ **YES** |

**Dependency Details:**

**BaseDao<TEntity>** provides these methods used by all services:
- `GetById(long id, ISession session)` - Used by: ALL services
- `GetAll(ISession session)` - Used by: ALL services
- `GetAll(ISession session, DataRequest dataRequest)` - Used by: ALL services (grid operations)
- `Create(TEntity entity, ISession session)` - Used by: ALL services
- `Update(TEntity entity, ISession session)` - Used by: ALL services
- `Delete(TEntity entity, ISession session)` - Used by: ALL services
- `GetTotalCount(ISession session)` - Used by: ALL services (pagination)
- `UpdateRank(...)` - Used by: ALL services (ranking operations)
- `GetHighestRank(ISession session)` - Used by: ALL services (ranking operations)
- `GetMonthlyTotalSales(ISession session)` - Used by: SalesOrderService
- `GetCategoryBasedProductCount(ISession session, string sql)` - Used by: ProductService

**SQL Server-Specific Code in BaseDao:**
- Lines 238-252: `UpdateRank()` - Uses `typeof(TEntity).Name` for table name
- Lines 258-263: `UpdateRankOnDelete()` - Uses `typeof(TEntity).Name` for table name
- Lines 98-105: `GetCategoryBasedProductCount()` - Accepts raw SQL string

---

### 2.2 Mapping Layer Dependencies

#### Configuration Entities (9 - Independent, Can Parallelize)

| Mapping | Entity | FK Dependencies | Can Start When | Complexity |
|---------|--------|----------------|---------------|-----------|
| **ProductCategoryMap** | ProductCategory | None | BaseDao ready | Simple |
| **UnitOfMeasurementMap** | UnitOfMeasurement | None | BaseDao ready | Simple |
| **CustomerTypeMap** | CustomerType | None | BaseDao ready | Simple |
| **VendorTypeMap** | VendorType | None | BaseDao ready | Simple |
| **BillTypeMap** | BillType | None | BaseDao ready | Simple |
| **InvoiceTypeMap** | InvoiceType | None | BaseDao ready | Simple |
| **PaymentTypeMap** | PaymentType | None | BaseDao ready | Simple |
| **ShipmentTypeMap** | ShipmentType | None | BaseDao ready | Simple |
| **CashBankMap** | CashBank | None | BaseDao ready | Simple |

**Migration Strategy:** All 9 configuration mappings can be migrated in parallel after BaseDao is ready.

---

#### Core Business Entities (Master Data)

| Mapping | Entity | FK Dependencies | Depends On Mappings | Complexity |
|---------|--------|----------------|---------------------|-----------|
| **CustomerMap** | Customer | CustomerTypeId | CustomerTypeMap | Medium |
| **VendorMap** | Vendor | VendorTypeId | VendorTypeMap | Medium |
| **ProductMap** | Product | ProductCategoryId, UnitOfMeasurementId | ProductCategoryMap, UnitOfMeasurementMap | Medium |

**Dependency Chain:**
- **CustomerMap** → requires **CustomerTypeMap** complete
- **VendorMap** → requires **VendorTypeMap** complete
- **ProductMap** → requires **ProductCategoryMap** + **UnitOfMeasurementMap** complete

---

#### Order & Document Entities (Complex Dependencies)

| Mapping | Entity | FK Dependencies | Depends On Mappings | Complexity | Special Notes |
|---------|--------|----------------|---------------------|-----------|---------------|
| **SalesOrderMap** | SalesOrder | CustomerId, InvoiceId (nullable) | CustomerMap | Medium | Circular ref with Invoice (can be null) |
| **PurchaseOrderMap** | PurchaseOrder | VendorId, BillId (nullable) | VendorMap | Medium | Circular ref with Bill (can be null) |
| **InvoiceMap** | Invoice | InvoiceTypeId, SalesOrderId | InvoiceTypeMap, SalesOrderMap | Medium | Circular ref with SalesOrder |
| **BillMap** | Bill | BillTypeId, PurchaseOrderId | BillTypeMap, PurchaseOrderMap | Medium | Circular ref with PurchaseOrder |
| **ShipmentMap** | Shipment | SalesOrderId, ShipmentTypeId | SalesOrderMap, ShipmentTypeMap | Medium | |
| **PaymentReceivedMap** | PaymentReceived | InvoiceId, PaymentTypeId | InvoiceMap, PaymentTypeMap | Medium | |
| **PaymentVoucherMap** | PaymentVoucher | BillId, PaymentTypeId, CashBankId | BillMap, PaymentTypeMap, CashBankMap | Medium | |

**Circular Dependencies (Handle with Nullable FKs):**
- **SalesOrder ↔ Invoice**: SalesOrder.InvoiceId (nullable), Invoice.SalesOrderId (not null)
- **PurchaseOrder ↔ Bill**: PurchaseOrder.BillId (nullable), Bill.PurchaseOrderId (not null)

**Resolution Strategy:** Nullable FKs allow initial record creation, then update FK later.

---

#### Order Line Items (Composite Keys - High Complexity)

| Mapping | Entity | Composite Key | FK Dependencies | Depends On Mappings | Complexity |
|---------|--------|---------------|----------------|---------------------|-----------|
| **SalesOrderLineMap** | SalesOrderLine | (SalesOrderId, ProductId) | SalesOrderId, ProductId | SalesOrderMap, ProductMap | **Complex** |
| **PurchaseOrderLineMap** | PurchaseOrderLine | (PurchaseOrderId, ProductId) | PurchaseOrderId, ProductId | PurchaseOrderMap, ProductMap | **Complex** |

**Special Handling Required:**
- NHibernate composite key configuration in PostgreSQL mappings
- Ensure both FK columns are part of composite key
- Test cascading operations carefully

---

### 2.3 Service Layer Dependencies

#### Base Services

| Service | Depends On | Used By | Complexity |
|---------|------------|---------|-----------|
| **BaseSecondaryService<TEntity>** | BaseDao<TEntity> | All 10 secondary services | Medium |
| **BaseConfigurationService<TDto, TDtoForm, TEntity>** | BaseDao<TEntity> | All 10 configuration controllers | **Complex** |

---

#### Secondary Services (10)

| Service | Instantiates DAO | Cross-Entity Dependencies | SQL Dependencies | Complexity | Migration Impact |
|---------|-----------------|--------------------------|-----------------|-----------|------------------|
| **ProductService** | `BaseDao<Product>` | None | **YES** (line 83-90) | Medium | **Medium** |
| **CustomerService** | `BaseDao<Customer>` | None | No | Simple | Low |
| **VendorService** | `BaseDao<Vendor>` | None | No | Simple | Low |
| **SalesOrderService** | `BaseDao<SalesOrder>` | **YES** (`BaseDao<Product>`, line 43) | No | Medium | Low |
| **PurchaseOrderService** | `BaseDao<PurchaseOrder>` | Likely `BaseDao<Product>` | No | Medium | Low |
| **InvoiceService** | `BaseDao<Invoice>` | None | No | Medium | Low |
| **BillService** | `BaseDao<Bill>` | None | No | Medium | Low |
| **ShipmentService** | `BaseDao<Shipment>` | None | No | Simple | Low |
| **PaymentVoucherService** | `BaseDao<PaymentVoucher>` | None | No | Medium | Low |
| **PaymentReceiveService** | `BaseDao<PaymentReceived>` | None | No | Medium | Low |

**Cross-Entity Dependencies:**

**SalesOrderService.Create()** (lines 43-55):
```csharp
var productDao = new BaseDao<Product>();  // Cross-entity dependency
foreach (var salesOrderLine in mappedSalesOrder.SalesOrderLines)
{
    salesOrderLine.Product = await productDao.GetById(salesOrderLine.ProductId, session);
    salesOrderLine.Product.StockQuantity -= salesOrderLine.Quantity;  // Updates Product
    await productDao.Update(salesOrderLine.Product, session);
}
```

**Dependency:** SalesOrderService → BaseDao<SalesOrder> + BaseDao<Product>

**Blocking:** SalesOrderService requires both SalesOrderMap and ProductMap to be migrated first.

---

**ProductService SQL Dependency** (lines 83-90):
```csharp
var sql = @"
    SELECT C.Name AS CategoryName, SUM(P.StockQuantity) AS NumberOfProducts
    FROM ProductCategory C
    LEFT JOIN Product P ON C.Id = P.ProductCategoryId
    GROUP BY C.Name";
```

**Migration Required:** Convert to HQL or PostgreSQL-compatible SQL.

---

### 2.4 Controller Layer Dependencies

All controllers depend on services and NHibernate session factory. No direct database dependencies.

| Controller | Service Dependency | Session Factory | Complexity | Migration Impact |
|-----------|-------------------|----------------|-----------|------------------|
| **ProductController** | ProductService | FluentNhibernateConfiguration | Medium | Low |
| **CustomerController** | CustomerService | FluentNhibernateConfiguration | Simple | Low |
| **VendorController** | VendorService | FluentNhibernateConfiguration | Simple | Low |
| **SalesOrderController** | SalesOrderService | FluentNhibernateConfiguration | Medium | Low |
| **PurchaseOrderController** | PurchaseOrderService | FluentNhibernateConfiguration | Medium | Low |
| **InvoiceController** | InvoiceService | FluentNhibernateConfiguration | Medium | Low |
| **BillController** | BillService | FluentNhibernateConfiguration | Medium | Low |
| **ShipmentController** | ShipmentService | FluentNhibernateConfiguration | Simple | Low |
| **PaymentVoucherController** | PaymentVoucherService | FluentNhibernateConfiguration | Medium | Low |
| **PaymentReceiveController** | PaymentReceiveService | FluentNhibernateConfiguration | Medium | Low |
| **All Config Controllers (10)** | BaseConfigurationService | FluentNhibernateConfiguration | Simple | Low |

**Session Factory Dependency:**
All controllers use `FluentNhibernateConfiguration.OpenSession()` to get NHibernate session.

**Migration Strategy:**
- Add `EnablePostgres` toggle in controllers
- Use `FluentNhibernateConfigurationPg.OpenSession()` when `EnablePostgres = true`
- Use `FluentNhibernateConfiguration.OpenSession()` when `EnablePostgres = false`

---

## 3. BLOCKING ANALYSIS

### 3.1 Critical Path

```
1. BaseDao<TEntity> refactoring (BLOCKS EVERYTHING)
   ↓
2. FluentNhibernateConfigurationPg (BLOCKS EVERYTHING)
   ↓
3. Configuration Entity Mappings (9 entities - can parallelize)
   ↓
4. Master Entity Mappings (Customer, Vendor, Product)
   ↓
5. Order & Document Mappings (SalesOrder, PurchaseOrder, Invoice, Bill, etc.)
   ↓
6. Composite Key Mappings (SalesOrderLine, PurchaseOrderLine)
   ↓
7. Service Layer Testing
   ↓
8. Controller Integration Testing
   ↓
9. End-to-End Testing
```

---

### 3.2 Blocking Table

| Component | Blocked By | Blocks | Can Start When | Estimated Work Size |
|-----------|------------|--------|----------------|-------------------|
| **BaseDao<TEntity> refactoring** | NuGet packages (Npgsql) | ALL mappings, ALL services | Day 1 | **Large** (3-5 days) |
| **FluentNhibernateConfigurationPg** | NuGet packages | ALL mappings, ALL services | Day 1 | **Medium** (1-2 days) |
| **NuGet package installation** | Nothing | BaseDao, SessionFactory | Day 1 | **Small** (1 hour) |
| **Configuration Mappings (9)** | BaseDao, SessionFactory | Master entity mappings | BaseDao + SessionFactory ready | **Medium** (2-3 days, can parallelize) |
| **CustomerMap** | CustomerTypeMap | SalesOrderMap, InvoiceMap | CustomerTypeMap done | **Small** (0.5 day) |
| **VendorMap** | VendorTypeMap | PurchaseOrderMap, BillMap | VendorTypeMap done | **Small** (0.5 day) |
| **ProductMap** | ProductCategoryMap, UnitOfMeasurementMap | SalesOrderLineMap, PurchaseOrderLineMap | ProductCategoryMap + UnitOfMeasurementMap done | **Small** (0.5 day) |
| **SalesOrderMap** | CustomerMap | SalesOrderLineMap, InvoiceMap, ShipmentMap | CustomerMap done | **Medium** (1 day) |
| **PurchaseOrderMap** | VendorMap | PurchaseOrderLineMap, BillMap | VendorMap done | **Medium** (1 day) |
| **InvoiceMap** | SalesOrderMap, InvoiceTypeMap | PaymentReceivedMap | SalesOrderMap + InvoiceTypeMap done | **Small** (0.5 day) |
| **BillMap** | PurchaseOrderMap, BillTypeMap | PaymentVoucherMap | PurchaseOrderMap + BillTypeMap done | **Small** (0.5 day) |
| **SalesOrderLineMap** | SalesOrderMap, ProductMap | SalesOrderService | SalesOrderMap + ProductMap done | **Large** (1-2 days, composite key) |
| **PurchaseOrderLineMap** | PurchaseOrderMap, ProductMap | PurchaseOrderService | PurchaseOrderMap + ProductMap done | **Large** (1-2 days, composite key) |
| **ShipmentMap** | SalesOrderMap, ShipmentTypeMap | ShipmentService | SalesOrderMap + ShipmentTypeMap done | **Small** (0.5 day) |
| **PaymentReceivedMap** | InvoiceMap, PaymentTypeMap | PaymentReceiveService | InvoiceMap + PaymentTypeMap done | **Small** (0.5 day) |
| **PaymentVoucherMap** | BillMap, PaymentTypeMap, CashBankMap | PaymentVoucherService | BillMap + PaymentTypeMap + CashBankMap done | **Small** (0.5 day) |
| **ProductService refactoring** | ProductMap, BaseDao | ProductController | ProductMap done + BaseDao ready | **Medium** (1 day, SQL conversion) |
| **All other services (9)** | Respective mappings, BaseDao | Respective controllers | Respective mappings + BaseDao done | **Small-Medium** (0.5-1 day each) |
| **All controllers (20)** | Respective services, SessionFactory | End-to-end testing | Services + SessionFactory done | **Small** (0.5 day each) |
| **Integration tests** | BaseDao, Mappings, Services | Production deployment | All components ready | **Large** (3-5 days) |

---

### 3.3 Parallelization Opportunities

**Phase 1: Foundation (Sequential - 4-7 days)**
- ❌ Cannot parallelize: BaseDao and SessionFactory are critical bottlenecks

**Phase 2: Configuration Entities (Parallel - 2-3 days)**
- ✅ **Can parallelize all 9 configuration mappings** after Phase 1 complete
- Assign 2-3 developers, each takes 3 entities

**Phase 3: Master Entities (Parallel - 1 day)**
- ✅ **Can parallelize Customer, Vendor, Product** after their respective configuration mappings done
- Assign 1 developer per entity

**Phase 4: Order & Document Entities (Semi-parallel - 3-4 days)**
- ✅ **Can parallelize SalesOrder + PurchaseOrder** (no cross-dependency)
- ✅ **Can parallelize Invoice + Bill** after SalesOrder + PurchaseOrder done
- ✅ **Can parallelize Shipment, PaymentReceived, PaymentVoucher** after Invoice + Bill done
- ❌ Cannot parallelize SalesOrderLine + PurchaseOrderLine (require Product + respective Order entities)

**Phase 5: Services (Parallel - 3-5 days)**
- ✅ **Can parallelize all 10 services** after their respective mappings done
- Assign 2-3 developers, each takes 3-4 services

**Phase 6: Controllers (Parallel - 2-3 days)**
- ✅ **Can parallelize all 20 controllers** after services done
- Mostly configuration changes (EnablePostgres toggle)

**Phase 7: Testing (Semi-parallel - 5-7 days)**
- ✅ Can write tests in parallel with implementation
- Integration tests require all components ready

---

## 4. INFRASTRUCTURE DEPENDENCIES

### 4.1 NHibernate Session Factory

**Current Implementation:**
- File: `/IMS.Services/Helpers/FluentNhibernateConfiguration.cs`
- Dialect: SQL Server 2012
- Connection: "DefaultConnection" from web.config
- Mapping: Scans IMS.Dao assembly for FluentNHibernate ClassMap<T>

**Required for PostgreSQL:**
- File: `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` (NEW)
- Dialect: PostgreSQL
- Connection: "PgConnectionString" from web.config
- Mapping: Scans IMS.Dao assembly for *MapPg classes

**Migration Pattern:**
```csharp
// In web.config
<add key="EnablePostgres" value="false" />
<add name="PgConnectionString" connectionString="Host=localhost;Database=ims_db;Username=postgres;Password=..." />

// In controllers/services
var enablePostgres = ConfigurationManager.AppSettings["EnablePostgres"] == "true";
var session = enablePostgres
    ? FluentNhibernateConfigurationPg.OpenSession()
    : FluentNhibernateConfiguration.OpenSession();
```

---

### 4.2 Raw SQL Utilities

**BaseDao.UpdateRank()** (lines 238-252):
```csharp
var sql = isPromoted ? $@"
    UPDATE {typeof(TEntity).Name}
    SET Rank = Rank + 1
    WHERE Rank >= {newRank} AND Rank < {oldRank};
    UPDATE {typeof(TEntity).Name}
    SET Rank = {newRank}
    WHERE Id = {id}
" : $@"
    UPDATE {typeof(TEntity).Name}
    SET Rank = Rank - 1
    WHERE Rank <= {newRank} AND Rank > {oldRank};
    UPDATE {typeof(TEntity).Name}
    SET Rank = {newRank}
    WHERE Id = {id}
";
```

**Issue:** Uses `typeof(TEntity).Name` which returns C# class name (e.g., "Product"), not database table name.

**SQL Server behavior:** SQL Server is case-insensitive, accepts both "Product" and "product".

**PostgreSQL behavior:** PostgreSQL is case-sensitive, expects lowercase unquoted identifiers ("product" not "Product").

**Migration Strategy:**
1. **Option A (Recommended):** Convert to HQL
```csharp
var hql = isPromoted
    ? "UPDATE TEntity SET Rank = Rank + 1 WHERE Rank >= :newRank AND Rank < :oldRank"
    : "UPDATE TEntity SET Rank = Rank - 1 WHERE Rank <= :newRank AND Rank > :oldRank";
session.CreateQuery(hql).SetParameter("newRank", newRank).SetParameter("oldRank", oldRank).ExecuteUpdate();

hql = "UPDATE TEntity SET Rank = :newRank WHERE Id = :id";
session.CreateQuery(hql).SetParameter("newRank", newRank).SetParameter("id", id).ExecuteUpdate();
```

2. **Option B:** Use NHibernate metadata to get actual table name
```csharp
var sessionFactory = session.SessionFactory;
var metadata = sessionFactory.GetClassMetadata(typeof(TEntity));
var tableName = metadata.TableName.ToLower();  // Force lowercase
```

---

### 4.3 Bulk Copy Operations

**Status:** ❌ **NOT USED** in this codebase.

No bulk copy operations found. All inserts/updates are single-record operations via NHibernate.

---

### 4.4 Temp Tables

**Status:** ❌ **NOT USED** in this codebase.

No temporary table usage found.

---

### 4.5 Error Categorization

**Status:** ❌ **NOT IMPLEMENTED** in this codebase.

No database-specific error handlers found. All errors are logged generically via log4net.

**Recommendation:** Add PostgreSQL error categorization for:
- Unique constraint violations (23505)
- Foreign key violations (23503)
- Connection failures (08000, 08003, 08006)
- Timeout errors (57014)

---

## 5. TEST DEPENDENCIES

### 5.1 Current Test Status

**Status:** ❌ **NO TESTS EXIST**

No test projects found in the solution. Must create test infrastructure from scratch.

---

### 5.2 Required Test Projects

| Test Project | Purpose | Dependencies | Complexity |
|-------------|---------|--------------|-----------|
| **IMS.Dao.Tests** | Unit tests for BaseDao, integration tests for mappings | NUnit, NHibernate, PostgreSQL test database | Medium |
| **IMS.Services.Tests** | Unit tests for services, integration tests with PostgreSQL | NUnit, Moq (for mocking), PostgreSQL test database | Medium |
| **IMS.WEB.Tests** | Controller tests (optional, can use Postman/Swagger) | NUnit, Moq | Simple |

---

### 5.3 Test Data Dependencies

**Seed Data Required:**
- Configuration entities (ProductCategory, UnitOfMeasurement, CustomerType, etc.)
- Master entities (Customer, Vendor, Product)
- Order entities (SalesOrder, PurchaseOrder)
- Document entities (Invoice, Bill)

**Test Data Strategy:**
1. **SQL scripts** for initial seed data
2. **Builder pattern** for test data (e.g., ProductBuilder, CustomerBuilder)
3. **Database cleanup** after each test (transaction rollback in `[TearDown]`)

**Test Categories:**
- `[Category("Unit")]` - Pure unit tests, no database
- `[Category("Integration")]` - Tests requiring database
- `[Category("RequiresPostgreSQL")]` - PostgreSQL-specific tests
- `[Category("RequiresSQLServer")]` - SQL Server-specific tests (for comparison)

---

### 5.4 Test Environment Setup

**Required:**
- PostgreSQL 15 test database instance
- Connection string: "TestPgConnectionString" in app.config
- Database initialization script
- Seed data script

**Test Database Lifecycle:**
```csharp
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
```

---

## 6. CRITICAL PATH SUMMARY

### 6.1 Must Complete Before Anything Else (BLOCKING)

1. ✅ **Install NuGet packages** (Npgsql, NHibernate.Driver.Npgsql)
2. ✅ **Create FluentNhibernateConfigurationPg.cs** (PostgreSQL session factory)
3. ✅ **Refactor BaseDao<TEntity>** (remove raw SQL, use HQL)
4. ✅ **Add EnablePostgres toggle** (web.config + controller logic)
5. ✅ **Create test project** (IMS.Dao.Tests)

**Estimated Time:** 4-7 days (1 developer, full-time)

**Complexity:** **High** - These components are critical bottlenecks

---

### 6.2 Can Start After Foundation Ready (PARALLELIZABLE)

6. ✅ **Create 9 configuration entity mappings** (*MapPg.cs)
   - Can be done in parallel by 2-3 developers
   - Estimated time: 2-3 days

7. ✅ **Create master entity mappings** (Customer, Vendor, Product)
   - Can be done in parallel after configuration mappings done
   - Estimated time: 1 day

---

### 6.3 Requires Master Entities (SEMI-PARALLELIZABLE)

8. ✅ **Create order & document mappings** (SalesOrder, PurchaseOrder, Invoice, Bill, Shipment, Payments)
   - Some parallelization possible
   - Estimated time: 3-4 days

9. ✅ **Create composite key mappings** (SalesOrderLine, PurchaseOrderLine)
   - High complexity, requires careful testing
   - Estimated time: 2-3 days

---

### 6.4 Final Integration (SEQUENTIAL)

10. ✅ **Refactor ProductService** (convert raw SQL to HQL)
    - Estimated time: 1 day

11. ✅ **Test all services** (integration tests against PostgreSQL)
    - Can parallelize service tests
    - Estimated time: 3-5 days

12. ✅ **Update controllers** (EnablePostgres toggle)
    - Mostly configuration changes
    - Estimated time: 2-3 days

13. ✅ **End-to-end testing** (full system test)
    - Estimated time: 3-5 days

---

## 7. RISK ANALYSIS

### 7.1 High-Risk Components

| Component | Risk Level | Risk Factors | Mitigation Strategy |
|-----------|-----------|--------------|-------------------|
| **BaseDao<TEntity>** | 🔴 **CRITICAL** | Used by everything; raw SQL; string interpolation | Refactor first; extensive testing; use HQL |
| **SalesOrderLine / PurchaseOrderLine** | 🔴 **HIGH** | Composite keys; NHibernate complexity | Prototype first; dedicated testing |
| **FluentNhibernateConfigurationPg** | 🟡 **MEDIUM** | Session factory configuration; wrong dialect breaks everything | Test thoroughly with simple entity first |
| **ProductService.GetCategoryBasedProductsCount()** | 🟡 **MEDIUM** | Raw SQL query | Convert to HQL; verify results match SQL Server |
| **Circular FK dependencies** | 🟡 **MEDIUM** | SalesOrder ↔ Invoice, PurchaseOrder ↔ Bill | Use nullable FKs; test creation order |

---

### 7.2 Low-Risk Components

- All configuration entities (9) - Simple, no dependencies
- All DTOs (19) - Database-agnostic
- Most services (8 out of 10) - No SQL dependencies
- All controllers (20) - Database-agnostic, delegate to services

---

## 8. WORK SEQUENCING RECOMMENDATION

### Optimal Work Order (Minimizes Blocking)

**Sprint 1: Foundation (Week 1)**
1. Install NuGet packages
2. Create FluentNhibernateConfigurationPg
3. Refactor BaseDao (remove raw SQL)
4. Create test project infrastructure
5. Test foundation with ProductCategory (simplest entity)

**Sprint 2: Configuration Entities (Week 2)**
6. Create all 9 configuration *MapPg.cs files (parallelize)
7. Test all configuration entity CRUD operations
8. Migrate all 10 configuration controllers

**Sprint 3: Master Entities (Week 3)**
9. Create CustomerMap, VendorMap, ProductMap
10. Test master entity CRUD operations
11. Refactor ProductService SQL query

**Sprint 4: Orders & Documents (Week 4)**
12. Create SalesOrderMap, PurchaseOrderMap
13. Create InvoiceMap, BillMap
14. Create ShipmentMap, PaymentReceivedMap, PaymentVoucherMap
15. Test order & document CRUD operations

**Sprint 5: Composite Keys & Services (Week 5)**
16. Create SalesOrderLineMap, PurchaseOrderLineMap (high complexity)
17. Test composite key operations thoroughly
18. Migrate all 10 secondary services
19. Test cross-entity operations (SalesOrderService → Product stock)

**Sprint 6: Controllers & Integration (Week 6)**
20. Add EnablePostgres toggle to all 20 controllers
21. Integration testing (all controllers + all services)
22. Performance testing and optimization
23. End-to-end testing

**Total Estimated Time:** 6 weeks (1 developer) OR 3-4 weeks (2-3 developers with parallelization)

---

## APPENDIX: Dependency Matrix

### Entity → Mapping → Service → Controller Dependency Chain

| Entity | Mapping | Depends On Mappings | Service | Controller | Can Parallelize? |
|--------|---------|-------------------|---------|-----------|-----------------|
| ProductCategory | ProductCategoryMap | None | BaseConfigurationService | ProductCategoryController | ✅ Yes (with other configs) |
| UnitOfMeasurement | UnitOfMeasurementMap | None | BaseConfigurationService | UOMController | ✅ Yes (with other configs) |
| CustomerType | CustomerTypeMap | None | BaseConfigurationService | CustomerTypeController | ✅ Yes (with other configs) |
| VendorType | VendorTypeMap | None | BaseConfigurationService | VendorTypeController | ✅ Yes (with other configs) |
| BillType | BillTypeMap | None | BaseConfigurationService | BillTypeController | ✅ Yes (with other configs) |
| InvoiceType | InvoiceTypeMap | None | BaseConfigurationService | InvoiceTypeController | ✅ Yes (with other configs) |
| PaymentType | PaymentTypeMap | None | BaseConfigurationService | PaymentTypeController | ✅ Yes (with other configs) |
| ShipmentType | ShipmentTypeMap | None | BaseConfigurationService | ShipmentTypeController | ✅ Yes (with other configs) |
| CashBank | CashBankMap | None | BaseConfigurationService | CashBankController | ✅ Yes (with other configs) |
| Customer | CustomerMap | CustomerTypeMap | CustomerService | CustomerController | ✅ Yes (with Vendor, Product) |
| Vendor | VendorMap | VendorTypeMap | VendorService | VendorController | ✅ Yes (with Customer, Product) |
| Product | ProductMap | ProductCategoryMap, UnitOfMeasurementMap | ProductService | ProductController | ✅ Yes (with Customer, Vendor) |
| SalesOrder | SalesOrderMap | CustomerMap | SalesOrderService | SalesOrderController | ✅ Yes (with PurchaseOrder) |
| PurchaseOrder | PurchaseOrderMap | VendorMap | PurchaseOrderService | PurchaseOrderController | ✅ Yes (with SalesOrder) |
| Invoice | InvoiceMap | SalesOrderMap, InvoiceTypeMap | InvoiceService | InvoiceController | ✅ Yes (with Bill) |
| Bill | BillMap | PurchaseOrderMap, BillTypeMap | BillService | BillController | ✅ Yes (with Invoice) |
| Shipment | ShipmentMap | SalesOrderMap, ShipmentTypeMap | ShipmentService | ShipmentController | ✅ Yes (with Payments) |
| PaymentReceived | PaymentReceivedMap | InvoiceMap, PaymentTypeMap | PaymentReceiveService | PaymentReceiveController | ✅ Yes (with PaymentVoucher, Shipment) |
| PaymentVoucher | PaymentVoucherMap | BillMap, PaymentTypeMap, CashBankMap | PaymentVoucherService | PaymentVoucherController | ✅ Yes (with PaymentReceived, Shipment) |
| SalesOrderLine | SalesOrderLineMap | SalesOrderMap, ProductMap | (part of SalesOrderService) | (part of SalesOrderController) | ❌ No (complex, sequential) |
| PurchaseOrderLine | PurchaseOrderLineMap | PurchaseOrderMap, ProductMap | (part of PurchaseOrderService) | (part of PurchaseOrderController) | ❌ No (complex, sequential) |

---

**End of Dependency Analysis**
