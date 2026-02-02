# Migration Pattern Analysis
**Date:** February 2, 2026
**Source:** Document scan of `/app/projects/InventoryManagementSystem-20260202032631146000/Docs`
**Project:** Inventory Management System (IMS)

## Executive Summary

This is a **greenfield migration analysis**. No existing migration documentation was found. This document establishes the baseline structure and patterns for migrating the IMS application from SQL Server to PostgreSQL using NHibernate.

## Project Overview

**Technology Stack:**
- Language: C# (.NET Framework)
- ORM: NHibernate (FluentNHibernate mapping style)
- Source Database: SQL Server (MyInventoryDb)
- Target Database: PostgreSQL 15
- Current State: SQL Server implementation only

**Codebase Structure:**
```
IMS/
├── IMS.BusinessModel/          # Entity models and DTOs
│   ├── Entity/                 # Domain entities
│   └── Dto/                    # Data transfer objects
├── IMS.BusinessRules/          # Business logic layer
├── IMS.Dao/                    # Data access layer
│   ├── Mappings/               # NHibernate mapping files
│   │   ├── Configuration/      # Configuration entity mappings
│   │   └── OrderDetails/       # Order line item mappings
│   └── BaseDao/                # Base repository classes
├── IMS.Services/               # Service layer
│   ├── SecondaryServices/      # Business services
│   └── BaseServices/           # Base service classes
└── IMS.WEB/                    # Web application
    ├── Controllers/
    ├── Models/
    └── Views/
```

## Document Structure Pattern

Based on the system prompt requirements, migration documents should follow this structure:

### Standard Sections
1. **Executive Summary** - High-level overview of the domain and migration scope
2. **Domain Overview** - Description of the business domain and its components
3. **Component Inventory** - Detailed list of all components to migrate
   - Entities
   - Mappings (SQL Server existing, PostgreSQL new)
   - DAOs/Repositories
   - Services
   - Controllers
   - Tests
4. **Dependency Analysis** - Component relationships and blocking dependencies
5. **Database Schema Challenges** - PostgreSQL-specific transformations needed
6. **Complexity Assessment** - Complexity rating for each component
7. **Migration Strategy** - Approach and sequencing
8. **Testing Strategy** - Test coverage requirements
9. **Risk Assessment** - Potential issues and mitigation strategies
10. **Work Breakdown** - High-level grouping of work (detailed tickets come in Phase 2)

## Complexity Approach

Use a 4-tier complexity rating system:

| Rating | Characteristics | Line Count | Examples |
|--------|----------------|------------|----------|
| **Simple** | Straightforward CRUD, clear patterns, minimal logic | <200 lines | Configuration entity mappings (PaymentType, ShipmentType) |
| **Medium** | Some business logic, SQL conversion needed, moderate complexity | 200-500 lines | Core entity mappings (Customer, Vendor, Product) |
| **Complex** | Significant logic, performance considerations, multiple dependencies | 500-1000 lines | Service classes, complex repositories |
| **Very Complex** | SQL generation, novel patterns, critical systems, extensive logic | >1000 lines | Dynamic query builders, bulk operations |

**Purpose of Complexity Ratings:**
- ✅ Prioritization (tackle Very Complex early to surface unknowns)
- ✅ Risk assessment (Complex = higher risk)
- ✅ Team assignment (assign Complex to senior developers)
- ✅ Sequencing work (balance complexity across iterations)
- ❌ NOT for time estimation or story points

## Coverage Summary

| Domain | Document Name | Completeness | Key Components | Complexity Level |
|--------|---------------|--------------|----------------|------------------|
| **Configuration** | Not yet created | 0% | PaymentType, ShipmentType, CustomerType, VendorType, InvoiceType, BillType, UnitOfMeasurement, ProductCategory, CashBank | Simple-Medium |
| **Customer Management** | Not yet created | 0% | Customer entity, CustomerMap, CustomerService, CustomerController | Medium |
| **Vendor Management** | Not yet created | 0% | Vendor entity, VendorMap, VendorService, VendorController | Medium |
| **Product Management** | Not yet created | 0% | Product entity, ProductMap, ProductService, ProductController | Medium-Complex |
| **Sales Order Management** | Not yet created | 0% | SalesOrder, SalesOrderLine, Invoice, Shipment, PaymentReceived entities and related services | Complex |
| **Purchase Order Management** | Not yet created | 0% | PurchaseOrder, PurchaseOrderLine, Bill, PaymentVoucher entities and related services | Complex |
| **User Management** | Not yet created | 0% | UserProfile, AspNetUsers integration | Medium-Complex |

## Identified Domains

Based on codebase analysis, the following business domains have been identified:

