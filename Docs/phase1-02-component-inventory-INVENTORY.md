# Component Inventory: Inventory Management System (IMS) Domain

**Date:** 2026-02-02
**Domain:** Inventory Management System (IMS)
**Technology:** .NET Framework 4.8, NHibernate 5.3.3, ASP.NET MVC
**Source Database:** SQL Server 2012
**Target Database:** PostgreSQL 15

---

## Executive Summary

This Inventory Management System is a full-stack N-tier .NET Framework 4.8 application using NHibernate for ORM, following a clean layered architecture with clear separation of concerns. The system manages products, customers, vendors, orders (sales and purchase), invoices, bills, payments, and shipments.

**Key Statistics:**
- **Total Projects:** 5 assemblies
- **Total Entities:** 22 (12 core business entities + 9 configuration entities + 1 base entity)
- **Total Services:** 12 (10 specific services + 2 base service classes)
- **Total Controllers:** 21 (10 main controllers + 10 configuration controllers + 1 base controller)
- **Total NHibernate Mappings:** 23 (22 entity mappings + FluentNHibernate configuration)
- **Lines of Code (estimated):** ~8,000-10,000 LOC

---

## 1. PROJECT STRUCTURE

### Solution Organization

**Solution File:** `/IMS/IMS.sln`

| Project Name | Type | Target Framework | Purpose | Complexity |
|-------------|------|-----------------|---------|-----------|
| **IMS.BusinessModel** | Class Library | .NET Standard 2.0 | Entity models, DTOs | Simple |
| **IMS.Dao** | Class Library | .NET Framework 4.8 | Data access, NHibernate mappings | Medium |
| **IMS.Services** | Class Library | .NET Framework 4.8 | Business logic, service layer | Medium |
| **IMS.BusinessRules** | Class Library | .NET Framework 4.8 | Business rules (currently unused placeholder) | Simple |
| **IMS.WEB** | ASP.NET MVC | .NET Framework 4.8 | Presentation layer, controllers, views | Medium |

---

## 2. DATA LAYER COMPONENTS

### 2.1 Base DAO

| Component | File Path | Lines | Complexity | Notes |
|-----------|-----------|-------|-----------|-------|
| **IBaseDao<TEntity>** | `/IMS.Dao/BaseDao/BaseDao.cs` | 282 | **Complex** | Generic interface defining all data operations |
| **BaseDao<TEntity>** | `/IMS.Dao/BaseDao/BaseDao.cs` | 282 | **Complex** | Generic implementation with NHibernate operations |

**Key Methods:**
- `GetById(long id, ISession session)` - async
- `GetAll(ISession session)` - async
- `GetAll(ISession session, DataRequest dataRequest)` - async with filtering/sorting/searching
- `Create(TEntity entity, ISession session)` - async
- `Update(TEntity entity, ISession session)` - async
- `Delete(TEntity entity, ISession session)` - async
- `GetTotalCount(ISession session)` - async
- `ExecuteRawSqlQuery(ISession session, string sqlQuery)` - **SQL Server specific**
- `UpdateRank(ISession session, bool isPromoted, int oldRank, int newRank, long id)` - **SQL Server specific**
- `GetHighestRank(ISession session)` - async
- `GetMonthlyTotalSales(ISession session)` - async
- `GetCategoryBasedProductCount(ISession session, string sql)` - async, **SQL Server specific**

**Migration Impact:**
- **High**: Contains raw SQL queries that reference SQL Server table names directly
- **SQL Server Dependencies:**
  - `UpdateRank()` uses string interpolation: `UPDATE {typeof(TEntity).Name}` (lines 238-252)
  - `UpdateRankOnDelete()` uses string interpolation: `UPDATE {typeof(TEntity).Name}` (lines 258-263)
  - `GetCategoryBasedProductCount()` accepts raw SQL string (lines 98-105)
  - `ExecuteRawSqlQuery()` methods execute raw SQL (lines 219-234)

---

### 2.2 NHibernate Mapping Files

**Configuration Helper:**
| Component | File Path | Lines | Complexity | Notes |
|-----------|-----------|-------|-----------|-------|
| **FluentNhibernateConfiguration** | `/IMS.Services/Helpers/FluentNhibernateConfiguration.cs` | ~50-100 | **Medium** | Session factory configuration for SQL Server |

**Migration Impact:** **High** - Must be duplicated to create PostgreSQL-specific session factory configuration

---

#### Configuration Entity Mappings (9 files)

All configuration entities follow the same simple pattern and extend `ConfigurationEntity`.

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

**Migration Pattern:** Create `*MapPg.cs` versions for PostgreSQL with proper schema and sequence configuration.

