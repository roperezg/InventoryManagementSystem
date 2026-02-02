# Migration Tickets: Inventory Management System (IMS)

**Date:** February 2, 2026
**Domain:** Inventory Management System
**Total Tickets:** 68
**Ticket Prefix:** IMS-

---

## Phase 1: Foundation Tickets (Critical Path)

### IMS-001: Install Npgsql and NHibernate PostgreSQL packages

**Size:** Small
**Complexity:** Simple
**Phase:** Foundation
**Dependencies:** None
**Can Start:** YES

#### Description
Install Npgsql 4.1.14 and NHibernate.Driver.Npgsql 5.3.3 NuGet packages to enable PostgreSQL connectivity. These versions are compatible with .NET Framework 4.8.

#### Files to Modify
- [ ] `/IMS.Services/packages.config` - Add Npgsql and NHibernate.Driver.Npgsql
- [ ] `/IMS.Dao/packages.config` - Add Npgsql and NHibernate.Driver.Npgsql
- [ ] `/IMS.Services/IMS.Services.csproj` - Update project references
- [ ] `/IMS.Dao/IMS.Dao.csproj` - Update project references

#### Acceptance Criteria
- [ ] Npgsql 4.1.14 installed in IMS.Services and IMS.Dao projects
- [ ] NHibernate.Driver.Npgsql 5.3.3 installed in both projects
- [ ] Build succeeds with no new warnings
- [ ] Package references correctly added to .csproj files

#### Technical Notes
Use Npgsql 4.x series (not 7.x) for .NET Framework 4.8 compatibility. Install via NuGet Package Manager or Package Manager Console:
```
Install-Package Npgsql -Version 4.1.14 -ProjectName IMS.Services
Install-Package NHibernate.Driver.Npgsql -Version 5.3.3 -ProjectName IMS.Services
```

#### Testing Required
- [ ] Build verification (no errors or warnings)
- [ ] Verify package restore works on clean checkout

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Build passing
- [ ] Packages committed to source control
- [ ] PR merged to main

---

### IMS-002: Refactor BaseDao.UpdateRank() to HQL

**Size:** Medium
**Complexity:** Complex
**Phase:** Foundation
**Dependencies:** None
**Can Start:** YES

#### Description
Refactor BaseDao.UpdateRank() method from raw SQL with string interpolation to parameterized HQL. This eliminates SQL injection vulnerability and makes the code database-agnostic. Current implementation uses `string.Format()` which is insecure and SQL Server-specific.

#### Files to Modify
- [ ] `/IMS.Dao/BaseDao/BaseDao.cs` (lines 238-252) - Replace raw SQL with HQL
- [ ] Create unit tests for UpdateRank method

#### Acceptance Criteria
- [ ] UpdateRank() uses HQL instead of raw SQL
- [ ] Parameters are properly bound (no string interpolation)
- [ ] Method is database-agnostic (works with both SQL Server and PostgreSQL)
- [ ] All entities with Rank field still work correctly
- [ ] Build succeeds with no new warnings
- [ ] Unit tests cover edge cases (rank 0, negative, large values)

#### Technical Notes

**Current Implementation (VULNERABLE):**
```csharp
var sql = $"UPDATE {typeof(TEntity).Name} SET Rank = Rank + 1 WHERE Rank >= {newRank}";
await session.CreateSQLQuery(sql).ExecuteUpdateAsync();
```

**Target Implementation (SECURE):**
```csharp
var hql = "UPDATE " + typeof(TEntity).Name + " e SET e.Rank = e.Rank + 1 WHERE e.Rank >= :newRank";
await session.CreateQuery(hql)
    .SetParameter("newRank", newRank)
    .ExecuteUpdateAsync();
```

**Affected Entities:** Product, Customer, Vendor, and all other entities inheriting from BaseEntity (19 entities total)

#### Testing Required
- [ ] Unit tests: UpdateRank with valid rank values
- [ ] Unit tests: UpdateRank with boundary conditions (0, 1, max)
- [ ] Integration tests: Verify rank updates across multiple entities
- [ ] Manual testing: Test with both SQL Server and PostgreSQL (after Phase 1 complete)

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing (unit + integration)
- [ ] No SQL injection vulnerability
- [ ] Documentation updated
- [ ] PR merged to main

---

### IMS-003: Refactor BaseDao.UpdateRankOnDelete() to HQL

**Size:** Small
**Complexity:** Medium
**Phase:** Foundation
**Dependencies:** IMS-002
**Can Start:** NO

#### Description
Refactor BaseDao.UpdateRankOnDelete() method from raw SQL to parameterized HQL. This follows the same pattern as IMS-002 and eliminates the remaining SQL injection vulnerability in BaseDao.

#### Files to Modify
- [ ] `/IMS.Dao/BaseDao/BaseDao.cs` (lines 258-263) - Replace raw SQL with HQL

#### Acceptance Criteria
- [ ] UpdateRankOnDelete() uses HQL instead of raw SQL
- [ ] Parameters are properly bound
- [ ] Method is database-agnostic
- [ ] Rank updates work correctly after entity deletion
- [ ] Build succeeds with no new warnings

#### Technical Notes

**Current Implementation (VULNERABLE):**
```csharp
var sql = $"UPDATE {typeof(TEntity).Name} SET Rank = Rank - 1 WHERE Rank > {deletedRank}";
await session.CreateSQLQuery(sql).ExecuteUpdateAsync();
```

**Target Implementation (SECURE):**
```csharp
var hql = "UPDATE " + typeof(TEntity).Name + " e SET e.Rank = e.Rank - 1 WHERE e.Rank > :deletedRank";
await session.CreateQuery(hql)
    .SetParameter("deletedRank", deletedRank)
    .ExecuteUpdateAsync();
```

#### Testing Required
- [ ] Unit tests: UpdateRankOnDelete with various rank values
- [ ] Integration tests: Delete entity and verify ranks updated
- [ ] Manual testing: Test rank consistency after deletions

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-004: Create FluentNhibernateConfigurationPg for PostgreSQL

**Size:** Medium
**Complexity:** Complex
**Phase:** Foundation
**Dependencies:** IMS-001
**Can Start:** NO

#### Description
Create a new PostgreSQL session factory configuration class that mirrors FluentNhibernateConfiguration but uses PostgreSQL connection string and registers PostgreSQL-specific mappings (*MapPg.cs files).

#### Files to Modify
- [ ] `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Create new file

#### Acceptance Criteria
- [ ] FluentNhibernateConfigurationPg.cs created with OpenSession() method
- [ ] Reads PgConnectionString from web.config
- [ ] Uses PostgreSQLConfiguration from NHibernate
- [ ] Registers PostgreSQL-specific mappings (*MapPg.cs)
- [ ] Session factory singleton pattern implemented
- [ ] Build succeeds with no new warnings

#### Technical Notes

**Implementation Pattern:**
```csharp
using FluentNHibernate.Cfg;
using FluentNHibernate.Cfg.Db;
using IMS.Dao.Mappings.Configuration;
using NHibernate;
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
                    // Will register *MapPg.cs files as they are created in later tickets
                    mapper.FluentMappings.AddFromAssemblyOf<ProductCategoryMapPg>();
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

**Note:** This ticket creates the infrastructure. Individual *MapPg.cs files will be added in later tickets (IMS-008 through IMS-033).

#### Testing Required
- [ ] Unit tests: Verify session factory creation
- [ ] Integration tests: Open session and execute simple query
- [ ] Manual testing: Verify connection to PostgreSQL database

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] Documentation added
- [ ] PR merged to main

---

### IMS-005: Add PostgreSQL configuration to web.config

**Size:** Small
**Complexity:** Simple
**Phase:** Foundation
**Dependencies:** IMS-001
**Can Start:** YES

#### Description
Add PostgreSQL connection string and EnablePostgres toggle to web.config to support switching between SQL Server and PostgreSQL databases.

#### Files to Modify
- [ ] `/IMS.WEB/Web.config` - Add connection string and app setting

#### Acceptance Criteria
- [ ] PgConnectionString added to <connectionStrings> section
- [ ] EnablePostgres setting added to <appSettings> with default value "false"
- [ ] Connection string includes Host, Port, Database, Username, Password
- [ ] Build succeeds with no new warnings

#### Technical Notes

**Add to Web.config:**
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

**Security Note:** Do not commit actual passwords. Use environment variables or secure configuration management in production.

#### Testing Required
- [ ] Verify application starts successfully
- [ ] Verify SQL Server still works (EnablePostgres = false)
- [ ] Manual testing: Change EnablePostgres and verify correct database is used

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Configuration validated
- [ ] PR merged to main

---

### IMS-006: Create IMS.Dao.Tests project with NUnit infrastructure

**Size:** Medium
**Complexity:** Medium
**Phase:** Foundation
**Dependencies:** None
**Can Start:** YES

#### Description
Create a new test project for integration and unit testing of data access layer components. Set up NUnit framework, test database connection, and base test classes for reusable setup/teardown logic.

#### Files to Modify
- [ ] Create `/IMS.Dao.Tests/IMS.Dao.Tests.csproj` - New test project
- [ ] Create `/IMS.Dao.Tests/packages.config` - NUnit packages
- [ ] Create `/IMS.Dao.Tests/BaseIntegrationTest.cs` - Base test class
- [ ] Create `/IMS.Dao.Tests/App.config` - Test configuration
- [ ] Update `/InventoryManagementSystem.sln` - Add test project to solution

#### Acceptance Criteria
- [ ] IMS.Dao.Tests project created as Class Library (.NET Framework 4.8)
- [ ] NUnit 3.x installed
- [ ] NUnit3TestAdapter installed for Visual Studio integration
- [ ] Base test class with SetUp/TearDown for session management
- [ ] Test configuration with PostgreSQL connection string
- [ ] Sample test passing
- [ ] Build succeeds with no new warnings

