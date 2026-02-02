# Work Sequence: Inventory Management System (IMS) Domain

**Date:** February 2, 2026
**Domain:** Inventory Management System (INVENTORY)
**Team Size:** 5 developers (2 Senior, 2 Mid-Level, 1 QA Engineer)
**Sprint Length:** 2 weeks
**Total Sprints:** 5 sprints (10 weeks)
**Total Tickets:** 68

---

## Executive Summary

### Work Distribution Strategy

This work sequence optimizes for:
1. **Surface unknowns early** - Complex HQL refactoring (IMS-002) and FluentNHibernate configuration (IMS-004) are prioritized in Sprint 1
2. **Get testable value early** - End-to-end test for configuration entities by end of Sprint 2
3. **Minimize idle time** - High parallelization in mapping and testing phases
4. **Reduce integration risk** - Testing integrated throughout, not saved for the end

### Key Characteristics

- **Critical Path:** 12 levels deep (minimum 12 sequential development cycles)
- **Parallelization Peaks:** Sprint 2 (16 mapping tickets), Sprint 4 (20+ test tickets)
- **Bottleneck Tickets:** IMS-004 (blocks 16 mappings), IMS-034 (blocks service tests), IMS-066 (blocks final validation)
- **Complexity Distribution:** Very Complex/Complex work front-loaded in Sprints 1-2

---

## Work Sequence Table

| Sprint | Week | Developer | Tickets | Complexity | Deliverable |
|--------|------|-----------|---------|------------|-------------|
| **Sprint 1** | 1-2 | Senior Dev 1 | IMS-001, IMS-004 | Simple + Complex | FluentNHibernate PostgreSQL configuration ready |
| Sprint 1 | 1-2 | Senior Dev 2 | IMS-002, IMS-003 | Complex + Medium | BaseDao HQL refactoring complete |
| Sprint 1 | 1-2 | Mid Dev 1 | IMS-006, IMS-005 | Medium + Simple | Test infrastructure + web.config ready |
| Sprint 1 | 1-2 | Mid Dev 2 | IMS-052, IMS-053 | Simple + Medium | Database scripts ready |
| Sprint 1 | 1-2 | QA 1 | Test planning, env setup | - | Test strategy documented |
| **Sprint 2** | 3-4 | Senior Dev 1 | IMS-008, IMS-009, IMS-020, IMS-021 | Simple x2 + Medium + Complex | Product entity complete with HQL service |
| Sprint 2 | 3-4 | Senior Dev 2 | IMS-010, IMS-018, IMS-025, IMS-032 | Simple + Medium x2 + Complex | SalesOrder with composite key line items |
| Sprint 2 | 3-4 | Mid Dev 1 | IMS-011, IMS-019, IMS-026, IMS-033 | Simple + Medium x2 + Complex | PurchaseOrder with composite key line items |
| Sprint 2 | 3-4 | Mid Dev 2 | IMS-012, IMS-013, IMS-014, IMS-015, IMS-016 | Simple x5 | All financial/type configuration mappings |
| Sprint 2 | 3-4 | QA 1 | IMS-017, IMS-022, IMS-023, IMS-024 | Medium x2 + Simple x2 | Configuration & core entity CRUD tests |
| **Sprint 3** | 5-6 | Senior Dev 1 | IMS-027, IMS-030, IMS-035 | Complex + Medium x2 | Invoice + Payment + Circular FK tests |
| Sprint 3 | 5-6 | Senior Dev 2 | IMS-028, IMS-031, IMS-036 | Complex + Medium x2 | Bill + PaymentVoucher + Circular FK tests |
| Sprint 3 | 5-6 | Mid Dev 1 | IMS-029, IMS-044 | Medium + Simple | Shipment mapping + service tests |
| Sprint 3 | 5-6 | Mid Dev 2 | IMS-007 | Medium | Controller EnablePostgres toggle |
| Sprint 3 | 5-6 | QA 1 | IMS-034, IMS-037, IMS-038, IMS-039 | Large/Complex + Medium x2 + Simple | Order creation + service tests |
| **Sprint 4** | 7-8 | Senior Dev 1 | Code reviews, architecture support | - | Review all Complex tickets |
| Sprint 4 | 7-8 | Senior Dev 2 | IMS-047, IMS-048, IMS-049, IMS-050, IMS-051 | Complex x3 + Medium x2 | Transaction, cross-entity, rank, grid, performance tests |
| Sprint 4 | 7-8 | Mid Dev 1 | IMS-040, IMS-041, IMS-042, IMS-043 | Complex x2 + Medium x2 | SalesOrder, PurchaseOrder, Invoice, Bill service tests |
| Sprint 4 | 7-8 | Mid Dev 2 | IMS-045, IMS-046 | Medium x2 | Payment service tests |
| Sprint 4 | 7-8 | QA 1 | IMS-054-064 (all 11 controller tests) | Simple-Medium | All controller endpoint tests |
| **Sprint 5** | 9-10 | All Team | IMS-066, IMS-067, IMS-068, IMS-065 | Large/Complex + Medium x2 + Simple | End-to-end test, performance, documentation, analytics |

---

## Sprint Details

### Sprint 1: Foundation + Early Validation
**Goal:** Complete infrastructure layer and surface architectural unknowns
**Duration:** Week 1-2
**Team Focus:** Foundation work only - no mapping yet

**Why this sequence:**
- **IMS-004 is THE critical bottleneck** - Blocks 16 mapping tickets. Must be done correctly first time, so senior developer with pair programming.
- **IMS-002 is Very Complex** - HQL refactoring affects all entities. Surface unknowns early before proceeding with mappings.
- **IMS-006 enables all testing** - QA can't start work without test infrastructure.
- **IMS-052/053 can be done in parallel** - Database scripts are independent and can proceed alongside NHibernate config.

**Tickets (11 total):**