---

#### Core Business Entity Mappings (13 files)

| Mapping Class | File Path | Entity Mapped | Relationships | Complexity | Migration Impact |
|--------------|-----------|---------------|---------------|-----------|------------------|
| **ProductMap** | `/IMS.Dao/Mappings/ProductMap.cs` | Product | FK: UnitOfMeasurementId, ProductCategoryId | Medium | Medium |
| **CustomerMap** | `/IMS.Dao/Mappings/CustomerMap.cs` | Customer | FK: CustomerTypeId; HasMany: SalesOrders | Medium | Medium |
| **VendorMap** | `/IMS.Dao/Mappings/VendorMap.cs` | Vendor | FK: VendorTypeId; HasMany: PurchaseOrders | Medium | Medium |
| **SalesOrderMap** | `/IMS.Dao/Mappings/SalesOrderMap.cs` | SalesOrder | FK: CustomerId, InvoiceId; HasMany: SalesOrderLines, Shipments | Medium | Medium |
| **PurchaseOrderMap** | `/IMS.Dao/Mappings/PurchaseOrderMap.cs` | PurchaseOrder | FK: VendorId, BillId; HasMany: PurchaseOrderLines | Medium | Medium |
| **SalesOrderLineMap** | `/IMS.Dao/Mappings/OrderDetails/SalesOrderLineMap.cs` | SalesOrderLine | CompositeKey: (SalesOrderId, ProductId) | **Complex** | **High** |
| **PurchaseOrderLineMap** | `/IMS.Dao/Mappings/OrderDetails/PurchaseOrderLineMap.cs` | PurchaseOrderLine | CompositeKey: (PurchaseOrderId, ProductId) | **Complex** | **High** |
| **InvoiceMap** | `/IMS.Dao/Mappings/InvoiceMap.cs` | Invoice | FK: InvoiceTypeId, SalesOrderId; HasMany: PaymentReceivedList | Medium | Medium |
| **BillMap** | `/IMS.Dao/Mappings/BillMap.cs` | Bill | FK: BillTypeId, PurchaseOrderId; HasMany: PaymentVoucherList | Medium | Medium |
| **ShipmentMap** | `/IMS.Dao/Mappings/ShipmentMap.cs` | Shipment | FK: SalesOrderId, ShipmentTypeId | Medium | Medium |
| **PaymentVoucherMap** | `/IMS.Dao/Mappings/PaymentVoucherMap.cs` | PaymentVoucher | FK: BillId, PaymentTypeId, CashBankId | Medium | Medium |
| **PaymentReceivedMap** | `/IMS.Dao/Mappings/PaymentReceivedMap.cs` | PaymentReceived | FK: InvoiceId, PaymentTypeId | Medium | Medium |

**Migration Pattern:** Create `*MapPg.cs` versions with:
- PostgreSQL sequences for ID generation
- Schema qualification (`public` schema)
- Proper composite key handling for `*LineMap` classes

---

## 3. ENTITY/MODEL LAYER COMPONENTS

### 3.1 Base Entity Classes

| Component | File Path | Lines | Complexity | Notes |
|-----------|-----------|-------|-----------|-------|
| **IBaseEntity** | `/IMS.BusinessModel/Entity/Common/IBaseEntity.cs` | ~20 | Simple | Base interface for all entities |
| **BaseEntity** | `/IMS.BusinessModel/Entity/Common/BaseEntity.cs` | ~50 | Simple | Base class implementing IBaseEntity |
| **IConfigurationEntity** | `/IMS.BusinessModel/Entity/Common/IConfigurationEntity.cs` | ~10 | Simple | Base interface for configuration entities |
| **ConfigurationEntity** | `/IMS.BusinessModel/Entity/Common/ConfigurationEntity.cs` | ~30 | Simple | Base class for all configuration/lookup entities |

**Common Properties (IBaseEntity):**
- `Id: long` - Primary key
- `CreatedBy: long` - User who created
- `CreationDate: DateTime` - Creation timestamp
- `ModifiedBy: long?` - User who last modified
- `ModificationDate: DateTime?` - Last modification timestamp
- `Rank: int` - Ordering/ranking field
- `BusinessId: string` - Business identifier
- `Version: int` - Versioning field
- `Status: int` - Status flag (404 = soft deleted)

**Migration Impact:** Low - No database-specific logic

---

### 3.2 Core Business Entities (12 entities)

#### Master Data Entities (3)