#### Technical Notes

**BaseIntegrationTest.cs Pattern:**
```csharp
using NHibernate;
using NUnit.Framework;
using IMS.Services.Helpers;

namespace IMS.Dao.Tests
{
    [TestFixture]
    [Category("Integration")]
    [Category("RequiresPostgreSQL")]
    public abstract class BaseIntegrationTest
    {
        protected ISessionFactory SessionFactory;
        protected ISession Session;
        protected ITransaction Transaction;

        [SetUp]
        public void SetUp()
        {
            SessionFactory = FluentNhibernateConfigurationPg.BuildSessionFactory();
            Session = SessionFactory.OpenSession();
            Transaction = Session.BeginTransaction();
        }

        [TearDown]
        public void TearDown()
        {
            Transaction?.Rollback();  // Rollback all test changes
            Transaction?.Dispose();
            Session?.Dispose();
        }
    }
}
```

**NuGet Packages Required:**
- NUnit 3.13.x
- NUnit3TestAdapter 4.x
- NHibernate 5.x (reference from main project)

#### Testing Required
- [ ] Create sample test that verifies database connection
- [ ] Verify tests appear in Test Explorer
- [ ] Verify transaction rollback works (no test data persists)

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Sample test passing
- [ ] Test infrastructure documented
- [ ] PR merged to main

---

### IMS-007: Update controllers to use EnablePostgres toggle

**Size:** Medium
**Complexity:** Medium
**Phase:** Foundation
**Dependencies:** IMS-004, IMS-005
**Can Start:** NO

#### Description
Update all 21 controllers to select the appropriate session factory (SQL Server or PostgreSQL) based on the EnablePostgres configuration setting. This enables runtime switching between databases.

#### Files to Modify
- [ ] `/IMS.WEB/Controllers/IMS/ProductController.cs` - Add GetSession() method
- [ ] `/IMS.WEB/Controllers/IMS/CustomerController.cs` - Add GetSession() method
- [ ] `/IMS.WEB/Controllers/IMS/VendorController.cs` - Add GetSession() method
- [ ] `/IMS.WEB/Controllers/IMS/SalesOrderController.cs` - Add GetSession() method
- [ ] `/IMS.WEB/Controllers/IMS/PurchaseOrderController.cs` - Add GetSession() method
- [ ] `/IMS.WEB/Controllers/IMS/InvoiceController.cs` - Add GetSession() method
- [ ] `/IMS.WEB/Controllers/IMS/BillController.cs` - Add GetSession() method
- [ ] `/IMS.WEB/Controllers/IMS/ShipmentController.cs` - Add GetSession() method
- [ ] `/IMS.WEB/Controllers/IMS/PaymentVoucherController.cs` - Add GetSession() method
- [ ] `/IMS.WEB/Controllers/IMS/PaymentReceiveController.cs` - Add GetSession() method
- [ ] `/IMS.WEB/Areas/Admin/Controllers/BaseControllers/BaseConfigurationController.cs` - Add GetSession() method
- [ ] All 10 configuration controllers (inherit from BaseConfigurationController)

#### Acceptance Criteria
- [ ] All controllers have GetSession() helper method
- [ ] GetSession() reads EnablePostgres from web.config
- [ ] GetSession() returns correct session factory based on toggle
- [ ] All controller actions use GetSession() instead of direct FluentNhibernateConfiguration.OpenSession()
- [ ] Application works with EnablePostgres = false (SQL Server - backward compatibility)
- [ ] Build succeeds with no new warnings

#### Technical Notes

**GetSession() Pattern:**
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
            // ... rest of controller logic unchanged
        }
    }
}
```

**Optimization for BaseConfigurationController:** Add GetSession() to the base class so all 10 configuration controllers inherit it automatically.

#### Testing Required
- [ ] Manual testing: Verify all controllers work with EnablePostgres = false
- [ ] Manual testing: Verify controllers fail gracefully when EnablePostgres = true but mappings don't exist yet
- [ ] Integration tests: Verify session factory selection logic

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] All controllers updated consistently
- [ ] Backward compatibility verified (SQL Server)
- [ ] PR merged to main

---

## Phase 2: Configuration Entity Tickets (Low Risk, High Value)

### IMS-008: Create ProductCategoryMapPg with PostgreSQL sequence

**Size:** Small
**Complexity:** Simple
**Phase:** Configuration Entities
**Dependencies:** IMS-004
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for ProductCategory entity. This is the first configuration entity and serves as a template for the other 8 configuration entities.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/Configuration/ProductCategoryMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register new mapping

#### Acceptance Criteria
- [ ] ProductCategoryMapPg.cs created following PostgreSQL conventions
- [ ] Uses sequence "ProductCategory_Id_seq" for ID generation
- [ ] Schema set to "public"
- [ ] All properties mapped correctly (Name, Description, Status, Rank, etc.)
- [ ] Mapping registered in FluentNhibernateConfigurationPg
- [ ] Build succeeds with no new warnings

#### Technical Notes

**Mapping Template:**
```csharp
using FluentNHibernate.Mapping;
using IMS.BusinessModel.Entity.Configuration;

namespace IMS.Dao.Mappings.Configuration
{
    public class ProductCategoryMapPg : ClassMap<ProductCategory>
    {
        public ProductCategoryMapPg()
        {
            Schema("public");
            Table("ProductCategory");

            Id(x => x.Id).Column("Id").GeneratedBy.Sequence("ProductCategory_Id_seq");

            Map(x => x.Name).Column("Name").Not.Nullable().Length(100);
            Map(x => x.Description).Column("Description").Nullable().Length(500);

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

**PostgreSQL Sequence:** Must be created in PostgreSQL database:
```sql
CREATE SEQUENCE IF NOT EXISTS public.ProductCategory_Id_seq START 1000;
```

#### Testing Required
- [ ] Unit tests: Verify mapping configuration is valid
- [ ] Integration tests: CRUD operations (Create, Read, Update, Delete)
- [ ] Integration tests: Verify sequence generates IDs correctly

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PostgreSQL sequence created
- [ ] PR merged to main

---

### IMS-009: Create UnitOfMeasurementMapPg with PostgreSQL sequence

**Size:** Small
**Complexity:** Simple
**Phase:** Configuration Entities
**Dependencies:** IMS-004
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for UnitOfMeasurement entity. Follows same pattern as ProductCategoryMapPg.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/Configuration/UnitOfMeasurementMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] UnitOfMeasurementMapPg.cs created
- [ ] Uses sequence "UnitOfMeasurement_Id_seq"
- [ ] All properties mapped correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes
Follow same pattern as IMS-008. Create sequence:
```sql
CREATE SEQUENCE IF NOT EXISTS public.UnitOfMeasurement_Id_seq START 1000;
```

#### Testing Required
- [ ] Integration tests: CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-010: Create CustomerTypeMapPg with PostgreSQL sequence

**Size:** Small
**Complexity:** Simple
**Phase:** Configuration Entities
**Dependencies:** IMS-004
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for CustomerType entity.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/Configuration/CustomerTypeMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] CustomerTypeMapPg.cs created
- [ ] Uses sequence "CustomerType_Id_seq"
- [ ] All properties mapped correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes
```sql
CREATE SEQUENCE IF NOT EXISTS public.CustomerType_Id_seq START 1000;
```

#### Testing Required
- [ ] Integration tests: CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-011: Create VendorTypeMapPg with PostgreSQL sequence

**Size:** Small
**Complexity:** Simple
**Phase:** Configuration Entities
**Dependencies:** IMS-004
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for VendorType entity.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/Configuration/VendorTypeMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] VendorTypeMapPg.cs created
- [ ] Uses sequence "VendorType_Id_seq"
- [ ] All properties mapped correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes
```sql
CREATE SEQUENCE IF NOT EXISTS public.VendorType_Id_seq START 1000;
```

#### Testing Required
- [ ] Integration tests: CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-012: Create BillTypeMapPg with PostgreSQL sequence

**Size:** Small
**Complexity:** Simple
**Phase:** Configuration Entities
**Dependencies:** IMS-004
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for BillType entity.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/Configuration/BillTypeMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] BillTypeMapPg.cs created
- [ ] Uses sequence "BillType_Id_seq"
- [ ] All properties mapped correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes
```sql
CREATE SEQUENCE IF NOT EXISTS public.BillType_Id_seq START 1000;
```

#### Testing Required
- [ ] Integration tests: CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-013: Create InvoiceTypeMapPg with PostgreSQL sequence

**Size:** Small
**Complexity:** Simple
**Phase:** Configuration Entities
**Dependencies:** IMS-004
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for InvoiceType entity.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/Configuration/InvoiceTypeMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] InvoiceTypeMapPg.cs created
- [ ] Uses sequence "InvoiceType_Id_seq"
- [ ] All properties mapped correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes
```sql
CREATE SEQUENCE IF NOT EXISTS public.InvoiceType_Id_seq START 1000;
```

#### Testing Required
- [ ] Integration tests: CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-014: Create PaymentTypeMapPg with PostgreSQL sequence

**Size:** Small
**Complexity:** Simple
**Phase:** Configuration Entities
**Dependencies:** IMS-004
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for PaymentType entity.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/Configuration/PaymentTypeMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] PaymentTypeMapPg.cs created
- [ ] Uses sequence "PaymentType_Id_seq"
- [ ] All properties mapped correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes
```sql
CREATE SEQUENCE IF NOT EXISTS public.PaymentType_Id_seq START 1000;
```

#### Testing Required
- [ ] Integration tests: CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-015: Create ShipmentTypeMapPg with PostgreSQL sequence