#### Dev 1 (Senior) - CRITICAL PATH
- **IMS-001:** Install Npgsql and NHibernate PostgreSQL packages (Small/Simple) - 1 day
- **IMS-004:** Create FluentNhibernateConfigurationPg for PostgreSQL (Medium/Complex) - 3-4 days
  - **CRITICAL:** Blocks 16 mapping tickets
  - **Mitigation:** Pair programming with Dev 2 on day 2-3
  - **Validation:** Create proof-of-concept with 1-2 entities before declaring complete

#### Dev 2 (Senior) - COMPLEX REFACTORING
- **IMS-002:** Refactor BaseDao.UpdateRank() to HQL (Medium/Complex) - 4-5 days
  - **CRITICAL:** Affects all entities
  - **Mitigation:** Unit tests first, incremental testing
- **IMS-003:** Refactor BaseDao.UpdateRankOnDelete() to HQL (Small/Medium) - 2 days
  - **Depends on:** IMS-002

#### Dev 3 (Mid-Level) - INFRASTRUCTURE
- **IMS-006:** Create IMS.Dao.Tests project with NUnit infrastructure (Medium/Medium) - 3 days
  - **CRITICAL:** Blocks all testing work
- **IMS-005:** Add PostgreSQL configuration to web.config (Small/Simple) - 1 day

#### Dev 4 (Mid-Level) - DATABASE SCRIPTS
- **IMS-052:** Create PostgreSQL sequence creation script (Small/Simple) - 1 day
  - **Depends on:** IMS-004 (can start once IMS-004 patterns are known)
- **IMS-053:** Create PostgreSQL index creation script (Medium/Medium) - 2-3 days

#### QA 1 - PLANNING
- Test strategy documentation
- PostgreSQL test database setup
- Test data builder pattern design
- Review test infrastructure (IMS-006)

**Sprint 1 Deliverables:**
- [ ] FluentNhibernateConfigurationPg working with 1-2 proof-of-concept entities
- [ ] BaseDao.UpdateRank() and UpdateRankOnDelete() converted to HQL and tested
- [ ] Test infrastructure ready for use
- [ ] Web.config has PostgreSQL connection string
- [ ] Database scripts ready for mapping work
- [ ] **At least 1 entity can be saved to PostgreSQL** (proof-of-concept)

**Sprint 1 Success Criteria:**
- ✅ IMS-004 passes code review (pair programming)
- ✅ IMS-002/003 HQL refactoring tests passing on SQL Server (baseline)
- ✅ IMS-006 test project can run tests against PostgreSQL
- ✅ No blockers identified for Sprint 2 mapping work

---

### Sprint 2: Mapping Blitz + Core Entity Testing
**Goal:** Complete all entity mappings and test configuration entities end-to-end
**Duration:** Week 3-4
**Team Focus:** Maximum parallelization - 16 mapping tickets

**Why this sequence:**
- **Configuration mappings are all Small/Simple** - Can be done quickly in parallel (9 tickets)
- **Core entity mappings unlock transaction mappings** - ProductMapPg unlocks SalesOrderLine/PurchaseOrderLine
- **Test as you go** - QA starts testing configuration entities as soon as mappings complete
- **Composite key tickets done early** - IMS-032/033 are Complex; do them in Sprint 2 to surface issues

**Tickets (21 total):**

#### Dev 1 (Senior) - PRODUCT CHAIN (CRITICAL PATH)
- **IMS-008:** Create ProductCategoryMapPg (Small/Simple) - 0.5 day
- **IMS-009:** Create UnitOfMeasurementMapPg (Small/Simple) - 0.5 day
- **IMS-020:** Create ProductMapPg (Medium/Medium) - 2 days
  - **CRITICAL:** Blocks order line mappings
- **IMS-021:** Refactor ProductService.GetCategoryBasedProductsCount() to HQL (Medium/Complex) - 3 days
  - **CRITICAL:** Raw SQL to HQL conversion

#### Dev 2 (Senior) - SALES ORDER CHAIN (CRITICAL PATH)
- **IMS-010:** Create CustomerTypeMapPg (Small/Simple) - 0.5 day
- **IMS-018:** Create CustomerMapPg (Small/Medium) - 1 day
- **IMS-025:** Create SalesOrderMapPg (Medium/Medium) - 2 days
- **IMS-032:** Create SalesOrderLineMapPg with composite key (Medium/Complex) - 3 days
  - **CRITICAL:** Composite key complexity - research NHibernate patterns first

#### Dev 3 (Mid-Level) - PURCHASE ORDER CHAIN
- **IMS-011:** Create VendorTypeMapPg (Small/Simple) - 0.5 day
- **IMS-019:** Create VendorMapPg (Small/Medium) - 1 day
- **IMS-026:** Create PurchaseOrderMapPg (Medium/Medium) - 2 days
- **IMS-033:** Create PurchaseOrderLineMapPg with composite key (Medium/Complex) - 3 days
  - **CRITICAL:** Composite key complexity

#### Dev 4 (Mid-Level) - FINANCIAL/TYPE CONFIGURATION ENTITIES
- **IMS-012:** Create BillTypeMapPg (Small/Simple) - 0.5 day
- **IMS-013:** Create InvoiceTypeMapPg (Small/Simple) - 0.5 day
- **IMS-014:** Create PaymentTypeMapPg (Small/Simple) - 0.5 day
- **IMS-015:** Create ShipmentTypeMapPg (Small/Simple) - 0.5 day
- **IMS-016:** Create CashBankMapPg (Small/Simple) - 0.5 day

#### QA 1 - TESTING WAVE 1
- **IMS-017:** Create integration tests for configuration entities (Medium/Medium) - 3 days
  - **Depends on:** IMS-008 through IMS-016 (can start when first 5 mappings complete)