| Entity Class | File Path | Lines | Complexity | Key Properties | Migration Impact |
|-------------|-----------|-------|-----------|----------------|------------------|
| **Product** | `/IMS.BusinessModel/Entity/Product.cs` | ~80 | Medium | ProductName, ProductImageUrl, BuyingUnitPrice, SellingUnitPrice, StockQuantity, SKU, ManufacturingDate, UnitOfMeasurementId, ProductCategoryId | Low |
| **Customer** | `/IMS.BusinessModel/Entity/Customer.cs` | ~60 | Simple | FirstName, LastName, Address, Email, Phone, CustomerTypeId | Low |
| **Vendor** | `/IMS.BusinessModel/Entity/Vendor.cs` | ~60 | Simple | FirstName, LastName, Address, Email, Phone, VendorTypeId | Low |

#### Order Entities (2)

| Entity Class | File Path | Lines | Complexity | Key Properties | Migration Impact |
|-------------|-----------|-------|-----------|----------------|------------------|
| **SalesOrder** | `/IMS.BusinessModel/Entity/SalesOrder.cs` | ~100 | Medium | TotalAmount, DueAmount, IsArchived, ShipmentStatus, PaymentStatus, CustomerId, InvoiceId | Low |
| **PurchaseOrder** | `/IMS.BusinessModel/Entity/PurchaseOrder.cs` | ~100 | Medium | PaymentStatus, TotalAmount, DueAmount, IsArchived, VendorId, BillId | Low |

#### Order Line Items (2 - Composite Keys)

| Entity Class | File Path | Lines | Complexity | Key Properties | Migration Impact |
|-------------|-----------|-------|-----------|----------------|------------------|
| **SalesOrderLine** | `/IMS.BusinessModel/Entity/OrderDetails/SalesOrderLine.cs` | ~60 | **Complex** | **CompositeKey: (SalesOrderId, ProductId)**, Quantity, UnitPrice, Discount, Amount, Total | **High** |
| **PurchaseOrderLine** | `/IMS.BusinessModel/Entity/OrderDetails/PurchaseOrderLine.cs` | ~60 | **Complex** | **CompositeKey: (PurchaseOrderId, ProductId)**, Quantity, UnitPrice, Discount, Amount, Total | **High** |

**Migration Note:** Composite key entities require special handling in NHibernate PostgreSQL mappings.

#### Document Entities (3)

| Entity Class | File Path | Lines | Complexity | Key Properties | Migration Impact |
|-------------|-----------|-------|-----------|----------------|------------------|
| **Invoice** | `/IMS.BusinessModel/Entity/Invoice.cs` | ~70 | Medium | InvoiceDate, InvoiceDueDate, InvoiceTypeId, SalesOrderId | Low |
| **Bill** | `/IMS.BusinessModel/Entity/Bill.cs` | ~70 | Medium | BillDate, BillDueDate, BillTypeId, PurchaseOrderId | Low |
| **Shipment** | `/IMS.BusinessModel/Entity/Shipment.cs` | ~50 | Simple | ShipmentDate, ShippingAddress, SalesOrderId, ShipmentTypeId | Low |

#### Payment Entities (2)

| Entity Class | File Path | Lines | Complexity | Key Properties | Migration Impact |
|-------------|-----------|-------|-----------|----------------|------------------|
| **PaymentVoucher** | `/IMS.BusinessModel/Entity/PaymentVoucher.cs` | ~60 | Medium | PaymentDate, PaymentAmount, BillId, PaymentTypeId, CashBankId | Low |
| **PaymentReceived** | `/IMS.BusinessModel/Entity/PaymentReceived.cs` | ~60 | Medium | PaymentDate, PaymentAmount, InvoiceId, PaymentTypeId | Low |

---

### 3.3 Configuration/Lookup Entities (9 entities)

All extend `ConfigurationEntity` (Name, Description properties).

| Entity Class | File Path | Complexity | Migration Impact |
|-------------|-----------|-----------|------------------|
| **ProductCategory** | `/IMS.BusinessModel/Entity/Configuration/ProductCategory.cs` | Simple | Low |
| **UnitOfMeasurement** | `/IMS.BusinessModel/Entity/Configuration/UnitOfMeasurement.cs` | Simple | Low |
| **CustomerType** | `/IMS.BusinessModel/Entity/Configuration/CustomerType.cs` | Simple | Low |
| **VendorType** | `/IMS.BusinessModel/Entity/Configuration/VendorType.cs` | Simple | Low |
| **BillType** | `/IMS.BusinessModel/Entity/Configuration/BillType.cs` | Simple | Low |
| **InvoiceType** | `/IMS.BusinessModel/Entity/Configuration/InvoiceType.cs` | Simple | Low |
| **PaymentType** | `/IMS.BusinessModel/Entity/Configuration/PaymentType.cs` | Simple | Low |
| **ShipmentType** | `/IMS.BusinessModel/Entity/Configuration/ShipmentType.cs` | Simple | Low |
| **CashBank** | `/IMS.BusinessModel/Entity/Configuration/CashBank.cs` | Simple | Low |