**Size:** Small
**Complexity:** Simple
**Phase:** Configuration Entities
**Dependencies:** IMS-004
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for ShipmentType entity.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/Configuration/ShipmentTypeMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] ShipmentTypeMapPg.cs created
- [ ] Uses sequence "ShipmentType_Id_seq"
- [ ] All properties mapped correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes
```sql
CREATE SEQUENCE IF NOT EXISTS public.ShipmentType_Id_seq START 1000;
```

#### Testing Required
- [ ] Integration tests: CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-016: Create CashBankMapPg with PostgreSQL sequence

**Size:** Small
**Complexity:** Simple
**Phase:** Configuration Entities
**Dependencies:** IMS-004
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for CashBank entity. This is the last of the 9 configuration entities.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/Configuration/CashBankMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] CashBankMapPg.cs created
- [ ] Uses sequence "CashBank_Id_seq"
- [ ] All properties mapped correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes
```sql
CREATE SEQUENCE IF NOT EXISTS public.CashBank_Id_seq START 1000;
```

#### Testing Required
- [ ] Integration tests: CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-017: Create integration tests for configuration entities

**Size:** Medium
**Complexity:** Medium
**Phase:** Configuration Entities
**Dependencies:** IMS-008, IMS-009, IMS-010, IMS-011, IMS-012, IMS-013, IMS-014, IMS-015, IMS-016
**Can Start:** NO

#### Description
Create comprehensive integration tests for all 9 configuration entities to verify CRUD operations work correctly with PostgreSQL backend. These tests validate the *MapPg.cs mappings.

#### Files to Modify
- [ ] Create `/IMS.Dao.Tests/Configuration/ProductCategoryPostgresTests.cs`
- [ ] Create `/IMS.Dao.Tests/Configuration/UnitOfMeasurementPostgresTests.cs`
- [ ] Create `/IMS.Dao.Tests/Configuration/CustomerTypePostgresTests.cs`
- [ ] Create `/IMS.Dao.Tests/Configuration/VendorTypePostgresTests.cs`
- [ ] Create `/IMS.Dao.Tests/Configuration/BillTypePostgresTests.cs`
- [ ] Create `/IMS.Dao.Tests/Configuration/InvoiceTypePostgresTests.cs`
- [ ] Create `/IMS.Dao.Tests/Configuration/PaymentTypePostgresTests.cs`
- [ ] Create `/IMS.Dao.Tests/Configuration/ShipmentTypePostgresTests.cs`
- [ ] Create `/IMS.Dao.Tests/Configuration/CashBankPostgresTests.cs`

#### Acceptance Criteria
- [ ] All 9 configuration entities have test classes
- [ ] Each test class covers: Create, Read, Update, Delete, GetAll
- [ ] Tests verify sequence-generated IDs
- [ ] Tests verify Status filtering (Status != 404)
- [ ] Tests verify Rank ordering
- [ ] All tests categorized [Category("Integration"), Category("RequiresPostgreSQL")]
- [ ] All tests passing
- [ ] Code coverage > 80% for configuration entity mappings

#### Technical Notes

**Test Template:**
```csharp
using NUnit.Framework;
using IMS.BusinessModel.Entity.Configuration;
using IMS.Dao.BaseDao;

namespace IMS.Dao.Tests.Configuration
{
    [TestFixture]
    [Category("Integration")]
    [Category("RequiresPostgreSQL")]
    public class ProductCategoryPostgresTests : BaseIntegrationTest
    {
        private IBaseDao<ProductCategory> _dao;

        [SetUp]
        public new void SetUp()
        {
            base.SetUp();
            _dao = new BaseDao<ProductCategory>();
        }

        [Test]
        public async Task Create_ValidEntity_ReturnsGeneratedId()
        {
            // Arrange
            var category = new ProductCategory
            {
                Name = "Test Category",
                Description = "Test Description",
                Status = 1,
                Rank = 1,
                CreatedBy = "Test User",
                CreationDate = DateTime.UtcNow,
                Version = 1
            };

            // Act
            var result = await _dao.Save(category, Session);

            // Assert
            Assert.That(result.Id, Is.GreaterThan(0));
            Assert.That(result.Name, Is.EqualTo("Test Category"));
        }

        [Test]
        public async Task GetById_ExistingEntity_ReturnsEntity()
        {
            // Arrange & Act & Assert
            // ... implement test
        }

        [Test]
        public async Task Update_ExistingEntity_UpdatesSuccessfully()
        {
            // Arrange & Act & Assert
            // ... implement test
        }

        [Test]
        public async Task Delete_ExistingEntity_SoftDeletesEntity()
        {
            // Arrange & Act & Assert
            // Verify Status = 404 after delete
        }

        [Test]
        public async Task GetAll_WithFilter_ReturnsFilteredResults()
        {
            // Arrange & Act & Assert
            // ... implement test
        }
    }
}
```

#### Testing Required
- [ ] Run all tests in Test Explorer
- [ ] Verify transaction rollback (no test data persists)
- [ ] Verify tests pass consistently (idempotent)

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] All tests passing
- [ ] Code coverage report generated
- [ ] PR merged to main

---

## Phase 3: Core Business Entity Tickets (Medium Risk)

### IMS-018: Create CustomerMapPg with PostgreSQL sequence

**Size:** Small
**Complexity:** Medium
**Phase:** Core Business Entities
**Dependencies:** IMS-010
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for Customer entity. This is a master entity with foreign key to CustomerType and one-to-many relationship with SalesOrder.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/CustomerMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] CustomerMapPg.cs created with all properties
- [ ] Uses sequence "Customer_Id_seq"
- [ ] Foreign key to CustomerType mapped correctly
- [ ] One-to-many relationship with SalesOrder mapped (HasMany)
- [ ] Build succeeds with no new warnings

#### Technical Notes

**Mapping Pattern:**
```csharp
public class CustomerMapPg : ClassMap<Customer>
{
    public CustomerMapPg()
    {
        Schema("public");
        Table("Customer");

        Id(x => x.Id).Column("Id").GeneratedBy.Sequence("Customer_Id_seq");

        Map(x => x.CustomerName).Column("CustomerName").Not.Nullable().Length(100);
        Map(x => x.PhoneNumber).Column("PhoneNumber").Nullable().Length(20);
        Map(x => x.Email).Column("Email").Nullable().Length(100);
        Map(x => x.Address).Column("Address").Nullable().Length(500);

        // Foreign key to CustomerType
        References(x => x.CustomerType).Column("CustomerTypeId").Not.Nullable();

        // One-to-many: Customer has many SalesOrders
        HasMany(x => x.SalesOrders)
            .KeyColumn("CustomerId")
            .Inverse()
            .Cascade.None();

        // BaseEntity properties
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
```

**PostgreSQL Sequence:**
```sql
CREATE SEQUENCE IF NOT EXISTS public.Customer_Id_seq START 1;
```

#### Testing Required
- [ ] Integration tests: CRUD operations
- [ ] Integration tests: Verify foreign key to CustomerType
- [ ] Integration tests: Lazy loading of SalesOrders collection

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-019: Create VendorMapPg with PostgreSQL sequence

**Size:** Small
**Complexity:** Medium
**Phase:** Core Business Entities
**Dependencies:** IMS-011
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for Vendor entity. Similar structure to Customer, with foreign key to VendorType and one-to-many with PurchaseOrder.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/VendorMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] VendorMapPg.cs created
- [ ] Uses sequence "Vendor_Id_seq"
- [ ] Foreign key to VendorType mapped
- [ ] One-to-many with PurchaseOrder mapped
- [ ] Build succeeds with no new warnings

#### Technical Notes
Follow same pattern as CustomerMapPg (IMS-018).

```sql
CREATE SEQUENCE IF NOT EXISTS public.Vendor_Id_seq START 1;
```

#### Testing Required
- [ ] Integration tests: CRUD operations
- [ ] Integration tests: Foreign key verification

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-020: Create ProductMapPg with PostgreSQL sequence

**Size:** Medium
**Complexity:** Medium
**Phase:** Core Business Entities
**Dependencies:** IMS-008, IMS-009
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for Product entity. Product has foreign keys to ProductCategory and UnitOfMeasurement, and is referenced by SalesOrderLine and PurchaseOrderLine.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/ProductMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] ProductMapPg.cs created with all properties
- [ ] Uses sequence "Product_Id_seq"
- [ ] Foreign keys to ProductCategory and UnitOfMeasurement mapped
- [ ] Decimal precision set correctly for prices (18,4)
- [ ] Build succeeds with no new warnings

#### Technical Notes

**Key Properties:**
```csharp
Map(x => x.ProductName).Column("ProductName").Not.Nullable().Length(55);
Map(x => x.ProductImageUrl).Column("ProductImageUrl").Nullable().Length(500);
Map(x => x.BuyingUnitPrice).Column("BuyingUnitPrice").Not.Nullable().Precision(18).Scale(4);
Map(x => x.SellingUnitPrice).Column("SellingUnitPrice").Not.Nullable().Precision(18).Scale(4);
Map(x => x.StockQuantity).Column("StockQuantity").Not.Nullable();
Map(x => x.SKU).Column("SKU").Nullable();
Map(x => x.ManufacturingDate).Column("ManufacturingDate").Nullable();

References(x => x.UnitOfMeasurement).Column("UnitOfMeasurementId").Not.Nullable();
References(x => x.ProductCategory).Column("ProductCategoryId").Not.Nullable();
```

**PostgreSQL Sequence:**
```sql
CREATE SEQUENCE IF NOT EXISTS public.Product_Id_seq START 1;
```

#### Testing Required
- [ ] Integration tests: CRUD operations
- [ ] Integration tests: Decimal precision handling
- [ ] Integration tests: Foreign key constraints

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-021: Refactor ProductService.GetCategoryBasedProductsCount() to HQL

**Size:** Medium
**Complexity:** Complex
**Phase:** Core Business Entities
**Dependencies:** IMS-020
**Can Start:** NO