- **IMS-022:** Create integration tests for Customer CRUD operations (Small/Simple) - 1 day
- **IMS-023:** Create integration tests for Vendor CRUD operations (Small/Simple) - 1 day
- **IMS-024:** Create integration tests for Product CRUD operations (Medium/Medium) - 2 days

**Sprint 2 Deliverables:**
- [ ] All 9 configuration entity mappings complete (IMS-008 through IMS-016)
- [ ] Core entity mappings complete (Customer, Vendor, Product)
- [ ] Transaction entity mappings complete (SalesOrder, PurchaseOrder)
- [ ] **Composite key mappings working** (SalesOrderLine, PurchaseOrderLine)
- [ ] ProductService HQL refactoring complete
- [ ] **Configuration entities tested end-to-end** (IMS-017)
- [ ] **Core entities tested** (Customer, Vendor, Product)

**Sprint 2 Success Criteria:**
- ✅ All configuration entity tests passing (IMS-017)
- ✅ Composite key mappings working (IMS-032, IMS-033)
- ✅ No issues found in IMS-017 testing
- ✅ ProductService.GetCategoryBasedProductsCount HQL produces identical results to SQL baseline

**Decision Point:**
- **After Sprint 2, assess composite key complexity.** If IMS-032/033 revealed fundamental issues with NHibernate composite key support, may need to adjust approach for remaining entities.

---

### Sprint 3: Financial Entity Mappings + Service Testing
**Goal:** Complete remaining mappings and begin service layer testing
**Duration:** Week 5-6
**Team Focus:** Financial entities + circular FK resolution + controller toggle

**Why this sequence:**
- **Financial entities unlock payment flows** - Invoice, Bill, PaymentReceived, PaymentVoucher
- **Circular FK testing happens immediately** - IMS-035/036 test right after IMS-027/028
- **Controller toggle (IMS-007) enables end-to-end testing** - Must be done before controller tests
- **Order creation tests (IMS-034) unlock service tests** - Large/Complex ticket gets dedicated QA time

**Tickets (15 total):**

#### Dev 1 (Senior) - INVOICE CHAIN (CRITICAL PATH)
- **IMS-027:** Create InvoiceMapPg (Medium/Complex) - 3 days
  - **CRITICAL:** Circular FK with SalesOrder
- **IMS-030:** Create PaymentReceivedMapPg (Medium/Medium) - 2 days
- **IMS-035:** Test circular FK resolution (SalesOrder ↔ Invoice) (Medium/Complex) - 2 days
  - **CRITICAL:** Validate circular FK approach works

#### Dev 2 (Senior) - BILL CHAIN
- **IMS-028:** Create BillMapPg (Medium/Complex) - 3 days
  - **CRITICAL:** Circular FK with PurchaseOrder
- **IMS-031:** Create PaymentVoucherMapPg (Medium/Medium) - 2 days
- **IMS-036:** Test circular FK resolution (PurchaseOrder ↔ Bill) (Medium/Complex) - 2 days

#### Dev 3 (Mid-Level) - SHIPMENT
- **IMS-029:** Create ShipmentMapPg (Small/Medium) - 1 day
- **IMS-044:** Create integration tests for ShipmentService (Small/Simple) - 1-2 days

#### Dev 4 (Mid-Level) - CONTROLLER TOGGLE
- **IMS-007:** Update controllers to use EnablePostgres toggle (Medium/Medium) - 5 days
  - **CRITICAL:** Enables end-to-end controller testing
  - **Affects:** All 20 controllers

#### QA 1 - TESTING WAVE 2
- **IMS-034:** Create integration tests for order creation flows (Large/Complex) - 5 days
  - **CRITICAL:** Blocks all service tests
  - **Scenarios:** SalesOrder + SalesOrderLine creation, PurchaseOrder + PurchaseOrderLine creation
- **IMS-037:** Create integration tests for ProductService (Medium/Medium) - 2 days
- **IMS-038:** Create integration tests for CustomerService (Small/Simple) - 1 day
- **IMS-039:** Create integration tests for VendorService (Small/Simple) - 1 day

**Sprint 3 Deliverables:**
- [ ] All financial entity mappings complete (Invoice, Bill, PaymentReceived, PaymentVoucher, Shipment)
- [ ] **Circular FK resolution validated** (IMS-035, IMS-036)
- [ ] **Controller toggle implementation complete** (all 20 controllers)
- [ ] **Order creation flows tested** (IMS-034)
- [ ] Core service tests complete (ProductService, CustomerService, VendorService)

**Sprint 3 Success Criteria:**
- ✅ Circular FK tests passing (IMS-035, IMS-036)
- ✅ Order creation tests passing (IMS-034)
- ✅ EnablePostgres toggle working correctly (can switch between SQL Server and PostgreSQL)
- ✅ No data corruption in order creation tests

**Decision Point:**
- **After Sprint 3, assess circular FK approach.** If IMS-035/036 revealed issues, may need to adjust Invoice/Bill/PaymentReceived/PaymentVoucher mappings.
- **After Sprint 3, verify controller toggle.** Run smoke tests with both SQL Server and PostgreSQL to ensure toggle works.

---

### Sprint 4: Service & Controller Testing Blitz
**Goal:** Complete all service and controller testing
**Duration:** Week 7-8
**Team Focus:** Maximum testing parallelization - 26 test tickets

**Why this sequence:**
- **Testing is highly parallelizable** - Service tests are independent, controller tests are independent
- **Senior devs focus on complex testing** - Transaction management, cross-entity operations, performance
- **QA does controller tests** - Straightforward endpoint testing, follows patterns
- **Mid-level devs do service tests** - Moderate complexity

**Tickets (26 total):**

#### Dev 1 (Senior) - CODE REVIEWS & ARCHITECTURE SUPPORT
- Code reviews for all Complex tickets
- Architecture guidance
- Assist with blocked tickets
- Planning for Sprint 5 end-to-end testing