---

## 4. SERVICE LAYER COMPONENTS

### 4.1 Base Service Classes

| Component | File Path | Lines | Complexity | Notes |
|-----------|-----------|-------|-----------|-------|
| **BaseSecondaryService<TEntity>** | `/IMS.Services/BaseServices/BaseSecondaryService.cs` | ~150 | Medium | Generic base service for core business entities |
| **BaseConfigurationService<TDto, TDtoForm, TEntity>** | `/IMS.Services/BaseServices/BaseConfigurationService.cs` | ~200 | **Complex** | Generic base service for configuration entities |

**BaseSecondaryService Methods:**
- `GetTotalCount(ISession session)` - async
- `UpdateRank(ChangeRankDto changeRankDto, ISession sess)` - async
- `Delete(long entityId, ISession sess)` - async
- `SoftDelete(long entityId, ISession session)` - async (sets Status=404)
- `GetNextRank(ISession session)` - protected helper

**BaseConfigurationService Methods:**
- `GetAll(ISession session)` - async
- `GetDropDownList(ISession session)` - async
- `Create(ConfigurationFormData dtoFormData, ISession session)` - async
- `Update(ConfigurationFormData dtoFormData, ISession session)` - async
- `Delete(long entityId, ISession session)` - async
- `MapToDto(TEntity entity, ConfigurationDto dto)` - abstract
- `MapToEntity(ConfigurationFormData dtoForm, TEntity entity)` - abstract

**Migration Impact:** Low - Services are database-agnostic, delegate to BaseDao

---

### 4.2 Secondary Services (10 services)

All services extend `BaseSecondaryService<TEntity>` and instantiate `BaseDao<TEntity>` directly.

| Service Class | File Path | Lines | Entity | Complexity | SQL Dependencies | Migration Impact |
|--------------|-----------|-------|--------|-----------|-----------------|------------------|
| **ProductService** | `/IMS.Services/SecondaryServices/ProductService.cs` | 197 | Product | Medium | **Yes** (line 83-90: raw SQL for category count) | **Medium** |
| **CustomerService** | `/IMS.Services/SecondaryServices/CustomerService.cs` | ~150 | Customer | Simple | No | Low |
| **VendorService** | `/IMS.Services/SecondaryServices/VendorService.cs` | ~150 | Vendor | Simple | No | Low |
| **SalesOrderService** | `/IMS.Services/SecondaryServices/SalesOrderService.cs` | 211 | SalesOrder | Medium | No | Low |
| **PurchaseOrderService** | `/IMS.Services/SecondaryServices/PurchaseOrderService.cs` | ~200 | PurchaseOrder | Medium | No | Low |
| **InvoiceService** | `/IMS.Services/SecondaryServices/InvoiceService.cs` | ~180 | Invoice | Medium | No | Low |
| **BillService** | `/IMS.Services/SecondaryServices/BillService.cs` | ~180 | Bill | Medium | No | Low |
| **ShipmentService** | `/IMS.Services/SecondaryServices/ShipmentService.cs` | ~150 | Shipment | Simple | No | Low |
| **PaymentVoucherService** | `/IMS.Services/SecondaryServices/PaymentVoucherService.cs` | ~160 | PaymentVoucher | Medium | No | Low |
| **PaymentReceiveService** | `/IMS.Services/SecondaryServices/PaymentReceiveService.cs` | ~160 | PaymentReceived | Medium | No | Low |

**Key Observations:**
- **ProductService** has raw SQL query (lines 83-90): `SELECT C.Name AS CategoryName, SUM(P.StockQuantity) AS NumberOfProducts FROM ProductCategory C LEFT JOIN Product P ON C.Id = P.ProductCategoryId GROUP BY C.Name`
- **SalesOrderService** has cross-entity operations (updates Product stock quantity on order creation, lines 43-55)
- All services use transaction management: `BeginTransaction()`, `CommitAsync()`, `RollbackAsync()`
- All services have manual mapping methods: `MapToDto()`, `MapToEntity()`

---

## 5. PRESENTATION LAYER COMPONENTS

### 5.1 Main Controllers (10 controllers)

All main controllers are in `/IMS.WEB/Controllers/IMS/` directory, use `[Authorize]` attribute, and return JSON responses.