#### Description
Refactor ProductService.GetCategoryBasedProductsCount() method from raw SQL to LINQ-to-HQL to make it database-agnostic. This analytics query joins ProductCategory and Product tables.

#### Files to Modify
- [ ] `/IMS.Services/SecondaryServices/ProductService.cs` (lines 83-90) - Replace raw SQL with LINQ

#### Acceptance Criteria
- [ ] Method uses LINQ or HQL instead of raw SQL
- [ ] Query returns same results as original SQL
- [ ] Method works with both SQL Server and PostgreSQL
- [ ] Build succeeds with no new warnings
- [ ] Unit tests verify results match original implementation

#### Technical Notes

**Current Implementation (Raw SQL):**
```csharp
var sql = @"SELECT C.Name AS CategoryName, SUM(P.StockQuantity) AS NumberOfProducts
            FROM ProductCategory C
            LEFT JOIN Product P ON C.Id = P.ProductCategoryId
            WHERE P.Status != 404
            GROUP BY C.Name";
var result = await session.CreateSQLQuery(sql)
    .SetResultTransformer(Transformers.AliasToBean<CategoryProductCountDto>())
    .ListAsync<CategoryProductCountDto>();
```

**Target Implementation (LINQ to HQL):**
```csharp
var result = await session.Query<ProductCategory>()
    .GroupJoin(
        session.Query<Product>().Where(p => p.Status != 404),
        category => category.Id,
        product => product.ProductCategoryId,
        (category, products) => new CategoryProductCountDto
        {
            CategoryName = category.Name,
            NumberOfProducts = products.Sum(p => (int?)p.StockQuantity) ?? 0
        })
    .ToListAsync();
```

**Alternative (HQL):**
```csharp
var hql = @"SELECT c.Name as CategoryName,
                   COALESCE(SUM(p.StockQuantity), 0) as NumberOfProducts
            FROM ProductCategory c
            LEFT JOIN Product p WITH p.ProductCategoryId = c.Id AND p.Status <> 404
            GROUP BY c.Name";
var result = await session.CreateQuery(hql)
    .SetResultTransformer(Transformers.AliasToBean<CategoryProductCountDto>())
    .ListAsync<CategoryProductCountDto>();
```

#### Testing Required
- [ ] Unit tests: Verify results match original SQL implementation
- [ ] Integration tests: Test with PostgreSQL backend
- [ ] Integration tests: Test with SQL Server backend (regression)
- [ ] Performance tests: Compare query execution time

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing (both databases)
- [ ] Performance acceptable
- [ ] PR merged to main

---

### IMS-022: Create integration tests for Customer CRUD operations

**Size:** Small
**Complexity:** Simple
**Phase:** Core Business Entities
**Dependencies:** IMS-018
**Can Start:** NO

#### Description
Create integration tests for Customer entity CRUD operations with PostgreSQL backend.

#### Files to Modify
- [ ] Create `/IMS.Dao.Tests/Customer/CustomerPostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover Create, Read, Update, Delete, GetAll
- [ ] Tests verify foreign key to CustomerType
- [ ] Tests verify Status filtering
- [ ] All tests passing

#### Technical Notes
Follow pattern from IMS-017 (configuration entity tests).

#### Testing Required
- [ ] Run all Customer tests
- [ ] Verify foreign key constraints

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-023: Create integration tests for Vendor CRUD operations

**Size:** Small
**Complexity:** Simple
**Phase:** Core Business Entities
**Dependencies:** IMS-019
**Can Start:** NO

#### Description
Create integration tests for Vendor entity CRUD operations with PostgreSQL backend.

#### Files to Modify
- [ ] Create `/IMS.Dao.Tests/Vendor/VendorPostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover Create, Read, Update, Delete, GetAll
- [ ] Tests verify foreign key to VendorType
- [ ] All tests passing

#### Technical Notes
Follow pattern from IMS-022 (Customer tests).

#### Testing Required
- [ ] Run all Vendor tests

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-024: Create integration tests for Product CRUD operations

**Size:** Medium
**Complexity:** Medium
**Phase:** Core Business Entities
**Dependencies:** IMS-020
**Can Start:** NO

#### Description
Create integration tests for Product entity CRUD operations with PostgreSQL backend. Includes testing decimal precision, foreign keys, and stock quantity updates.

#### Files to Modify
- [ ] Create `/IMS.Dao.Tests/Product/ProductPostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover Create, Read, Update, Delete, GetAll
- [ ] Tests verify decimal precision (BuyingUnitPrice, SellingUnitPrice)
- [ ] Tests verify foreign keys (ProductCategory, UnitOfMeasurement)
- [ ] Tests verify StockQuantity updates
- [ ] All tests passing

#### Technical Notes
Pay special attention to decimal precision handling (18,4 scale).

#### Testing Required
- [ ] Test decimal rounding behavior
- [ ] Test stock quantity calculations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

## Phase 4: Order & Document Entity Tickets (Medium-High Risk)

### IMS-025: Create SalesOrderMapPg with PostgreSQL sequence

**Size:** Medium
**Complexity:** Medium
**Phase:** Order & Document Entities
**Dependencies:** IMS-018
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for SalesOrder entity. SalesOrder has foreign keys to Customer and Invoice (nullable, circular dependency), and one-to-many with SalesOrderLine.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/SalesOrderMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] SalesOrderMapPg.cs created
- [ ] Uses sequence "SalesOrder_Id_seq"
- [ ] Foreign key to Customer mapped
- [ ] Foreign key to Invoice mapped (nullable - circular dependency)
- [ ] One-to-many with SalesOrderLine mapped
- [ ] Decimal properties mapped with correct precision
- [ ] Build succeeds with no new warnings

#### Technical Notes

**Key Mappings:**
```csharp
Map(x => x.OrderDate).Column("OrderDate").Not.Nullable();
Map(x => x.TotalAmount).Column("TotalAmount").Not.Nullable().Precision(18).Scale(4);
Map(x => x.Discount).Column("Discount").Nullable().Precision(18).Scale(4);
Map(x => x.NetAmount).Column("NetAmount").Not.Nullable().Precision(18).Scale(4);

References(x => x.Customer).Column("CustomerId").Not.Nullable();
References(x => x.Invoice).Column("InvoiceId").Nullable();  // Circular FK

HasMany(x => x.SalesOrderLines)
    .KeyColumn("SalesOrderId")
    .Inverse()
    .Cascade.AllDeleteOrphan();