#### Dev 2 (Senior) - SPECIALIZED TESTING
- **IMS-047:** Test transaction management (commit, rollback) (Medium/Complex) - 2 days
- **IMS-048:** Test cross-entity operations (stock updates) (Medium/Complex) - 2 days
- **IMS-049:** Test rank update operations across entities (Medium/Medium) - 2 days
- **IMS-050:** Test grid operations (filtering, sorting, paging) (Medium/Medium) - 2 days
- **IMS-051:** Performance baseline tests (SQL Server vs PostgreSQL) (Medium/Medium) - 2 days

#### Dev 3 (Mid-Level) - SERVICE TESTS WAVE 1
- **IMS-040:** Create integration tests for SalesOrderService (Medium/Complex) - 3 days
- **IMS-041:** Create integration tests for PurchaseOrderService (Medium/Complex) - 3 days
- **IMS-042:** Create integration tests for InvoiceService (Medium/Medium) - 2 days
- **IMS-043:** Create integration tests for BillService (Medium/Medium) - 2 days

#### Dev 4 (Mid-Level) - SERVICE TESTS WAVE 2
- **IMS-045:** Create integration tests for PaymentVoucherService (Medium/Medium) - 2 days
- **IMS-046:** Create integration tests for PaymentReceiveService (Medium/Medium) - 2 days

#### QA 1 - CONTROLLER TESTS (ALL 11 TICKETS)
- **IMS-054:** Test all configuration controller endpoints (Medium/Simple) - 2 days
- **IMS-055:** Test ProductController endpoints with PostgreSQL (Medium/Medium) - 1 day
- **IMS-056:** Test CustomerController endpoints with PostgreSQL (Small/Simple) - 0.5 day
- **IMS-057:** Test VendorController endpoints with PostgreSQL (Small/Simple) - 0.5 day
- **IMS-058:** Test SalesOrderController endpoints with PostgreSQL (Medium/Medium) - 1 day
- **IMS-059:** Test PurchaseOrderController endpoints with PostgreSQL (Medium/Medium) - 1 day
- **IMS-060:** Test InvoiceController endpoints with PostgreSQL (Medium/Medium) - 1 day
- **IMS-061:** Test BillController endpoints with PostgreSQL (Medium/Medium) - 1 day
- **IMS-062:** Test ShipmentController endpoints with PostgreSQL (Small/Simple) - 0.5 day
- **IMS-063:** Test PaymentVoucherController endpoints with PostgreSQL (Medium/Medium) - 1 day
- **IMS-064:** Test PaymentReceiveController endpoints with PostgreSQL (Medium/Medium) - 1 day

**Sprint 4 Deliverables:**
- [ ] All service integration tests complete (IMS-040, IMS-041, IMS-042, IMS-043, IMS-045, IMS-046)
- [ ] All specialized tests complete (transaction, cross-entity, rank, grid, performance)
- [ ] **All 11 controller endpoint tests complete** (IMS-054 through IMS-064)
- [ ] **Performance baseline established** (SQL Server vs PostgreSQL)

**Sprint 4 Success Criteria:**
- ✅ All service tests passing
- ✅ All controller tests passing
- ✅ Transaction management tests passing (no data corruption)
- ✅ Cross-entity operations working correctly (stock updates)
- ✅ Performance acceptable (PostgreSQL within 20% of SQL Server baseline)

**Decision Point:**
- **After Sprint 4, assess performance.** If PostgreSQL performance is significantly worse than SQL Server, may need optimization sprint.
- **After Sprint 4, verify test coverage.** Aim for 80%+ coverage for all services, 100% for critical paths.

---

### Sprint 5: End-to-End Validation & Production Readiness
**Goal:** Complete end-to-end testing and production readiness
**Duration:** Week 9-10
**Team Focus:** End-to-end testing, performance under load, documentation

**Why this sequence:**
- **End-to-end test validates entire migration** - IMS-066 is the final gate
- **Performance testing under load** - Simulate production conditions
- **Documentation for rollback** - Critical for production deployment
- **Dashboard analytics** - Validates reporting functionality

**Tickets (4 total):**

#### All Team - END-TO-END TESTING
- **IMS-066:** End-to-end test (order → invoice → payment → shipment) (Large/Complex) - 4 days
  - **CRITICAL:** Final validation gate
  - **Team effort:** All developers + QA
  - **Scenarios:**
    - Create SalesOrder with SalesOrderLines
    - Generate Invoice from SalesOrder
    - Receive PaymentReceived against Invoice
    - Create Shipment for SalesOrder
    - Verify all FKs resolved correctly
    - Verify all data persisted to PostgreSQL
    - Verify no regressions in SQL Server path

- **IMS-067:** Performance testing under load (Medium/Medium) - 2 days
  - **Scenarios:**
    - Concurrent order creation (10+ users)
    - Large dataset queries (10,000+ records)
    - Dashboard analytics with large datasets
    - Memory profiling
    - Connection pool testing

- **IMS-068:** Document rollback procedures (Small/Simple) - 1 day
  - **Contents:**
    - How to disable EnablePostgres toggle
    - Database backup procedures
    - Rollback testing validation
    - Emergency contact information

- **IMS-065:** Test dashboard analytics with PostgreSQL (Medium/Medium) - 2 days
  - **Scenarios:**
    - GetCategoryBasedProductsCount analytics
    - GetMonthlyTotalSales analytics
    - Other dashboard queries
    - Verify results match SQL Server baseline

**Sprint 5 Deliverables:**
- [ ] **End-to-end test passing** (order → invoice → payment → shipment)
- [ ] **Performance under load validated** (no memory leaks, acceptable response times)
- [ ] **Rollback procedures documented and tested**
- [ ] **Dashboard analytics working with PostgreSQL**
- [ ] **Migration complete and ready for production**