| Controller Class | File Path | Lines | Service Dependency | Complexity | Migration Impact |
|-----------------|-----------|-------|-------------------|-----------|------------------|
| **ProductController** | `/IMS.WEB/Controllers/IMS/ProductController.cs` | ~250 | ProductService | Medium | Low |
| **CustomerController** | `/IMS.WEB/Controllers/IMS/CustomerController.cs` | ~200 | CustomerService | Simple | Low |
| **VendorController** | `/IMS.WEB/Controllers/IMS/VendorController.cs` | ~200 | VendorService | Simple | Low |
| **SalesOrderController** | `/IMS.WEB/Controllers/IMS/SalesOrderController.cs` | ~250 | SalesOrderService | Medium | Low |
| **PurchaseOrderController** | `/IMS.WEB/Controllers/IMS/PurchaseOrderController.cs` | ~250 | PurchaseOrderService | Medium | Low |
| **InvoiceController** | `/IMS.WEB/Controllers/IMS/InvoiceController.cs` | ~220 | InvoiceService | Medium | Low |
| **BillController** | `/IMS.WEB/Controllers/IMS/BillController.cs` | ~220 | BillService | Medium | Low |
| **ShipmentController** | `/IMS.WEB/Controllers/IMS/ShipmentController.cs` | ~180 | ShipmentService | Simple | Low |
| **PaymentVoucherController** | `/IMS.WEB/Controllers/IMS/PaymentVoucherController.cs` | ~200 | PaymentVoucherService | Medium | Low |
| **PaymentReceiveController** | `/IMS.WEB/Controllers/IMS/PaymentReceiveController.cs` | ~200 | PaymentReceiveService | Medium | Low |

**Common Controller Pattern:**
- NHibernate session management via `FluentNhibernateConfiguration.OpenSession()`
- Methods: `Index()`, `DataSource(DataRequest)`, `GetById(DropDownDto)`, `DropDownList()`, `Insert(CRUDRequest<TFormDto>)`, `Update(CRUDRequest<TDto>)`, `UpdateRank(ChangeRankDto)`, `Delete(DeleteRequest)`
- Logging with log4net
- JSON responses with success/error status

**Migration Impact:** Low - Controllers are database-agnostic, delegate to services

---

### 5.2 Configuration Controllers (Admin Area - 10 controllers + 1 base)

All configuration controllers extend `BaseConfigurationController<TEntity>` and are in `/IMS.WEB/Areas/Admin/Controllers/` directory.

| Controller Class | File Path | Entity | Complexity | Migration Impact |
|-----------------|-----------|--------|-----------|------------------|
| **BaseConfigurationController<TEntity>** | `/IMS.WEB/Areas/Admin/Controllers/BaseControllers/BaseConfigurationController.cs` | Generic | Medium | Low |
| **ProductCategoryController** | `/IMS.WEB/Areas/Admin/Controllers/ProductCategoryController.cs` | ProductCategory | Simple | Low |
| **UOMController** | `/IMS.WEB/Areas/Admin/Controllers/UOMController.cs` | UnitOfMeasurement | Simple | Low |
| **CustomerTypeController** | `/IMS.WEB/Areas/Admin/Controllers/CustomerTypeController.cs` | CustomerType | Simple | Low |
| **VendorTypeController** | `/IMS.WEB/Areas/Admin/Controllers/VendorTypeController.cs` | VendorType | Simple | Low |
| **BillTypeController** | `/IMS.WEB/Areas/Admin/Controllers/BillTypeController.cs` | BillType | Simple | Low |
| **InvoiceTypeController** | `/IMS.WEB/Areas/Admin/Controllers/InvoiceTypeController.cs` | InvoiceType | Simple | Low |
| **PaymentTypeController** | `/IMS.WEB/Areas/Admin/Controllers/PaymentTypeController.cs` | PaymentType | Simple | Low |
| **ShipmentTypeController** | `/IMS.WEB/Areas/Admin/Controllers/ShipmentTypeController.cs` | ShipmentType | Simple | Low |
| **CashBankController** | `/IMS.WEB/Areas/Admin/Controllers/CashBankController.cs` | CashBank | Simple | Low |

**Migration Impact:** Low - Inherit from generic base controller

---

## 6. DATA TRANSFER OBJECTS (DTOs)

### 6.1 Base/Common DTOs (6 classes)

