# Database Migration Challenges: Inventory Management System (IMS) Domain

**Date:** 2026-02-02
**Domain:** Inventory Management System (IMS)
**Migration:** SQL Server 2012 → PostgreSQL 15
**Source:** phase1-02-component-inventory-INVENTORY.md
**Technology:** .NET Framework 4.8, NHibernate 5.3.3

---

## Challenge Summary

| Challenge Type | Occurrences | Example Location | PostgreSQL Solution | Complexity |
|----------------|-------------|------------------|---------------------|------------|
| **Raw SQL with String Interpolation** | 3 methods | BaseDao.cs:238-263 | Convert to HQL or parameterized PostgreSQL queries | **Very Complex** |
| **IDENTITY Column ID Generation** | 23 mappings | All *Map.cs files | Replace with PostgreSQL sequences | **Complex** |
| **SQL Server Dialect Configuration** | 1 config | FluentNhibernateConfiguration.cs:28 | Create PostgreSQL session factory | **Medium** |
| **Raw SQL Query (Analytics)** | 1 query | ProductService.cs:83-90 | Convert to HQL or PostgreSQL syntax | **Medium** |
| **Composite Key Mappings** | 2 entities | SalesOrderLineMap, PurchaseOrderLineMap | Verify PostgreSQL compatibility | **Medium** |
| **Connection String** | 1 config | Web.config:63 | Add PgConnectionString, EnablePostgres toggle | **Simple** |
| **NuGet Package Dependencies** | 2 missing | N/A | Install Npgsql + NHibernate.Driver.Npgsql | **Simple** |

**Total Challenges:** 33 instances across 7 categories

---

## Detailed Analysis

### 1. Data Type Conversions

| SQL Server Type | PostgreSQL Type | Occurrences | Files Affected | Notes |
|-----------------|-----------------|-------------|----------------|-------|
| `BIGINT IDENTITY` | `BIGINT` + Sequence | 21 entities | All entity mappings (except 2 composite key entities) | Primary key generation strategy |
| `NVARCHAR(n)` | `VARCHAR(n)` or `TEXT` | ~50+ columns | All entities with string fields | PostgreSQL VARCHAR is Unicode by default |
| `DATETIME` | `TIMESTAMP` | ~44 columns | All entities (CreationDate, ModificationDate) | All entities have audit dates |
| `DECIMAL` | `NUMERIC` | ~10 columns | Product, Invoice, Bill, Payment entities | Money/price fields |
| `INT` | `INTEGER` | ~30 columns | Status, Rank, Version, StockQuantity, SKU | No conversion needed |

**Key Entities with Data Types:**
- **BaseEntity** (inherited by all 22 entities):
  - `Id: long` → BIGINT with sequence
  - `CreatedBy: long` → BIGINT
  - `CreationDate: DateTime` → TIMESTAMP
  - `ModifiedBy: long?` → BIGINT (nullable)
  - `ModificationDate: DateTime?` → TIMESTAMP (nullable)
  - `Rank: int` → INTEGER
  - `BusinessId: string` → VARCHAR(256)
  - `Version: int` → INTEGER
  - `Status: int` → INTEGER

**Impact:** **Medium**
**Migration approach:** NHibernate will handle most type mappings automatically. Main work is updating ID generation from `IDENTITY` to sequences.

---

### 2. SQL Syntax Differences

| SQL Server Syntax | PostgreSQL Syntax | Occurrences | Example Location | Auto-convertible? |
|-------------------|-------------------|-------------|------------------|-------------------|
| `typeof(TEntity).Name` | Must use actual table name or HQL | 3 methods | BaseDao.cs:239, 246, 260 | **No** - requires rewrite |
| `UPDATE TableName SET ...` (native SQL) | HQL: `UPDATE Entity e SET ...` | 3 queries | BaseDao.cs:238-263 | **No** - requires rewrite |
| `SELECT ... FROM TableName` (native SQL) | HQL or PostgreSQL syntax | 1 query | ProductService.cs:83-90 | **Partial** - needs review |
| `LEFT JOIN` | `LEFT JOIN` | 1 query | ProductService.cs:86 | **Yes** - same syntax |
| `SUM()`, `GROUP BY` | `SUM()`, `GROUP BY` | 1 query | ProductService.cs:84-87 | **Yes** - same syntax |
| `IDENTITY` column | `SERIAL` or sequence | 21 entities | All *Map.cs (except composite keys) | **No** - NHibernate config change |