```

**Circular FK Note:** SalesOrder → Invoice and Invoice → SalesOrder. Must use nullable FK and careful creation order.

**PostgreSQL Sequence:**
```sql
CREATE SEQUENCE IF NOT EXISTS public.SalesOrder_Id_seq START 1;
```

#### Testing Required
- [ ] Integration tests: CRUD operations
- [ ] Integration tests: Nullable Invoice FK
- [ ] Integration tests: Cascade delete of SalesOrderLines

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-026: Create PurchaseOrderMapPg with PostgreSQL sequence

**Size:** Medium
**Complexity:** Medium
**Phase:** Order & Document Entities
**Dependencies:** IMS-019
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for PurchaseOrder entity. Similar to SalesOrder but references Vendor and Bill.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/PurchaseOrderMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] PurchaseOrderMapPg.cs created
- [ ] Uses sequence "PurchaseOrder_Id_seq"
- [ ] Foreign key to Vendor mapped
- [ ] Foreign key to Bill mapped (nullable - circular dependency)
- [ ] One-to-many with PurchaseOrderLine mapped
- [ ] Build succeeds with no new warnings

#### Technical Notes
Follow same pattern as SalesOrderMapPg (IMS-025).

```sql
CREATE SEQUENCE IF NOT EXISTS public.PurchaseOrder_Id_seq START 1;
```

#### Testing Required
- [ ] Integration tests: CRUD operations
- [ ] Integration tests: Circular FK handling

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-027: Create InvoiceMapPg with PostgreSQL sequence

**Size:** Medium
**Complexity:** Complex
**Phase:** Order & Document Entities
**Dependencies:** IMS-025, IMS-013
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for Invoice entity. Invoice has circular FK relationship with SalesOrder and references InvoiceType.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/InvoiceMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] InvoiceMapPg.cs created
- [ ] Uses sequence "Invoice_Id_seq"
- [ ] Foreign key to SalesOrder mapped
- [ ] Foreign key to InvoiceType mapped
- [ ] Circular FK with SalesOrder handled correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes

**Circular FK Pattern:**
```csharp
References(x => x.SalesOrder).Column("SalesOrderId").Not.Nullable();
References(x => x.InvoiceType).Column("InvoiceTypeId").Not.Nullable();
```

**Creation Order:**
1. Create SalesOrder (InvoiceId = null)
2. Create Invoice (SalesOrderId = salesOrder.Id)
3. Update SalesOrder (InvoiceId = invoice.Id)

**PostgreSQL Sequence:**
```sql
CREATE SEQUENCE IF NOT EXISTS public.Invoice_Id_seq START 1;
```

#### Testing Required
- [ ] Integration tests: CRUD operations
- [ ] Integration tests: Circular FK creation order
- [ ] Integration tests: Verify both sides of relationship

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-028: Create BillMapPg with PostgreSQL sequence

**Size:** Medium
**Complexity:** Complex
**Phase:** Order & Document Entities
**Dependencies:** IMS-026, IMS-012
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for Bill entity. Bill has circular FK relationship with PurchaseOrder and references BillType.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/BillMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] BillMapPg.cs created
- [ ] Uses sequence "Bill_Id_seq"
- [ ] Circular FK with PurchaseOrder handled
- [ ] Foreign key to BillType mapped
- [ ] Build succeeds with no new warnings

#### Technical Notes
Follow same circular FK pattern as InvoiceMapPg (IMS-027).

```sql
CREATE SEQUENCE IF NOT EXISTS public.Bill_Id_seq START 1;
```

#### Testing Required
- [ ] Integration tests: Circular FK creation order

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-029: Create ShipmentMapPg with PostgreSQL sequence

**Size:** Small
**Complexity:** Medium
**Phase:** Order & Document Entities
**Dependencies:** IMS-025, IMS-015
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for Shipment entity. Shipment references SalesOrder and ShipmentType.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/ShipmentMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] ShipmentMapPg.cs created
- [ ] Uses sequence "Shipment_Id_seq"
- [ ] Foreign keys mapped correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes
```sql
CREATE SEQUENCE IF NOT EXISTS public.Shipment_Id_seq START 1;
```

#### Testing Required
- [ ] Integration tests: CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-030: Create PaymentReceivedMapPg with PostgreSQL sequence

**Size:** Medium
**Complexity:** Medium
**Phase:** Order & Document Entities
**Dependencies:** IMS-027, IMS-014
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for PaymentReceived entity. PaymentReceived references Invoice and PaymentType.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/PaymentReceivedMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] PaymentReceivedMapPg.cs created
- [ ] Uses sequence "PaymentReceived_Id_seq"
- [ ] Decimal properties mapped correctly
- [ ] Foreign keys mapped
- [ ] Build succeeds with no new warnings

#### Technical Notes
```sql
CREATE SEQUENCE IF NOT EXISTS public.PaymentReceived_Id_seq START 1;
```

#### Testing Required
- [ ] Integration tests: CRUD operations
- [ ] Integration tests: Decimal precision

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-031: Create PaymentVoucherMapPg with PostgreSQL sequence

**Size:** Medium
**Complexity:** Medium
**Phase:** Order & Document Entities
**Dependencies:** IMS-028, IMS-014, IMS-016
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for PaymentVoucher entity. PaymentVoucher references Bill, PaymentType, and CashBank.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/PaymentVoucherMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] PaymentVoucherMapPg.cs created
- [ ] Uses sequence "PaymentVoucher_Id_seq"
- [ ] All three foreign keys mapped
- [ ] Decimal properties mapped correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes
```sql
CREATE SEQUENCE IF NOT EXISTS public.PaymentVoucher_Id_seq START 1;
```

#### Testing Required
- [ ] Integration tests: CRUD operations
- [ ] Integration tests: Multiple foreign keys

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-032: Create SalesOrderLineMapPg with composite key

**Size:** Medium
**Complexity:** Complex
**Phase:** Order & Document Entities
**Dependencies:** IMS-025, IMS-020
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for SalesOrderLine entity. This entity uses a composite key (SalesOrderId + ProductId) which requires special NHibernate configuration.

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/OrderDetails/SalesOrderLineMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] SalesOrderLineMapPg.cs created
- [ ] Composite key mapped correctly (SalesOrderId + ProductId)
- [ ] Foreign keys to SalesOrder and Product mapped
- [ ] Decimal properties (Quantity, UnitPrice, Total) mapped correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes

**Composite Key Mapping:**
```csharp
public class SalesOrderLineMapPg : ClassMap<SalesOrderLine>
{
    public SalesOrderLineMapPg()
    {
        Schema("public");
        Table("SalesOrderLine");

        // Composite key
        CompositeId()
            .KeyReference(x => x.SalesOrder, "SalesOrderId")
            .KeyReference(x => x.Product, "ProductId");

        Map(x => x.Quantity).Column("Quantity").Not.Nullable().Precision(18).Scale(4);
        Map(x => x.UnitPrice).Column("UnitPrice").Not.Nullable().Precision(18).Scale(4);
        Map(x => x.Total).Column("Total").Not.Nullable().Precision(18).Scale(4);
        Map(x => x.Discount).Column("Discount").Nullable().Precision(18).Scale(4);

        // BaseEntity properties (no Id property for composite key entities)
        Map(x => x.CreatedBy).Column("CreatedBy").Not.Nullable();
        Map(x => x.CreationDate).Column("CreationDate").Not.Nullable();
        Map(x => x.ModifiedBy).Column("ModifiedBy").Nullable();
        Map(x => x.ModificationDate).Column("ModificationDate").Nullable();
        Map(x => x.Status).Column("Status").Not.Nullable();
        Map(x => x.Version).Column("Version").Not.Nullable();
    }
}
```

**No Sequence Required** (composite key doesn't use sequences)

**Important:** Verify SalesOrderLine entity class overrides Equals() and GetHashCode() for composite key comparison.

#### Testing Required
- [ ] Integration tests: Create SalesOrderLine
- [ ] Integration tests: Retrieve by composite key
- [ ] Integration tests: Update and delete
- [ ] Integration tests: Cascade delete from SalesOrder

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] Composite key behavior validated
- [ ] PR merged to main

---

### IMS-033: Create PurchaseOrderLineMapPg with composite key

**Size:** Medium
**Complexity:** Complex
**Phase:** Order & Document Entities
**Dependencies:** IMS-026, IMS-020
**Can Start:** NO

#### Description
Create PostgreSQL-specific NHibernate mapping for PurchaseOrderLine entity. Uses composite key (PurchaseOrderId + ProductId).

#### Files to Modify
- [ ] Create `/IMS.Dao/Mappings/OrderDetails/PurchaseOrderLineMapPg.cs` - New mapping file
- [ ] Update `/IMS.Services/Helpers/FluentNhibernateConfigurationPg.cs` - Register mapping

#### Acceptance Criteria
- [ ] PurchaseOrderLineMapPg.cs created
- [ ] Composite key mapped correctly
- [ ] Foreign keys mapped
- [ ] Decimal properties mapped correctly
- [ ] Build succeeds with no new warnings

#### Technical Notes
Follow same composite key pattern as SalesOrderLineMapPg (IMS-032).

#### Testing Required
- [ ] Integration tests: Composite key operations
- [ ] Integration tests: Cascade behavior

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-034: Create integration tests for order creation flows

**Size:** Large
**Complexity:** Complex
**Phase:** Order & Document Entities
**Dependencies:** IMS-032, IMS-033
**Can Start:** NO

#### Description
Create comprehensive integration tests for order creation flows (SalesOrder with SalesOrderLines, PurchaseOrder with PurchaseOrderLines). These tests verify composite key mappings, cascade operations, and transactional consistency.

#### Files to Modify
- [ ] Create `/IMS.Dao.Tests/Orders/SalesOrderPostgresTests.cs`
- [ ] Create `/IMS.Dao.Tests/Orders/PurchaseOrderPostgresTests.cs`
- [ ] Create `/IMS.Dao.Tests/Orders/SalesOrderLinePostgresTests.cs`
- [ ] Create `/IMS.Dao.Tests/Orders/PurchaseOrderLinePostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests create SalesOrder with multiple SalesOrderLines
- [ ] Tests create PurchaseOrder with multiple PurchaseOrderLines
- [ ] Tests verify composite key uniqueness constraints
- [ ] Tests verify cascade delete behavior
- [ ] Tests verify total amount calculations
- [ ] All tests passing

#### Technical Notes

**Test Scenarios:**
1. Create order with 3 line items
2. Add line item to existing order
3. Update line item quantities and prices
4. Delete line item (verify cascade)
5. Delete entire order (verify all lines deleted)
6. Verify composite key prevents duplicates

**Example Test:**
```csharp
[Test]
public async Task CreateSalesOrder_WithMultipleLines_CreatesSuccessfully()
{
    // Arrange
    var customer = await CreateTestCustomer();
    var product1 = await CreateTestProduct();
    var product2 = await CreateTestProduct();

    var salesOrder = new SalesOrder
    {
        CustomerId = customer.Id,
        OrderDate = DateTime.UtcNow,
        TotalAmount = 200.00m,
        NetAmount = 200.00m,
        Status = 1,
        CreatedBy = "Test",
        CreationDate = DateTime.UtcNow,
        Version = 1
    };

    var line1 = new SalesOrderLine
    {
        SalesOrderId = salesOrder.Id,
        ProductId = product1.Id,
        Quantity = 2,
        UnitPrice = 50.00m,
        Total = 100.00m
    };

    var line2 = new SalesOrderLine
    {
        SalesOrderId = salesOrder.Id,
        ProductId = product2.Id,
        Quantity = 2,
        UnitPrice = 50.00m,
        Total = 100.00m
    };

    // Act
    var dao = new BaseDao<SalesOrder>();
    var savedOrder = await dao.Save(salesOrder, Session);

    var lineDao = new BaseDao<SalesOrderLine>();
    await lineDao.Save(line1, Session);
    await lineDao.Save(line2, Session);

    // Assert
    Assert.That(savedOrder.Id, Is.GreaterThan(0));
    // ... additional assertions
}
```

#### Testing Required
- [ ] Run all order flow tests
- [ ] Verify cascade delete
- [ ] Verify foreign key constraints

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] All tests passing
- [ ] Edge cases covered
- [ ] PR merged to main

---

### IMS-035: Test circular FK resolution (SalesOrder ↔ Invoice)

**Size:** Medium
**Complexity:** Complex
**Phase:** Order & Document Entities
**Dependencies:** IMS-027
**Can Start:** NO

#### Description
Create integration tests to verify the circular foreign key relationship between SalesOrder and Invoice is handled correctly. Test the creation order and update sequence.

#### Files to Modify
- [ ] Create `/IMS.Dao.Tests/Documents/InvoicePostgresTests.cs`

#### Acceptance Criteria
- [ ] Test creates SalesOrder → Invoice → Updates SalesOrder
- [ ] Test verifies both FK relationships are correct
- [ ] Test verifies nullable FK handling
- [ ] All tests passing

#### Technical Notes