| DTO Class | File Path | Lines | Purpose | Complexity |
|-----------|-----------|-------|---------|-----------|
| **BaseDto** | `/IMS.BusinessModel/Dto/CommonDtos/BaseDto.cs` | ~30 | Base DTO corresponding to IBaseEntity | Simple |
| **ConfigurationDto** | `/IMS.BusinessModel/Dto/CommonDtos/ConfigurationDto.cs` | ~20 | Base DTO for configuration entities | Simple |
| **DropDownDto** | `/IMS.BusinessModel/Dto/CommonDtos/DropDownDto.cs` | ~15 | DTO for dropdown lists (Id, Name, Description) | Simple |
| **ChangeRankDto** | `/IMS.BusinessModel/Dto/CommonDtos/ChangeRankDto.cs` | ~15 | DTO for rank change operations (Id, OldRank, NewRank) | Simple |
| **IConfigurationDto** | `/IMS.BusinessModel/Dto/CommonDtos/IConfigurationDto.cs` | ~10 | Interface for configuration DTOs | Simple |
| **ConfigurationFormData** | `/IMS.BusinessModel/Dto/CommonDtos/ConfigurationFormData.cs` | ~15 | Base class for configuration form input | Simple |

---

### 6.2 Entity-Specific DTOs (10 sets)

Each entity has corresponding DTO classes for display and form input.

| DTO Class | File Path | Lines | Complexity | Migration Impact |
|-----------|-----------|-------|-----------|------------------|
| **ProductDto** | `/IMS.BusinessModel/Dto/Product/ProductDto.cs` | ~50 | Simple | Low |
| **ProductFormDto** | `/IMS.BusinessModel/Dto/Product/ProductFormDto.cs` | ~30 | Simple | Low |
| **CustomerDto** | `/IMS.BusinessModel/Dto/Customer/CustomerDto.cs` | ~40 | Simple | Low |
| **VendorDto** | `/IMS.BusinessModel/Dto/Vendor/VendorDto.cs` | ~40 | Simple | Low |
| **SalesOrderDto** | `/IMS.BusinessModel/Dto/SalesOrder/SalesOrderDto.cs` | ~60 | Simple | Low |
| **SalesOrderFormDto** | `/IMS.BusinessModel/Dto/SalesOrder/SalesOrderFormDto.cs` | ~30 | Simple | Low |
| **PurchaseOrderDto** | `/IMS.BusinessModel/Dto/PurchaseOrder/PurchaseOrderDto.cs` | ~60 | Simple | Low |
| **InvoiceDto** | `/IMS.BusinessModel/Dto/Invoice/InvoiceDto.cs` | ~50 | Simple | Low |
| **BillDto** | `/IMS.BusinessModel/Dto/Bill/BillDto.cs` | ~50 | Simple | Low |
| **ShipmentDto** | `/IMS.BusinessModel/Dto/Shipment/ShipmentDto.cs` | ~40 | Simple | Low |
| **PaymentVoucherDto** | `/IMS.BusinessModel/Dto/PaymentVoucher/PaymentVoucherDto.cs` | ~50 | Simple | Low |
| **PaymentReceiveDto** | `/IMS.BusinessModel/Dto/PaymentReceive/PaymentReceiveDto.cs` | ~50 | Simple | Low |

**Migration Impact:** None - DTOs are database-agnostic

---

### 6.3 Grid & Request DTOs (4 classes)

| DTO Class | File Path | Lines | Purpose | Complexity |
|-----------|-----------|-------|---------|-----------|
| **DataRequest** | `/IMS.BusinessModel/Dto/GridData/DataRequest.cs` | ~80 | Request DTO for grid filtering, sorting, searching, paging | Medium |
| **DataResult<T>** | `/IMS.BusinessModel/Dto/GridData/DataResult.cs` | ~15 | Response DTO for grid data (count, result list) | Simple |
| **CRUDRequest<T>** | `/IMS.BusinessModel/Dto/GridData/CRUDRequest.cs` | ~10 | Generic wrapper for CRUD operations | Simple |
| **CategoryBasedProductCount** | `/IMS.BusinessModel/Dto/DashBoard/CategoryBasedProductCount.cs` | ~15 | DTO for dashboard analytics | Simple |

**Migration Impact:** None - DTOs are database-agnostic

---

## 7. DATABASE-SPECIFIC COMPONENTS

### 7.1 SQL Server-Specific Code