**Critical SQL Issues:**

#### **Issue 1: BaseDao.UpdateRank() - Lines 238-252**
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

**Problems:**
1. Uses `typeof(TEntity).Name` which returns C# class name (e.g., "Product"), not SQL Server table name
2. SQL injection vulnerability via string interpolation of `newRank`, `oldRank`, `id`
3. Multiple statements in one query (PostgreSQL supports with semicolons, but better to split)
4. Not database-agnostic

**PostgreSQL Solution:** Convert to HQL (preferred) or parameterized native PostgreSQL query

**HQL Version (Recommended):**
```csharp
public async Task UpdateRank(ISession session, bool isPromoted, int oldRank, int newRank, long id)
{
    if (isPromoted)
    {
        // Shift ranks up
        var hql1 = "UPDATE " + typeof(TEntity).Name + " e SET e.Rank = e.Rank + 1 WHERE e.Rank >= :newRank AND e.Rank < :oldRank";
        await session.CreateQuery(hql1)
            .SetParameter("newRank", newRank)
            .SetParameter("oldRank", oldRank)
            .ExecuteUpdateAsync();

        // Set new rank for target entity
        var hql2 = "UPDATE " + typeof(TEntity).Name + " e SET e.Rank = :newRank WHERE e.Id = :id";
        await session.CreateQuery(hql2)
            .SetParameter("newRank", newRank)
            .SetParameter("id", id)
            .ExecuteUpdateAsync();
    }
    else
    {
        // Shift ranks down
        var hql1 = "UPDATE " + typeof(TEntity).Name + " e SET e.Rank = e.Rank - 1 WHERE e.Rank <= :newRank AND e.Rank > :oldRank";
        await session.CreateQuery(hql1)
            .SetParameter("newRank", newRank)
            .SetParameter("oldRank", oldRank)
            .ExecuteUpdateAsync();

        // Set new rank for target entity
        var hql2 = "UPDATE " + typeof(TEntity).Name + " e SET e.Rank = :newRank WHERE e.Id = :id";
        await session.CreateQuery(hql2)
            .SetParameter("newRank", newRank)
            .SetParameter("id", id)
            .ExecuteUpdateAsync();
    }
}
```

#### **Issue 2: BaseDao.UpdateRankOnDelete() - Lines 258-263**
```csharp
private async Task UpdateRankOnDelete(ISession session, int deletedRank)
{
    var sql = $"UPDATE {typeof(TEntity).Name} SET Rank = Rank - 1 WHERE Rank > {deletedRank}";
    IQuery query = session.CreateSQLQuery(sql);
    await query.ExecuteUpdateAsync();
}
```

**Problems:**
1. Same issues as UpdateRank()
2. SQL injection vulnerability

**HQL Version (Recommended):**
```csharp
private async Task UpdateRankOnDelete(ISession session, int deletedRank)
{
    var hql = "UPDATE " + typeof(TEntity).Name + " e SET e.Rank = e.Rank - 1 WHERE e.Rank > :deletedRank";
    await session.CreateQuery(hql)
        .SetParameter("deletedRank", deletedRank)
        .ExecuteUpdateAsync();
}
```

#### **Issue 3: ProductService.GetCategoryBasedProductsCount() - Lines 83-90**
```csharp
var sql = @"
    SELECT C.Name AS CategoryName, SUM(P.StockQuantity) AS NumberOfProducts
    FROM ProductCategory C
    LEFT JOIN Product P ON C.Id = P.ProductCategoryId
    GROUP BY C.Name";
```

**Problems:**
1. Assumes SQL Server table names (no schema qualification)
2. Not database-agnostic (though syntax is compatible)

**PostgreSQL Solution:** This query will work in PostgreSQL with minor adjustments:
- PostgreSQL may require schema qualification: `public.ProductCategory`
- Or better: Convert to HQL for database independence