**Creation Sequence:**
```csharp
// Step 1: Create SalesOrder (InvoiceId = null)
var salesOrder = new SalesOrder
{
    CustomerId = customer.Id,
    InvoiceId = null,  // Nullable FK
    // ... other properties
};
await salesOrderDao.Save(salesOrder, Session);

// Step 2: Create Invoice (SalesOrderId = salesOrder.Id)
var invoice = new Invoice
{
    SalesOrderId = salesOrder.Id,
    InvoiceTypeId = invoiceType.Id,
    // ... other properties
};
await invoiceDao.Save(invoice, Session);

// Step 3: Update SalesOrder (InvoiceId = invoice.Id)
salesOrder.InvoiceId = invoice.Id;
await salesOrderDao.Update(salesOrder, Session);
```

#### Testing Required
- [ ] Test complete creation flow
- [ ] Test FK constraint violations
- [ ] Test delete behavior

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-036: Test circular FK resolution (PurchaseOrder ↔ Bill)

**Size:** Medium
**Complexity:** Complex
**Phase:** Order & Document Entities
**Dependencies:** IMS-028
**Can Start:** NO

#### Description
Create integration tests for circular FK relationship between PurchaseOrder and Bill. Mirrors IMS-035 but for purchase side.

#### Files to Modify
- [ ] Create `/IMS.Dao.Tests/Documents/BillPostgresTests.cs`

#### Acceptance Criteria
- [ ] Test creates PurchaseOrder → Bill → Updates PurchaseOrder
- [ ] Test verifies circular FK handling
- [ ] All tests passing

#### Technical Notes
Follow same pattern as IMS-035 (SalesOrder ↔ Invoice).

#### Testing Required
- [ ] Test creation flow
- [ ] Test FK constraints

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

## Phase 5: Service Layer Testing Tickets (Medium Risk)

### IMS-037: Create integration tests for ProductService

**Size:** Medium
**Complexity:** Medium
**Phase:** Service Layer Testing
**Dependencies:** IMS-021
**Can Start:** NO

#### Description
Create integration tests for ProductService to verify all CRUD operations and analytics queries (GetCategoryBasedProductsCount) work correctly with PostgreSQL backend.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/ProductServicePostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover all ProductService methods
- [ ] Test GetCategoryBasedProductsCount() analytics query
- [ ] Test stock quantity updates
- [ ] Test filtering and paging
- [ ] All tests passing

#### Technical Notes
Verify analytics query returns same results as SQL Server implementation.

#### Testing Required
- [ ] Test all CRUD methods
- [ ] Test analytics queries
- [ ] Performance comparison

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-038: Create integration tests for CustomerService

**Size:** Small
**Complexity:** Simple
**Phase:** Service Layer Testing
**Dependencies:** IMS-022
**Can Start:** NO

#### Description
Create integration tests for CustomerService.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/CustomerServicePostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover all CustomerService methods
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-039: Create integration tests for VendorService

**Size:** Small
**Complexity:** Simple
**Phase:** Service Layer Testing
**Dependencies:** IMS-023
**Can Start:** NO

#### Description
Create integration tests for VendorService.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/VendorServicePostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover all VendorService methods
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-040: Create integration tests for SalesOrderService

**Size:** Medium
**Complexity:** Complex
**Phase:** Service Layer Testing
**Dependencies:** IMS-034
**Can Start:** NO

#### Description
Create integration tests for SalesOrderService including cross-entity operations (stock quantity updates) and transaction management.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/SalesOrderServicePostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover order creation flow
- [ ] Tests verify Product stock quantity is decremented
- [ ] Tests verify transaction rollback restores stock
- [ ] All tests passing

#### Technical Notes
Verify cross-entity updates (SalesOrder creation updates Product.StockQuantity).

#### Testing Required
- [ ] Test stock updates
- [ ] Test transaction rollback

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-041: Create integration tests for PurchaseOrderService

**Size:** Medium
**Complexity:** Complex
**Phase:** Service Layer Testing
**Dependencies:** IMS-034
**Can Start:** NO

#### Description
Create integration tests for PurchaseOrderService.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/PurchaseOrderServicePostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover order creation flow
- [ ] Tests verify Product stock quantity is incremented
- [ ] Tests verify transaction rollback
- [ ] All tests passing

#### Technical Notes
Similar to IMS-040 but for purchase side.

#### Testing Required
- [ ] Test stock updates
- [ ] Test transactions

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-042: Create integration tests for InvoiceService

**Size:** Medium
**Complexity:** Medium
**Phase:** Service Layer Testing
**Dependencies:** IMS-027
**Can Start:** NO

#### Description
Create integration tests for InvoiceService.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/InvoiceServicePostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover all InvoiceService methods
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-043: Create integration tests for BillService

**Size:** Medium
**Complexity:** Medium
**Phase:** Service Layer Testing
**Dependencies:** IMS-028
**Can Start:** NO

#### Description
Create integration tests for BillService.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/BillServicePostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover all BillService methods
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-044: Create integration tests for ShipmentService

**Size:** Small
**Complexity:** Simple
**Phase:** Service Layer Testing
**Dependencies:** IMS-029
**Can Start:** NO

#### Description
Create integration tests for ShipmentService.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/ShipmentServicePostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover all ShipmentService methods
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD operations

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-045: Create integration tests for PaymentVoucherService

**Size:** Medium
**Complexity:** Medium
**Phase:** Service Layer Testing
**Dependencies:** IMS-031
**Can Start:** NO

#### Description
Create integration tests for PaymentVoucherService.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/PaymentVoucherServicePostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover all PaymentVoucherService methods
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD operations
- [ ] Test decimal precision

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-046: Create integration tests for PaymentReceiveService

**Size:** Medium
**Complexity:** Medium
**Phase:** Service Layer Testing
**Dependencies:** IMS-030
**Can Start:** NO

#### Description
Create integration tests for PaymentReceiveService.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/PaymentReceiveServicePostgresTests.cs`

#### Acceptance Criteria
- [ ] Tests cover all PaymentReceiveService methods
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD operations
- [ ] Test decimal precision

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-047: Test transaction management (commit, rollback)

**Size:** Medium
**Complexity:** Complex
**Phase:** Service Layer Testing
**Dependencies:** IMS-040, IMS-041
**Can Start:** NO

#### Description
Create tests to verify NHibernate transaction management works correctly with PostgreSQL. Test commit and rollback scenarios.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/TransactionManagementTests.cs`

#### Acceptance Criteria
- [ ] Tests verify successful commit persists changes
- [ ] Tests verify rollback reverts all changes
- [ ] Tests verify cross-entity transaction atomicity
- [ ] All tests passing

#### Technical Notes

**Test Scenarios:**
```csharp
[Test]
public async Task Rollback_MultipleEntities_RevertsAllChanges()
{
    // Arrange
    var product = await CreateTestProduct();
    var initialStock = product.StockQuantity;

    // Act - Start transaction, modify, rollback
    using (var transaction = Session.BeginTransaction())
    {
        product.StockQuantity -= 10;
        await productDao.Update(product, Session);

        var salesOrder = new SalesOrder { /* ... */ };
        await orderDao.Save(salesOrder, Session);

        // Rollback instead of commit
        await transaction.RollbackAsync();
    }

    // Assert - Verify no changes persisted
    var productAfterRollback = await productDao.GetById(product.Id, Session);
    Assert.That(productAfterRollback.StockQuantity, Is.EqualTo(initialStock));
}
```

#### Testing Required
- [ ] Test commit success
- [ ] Test rollback on exception
- [ ] Test nested transactions

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-048: Test cross-entity operations (stock updates)

**Size:** Medium
**Complexity:** Complex
**Phase:** Service Layer Testing
**Dependencies:** IMS-040
**Can Start:** NO