| Component | Location | Issue | Lines | Migration Effort |
|-----------|----------|-------|-------|-----------------|
| **Raw SQL in BaseDao.UpdateRank()** | `/IMS.Dao/BaseDao/BaseDao.cs:238-252` | Uses `typeof(TEntity).Name` for table name, string interpolation | 15 | **High** - Must rewrite as HQL or PostgreSQL-compatible |
| **Raw SQL in BaseDao.UpdateRankOnDelete()** | `/IMS.Dao/BaseDao/BaseDao.cs:258-263` | Uses `typeof(TEntity).Name` for table name, string interpolation | 6 | **High** - Must rewrite as HQL or PostgreSQL-compatible |
| **Raw SQL in ProductService.GetCategoryBasedProductsCount()** | `/IMS.Services/SecondaryServices/ProductService.cs:83-90` | Raw SQL query with SQL Server syntax | 8 | **Medium** - Must rewrite as HQL or PostgreSQL-compatible |
| **NHibernate Session Factory** | `/IMS.Services/Helpers/FluentNhibernateConfiguration.cs` | Configured for SQL Server 2012 dialect | ~50-100 | **High** - Must create PostgreSQL session factory |
| **All NHibernate Mappings** | `/IMS.Dao/Mappings/*.cs` (23 files) | Fluent mappings without schema/sequence configuration | ~1,500 | **High** - Must create `*MapPg.cs` versions for all entities |

---

### 7.2 PostgreSQL Migration Requirements

**Foundation Infrastructure:**
- [ ] **FluentNhibernateConfigurationPg.cs** - New PostgreSQL session factory configuration
- [ ] **EnablePostgres toggle** - Configuration flag in `web.config` to switch between SQL Server and PostgreSQL
- [ ] **PgConnectionString** - PostgreSQL connection string in `web.config`
- [ ] **BaseDao PostgreSQL refactoring** - Replace raw SQL with HQL or database-agnostic queries

**NHibernate Mappings:**
- [ ] Create 23 `*MapPg.cs` files (one for each entity mapping)
- [ ] Configure PostgreSQL sequences for ID generation (all entities except composite key entities)
- [ ] Configure schema qualification (`public` schema)
- [ ] Handle composite keys for `SalesOrderLineMapPg` and `PurchaseOrderLineMapPg`

**Service Layer:**
- [ ] Refactor `ProductService.GetCategoryBasedProductsCount()` to use HQL or PostgreSQL-compatible SQL

**Testing:**
- [ ] Create integration tests for all 10 secondary services against PostgreSQL
- [ ] Create mapping tests for all 23 entity mappings
- [ ] Create end-to-end tests for CRUD operations

---

## 8. TESTING REQUIREMENTS

### Current Test Coverage

**Status:** No existing test projects found in the solution.

**Required Test Projects:**
- [ ] **IMS.Dao.Tests** - Unit tests for BaseDao, integration tests for mappings
- [ ] **IMS.Services.Tests** - Unit tests for all services, integration tests with PostgreSQL
- [ ] **IMS.WEB.Tests** - Controller tests (optional, can use Postman/Swagger for API testing)

**Test Categories:**
- `[Category("Unit")]` - Pure unit tests, no database
- `[Category("Integration")]` - Tests requiring database
- `[Category("RequiresPostgreSQL")]` - PostgreSQL-specific tests
- `[Category("RequiresSQLServer")]` - SQL Server-specific tests (for baseline comparison)

**Test Coverage Goals:**
- [ ] 100% coverage for all NHibernate mappings (CRUD operations)
- [ ] 80%+ coverage for all services (business logic)
- [ ] Key integration tests for cross-entity operations (SalesOrderService → Product stock updates)

---

## 9. MIGRATION COMPLEXITY ASSESSMENT

### Component Complexity Summary

| Component Category | Total Count | Simple | Medium | Complex | Very Complex |
|-------------------|------------|--------|--------|---------|--------------|
| **Entities** | 22 | 12 | 8 | 2 | 0 |
| **NHibernate Mappings** | 23 | 9 | 12 | 2 | 0 |
| **Services** | 12 | 2 | 9 | 1 | 0 |
| **Controllers** | 21 | 11 | 10 | 0 | 0 |
| **DAOs** | 1 | 0 | 0 | 1 | 0 |
| **Infrastructure** | 1 | 0 | 1 | 0 | 0 |
| **TOTAL** | 80 | 34 | 40 | 6 | 0 |

---

### High-Risk Components (Require Special Attention)

1. **BaseDao<TEntity>** (Complex) - Contains raw SQL with string interpolation, affects all entities
2. **SalesOrderLineMap / PurchaseOrderLineMap** (Complex) - Composite key handling
3. **FluentNhibernateConfiguration** (Medium) - Session factory reconfiguration required
4. **ProductService.GetCategoryBasedProductsCount()** (Medium) - Raw SQL query

---

### Low-Risk Components (Straightforward Migration)

1. All configuration entity mappings (9 files) - Simple pattern, easy to replicate
2. All DTOs (19 classes) - Database-agnostic, no changes needed
3. Most services (8 out of 10) - No SQL dependencies, delegate to BaseDao
4. All controllers (21 files) - Database-agnostic, delegate to services

---

## 10. MIGRATION STRATEGY RECOMMENDATIONS