**HQL Version (Recommended):**
```csharp
public async Task<List<CategoryBasedProductCount>> GetCategoryBasedProductsCount(ISession session)
{
    try
    {
        var result = await session.Query<ProductCategory>()
            .GroupJoin(
                session.Query<Product>(),
                c => c.Id,
                p => p.ProductCategoryId,
                (category, products) => new
                {
                    CategoryName = category.Name,
                    NumberOfProducts = products.Sum(p => (int?)p.StockQuantity) ?? 0
                })
            .ToListAsync();

        return result.Select(r => new CategoryBasedProductCount
        {
            CategoryName = r.CategoryName,
            NumberOfProducts = r.NumberOfProducts
        }).ToList();
    }
    catch (Exception e)
    {
        Console.WriteLine(e);
        throw;
    }
}
```

**Impact:** **High**
**Migration approach:**
1. Refactor all raw SQL in BaseDao to use HQL (database-agnostic)
2. Convert ProductService query to HQL or verify PostgreSQL compatibility
3. Add unit tests to verify HQL query behavior matches original SQL

---

### 3. Schema & Naming Differences

| Issue | SQL Server Pattern | PostgreSQL Pattern | Occurrences | Risk |
|-------|-------------------|-------------------|-------------|------|
| Table names | Case-insensitive, no schema | Case-sensitive by default (if quoted) | 23 mappings | **Low** (unquoted identifiers are lowercased) |
| Schema qualification | Implicit `dbo` schema | Explicit `public` schema recommended | 23 mappings | **Low** (PostgreSQL defaults to public) |
| Identifier quoting | Square brackets `[Table]` | Double quotes `"table"` or no quotes | 0 occurrences | **None** (not used in codebase) |
| Column names | Case-insensitive | Case-sensitive (if quoted) | ~150+ columns | **Low** (FluentNHibernate uses unquoted) |

**Current Mapping Pattern (SQL Server):**
```csharp
public class ProductMap : ClassMap<Product>
{
    public ProductMap()
    {
        Table("Product");  // No schema qualification
        Id(x => x.Id).Column("Id").GeneratedBy.Identity();
        Map(x => x.ProductName).Column("ProductName").Not.Nullable().Length(55);
        // ... more mappings
    }
}
```

**PostgreSQL Mapping Pattern (Recommended):**
```csharp
public class ProductMapPg : ClassMap<Product>
{
    public ProductMapPg()
    {
        Schema("public");  // Explicit schema
        Table("Product");

        Id(x => x.Id).Column("Id").GeneratedBy.Sequence("Product_Id_seq");
        Map(x => x.ProductName).Column("ProductName").Not.Nullable().Length(55);
        // ... more mappings (same as SQL Server version)
    }
}
```

**Impact:** **Low**
**Migration approach:**
1. Create `*MapPg.cs` versions of all 23 mapping files
2. Add explicit `Schema("public")` to all PostgreSQL mappings
3. Keep table and column names identical to SQL Server (for data migration ease)

---

### 4. Stored Procedures & Functions

| Type | Name | Location | Conversion Strategy | Complexity |
|------|------|----------|---------------------|-----------|
| **N/A** | None found | N/A | No stored procedures in codebase | **None** |

**Analysis:** This codebase uses NHibernate exclusively for data access. No stored procedures, user-defined functions, triggers, or custom aggregates were found.

**Impact:** **None**
**Migration approach:** No action needed

---

### 5. Performance-Critical Areas

| Component | Operation | Current Approach | PostgreSQL Considerations | Risk |
|-----------|-----------|------------------|--------------------------|------|
| **BaseDao.GetAll()** | Grid filtering, sorting, paging | NHibernate Criteria API | Identical in PostgreSQL | **Low** |
| **ProductService.GetCategoryBasedProductsCount()** | Aggregate query with LEFT JOIN | Raw SQL | Convert to HQL for consistency | **Medium** |
| **BaseDao.UpdateRank()** | Bulk update on rank changes | Raw SQL, multiple updates | Convert to HQL; consider index on Rank column | **Medium** |
| **SalesOrderService.Create()** | Cross-entity updates (stock quantity) | Multiple SaveAsync calls in transaction | Same approach in PostgreSQL | **Low** |
| **BaseDao.GetMonthlyTotalSales()** | Aggregate query with GROUP BY | LINQ to NHibernate | Identical in PostgreSQL | **Low** |