#### Description
Create tests to verify cross-entity operations (SalesOrderService updates Product.StockQuantity) work correctly and maintain consistency.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/CrossEntityOperationsTests.cs`

#### Acceptance Criteria
- [ ] Test SalesOrder creation decrements Product stock
- [ ] Test PurchaseOrder creation increments Product stock
- [ ] Test rollback restores stock quantities
- [ ] Test concurrent stock updates (pessimistic locking)
- [ ] All tests passing

#### Technical Notes
Verify optimistic locking (Version field) prevents lost updates.

#### Testing Required
- [ ] Test stock consistency
- [ ] Test concurrent modifications

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-049: Test rank update operations across entities

**Size:** Medium
**Complexity:** Medium
**Phase:** Service Layer Testing
**Dependencies:** IMS-002, IMS-003
**Can Start:** NO

#### Description
Test the refactored UpdateRank() and UpdateRankOnDelete() methods work correctly across all entities with PostgreSQL backend.

#### Files to Modify
- [ ] Create `/IMS.Dao.Tests/RankOperationsTests.cs`

#### Acceptance Criteria
- [ ] Test UpdateRank() across multiple entities
- [ ] Test UpdateRankOnDelete() across multiple entities
- [ ] Test rank consistency after reordering
- [ ] All tests passing

#### Technical Notes
Test with Product, Customer, Vendor entities.

#### Testing Required
- [ ] Test rank reordering
- [ ] Test rank gaps after delete

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-050: Test grid operations (filtering, sorting, paging)

**Size:** Medium
**Complexity:** Medium
**Phase:** Service Layer Testing
**Dependencies:** IMS-037, IMS-038, IMS-039
**Can Start:** NO

#### Description
Test BaseDao.GetAll() grid operations (DataRequest filtering, sorting, paging) work correctly with PostgreSQL.

#### Files to Modify
- [ ] Create `/IMS.Dao.Tests/GridOperationsTests.cs`

#### Acceptance Criteria
- [ ] Test filtering by Status, Rank, Name
- [ ] Test sorting (ascending, descending)
- [ ] Test paging (Skip, Take)
- [ ] Test combined filters
- [ ] All tests passing

#### Technical Notes
Verify grid operations have same performance as SQL Server.

#### Testing Required
- [ ] Test DataRequest parsing
- [ ] Test complex filters

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] PR merged to main

---

### IMS-051: Performance baseline tests (SQL Server vs PostgreSQL)

**Size:** Medium
**Complexity:** Medium
**Phase:** Service Layer Testing
**Dependencies:** IMS-050
**Can Start:** NO

#### Description
Create performance benchmark tests comparing SQL Server and PostgreSQL query execution times. Document baseline performance metrics.

#### Files to Modify
- [ ] Create `/IMS.Services.Tests/PerformanceTests.cs`
- [ ] Create `/Docs/performance-baseline-report.md`

#### Acceptance Criteria
- [ ] Benchmark tests for CRUD operations
- [ ] Benchmark tests for complex queries (joins, aggregations)
- [ ] Benchmark tests for bulk operations
- [ ] Performance report documents SQL Server vs PostgreSQL metrics
- [ ] PostgreSQL performance within 20% of SQL Server baseline

#### Technical Notes

**Benchmark Scenarios:**
1. Insert 1000 products
2. Query products with filtering (Status, Category)
3. Update 100 product prices
4. Analytics query (GetCategoryBasedProductsCount)
5. Complex join (SalesOrder with lines and customer)

**Report Format:**
```markdown
| Operation | SQL Server (ms) | PostgreSQL (ms) | Delta (%) | Status |
|-----------|-----------------|-----------------|-----------|--------|
| Insert 1000 products | 250ms | 280ms | +12% | ✅ PASS |
| Query with filter | 45ms | 50ms | +11% | ✅ PASS |
| Update 100 products | 120ms | 130ms | +8% | ✅ PASS |
| Analytics query | 85ms | 90ms | +6% | ✅ PASS |
```

#### Testing Required
- [ ] Run benchmarks multiple times
- [ ] Warm up database before tests
- [ ] Document hardware specs

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Performance report completed
- [ ] No performance regressions identified
- [ ] PR merged to main

---

## Phase 6: Controller Integration & Infrastructure Tickets

### IMS-052: Create PostgreSQL sequence creation script

**Size:** Small
**Complexity:** Simple
**Phase:** Controller Integration
**Dependencies:** IMS-004
**Can Start:** NO

#### Description
Create a comprehensive SQL script that creates all PostgreSQL sequences required for the migration. This script can be run on fresh PostgreSQL databases to set up sequence infrastructure.

#### Files to Modify
- [ ] Create `/Docs/postgres-sequences.sql`

#### Acceptance Criteria
- [ ] Script creates all 22 sequences (9 configuration + 13 business entities)
- [ ] Uses IF NOT EXISTS to support idempotent execution
- [ ] Sequences start at appropriate values (1000 for config, 1 for business)
- [ ] Comments document each sequence purpose
- [ ] Script executes without errors

#### Technical Notes

**Script Content:**
```sql
-- Configuration entity sequences (start at 1000)
CREATE SEQUENCE IF NOT EXISTS public.ProductCategory_Id_seq START 1000;
CREATE SEQUENCE IF NOT EXISTS public.UnitOfMeasurement_Id_seq START 1000;
-- ... (all 9 configuration sequences)

-- Core business entity sequences (start at 1)
CREATE SEQUENCE IF NOT EXISTS public.Product_Id_seq START 1;
CREATE SEQUENCE IF NOT EXISTS public.Customer_Id_seq START 1;
-- ... (all 13 business entity sequences)