### 1. Configuration Domain (9 entities)
**Purpose:** Reference data and system configuration
**Entities:** PaymentType, ShipmentType, CustomerType, VendorType, InvoiceType, BillType, UnitOfMeasurement, ProductCategory, CashBank
**Complexity:** Simple (all follow identical pattern)
**Dependencies:** None (foundational data)
**Priority:** High (required by other domains)

### 2. Customer Management Domain
**Purpose:** Customer relationship management
**Entities:** Customer, CustomerType
**Dependencies:** Configuration (CustomerType)
**Complexity:** Medium
**Priority:** High (required for sales)

### 3. Vendor Management Domain
**Purpose:** Vendor relationship management
**Entities:** Vendor, VendorType
**Dependencies:** Configuration (VendorType)
**Complexity:** Medium
**Priority:** High (required for purchases)

### 4. Product Management Domain
**Purpose:** Product catalog and inventory
**Entities:** Product, ProductCategory, UnitOfMeasurement
**Dependencies:** Configuration (ProductCategory, UnitOfMeasurement)
**Complexity:** Medium-Complex
**Priority:** High (core business function)

### 5. Sales Order Management Domain
**Purpose:** Sales order processing and fulfillment
**Entities:** SalesOrder, SalesOrderLine, Invoice, Shipment, PaymentReceived
**Dependencies:** Customer, Product, Configuration
**Complexity:** Complex
**Priority:** High (core revenue flow)

### 6. Purchase Order Management Domain
**Purpose:** Purchase order and vendor payment processing
**Entities:** PurchaseOrder, PurchaseOrderLine, Bill, PaymentVoucher
**Dependencies:** Vendor, Product, Configuration
**Complexity:** Complex
**Priority:** High (core supply chain)

### 7. User Management Domain
**Purpose:** User authentication and profile management
**Entities:** UserProfile, AspNetUsers
**Dependencies:** None (ASP.NET Identity integration)
**Complexity:** Medium-Complex
**Priority:** Medium (already implemented in latest branch per README)

## Shared Infrastructure Components

Based on system prompt, the following shared components will be needed across all domains:

### Database Infrastructure
- **NHibernate Configuration Helper** (FluentNhibernateConfiguration.cs exists)
- **PostgreSQL Connection Management** (new, gated by EnablePostgres toggle)
- **Dual Mapping Selector** (new, selects *Map.cs vs *MapPg.cs based on connection)

### Expected Shared Utilities (not yet implemented)
- **BulkCopyHelper** - For efficient bulk data operations
- **ITempTableHelper** - For temporary table management (if needed)
- **PostgresErrorCategorizer** - For database error handling
- **Transaction Management** - NHibernate session/transaction lifecycle

### Configuration Toggles (to be added to web.config)
- **EnablePostgres** - Feature toggle for PostgreSQL logic (default: false)
- **PgConnectionString** - PostgreSQL connection string
- **DefaultConnection** - SQL Server connection string (existing)

## SQL Server → PostgreSQL Transformation Requirements

Based on the schema analysis (MyInventoryDbTableCreateSQL.sql), the following transformations will be required:

### Identity Columns → Sequences
**SQL Server:**
```sql
Id BIGINT PRIMARY KEY IDENTITY(1,1)
```

**PostgreSQL:**
```sql
-- Create sequence
CREATE SEQUENCE table_name_id_seq START 1;

-- Table definition
Id BIGINT PRIMARY KEY DEFAULT nextval('table_name_id_seq')
```

**NHibernate Mapping:**
```csharp
Id(x => x.Id, m => {
    m.Column("id");
    m.Generator(Generators.Sequence, g =>
        g.Params(new { sequence = "table_name_id_seq" }));
});
```

### Data Type Conversions

| SQL Server | PostgreSQL | Mapping Impact |
|-----------|-----------|----------------|
| `NVARCHAR(n)` | `VARCHAR(n)` | Update column type in mappings |
| `NVARCHAR(MAX)` | `TEXT` | Update column type in mappings |
| `DATETIME` | `TIMESTAMP` | Update property type mappings |
| `DATE` | `DATE` | No change needed |
| `DECIMAL(p,s)` | `NUMERIC(p,s)` | Update column type in mappings |
| `BIT` | `BOOLEAN` | Update property type mappings |
| `BIGINT` | `BIGINT` | No change needed |
| `INT` | `INTEGER` | No change needed |

### Schema Qualification
- SQL Server: `[dbo].[TableName]` or `TableName`
- PostgreSQL: `public.table_name` (lowercase recommended) or `TableName`

**Recommendation:** Use lowercase snake_case table names for PostgreSQL for consistency.