**Key Performance Considerations:**

#### **1. Indexing Strategy**
PostgreSQL does NOT automatically create indexes on foreign key columns (unlike SQL Server). Must add explicit indexes:

**Required Indexes (Foreign Keys):**
- Product: `ProductCategoryId`, `UnitOfMeasurementId`
- Customer: `CustomerTypeId`
- Vendor: `VendorTypeId`
- SalesOrder: `CustomerId`, `InvoiceId`
- PurchaseOrder: `VendorId`, `BillId`
- SalesOrderLine: `SalesOrderId`, `ProductId` (composite key, likely already indexed)
- PurchaseOrderLine: `PurchaseOrderId`, `ProductId` (composite key, likely already indexed)
- Invoice: `InvoiceTypeId`, `SalesOrderId`
- Bill: `BillTypeId`, `PurchaseOrderId`
- Shipment: `SalesOrderId`, `ShipmentTypeId`
- PaymentVoucher: `BillId`, `PaymentTypeId`, `CashBankId`
- PaymentReceived: `InvoiceId`, `PaymentTypeId`

**Required Indexes (Commonly Queried Columns):**
- All entities: `Status` (used in WHERE clause: `Status != 404`)
- All entities: `Rank` (used in ORDER BY, updated frequently)
- All entities: `CreationDate` (used in analytics queries)

**PostgreSQL Index Creation Script:**
```sql
-- Foreign key indexes
CREATE INDEX idx_product_category ON Product(ProductCategoryId);
CREATE INDEX idx_product_uom ON Product(UnitOfMeasurementId);
CREATE INDEX idx_customer_type ON Customer(CustomerTypeId);
CREATE INDEX idx_vendor_type ON Vendor(VendorTypeId);
CREATE INDEX idx_salesorder_customer ON SalesOrder(CustomerId);
CREATE INDEX idx_salesorder_invoice ON SalesOrder(InvoiceId);
CREATE INDEX idx_purchaseorder_vendor ON PurchaseOrder(VendorId);
CREATE INDEX idx_purchaseorder_bill ON PurchaseOrder(BillId);
-- ... (continue for all FK columns)

-- Performance indexes
CREATE INDEX idx_product_status ON Product(Status);
CREATE INDEX idx_product_rank ON Product(Rank);
CREATE INDEX idx_salesorder_creationdate ON SalesOrder(CreationDate);
-- ... (continue for all entities)
```

#### **2. Bulk Operations**
No bulk insert operations found in current codebase (all CRUD is single-entity). If bulk operations are added later:
- Use NHibernate batch updates: `session.SetBatchSize(50)`
- PostgreSQL COPY command for bulk inserts (if needed)

#### **3. Transaction Isolation**
Current code uses default transaction isolation. PostgreSQL default is READ COMMITTED (same as SQL Server).

**Impact:** **Medium**
**Migration approach:**
1. Create comprehensive indexing script for PostgreSQL
2. Performance test all grid operations (GetAll with filtering/sorting/paging)
3. Benchmark analytics queries (GetMonthlyTotalSales, GetCategoryBasedProductsCount)
4. Monitor query plans using PostgreSQL EXPLAIN ANALYZE

---

## Overall Complexity Assessment

**Total challenges found:** 33 instances

**Distribution:**
- **Simple** (straightforward conversion): 3 items
  - Add PgConnectionString to web.config
  - Add EnablePostgres toggle
  - Install Npgsql NuGet packages

- **Medium** (requires testing): 25 items
  - Create 23 `*MapPg.cs` mapping files
  - Update FluentNhibernateConfiguration for PostgreSQL
  - Convert ProductService raw SQL query

- **Complex** (requires rewrite): 4 items
  - Refactor BaseDao.UpdateRank() to use HQL
  - Refactor BaseDao.UpdateRankOnDelete() to use HQL
  - Create PostgreSQL indexing strategy
  - Handle composite key mappings (2 entities)