-- Script to sync sequences after data migration
-- SELECT setval('public.Product_Id_seq', (SELECT COALESCE(MAX(Id), 0) FROM public.Product));
-- (Include for all sequences)
```

#### Testing Required
- [ ] Run script on fresh PostgreSQL database
- [ ] Verify all sequences created
- [ ] Test sequence usage with INSERT

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Script tested
- [ ] Documentation added
- [ ] PR merged to main

---

### IMS-053: Create PostgreSQL index creation script

**Size:** Medium
**Complexity:** Medium
**Phase:** Controller Integration
**Dependencies:** IMS-052
**Can Start:** NO

#### Description
Create SQL script that creates all necessary indexes for PostgreSQL database. PostgreSQL doesn't automatically create indexes for foreign keys, so this is critical for performance.

#### Files to Modify
- [ ] Create `/Docs/postgres-indexes.sql`

#### Acceptance Criteria
- [ ] Script creates all foreign key indexes
- [ ] Script creates performance indexes (Status, Rank, CreationDate)
- [ ] Uses IF NOT EXISTS for idempotent execution
- [ ] Comments document index purpose
- [ ] Script executes without errors

#### Technical Notes

**Index Categories:**
1. **Foreign Key Indexes** (required for JOIN performance)
2. **Status Indexes** (used in WHERE Status != 404 filters)
3. **Rank Indexes** (used in ORDER BY Rank)
4. **Date Indexes** (used in analytics queries)

**Script Content:**
```sql
-- Foreign key indexes (PostgreSQL doesn't auto-create these)
CREATE INDEX IF NOT EXISTS idx_product_category ON public.Product(ProductCategoryId);
CREATE INDEX IF NOT EXISTS idx_product_uom ON public.Product(UnitOfMeasurementId);
CREATE INDEX IF NOT EXISTS idx_customer_type ON public.Customer(CustomerTypeId);
-- ... (all FK indexes)

-- Performance indexes (commonly queried columns)
CREATE INDEX IF NOT EXISTS idx_product_status ON public.Product(Status);
CREATE INDEX IF NOT EXISTS idx_product_rank ON public.Product(Rank);
CREATE INDEX IF NOT EXISTS idx_customer_status ON public.Customer(Status);
-- ... (all performance indexes)

-- Analytics indexes
CREATE INDEX IF NOT EXISTS idx_salesorder_creationdate ON public.SalesOrder(CreationDate);
CREATE INDEX IF NOT EXISTS idx_purchaseorder_creationdate ON public.PurchaseOrder(CreationDate);
```

#### Testing Required
- [ ] Run script on PostgreSQL database
- [ ] Verify all indexes created
- [ ] Run EXPLAIN ANALYZE on key queries
- [ ] Verify index usage

#### Definition of Done
- [ ] Code reviewed and approved
- [ ] Script tested
- [ ] Performance impact documented
- [ ] PR merged to main

---

### IMS-054: Test all configuration controller endpoints

**Size:** Medium
**Complexity:** Simple
**Phase:** Controller Integration
**Dependencies:** IMS-017
**Can Start:** NO

#### Description
Test all configuration controller endpoints (ProductCategory, UnitOfMeasurement, etc.) work correctly with PostgreSQL backend via EnablePostgres toggle.

#### Files to Modify
- [ ] Create `/Docs/controller-test-results-config.md` - Test results documentation

#### Acceptance Criteria
- [ ] All 10 configuration controllers tested
- [ ] All endpoints (Get, GetAll, Create, Update, Delete) working
- [ ] DataTable grid operations working
- [ ] EnablePostgres toggle correctly switches databases
- [ ] Test results documented

#### Technical Notes
Use Postman or Swagger to test endpoints. Document request/response for each endpoint.

#### Testing Required
- [ ] Manual endpoint testing
- [ ] Grid filtering and sorting
- [ ] CRUD operations

#### Definition of Done
- [ ] All configuration controllers tested
- [ ] Test results documented
- [ ] Issues logged if any
- [ ] Sign-off complete

---

### IMS-055: Test ProductController endpoints with PostgreSQL

**Size:** Medium
**Complexity:** Medium
**Phase:** Controller Integration
**Dependencies:** IMS-037
**Can Start:** NO

#### Description
Test ProductController endpoints with PostgreSQL backend.

#### Files to Modify
- [ ] Update `/Docs/controller-test-results.md`

#### Acceptance Criteria
- [ ] All ProductController endpoints tested
- [ ] Analytics endpoint (GetCategoryBasedProductsCount) tested
- [ ] File upload (product images) tested
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD endpoints
- [ ] Test analytics queries
- [ ] Test file uploads

#### Definition of Done
- [ ] All endpoints tested
- [ ] Test results documented
- [ ] Sign-off complete

---

### IMS-056: Test CustomerController endpoints with PostgreSQL

**Size:** Small
**Complexity:** Simple
**Phase:** Controller Integration
**Dependencies:** IMS-038
**Can Start:** NO

#### Description
Test CustomerController endpoints with PostgreSQL backend.

#### Files to Modify
- [ ] Update `/Docs/controller-test-results.md`

#### Acceptance Criteria
- [ ] All CustomerController endpoints tested
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD endpoints

#### Definition of Done
- [ ] All endpoints tested
- [ ] Test results documented
- [ ] Sign-off complete

---

### IMS-057: Test VendorController endpoints with PostgreSQL

**Size:** Small
**Complexity:** Simple
**Phase:** Controller Integration
**Dependencies:** IMS-039
**Can Start:** NO

#### Description
Test VendorController endpoints with PostgreSQL backend.

#### Files to Modify
- [ ] Update `/Docs/controller-test-results.md`

#### Acceptance Criteria
- [ ] All VendorController endpoints tested
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD endpoints

#### Definition of Done
- [ ] All endpoints tested
- [ ] Test results documented
- [ ] Sign-off complete

---

### IMS-058: Test SalesOrderController endpoints with PostgreSQL

**Size:** Medium
**Complexity:** Medium
**Phase:** Controller Integration
**Dependencies:** IMS-040
**Can Start:** NO

#### Description
Test SalesOrderController endpoints with PostgreSQL backend.

#### Files to Modify
- [ ] Update `/Docs/controller-test-results.md`

#### Acceptance Criteria
- [ ] All SalesOrderController endpoints tested
- [ ] Order creation with lines tested
- [ ] Stock updates verified
- [ ] All tests passing

#### Testing Required
- [ ] Test order creation flow
- [ ] Verify cross-entity updates

#### Definition of Done
- [ ] All endpoints tested
- [ ] Test results documented
- [ ] Sign-off complete

---

### IMS-059: Test PurchaseOrderController endpoints with PostgreSQL

**Size:** Medium
**Complexity:** Medium
**Phase:** Controller Integration
**Dependencies:** IMS-041
**Can Start:** NO

#### Description
Test PurchaseOrderController endpoints with PostgreSQL backend.

#### Files to Modify
- [ ] Update `/Docs/controller-test-results.md`

#### Acceptance Criteria
- [ ] All PurchaseOrderController endpoints tested
- [ ] Order creation with lines tested
- [ ] All tests passing

#### Testing Required
- [ ] Test order creation flow

#### Definition of Done
- [ ] All endpoints tested
- [ ] Test results documented
- [ ] Sign-off complete

---

### IMS-060: Test InvoiceController endpoints with PostgreSQL

**Size:** Medium
**Complexity:** Medium
**Phase:** Controller Integration
**Dependencies:** IMS-042
**Can Start:** NO

#### Description
Test InvoiceController endpoints with PostgreSQL backend.

#### Files to Modify
- [ ] Update `/Docs/controller-test-results.md`

#### Acceptance Criteria
- [ ] All InvoiceController endpoints tested
- [ ] Circular FK with SalesOrder tested
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD operations
- [ ] Test circular FK

#### Definition of Done
- [ ] All endpoints tested
- [ ] Test results documented
- [ ] Sign-off complete

---

### IMS-061: Test BillController endpoints with PostgreSQL

**Size:** Medium
**Complexity:** Medium
**Phase:** Controller Integration
**Dependencies:** IMS-043
**Can Start:** NO

#### Description
Test BillController endpoints with PostgreSQL backend.

#### Files to Modify
- [ ] Update `/Docs/controller-test-results.md`

#### Acceptance Criteria
- [ ] All BillController endpoints tested
- [ ] Circular FK with PurchaseOrder tested
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD operations

#### Definition of Done
- [ ] All endpoints tested
- [ ] Test results documented
- [ ] Sign-off complete

---

### IMS-062: Test ShipmentController endpoints with PostgreSQL

**Size:** Small
**Complexity:** Simple
**Phase:** Controller Integration
**Dependencies:** IMS-044
**Can Start:** NO

#### Description
Test ShipmentController endpoints with PostgreSQL backend.

#### Files to Modify
- [ ] Update `/Docs/controller-test-results.md`

#### Acceptance Criteria
- [ ] All ShipmentController endpoints tested
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD operations

#### Definition of Done
- [ ] All endpoints tested
- [ ] Test results documented
- [ ] Sign-off complete

---

### IMS-063: Test PaymentVoucherController endpoints with PostgreSQL

**Size:** Medium
**Complexity:** Medium
**Phase:** Controller Integration
**Dependencies:** IMS-045
**Can Start:** NO

#### Description
Test PaymentVoucherController endpoints with PostgreSQL backend.

#### Files to Modify
- [ ] Update `/Docs/controller-test-results.md`

#### Acceptance Criteria
- [ ] All PaymentVoucherController endpoints tested
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD operations

#### Definition of Done
- [ ] All endpoints tested
- [ ] Test results documented
- [ ] Sign-off complete

---

### IMS-064: Test PaymentReceiveController endpoints with PostgreSQL

**Size:** Medium
**Complexity:** Medium
**Phase:** Controller Integration
**Dependencies:** IMS-046
**Can Start:** NO

#### Description
Test PaymentReceiveController endpoints with PostgreSQL backend.

#### Files to Modify
- [ ] Update `/Docs/controller-test-results.md`

#### Acceptance Criteria
- [ ] All PaymentReceiveController endpoints tested
- [ ] All tests passing

#### Testing Required
- [ ] Test CRUD operations

#### Definition of Done
- [ ] All endpoints tested
- [ ] Test results documented
- [ ] Sign-off complete

---

### IMS-065: Test dashboard analytics with PostgreSQL

**Size:** Medium
**Complexity:** Medium
**Phase:** Controller Integration
**Dependencies:** IMS-051
**Can Start:** NO

#### Description
Test dashboard analytics queries work correctly with PostgreSQL backend. Verify charts, reports, and aggregation queries.

#### Files to Modify
- [ ] Update `/Docs/controller-test-results.md`

#### Acceptance Criteria
- [ ] Monthly sales charts display correctly
- [ ] Category-based product counts accurate
- [ ] All dashboard widgets working
- [ ] Performance acceptable

#### Testing Required
- [ ] Test all dashboard queries
- [ ] Verify data accuracy

#### Definition of Done
- [ ] Dashboard tested
- [ ] Test results documented
- [ ] Sign-off complete

---

### IMS-066: End-to-end test (order → invoice → payment → shipment)

**Size:** Large
**Complexity:** Complex
**Phase:** Controller Integration
**Dependencies:** IMS-058, IMS-060, IMS-063, IMS-062
**Can Start:** NO

#### Description
Execute comprehensive end-to-end test of complete order lifecycle: Create customer → Create order with lines → Create invoice → Record payment → Record shipment. Verify all entities created correctly and relationships maintained.

#### Files to Modify
- [ ] Create `/Docs/end-to-end-test-results.md`

#### Acceptance Criteria
- [ ] Complete order lifecycle tested
- [ ] All entities created successfully
- [ ] FK relationships correct
- [ ] Stock quantities updated correctly
- [ ] Financial totals accurate
- [ ] Test repeatable and documented

#### Technical Notes

**Test Flow:**
1. Create Customer (CustomerType = "Retail")
2. Create 3 Products with stock
3. Create SalesOrder with 3 SalesOrderLines
4. Verify Product stock decremented
5. Create Invoice for SalesOrder
6. Verify circular FK (SalesOrder ↔ Invoice)
7. Create PaymentReceived for Invoice
8. Create Shipment for SalesOrder
9. Verify all relationships and totals

#### Testing Required
- [ ] Execute complete flow
- [ ] Verify data integrity
- [ ] Test error handling

#### Definition of Done
- [ ] End-to-end test successful
- [ ] Test documented with screenshots
- [ ] Issues logged if any
- [ ] Sign-off complete

---

### IMS-067: Performance testing under load

**Size:** Medium
**Complexity:** Medium
**Phase:** Controller Integration
**Dependencies:** IMS-066
**Can Start:** NO

#### Description
Conduct load testing to verify PostgreSQL performance under concurrent user load. Simulate multiple users performing CRUD operations simultaneously.

#### Files to Modify
- [ ] Create `/Docs/load-test-results.md`

#### Acceptance Criteria
- [ ] Load test simulates 50 concurrent users
- [ ] Test duration: 15 minutes sustained load
- [ ] Response times < 2 seconds for 95th percentile
- [ ] No database errors or deadlocks
- [ ] Results documented

#### Technical Notes

**Load Test Scenarios:**
1. 10 users creating products
2. 15 users creating orders
3. 10 users querying products (grid operations)
4. 15 users creating invoices/payments

**Tools:** JMeter, Apache Bench, or custom C# load test

**Success Criteria:**
- Average response time < 500ms
- 95th percentile < 2 seconds
- 99th percentile < 5 seconds
- 0 errors
- Database connections stable

#### Testing Required
- [ ] Execute load tests
- [ ] Monitor database performance
- [ ] Document bottlenecks

#### Definition of Done
- [ ] Load test completed
- [ ] Results documented
- [ ] Performance acceptable
- [ ] Sign-off complete

---

### IMS-068: Document rollback procedures

**Size:** Small
**Complexity:** Simple
**Phase:** Controller Integration
**Dependencies:** IMS-066
**Can Start:** NO

#### Description
Document procedures for rolling back from PostgreSQL to SQL Server in case of production issues. Include configuration changes, data migration steps, and verification procedures.

#### Files to Modify
- [ ] Create `/Docs/rollback-procedures.md`

#### Acceptance Criteria
- [ ] Rollback steps documented clearly
- [ ] Configuration changes listed
- [ ] Data migration considerations documented
- [ ] Verification checklist included
- [ ] Emergency contact information included

#### Technical Notes

**Rollback Procedure:**
1. Set EnablePostgres = false in web.config
2. Restart application pool
3. Verify SQL Server connection works
4. Test critical functionality
5. If data was migrated, restore from backup or sync from PostgreSQL
6. Notify stakeholders
7. Document issues encountered

**Verification Checklist:**
- [ ] Application starts successfully
- [ ] Users can login
- [ ] CRUD operations work
- [ ] Reports display correctly
- [ ] No errors in logs

#### Testing Required
- [ ] Test rollback procedure in staging
- [ ] Verify documentation accuracy

#### Definition of Done
- [ ] Documentation reviewed
- [ ] Rollback procedure tested
- [ ] Sign-off from operations team
- [ ] PR merged to main

---

**End of Detailed Tickets**

---

## Summary Statistics

**Total Tickets:** 68
**Foundation Phase:** 7 tickets
**Configuration Entities:** 10 tickets
**Core Business Entities:** 7 tickets
**Order & Document Entities:** 13 tickets
**Service Layer Testing:** 15 tickets
**Controller Integration:** 16 tickets

**Complexity Breakdown:**
- Simple: 22 tickets (32%)
- Medium: 33 tickets (49%)
- Complex: 12 tickets (18%)
- Very Complex: 1 ticket (1%)

**Size Breakdown:**
- Small: 28 tickets (41%)
- Medium: 37 tickets (54%)
- Large: 3 tickets (4%)

**Can Start Immediately:** 6 tickets (IMS-001, IMS-002, IMS-005, IMS-006)

**Critical Path:** IMS-001 → IMS-002 → IMS-003 → IMS-004 → Configuration mappings → Master entities → Orders → Services → Controllers → E2E testing