**Sprint 5 Success Criteria:**
- ✅ IMS-066 end-to-end test passing on first run (no major issues)
- ✅ Performance under load acceptable (no memory leaks, response times < 2 seconds)
- ✅ Rollback tested and working
- ✅ Dashboard analytics results match SQL Server baseline
- ✅ All 68 tickets complete
- ✅ Code review approved for all tickets
- ✅ Documentation complete

**Final Decision Point:**
- **Go/No-Go decision for production deployment**
  - ✅ All tests passing
  - ✅ Performance acceptable
  - ✅ Rollback tested
  - ✅ Stakeholder approval

---

## Decision Points

### After Sprint 1: Foundation Assessment
**Decision: Any architectural issues discovered? Rework approach?**

**Green Flags (Proceed to Sprint 2):**
- ✅ IMS-004 FluentNhibernateConfigurationPg working with proof-of-concept entities
- ✅ IMS-002/003 HQL refactoring tests passing
- ✅ No fundamental issues with NHibernate PostgreSQL support

**Yellow Flags (Minor Adjustments):**
- ⚠️ IMS-004 took longer than expected (> 4 days)
- ⚠️ IMS-002/003 HQL refactoring needed multiple iterations
- ⚠️ Test infrastructure setup had issues

**Red Flags (Major Reassessment):**
- 🚨 IMS-004 failed code review or has fundamental architecture issues
- 🚨 IMS-002/003 HQL refactoring produces incorrect results
- 🚨 NHibernate PostgreSQL driver has severe bugs
- 🚨 PostgreSQL incompatible with current entity structure

**Actions if Red Flags:**
- Pause Sprint 2
- Conduct technical spike to resolve issues
- Revise approach if necessary
- Re-plan Sprints 2-5

---

### After Sprint 2: Mapping Validation
**Decision: Composite key and core entity mappings working? Ready for financial entities?**

**Green Flags (Proceed to Sprint 3):**
- ✅ All configuration entity tests passing (IMS-017)
- ✅ Composite key mappings working (IMS-032, IMS-033)
- ✅ ProductService HQL refactoring produces correct results

**Yellow Flags (Minor Adjustments):**
- ⚠️ Test failures in IMS-017 (configuration entities)
- ⚠️ Composite key mappings needed rework
- ⚠️ ProductService HQL results slightly different from SQL baseline

**Red Flags (Major Reassessment):**
- 🚨 Multiple test failures in IMS-017 or IMS-022/023/024
- 🚨 Composite key mappings fundamentally broken
- 🚨 ProductService HQL produces significantly different results (> 5% variance)
- 🚨 Data corruption found in testing

**Actions if Red Flags:**
- Pause Sprint 3
- Fix issues before proceeding to financial entities
- Re-test all affected entities
- May need to add buffer sprint

---

### After Sprint 3: Circular FK & Controller Toggle Validation
**Decision: Circular FK approach working? Controller toggle functional? Ready for testing blitz?**

**Green Flags (Proceed to Sprint 4):**
- ✅ Circular FK tests passing (IMS-035, IMS-036)
- ✅ Order creation tests passing (IMS-034)
- ✅ EnablePostgres toggle working correctly

**Yellow Flags (Minor Adjustments):**
- ⚠️ Circular FK tests needed rework
- ⚠️ Order creation tests found minor issues
- ⚠️ Toggle behavior slightly inconsistent