- **Very Complex** (significant redesign): 1 item
  - Comprehensive BaseDao refactoring to eliminate all raw SQL

---

## Migration Risks

### High-Risk Areas

1. **BaseDao Raw SQL String Interpolation (Lines 238-263)**
   - **Why risky:**
     - Used by ALL entities (10 core + 9 configuration = 19 entities with Rank field)
     - SQL injection vulnerability
     - Breaks if table names don't match C# class names
     - Not database-agnostic
   - **Mitigation:**
     - Convert to HQL immediately (before any PostgreSQL work)
     - Add integration tests for UpdateRank with both databases
     - Code review by senior developer

2. **Identity → Sequence Migration (21 entities)**
   - **Why risky:**
     - Affects ALL entity creation operations
     - Existing data will have IDs; sequences must start at correct value
     - Sequence naming convention must be consistent
   - **Mitigation:**
     - Create all 23 `*MapPg.cs` files in one batch (consistency)
     - Document sequence naming pattern: `{TableName}_Id_seq`
     - Script to set sequence start values after data migration
     - Test entity creation with PostgreSQL before migrating existing data

3. **Composite Key Entities (2 entities)**
   - **Why risky:**
     - SalesOrderLine and PurchaseOrderLine use composite keys
     - NHibernate composite key handling can be tricky
     - Must verify PostgreSQL mapping compatibility
   - **Mitigation:**
     - Test composite key CRUD operations early
     - Verify cascading behavior (delete SalesOrder → delete SalesOrderLines)
     - Integration tests for all composite key scenarios

4. **Missing Foreign Key Indexes**
   - **Why risky:**
     - PostgreSQL doesn't auto-index foreign keys
     - JOIN operations will be slow without indexes
     - May not be noticed until production load
   - **Mitigation:**
     - Create comprehensive indexing script before any testing
     - Run EXPLAIN ANALYZE on all common queries
     - Performance baseline tests comparing SQL Server vs PostgreSQL

### Medium-Risk Areas

1. **ProductService Raw SQL Query**
   - Impact: Only affects one dashboard widget (category-based product count)
   - Mitigation: Convert to HQL or test PostgreSQL compatibility early

2. **Connection String Configuration**
   - Impact: Application won't start if misconfigured
   - Mitigation: Clear documentation, example web.config

3. **NHibernate Session Factory Configuration**
   - Impact: Must create separate PostgreSQL session factory
   - Mitigation: Copy existing pattern, test with sample entity first

### Low-Risk Areas