### Phase 1: Foundation (Critical Path)
1. Create `FluentNhibernateConfigurationPg.cs` for PostgreSQL session factory
2. Add `EnablePostgres` toggle and `PgConnectionString` to `web.config`
3. Refactor `BaseDao<TEntity>` to remove raw SQL (replace with HQL)
4. Create test project: `IMS.Dao.Tests`

### Phase 2: Configuration Entities (Low Risk, High Value)
1. Create 9 `*MapPg.cs` files for configuration entities
2. Test all configuration entity CRUD operations
3. Migrate 9 configuration controllers (already generic, minimal changes)

### Phase 3: Core Business Entities (Medium Risk)
1. Create 12 `*MapPg.cs` files for core business entities (excluding composite key entities)
2. Test all core entity CRUD operations
3. Handle special case: Composite key entities (SalesOrderLine, PurchaseOrderLine)

### Phase 4: Service Layer (Low Risk)
1. Refactor `ProductService.GetCategoryBasedProductsCount()` to use HQL
2. Create integration tests for all 10 services against PostgreSQL
3. Test cross-entity operations (SalesOrderService → Product stock updates)

### Phase 5: End-to-End Testing
1. Test all 10 main controllers with PostgreSQL backend
2. Test all 10 configuration controllers
3. Performance testing and optimization

---

## 11. EXTERNAL DEPENDENCIES

### NuGet Packages (ORM & Database)

| Package | Version | Purpose | Migration Impact |
|---------|---------|---------|------------------|
| **NHibernate** | 5.3.3 | ORM framework | No change - PostgreSQL dialect available |
| **FluentNHibernate** | 3.2.1 | Fluent mapping API | No change - PostgreSQL compatible |
| **Npgsql** | Not installed | PostgreSQL ADO.NET provider | **Must install** |
| **NHibernate.Driver.Npgsql** | Not installed | PostgreSQL driver for NHibernate | **Must install** |

**Required NuGet Packages to Add:**
```xml
<package id="Npgsql" version="7.0.0" targetFramework="net48" />
<package id="NHibernate.Driver.Npgsql" version="5.3.3" targetFramework="net48" />
```

---

## 12. KEY OBSERVATIONS

### Architecture Strengths
1. **Clean layered architecture** - Clear separation of concerns (DAO → Service → Controller)
2. **Generic base classes** - Significant code reuse, easier to maintain
3. **Transaction management** - Proper transaction handling in service layer
4. **Soft delete pattern** - Status=404 for soft deletes, preserves data integrity
5. **Audit trail** - CreatedBy, CreationDate, ModifiedBy, ModificationDate on all entities

### Migration Challenges
1. **Raw SQL in BaseDao** - String interpolation for table names, not database-agnostic
2. **Composite key entities** - Require special handling in NHibernate PostgreSQL mappings
3. **No existing tests** - Must create test infrastructure from scratch
4. **SQL Server-specific queries** - `ProductService.GetCategoryBasedProductsCount()` uses raw SQL

### Opportunities
1. **Generic base classes** - Fix once in base class, benefits all entities
2. **Small codebase** - Only 10 core business entities, manageable scope
3. **Well-structured** - Follows common .NET patterns, easy to understand
4. **Feature toggles** - Can enable gradual rollout with `EnablePostgres` flag

---

## APPENDIX: File Path Reference

**Data Layer:**
- `/app/projects/InventoryManagementSystem-20260202032631146000/IMS/IMS.Dao/BaseDao/BaseDao.cs`
- `/app/projects/InventoryManagementSystem-20260202032631146000/IMS/IMS.Dao/Mappings/*.cs`

**Business Model:**
- `/app/projects/InventoryManagementSystem-20260202032631146000/IMS/IMS.BusinessModel/Entity/*.cs`
- `/app/projects/InventoryManagementSystem-20260202032631146000/IMS/IMS.BusinessModel/Dto/*.cs`

**Service Layer:**
- `/app/projects/InventoryManagementSystem-20260202032631146000/IMS/IMS.Services/BaseServices/*.cs`
- `/app/projects/InventoryManagementSystem-20260202032631146000/IMS/IMS.Services/SecondaryServices/*.cs`
- `/app/projects/InventoryManagementSystem-20260202032631146000/IMS/IMS.Services/Helpers/FluentNhibernateConfiguration.cs`

**Presentation:**
- `/app/projects/InventoryManagementSystem-20260202032631146000/IMS/IMS.WEB/Controllers/IMS/*.cs`
- `/app/projects/InventoryManagementSystem-20260202032631146000/IMS/IMS.WEB/Areas/Admin/Controllers/*.cs`

---

**End of Component Inventory**