**Red Flags (Major Reassessment):**
- 🚨 Circular FK approach fundamentally broken
- 🚨 Order creation tests failing with data corruption
- 🚨 EnablePostgres toggle not working (can't switch between databases)
- 🚨 Performance degradation > 50% compared to SQL Server

**Actions if Red Flags:**
- Pause Sprint 4
- Fix circular FK or controller toggle issues
- Re-test all affected entities
- May need to revise Invoice/Bill/Payment mappings

---

### After Sprint 4: Testing Coverage & Performance Validation
**Decision: Test coverage adequate? Performance acceptable? Ready for end-to-end?**

**Green Flags (Proceed to Sprint 5):**
- ✅ All service tests passing
- ✅ All controller tests passing
- ✅ Performance within 20% of SQL Server baseline
- ✅ Test coverage > 80% for all services

**Yellow Flags (Minor Adjustments):**
- ⚠️ Performance 20-50% slower than SQL Server
- ⚠️ Test coverage 60-80%
- ⚠️ Some test failures in complex scenarios

**Red Flags (Major Reassessment):**
- 🚨 Performance > 50% slower than SQL Server
- 🚨 Test coverage < 60%
- 🚨 Multiple test failures in critical paths
- 🚨 Memory leaks or resource exhaustion found

**Actions if Red Flags:**
- Add optimization sprint
- Add testing sprint to increase coverage
- Fix critical path issues before end-to-end testing

---

### After Sprint 5: Production Readiness
**Decision: Go/No-Go for production deployment?**

**Go Criteria:**
- ✅ IMS-066 end-to-end test passing
- ✅ IMS-067 performance testing passing
- ✅ IMS-068 rollback procedures tested
- ✅ All 68 tickets complete
- ✅ Code review approved
- ✅ Stakeholder approval
- ✅ No critical bugs outstanding

**No-Go Criteria:**
- ❌ End-to-end test failing
- ❌ Performance unacceptable
- ❌ Critical bugs found
- ❌ Stakeholder concerns

**Actions if No-Go:**
- Add stabilization sprint
- Fix critical issues
- Re-run end-to-end testing
- Schedule new Go/No-Go decision

---

## Risk Mitigation

### How Complex Tickets Are Distributed

**Sprint 1 (Front-Load Complexity):**
- 2 Complex tickets (IMS-002, IMS-004) - Highest priority, assigned to senior developers
- **Rationale:** Surface unknowns early when we have flexibility to adjust approach

**Sprint 2 (Moderate Complexity):**
- 3 Complex tickets (IMS-021, IMS-032, IMS-033) - Composite keys and HQL refactoring
- **Rationale:** Build on Sprint 1 foundation, validate patterns before financial entities

**Sprint 3 (Controlled Complexity):**
- 4 Complex tickets (IMS-027, IMS-028, IMS-035, IMS-036) - Circular FKs
- **Rationale:** Circular FK complexity isolated and tested immediately

**Sprint 4 (Testing Complexity):**
- 3 Complex tickets (IMS-040, IMS-041, IMS-047, IMS-048) - Service testing
- **Rationale:** Testing complexity is lower risk than implementation complexity

**Sprint 5 (Final Validation):**
- 1 Complex ticket (IMS-066) - End-to-end test
- **Rationale:** Final gate before production

**Complexity Distribution:**
- Very Complex/Complex: 30% (Sprints 1-2)
- Medium: 50% (Sprints 2-4)
- Simple: 20% (Sprints 1-5)

---

### How Testing Is Integrated Throughout

**Sprint 1:**
- IMS-006 test infrastructure setup
- Proof-of-concept testing for IMS-004

**Sprint 2:**
- IMS-017 configuration entity tests (end-to-end validation)
- IMS-022, IMS-023, IMS-024 core entity tests

**Sprint 3:**
- IMS-034 order creation tests (Large/Complex, dedicated time)
- IMS-035, IMS-036 circular FK tests
- IMS-037, IMS-038, IMS-039 service tests

**Sprint 4:**
- 26 test tickets (service + controller tests)
- Performance baseline testing

**Sprint 5:**
- End-to-end testing
- Performance under load
- Rollback testing

**Testing Strategy:**
- ✅ Test as you go (not saved for the end)
- ✅ Configuration entities tested by end of Sprint 2
- ✅ Order creation flows tested by end of Sprint 3
- ✅ All services tested by end of Sprint 4
- ✅ End-to-end validation in Sprint 5

---

### How Unknowns Are Surfaced Early

**Sprint 1 Unknowns:**
- Can NHibernate PostgreSQL configuration be created? (IMS-004)
- Can raw SQL be converted to HQL? (IMS-002)
- **Mitigation:** Proof-of-concept, pair programming, incremental testing

**Sprint 2 Unknowns:**
- Do composite keys work with NHibernate PostgreSQL? (IMS-032, IMS-033)
- Does ProductService HQL produce correct results? (IMS-021)
- **Mitigation:** Test immediately after implementation, compare to SQL baseline

**Sprint 3 Unknowns:**
- Do circular FKs work correctly? (IMS-035, IMS-036)
- Does EnablePostgres toggle work? (IMS-007)
- **Mitigation:** Dedicated testing tickets, smoke tests with both databases

**Sprint 4 Unknowns:**
- Performance acceptable? (IMS-051)
- Transaction management working? (IMS-047)
- Cross-entity operations working? (IMS-048)
- **Mitigation:** Performance baseline testing, dedicated transaction tests

**Sprint 5 Unknowns:**
- End-to-end flow working? (IMS-066)
- Performance under load acceptable? (IMS-067)
- **Mitigation:** Comprehensive end-to-end testing, load testing

---

## Parallelization Strategy

### Sprint 1: Low Parallelization (Foundation Layer)
**Team Size:** 5 developers
**Parallel Work:** 5 independent tickets
**Bottleneck:** IMS-004 blocks all mapping work

**Work Distribution:**
- Dev 1: IMS-001 → IMS-004 (sequential, critical path)
- Dev 2: IMS-002 → IMS-003 (sequential, complex)
- Dev 3: IMS-006, IMS-005 (independent)
- Dev 4: IMS-052, IMS-053 (sequential, independent of others)
- QA 1: Planning (independent)

**Parallelization Score:** 3/5 (60% - moderate parallelization)

---

### Sprint 2: High Parallelization (Mapping Layer)
**Team Size:** 5 developers
**Parallel Work:** 21 tickets (16 mappings + 5 tests)
**Bottleneck:** None (all mappings depend on IMS-004 which is complete)

**Work Distribution:**
- Dev 1: 4 tickets (critical path: Product chain)
- Dev 2: 4 tickets (critical path: SalesOrder chain)
- Dev 3: 4 tickets (PurchaseOrder chain)
- Dev 4: 5 tickets (configuration entities)
- QA 1: 4 tickets (testing)

**Parallelization Score:** 5/5 (100% - maximum parallelization)

**Key Success Factor:** All developers working on independent entity chains

---

### Sprint 3: Moderate Parallelization (Financial Entities)
**Team Size:** 5 developers
**Parallel Work:** 15 tickets
**Bottleneck:** IMS-034 (Large/Complex) requires dedicated QA time

**Work Distribution:**
- Dev 1: 3 tickets (Invoice chain)
- Dev 2: 3 tickets (Bill chain)
- Dev 3: 2 tickets (Shipment)
- Dev 4: 1 ticket (Controller toggle - affects all controllers)
- QA 1: 4 tickets (testing)

**Parallelization Score:** 4/5 (80% - high parallelization)

---

### Sprint 4: High Parallelization (Testing Layer)
**Team Size:** 5 developers
**Parallel Work:** 26 test tickets
**Bottleneck:** None (all testing is independent)

**Work Distribution:**
- Dev 1: Code reviews (continuous)
- Dev 2: 5 tickets (specialized testing)
- Dev 3: 4 tickets (service tests)
- Dev 4: 2 tickets (service tests)
- QA 1: 11 tickets (controller tests)

**Parallelization Score:** 5/5 (100% - maximum parallelization)

**Key Success Factor:** Testing is highly parallelizable - all tickets independent

---

### Sprint 5: Low Parallelization (End-to-End Validation)
**Team Size:** 5 developers
**Parallel Work:** 4 tickets
**Bottleneck:** IMS-066 requires entire team

**Work Distribution:**
- All Team: IMS-066 (end-to-end test - collaborative effort)
- Dev 2: IMS-067 (performance testing)
- Dev 4: IMS-068 (documentation)
- QA 1: IMS-065 (dashboard analytics)

**Parallelization Score:** 2/5 (40% - low parallelization, collaborative work)

**Key Success Factor:** Team collaboration on final validation

---

### Overall Parallelization Strategy

**Average Parallelization:** 3.8/5 (76% - high overall parallelization)

**Peak Parallelization:** Sprint 2 and Sprint 4 (mapping and testing layers)

**Bottlenecks Managed:**
1. IMS-004 (Sprint 1) - Assigned to senior developer, pair programming
2. IMS-034 (Sprint 3) - Dedicated QA time, large ticket
3. IMS-066 (Sprint 5) - Team collaboration

**Team Utilization:**
- Sprint 1: 80% (some idle time waiting for IMS-004)
- Sprint 2: 100% (maximum parallelization)
- Sprint 3: 90% (high parallelization)
- Sprint 4: 100% (maximum parallelization)
- Sprint 5: 70% (collaborative end-to-end testing)

**Overall Team Utilization:** 88% (very efficient)

---

## Continuous Integration Checkpoints

### After Sprint 1 (Week 2)
- [ ] All Sprint 1 tickets merged to main branch
- [ ] FluentNhibernateConfigurationPg code review approved
- [ ] BaseDao HQL refactoring tests passing (SQL Server baseline)
- [ ] Test infrastructure working (can run tests against PostgreSQL)
- [ ] No regressions in unrelated areas
- [ ] **Demo:** Show proof-of-concept entity saved to PostgreSQL
- [ ] **Decision:** Proceed to Sprint 2? Any adjustments needed?

---

### After Sprint 2 (Week 4)
- [ ] All Sprint 2 tickets merged to main branch
- [ ] All 16 entity mappings complete
- [ ] Configuration entity tests passing (IMS-017)
- [ ] Core entity tests passing (IMS-022, IMS-023, IMS-024)
- [ ] Composite key tests passing (IMS-032, IMS-033)
- [ ] No regressions in SQL Server path
- [ ] **Demo:** Show configuration entity CRUD operations with PostgreSQL
- [ ] **Decision:** Proceed to Sprint 3? Any composite key issues?

---

### After Sprint 3 (Week 6)
- [ ] All Sprint 3 tickets merged to main branch
- [ ] All financial entity mappings complete
- [ ] Circular FK tests passing (IMS-035, IMS-036)
- [ ] Order creation tests passing (IMS-034)
- [ ] Controller toggle working (IMS-007)
- [ ] No regressions in SQL Server path
- [ ] **Demo:** Show order creation flow (SalesOrder + SalesOrderLine) with PostgreSQL
- [ ] **Decision:** Proceed to Sprint 4? Any circular FK issues?

---

### After Sprint 4 (Week 8)
- [ ] All Sprint 4 tickets merged to main branch
- [ ] All service tests passing
- [ ] All controller tests passing
- [ ] Performance baseline established (IMS-051)
- [ ] Transaction management tests passing (IMS-047)
- [ ] Cross-entity operations working (IMS-048)
- [ ] No regressions in SQL Server path
- [ ] **Demo:** Show all controller endpoints working with PostgreSQL
- [ ] **Decision:** Proceed to Sprint 5? Any performance issues?

---

### After Sprint 5 (Week 10)
- [ ] All Sprint 5 tickets merged to main branch
- [ ] End-to-end test passing (IMS-066)
- [ ] Performance under load acceptable (IMS-067)
- [ ] Rollback procedures documented and tested (IMS-068)
- [ ] Dashboard analytics working (IMS-065)
- [ ] All 68 tickets complete
- [ ] No critical bugs outstanding
- [ ] **Demo:** Show full order lifecycle (order → invoice → payment → shipment) with PostgreSQL
- [ ] **Decision:** Go/No-Go for production deployment?

---

## Progress Tracking Metrics

### Ticket Completion by Sprint

| Sprint | Tickets Planned | Tickets Completed | % Complete | Cumulative % |
|--------|-----------------|-------------------|------------|--------------|
| Sprint 1 | 11 | 11 | 16% | 16% |
| Sprint 2 | 21 | 21 | 31% | 47% |
| Sprint 3 | 15 | 15 | 22% | 69% |
| Sprint 4 | 26 | 26 | 38% | 100% |
| Sprint 5 | 4 | 4 | 6% | 100% |
| **Total** | **68** | **68** | **100%** | **100%** |

---

### Complexity Completion by Sprint

| Sprint | Simple | Medium | Complex | Very Complex | Total Complexity |
|--------|--------|--------|---------|--------------|------------------|
| Sprint 1 | 3 | 3 | 2 | 0 | 8 tickets |
| Sprint 2 | 11 | 7 | 3 | 0 | 21 tickets |
| Sprint 3 | 2 | 7 | 4 | 0 | 13 tickets |
| Sprint 4 | 4 | 14 | 6 | 0 | 24 tickets |
| Sprint 5 | 1 | 3 | 1 | 0 | 5 tickets |
| **Total** | **21** | **34** | **16** | **0** | **71 tickets** |

*(Note: Some tickets may be double-counted if they span multiple complexity dimensions)*

---

### Lead Indicators by Sprint

**Sprint 1 Lead Indicators:**
- IMS-004 completed within 4 days? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)
- IMS-002 HQL refactoring tests passing? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)
- Test infrastructure working? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)