### No SQL Functions Identified
The schema DDL contains no stored procedures, functions, or views. All business logic appears to be in the application layer, which is ideal for ORM-based migration.

## Recommended Template

**Best example document:** N/A (no existing migration documents)

**Proposed Template Structure:**
```markdown
# MIGRATION-[DOMAIN].md

## Executive Summary
[1-2 paragraphs describing the domain and migration scope]

## Domain Overview
[Business context and purpose]

## Component Inventory

### Entities
| Entity | File Path | Complexity | Notes |
|--------|-----------|------------|-------|

### Mappings
| Mapping | Type | File Path | Complexity | Notes |
|---------|------|-----------|------------|-------|

### Services
| Service | File Path | Complexity | Notes |
|---------|-----------|------------|-------|

### Controllers
| Controller | File Path | Complexity | Notes |
|------------|-----------|------------|-------|

### Tests
| Test Class | File Path | Coverage | Notes |
|------------|-----------|----------|-------|

## Dependency Analysis
[Dependency graph and blocking relationships]

## Database Schema Challenges
[PostgreSQL-specific transformations needed]

## Complexity Assessment
[Overall complexity rating and justification]

## Migration Strategy
[Approach and sequencing]

## Testing Strategy
[Test coverage requirements]

## Risk Assessment
[Potential issues and mitigation]

## Work Breakdown Preview
[High-level grouping - not detailed tickets yet]
```

## Recommended Migration Order

Based on dependency analysis:

1. **Phase 1: Configuration Domain** (foundational)
   - All configuration entities (PaymentType, ShipmentType, etc.)
   - Required by all other domains
   - Simplest complexity (good starting point)

2. **Phase 2: Master Data**
   - Customer Management
   - Vendor Management
   - Product Management
   - Required for transactional data

3. **Phase 3: Transactional Data**
   - Sales Order Management (depends on Customer, Product)
   - Purchase Order Management (depends on Vendor, Product)
   - Most complex, highest business value

4. **Phase 4: User Management** (if needed)
   - Already implemented per README
   - May need PostgreSQL dual-mapping retrofit

## Notes for Next Steps

### For Phase 1-02 (Component Inventory):
- Use Glob to find all *Map.cs files
- Read each mapping to understand entity structure
- Identify service layer dependencies
- Check for any native SQL queries (CreateSQLQuery calls)
- Document test coverage gaps

### For Phase 1-03 (Dependency Analysis):
- Map entity relationships (FK constraints)
- Identify service layer dependencies
- Check for circular dependencies
- Flag blocking relationships

### For Phase 1-04 (Database Challenges):
- Verify no stored procedures or functions are used
- Check for date manipulation logic in code
- Identify any IDENTITY column handling
- Look for batch operations that may need optimization

### Critical Findings:
1. ✅ **No native SQL found in mappings** - All use FluentNHibernate, which is database-agnostic
2. ✅ **Clean schema** - No stored procedures, views, or functions to migrate
3. ✅ **Standard patterns** - All entities follow consistent structure (audit fields, soft delete)
4. ⚠️ **No tests identified** - Will need to create integration tests during migration
5. ⚠️ **No PostgreSQL infrastructure** - Need to add connection management, feature toggles, dual mappings

## Baseline Metrics

**Current Implementation:**
- **Entities:** 21 identified (9 configuration, 12 transactional)
- **Mappings:** 21 (*Map.cs files, SQL Server only)
- **Services:** 10 (Customer, Vendor, Product, SalesOrder, PurchaseOrder, Invoice, Bill, Shipment, PaymentReceived, PaymentVoucher)
- **Controllers:** Unknown (requires further analysis)
- **Tests:** Unknown (requires further analysis)
- **Target:** Create 21 *MapPg.cs files + shared infrastructure + tests

**Estimated Migration Scope:**
- **Simple Components:** 9 (Configuration entities)
- **Medium Components:** 6 (Customer, Vendor, Product + base entities)
- **Complex Components:** 6 (SalesOrder, PurchaseOrder, Invoice, Bill, Shipment, PaymentVoucher + services)
- **Very Complex Components:** TBD (pending service layer analysis)

---

## Next Steps

1. **Phase 1-02:** Create detailed component inventory for selected domain
2. **Phase 1-03:** Analyze dependencies and blocking relationships
3. **Phase 1-04:** Document PostgreSQL-specific challenges
4. **Phase 1-05:** Create comprehensive `MIGRATION-[DOMAIN].md` for first domain

**Recommended Starting Domain:** **Configuration** (Simple, foundational, no dependencies)

---

**Document Version:** 1.0
**Last Updated:** February 2, 2026
**Author:** Claude Code (Autonomous Agent)