1. **Data Type Mappings** - NHibernate handles automatically
2. **Schema Qualification** - PostgreSQL defaults to `public` schema (same as SQL Server's `dbo`)
3. **Case Sensitivity** - Codebase uses consistent PascalCase, no special characters

---

## Recommended Approach

### **Phase 1: Foundation (Critical Path) - Week 1**

1. **Refactor BaseDao to eliminate raw SQL** ⚠️ **MUST DO FIRST**
   - Convert `UpdateRank()` to HQL
   - Convert `UpdateRankOnDelete()` to HQL
   - Add unit tests for rank update logic
   - **Complexity:** Very Complex
   - **Risk:** High (affects all entities)
   - **Blocking:** Must complete before any PostgreSQL work

2. **Install PostgreSQL NuGet packages**
   - Add `Npgsql` (7.0.0 or compatible with .NET Framework 4.8)
   - Add `NHibernate.Driver.Npgsql` (5.3.3 to match NHibernate version)
   - **Complexity:** Simple
   - **Risk:** Low

3. **Create PostgreSQL session factory**
   - Create `FluentNhibernateConfigurationPg.cs` (copy and modify existing)
   - Update to use PostgreSQL dialect and Npgsql driver
   - **Complexity:** Medium
   - **Risk:** Medium

4. **Add configuration toggles**
   - Add `EnablePostgres` setting to web.config appSettings
   - Add `PgConnectionString` to web.config connectionStrings
   - Update controllers to select session factory based on toggle
   - **Complexity:** Simple
   - **Risk:** Low

### **Phase 2: Configuration Entities (Low Risk) - Week 2**

5. **Create PostgreSQL mappings for configuration entities (9 files)**
   - ProductCategoryMapPg, UnitOfMeasurementMapPg, CustomerTypeMapPg, etc.
   - All follow same simple pattern (extend ConfigurationEntity)
   - Add sequences for ID generation
   - **Complexity:** Medium (repetitive work)
   - **Risk:** Low

6. **Test configuration entities**
   - Create integration tests for all 9 configuration entities
   - Test CRUD operations against PostgreSQL
   - Verify cascading behavior (ProductCategory → Products)
   - **Complexity:** Medium
   - **Risk:** Low

### **Phase 3: Core Business Entities (Medium Risk) - Week 3-4**

7. **Create PostgreSQL mappings for core entities (12 files)**
   - ProductMapPg, CustomerMapPg, VendorMapPg, etc.
   - Handle foreign key references
   - Add sequences for ID generation
   - **Complexity:** Complex
   - **Risk:** Medium

8. **Handle composite key entities (2 files)**
   - SalesOrderLineMapPg, PurchaseOrderLineMapPg
   - Verify composite key mapping with PostgreSQL
   - Test cascading deletes
   - **Complexity:** Complex
   - **Risk:** High

9. **Create PostgreSQL indexing strategy**
   - Script to create all foreign key indexes
   - Script to create performance indexes (Status, Rank, CreationDate)
   - **Complexity:** Medium
   - **Risk:** Medium

### **Phase 4: Service Layer (Low Risk) - Week 5**

10. **Refactor ProductService raw SQL query**
    - Convert `GetCategoryBasedProductsCount()` to HQL
    - Test against both SQL Server and PostgreSQL
    - **Complexity:** Medium
    - **Risk:** Low

11. **Integration testing**
    - Create test project: `IMS.Dao.Tests`
    - Test all 10 secondary services against PostgreSQL
    - Test cross-entity operations (SalesOrderService → Product stock updates)
    - **Complexity:** Complex
    - **Risk:** Medium

### **Phase 5: End-to-End Testing & Performance (Week 6)**

12. **End-to-end testing**
    - Test all 10 main controllers with PostgreSQL backend
    - Test all 10 configuration controllers
    - Test grid operations (filtering, sorting, paging)
    - Test dashboard analytics
    - **Complexity:** Complex
    - **Risk:** Medium

13. **Performance testing and optimization**
    - Benchmark common operations (CRUD, grid loading, analytics)
    - Compare SQL Server vs PostgreSQL performance
    - Tune indexes based on query plans
    - **Complexity:** Complex
    - **Risk:** Medium

---

## Notes for Migration Document

### Key Observations

1. **Architecture Strengths:**
   - Clean layered architecture makes database abstraction easier
   - NHibernate ORM means most SQL is abstracted away
   - Generic base classes (BaseDao, BaseSecondaryService) mean fixing once benefits all entities
   - Small codebase (22 entities) is manageable scope

2. **Critical Blockers:**
   - **MUST refactor BaseDao raw SQL BEFORE starting PostgreSQL work**
   - Raw SQL with string interpolation is security vulnerability AND migration blocker
   - Affects 19 entities (all with Rank field)

3. **Quick Wins:**
   - Configuration entities (9 files) are simple and follow same pattern
   - Can be migrated quickly to show early progress
   - No dependencies on core business logic

4. **Testing Strategy:**
   - No existing test project; must create from scratch
   - Integration tests required for all entity CRUD operations
   - Performance benchmarks needed to validate migration
   - Test categories: `[Category("Integration")]` `[Category("RequiresPostgreSQL")]`

5. **Incremental Rollout:**
   - `EnablePostgres` toggle allows gradual migration
   - Can test in development/staging before production
   - Can roll back quickly if issues found
   - Dual mapping strategy (`*Map.cs` and `*MapPg.cs`) allows side-by-side testing

6. **Documentation Needs:**
   - Clear instructions for setting up PostgreSQL locally
   - Example web.config with both connection strings
   - Sequence initialization scripts (for existing data)
   - Index creation scripts
   - Testing guide for developers

### Migration Timeline Estimate

**Not providing time estimates** per project requirements, but here's the **complexity-based sequencing**:

**Critical Path Items (Must do first):**
1. Refactor BaseDao raw SQL → HQL (Very Complex, blocks everything)
2. Create PostgreSQL session factory (Medium)
3. Add configuration toggles (Simple)

**Parallel Work Streams (After critical path):**
- Stream A: Configuration entity mappings (9 files, Medium)
- Stream B: Core business entity mappings (12 files, Complex)
- Stream C: Test infrastructure setup (Medium)

**Integration Phase (After mappings complete):**
- Service layer refactoring (Medium)
- End-to-end testing (Complex)
- Performance tuning (Complex)

**Risk-based Ordering:**
- Do composite key entities early (high risk, need time to fix issues)
- Do configuration entities early (low risk, quick wins)
- Leave performance tuning for end (can iterate after functional migration)

---

## Appendix: Technical Reference

### NHibernate Configuration Comparison

**SQL Server (Current):**
```csharp
_sessionFactory = Fluently.Configure()
    .Database(MsSqlConfiguration.MsSql2012.ConnectionString(connectionString))
    .Mappings(mapper =>
    {
        mapper.FluentMappings.AddFromAssemblyOf<PaymentTypeMap>();
    })
    .BuildSessionFactory();
```

**PostgreSQL (Target):**
```csharp
_sessionFactory = Fluently.Configure()
    .Database(PostgreSQLConfiguration.Standard.ConnectionString(connectionString))
    .Mappings(mapper =>
    {
        mapper.FluentMappings.AddFromAssemblyOf<PaymentTypeMapPg>();
    })
    .BuildSessionFactory();
```

### Sequence Creation Script Template

```sql
-- Template for creating sequences for all entities
-- Adjust START value based on existing data

-- Configuration entities
CREATE SEQUENCE public.ProductCategory_Id_seq START 1000;
CREATE SEQUENCE public.UnitOfMeasurement_Id_seq START 1000;
CREATE SEQUENCE public.CustomerType_Id_seq START 1000;
CREATE SEQUENCE public.VendorType_Id_seq START 1000;
CREATE SEQUENCE public.BillType_Id_seq START 1000;
CREATE SEQUENCE public.InvoiceType_Id_seq START 1000;
CREATE SEQUENCE public.PaymentType_Id_seq START 1000;
CREATE SEQUENCE public.ShipmentType_Id_seq START 1000;
CREATE SEQUENCE public.CashBank_Id_seq START 1000;

-- Core business entities
CREATE SEQUENCE public.Product_Id_seq START 1;
CREATE SEQUENCE public.Customer_Id_seq START 1;
CREATE SEQUENCE public.Vendor_Id_seq START 1;
CREATE SEQUENCE public.SalesOrder_Id_seq START 1;
CREATE SEQUENCE public.PurchaseOrder_Id_seq START 1;
CREATE SEQUENCE public.Invoice_Id_seq START 1;
CREATE SEQUENCE public.Bill_Id_seq START 1;
CREATE SEQUENCE public.Shipment_Id_seq START 1;
CREATE SEQUENCE public.PaymentVoucher_Id_seq START 1;
CREATE SEQUENCE public.PaymentReceived_Id_seq START 1;

-- Note: SalesOrderLine and PurchaseOrderLine use composite keys (no sequence needed)

-- Script to set sequence start values based on existing data:
-- SELECT setval('public.Product_Id_seq', (SELECT MAX(Id) FROM public.Product));
-- (Repeat for all sequences)
```

### Web.config Configuration Template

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

### Required NuGet Packages

```xml
<!-- Add to IMS.Services and IMS.Dao projects -->
<package id="Npgsql" version="4.1.14" targetFramework="net48" />
<package id="NHibernate.Driver.Npgsql" version="5.3.3" targetFramework="net48" />
```

**Note:** Use Npgsql 4.x (not 7.x) for .NET Framework 4.8 compatibility.

---

**End of Database Challenges Analysis**