**Sprint 2 Lead Indicators:**
- Configuration entity tests passing (IMS-017)? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)
- Composite key mappings working (IMS-032, IMS-033)? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)
- ProductService HQL results match SQL baseline? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)

**Sprint 3 Lead Indicators:**
- Circular FK tests passing (IMS-035, IMS-036)? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)
- Order creation tests passing (IMS-034)? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)
- EnablePostgres toggle working? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)

**Sprint 4 Lead Indicators:**
- All service tests passing? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)
- All controller tests passing? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)
- Performance within 20% of SQL Server? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)

**Sprint 5 Lead Indicators:**
- End-to-end test passing on first run? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)
- Performance under load acceptable? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)
- No critical bugs? (✅ = on track, ⚠️ = at risk, 🚨 = blocked)

---

## Team Assignment Summary

### Developer Roles & Responsibilities

#### Senior Developer 1 (Architect)
**Primary Focus:** Critical path foundation and architecture
**Sprint 1:** IMS-001, IMS-004 (FluentNhibernate configuration)
**Sprint 2:** IMS-008, IMS-009, IMS-020, IMS-021 (Product chain)
**Sprint 3:** IMS-027, IMS-030, IMS-035 (Invoice chain + circular FK)
**Sprint 4:** Code reviews, architecture support
**Sprint 5:** End-to-end testing collaboration
**Total Tickets:** ~15-20 tickets + code reviews

---

#### Senior Developer 2 (Database Specialist)
**Primary Focus:** Complex HQL refactoring and database-intensive work
**Sprint 1:** IMS-002, IMS-003 (BaseDao HQL refactoring)
**Sprint 2:** IMS-010, IMS-018, IMS-025, IMS-032 (SalesOrder chain)
**Sprint 3:** IMS-028, IMS-031, IMS-036 (Bill chain + circular FK)
**Sprint 4:** IMS-047, IMS-048, IMS-049, IMS-050, IMS-051 (Specialized testing)
**Sprint 5:** Performance testing, end-to-end testing collaboration
**Total Tickets:** ~15-20 tickets

---

#### Mid-Level Developer 1
**Primary Focus:** Core entity mappings and service testing
**Sprint 1:** IMS-006, IMS-005 (Test infrastructure + web.config)
**Sprint 2:** IMS-011, IMS-019, IMS-026, IMS-033 (PurchaseOrder chain)
**Sprint 3:** IMS-029, IMS-044 (Shipment mapping + service tests)
**Sprint 4:** IMS-040, IMS-041, IMS-042, IMS-043 (Service tests)
**Sprint 5:** End-to-end testing collaboration
**Total Tickets:** ~12-15 tickets

---

#### Mid-Level Developer 2
**Primary Focus:** Configuration entities and controller toggle
**Sprint 1:** IMS-052, IMS-053 (Database scripts)
**Sprint 2:** IMS-012, IMS-013, IMS-014, IMS-015, IMS-016 (Financial/type configurations)
**Sprint 3:** IMS-007 (Controller toggle - affects all 20 controllers)
**Sprint 4:** IMS-045, IMS-046 (Payment service tests)
**Sprint 5:** Documentation (IMS-068), end-to-end testing collaboration
**Total Tickets:** ~10-12 tickets

---

#### QA Engineer 1 (Test Lead)
**Primary Focus:** Test infrastructure, integration testing, end-to-end testing
**Sprint 1:** Test strategy, environment setup, IMS-006 review
**Sprint 2:** IMS-017, IMS-022, IMS-023, IMS-024 (Configuration + core entity tests)
**Sprint 3:** IMS-034, IMS-037, IMS-038, IMS-039 (Order creation + service tests)
**Sprint 4:** IMS-054 through IMS-064 (All 11 controller tests)
**Sprint 5:** IMS-065, IMS-066, IMS-067 (Dashboard analytics, end-to-end, performance)
**Total Tickets:** ~20-25 tickets

---

## Next Steps

1. **Review work sequence** with entire team (Developers + QA + Product Owner)
2. **Confirm team availability** (5 developers for 10 weeks)
3. **Set up project tracking** (JIRA, Azure DevOps, or equivalent)
   - Import all 68 tickets from `phase2-01-tickets-detailed-INVENTORY.md`
   - Assign tickets to developers based on this work sequence
   - Configure sprint boards (5 sprints x 2 weeks)
4. **Set up CI/CD pipeline** for automated testing
5. **Schedule sprint planning meetings** (Sprint 1 planning first)
6. **Schedule daily standups** (15 minutes, progress + blockers)
7. **Schedule sprint reviews** (Demo deliverables to stakeholders)
8. **Schedule sprint retrospectives** (Continuous improvement)
9. **Begin Sprint 1 work** immediately after planning

---

## Files Referenced

### Input Files (Phase 2)
- `phase2-01-tickets-summary-INVENTORY.txt` - 68 tickets with dependencies
- `phase2-01-tickets-detailed-INVENTORY.md` - Full ticket specifications
- `phase2-02-dependency-graph-INVENTORY.md` - Dependency analysis and critical path
- `phase2-03-testing-analysis-INVENTORY.md` - Testing requirements and controller analysis

### Output File (This Document)
- `phase2-04-work-sequence-INVENTORY.md` - Optimal work sequence for 5 developers across 5 sprints

### Files to Carry Forward to Phase 3
- `MIGRATION-INVENTORY.md` (Phase 1 output) - Migration plan overview
- `phase2-01-tickets-detailed-INVENTORY.md` - Detailed ticket specifications
- `phase2-04-work-sequence-INVENTORY.md` - This work sequence document

---

**Document Version:** 1.0
**Last Updated:** February 2, 2026
**Author:** Claude Code (Autonomous Agent)
**Status:** Ready for Team Review & Sprint Planning

**Navigation:**
- ← Previous: `phase2-03-testing-analysis-INVENTORY.md`
- → Next: **Phase 3 Implementation** (Begin with Sprint 1 execution)
