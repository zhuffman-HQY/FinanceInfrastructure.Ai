# Employer Domain — Architecture Overview

> **Audience:** Agents working on employer-related features, tracing bugs, or planning changes.
> **Scope:** End-to-end architecture from browser to database across all employer repositories.

## Classic Repositories — Details

- **ClassicWebsite** (`C:\src\Platform.Classic.Website`): ASP.NET MVC 5 / .NET Framework 4.8. Owns legacy UI (ASPX/Razor), internal API controllers consumed by BEFE, authentication mapping, and runtime feature flags. Developer notes: look under `Areas/Internal` for BEFE-facing endpoints; routing and auth are implemented in Global.asax/Web.config and MVC controllers.

- **Platform.Classic (Segment3)** (`C:\src\Platform.Classic\Segment3`): DDD-style bounded contexts (BenefitGroups, EmployerConfig, Invoices, Reports). Implements application services, domain models, and EF6 DbContexts. Developer notes: contains validators, directives, and unit tests (NUnit); changes here are primarily write-side business logic.

- **Platform.Classic (Segment4)** (`C:\src\Platform.Classic\Segment4`): Transaction/Query engine for enrollment, CoverageIntent, ActualCoverage, and related flows. Uses X/Q transaction files, WCF service contracts, and HEData (EDM) read paths. Developer notes: search for `XAdd*`/`Q*` files and `WcfWrapperDi<T>` proxies when tracing flows.

- **DataLayer** (`C:\src\Platform.Classic.DataLayer`): Shared entity definitions and dual ORM support (HEData EDM + EF6). Contains `HEObjectsSchema.xml`, `.Shared.cs` files, and the canonical entity model used across Segment3/4. Developer notes: modifying shared entities affects both read and write paths — coordinate changes and run integration tests.

- **Platform.Finance** (`C:\src\Platform.Finance`): Financial services and reconciliation components supporting billing, invoicing, payment processing, and ledger/reporting functions. Developer notes: look for batch jobs, reconciliation pipelines, and integration adapters; tests and integration contracts often live alongside service projects.

- **Platform.Classic.Tests** (`C:\src\Platform.Classic.Tests`): Test projects covering ClassicWebsite, Segment3/4, and DataLayer. Typically contains NUnit unit tests, `TestHEDataSet` helpers, test data factories (e.g., `TestEmployer`), and integration test harnesses. Developer notes: reuse `TestHEDataSet` patterns when adding tests; CI runs NUnit runners and reports results to the pipeline.

**Build & Developer Notes:**

- All Classic repos target .NET Framework 4.8 and are typically built with Visual Studio/MSBuild; solution files live at repo roots and CI pipelines run NUnit-based tests.
- WCF services are surfaced via `WcfWrapperDi<T>`; BEFE calls to Classic entry points appear under `Areas/Internal` controllers.
- For EDM/HEData investigations, search for `HEObjectsSchema.xml`, `EdmQueryDef`, and `RequestHelper.ExecuteQuery()`.
- When changing entities or transactions, add integration test coverage and coordinate schema changes with DBA/ops.

---

## Request Flow Patterns

```
┌─────────────────────────────────────────────────────────────────────┐
│  UnifiedEmployer (Angular SPA)                                      │
│  C:\src\UnifiedEmployer                                             │
│  Angular 21 · Nx monorepo · NgRx · Facade pattern                  │
│  Apps: employer-dashboard, broker-portal, rate-renewal              │
└────────────────────────┬────────────────────────────────────────────┘
                         │  HTTP (OpenAPI-generated client)
                         ▼
┌─────────────────────────────────────────────────────────────────────┐
│  EmployerBEFE (Backend-for-Frontend)                                │
│  C:\src\EmployerAccountAggregationBEFE                              │
│  .NET 10 · ASP.NET Core · N-tier services                           │
│  Aggregates data from Classic + V5 + Databricks + BrokerServices    │
└────────────┬────────────────────────────────┬───────────────────────┘
             │  HTTP (client-credentials +     │
             │  delegated user token)          │
             ▼                                 ▼
┌──────────────────────────────┐  ┌──────────────────────────────────┐
│  ClassicWebsite              │  │  Other Services                  │
│  C:\src\Platform.Classic.    │  │  BrokerServices, V5, Databricks  │
│  Website                     │  └──────────────────────────────────┘
│  .NET Framework 4.8          │
│  ASP.NET MVC 5 + Web API 2  │
│  ASPX pages + Internal APIs  │
│  (BEFE entry points)         │
└────────────┬────────────────────────────────────────────────────────┘
             │  WCF proxies (WcfWrapperDi<T>)
             │  + HEData EDM queries
             ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Platform.Classic (Back-End Services)                               │
│  C:\src\Platform.Classic                                            │
│                                                                     │
│  ┌──────────────────────┐    ┌──────────────────────────────────┐  │
│  │  Segment3             │    │  Segment4                        │  │
│  │  DDD: Interfaces →   │    │  Transaction/Query pattern:      │  │
│  │  AppServices → Domain │    │  X files (writes) + Q files      │  │
│  │  → EF6 → SQL Server  │    │  (reads) → custom ORM (EDM)     │  │
│  │                       │    │  → SQL Server                    │  │
│  │  Employer contexts:   │    │                                  │  │
│  │  BenefitGroups,       │    │  Employer handlers:              │  │
│  │  EmployerConfig,      │    │  Enrollment, CoverageIntent,     │  │
│  │  Invoices, Reports,   │    │  Plans, Profile, HSA Summary,    │  │
│  │  Codes, Migration     │    │  Messaging, File Storage         │  │
│  └──────────────────────┘    └──────────────────────────────────┘  │
└────────────────────────────────────┬────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────┐
│  DataLayer (Entity Definitions + ORM)                               │
│  C:\src\Platform.Classic.DataLayer                                  │
│  Dual ORM: HEData (EDM) + HEDataEF (EF6) sharing .Shared.cs files │
│  Entity schema defined in HEObjectsSchema.xml                      │
│  130+ DbSet<T> entities                                            │
└────────────────────────────────────┬────────────────────────────────┘
                                     │
                                     ▼
                              ┌──────────────┐
                              │  SQL Server   │
                              └──────────────┘
```

---

## Repository Map

| Repository | Path | Runtime | Role |
|---|---|---|---|
| **UnifiedEmployer** | `C:\src\UnifiedEmployer` | Angular 21 / Nginx | Modern SPA for employer dashboard, broker portal, rate renewal |
| **EmployerBEFE** | `C:\src\EmployerAccountAggregationBEFE` | .NET 10 / Kestrel | Aggregation API — single entry point for the SPA |
| **ClassicWebsite** | `C:\src\Platform.Classic.Website` | .NET Framework 4.8 / IIS | ASPX/Razor pages + Internal Web API controllers consumed by BEFE |
| **Platform.Classic (Segment3)** | `C:\src\Platform.Classic\Segment3` | .NET Framework 4.8 / WCF | DDD services — BenefitGroups, EmployerConfig, Invoices, Reports |
| **Platform.Classic (Segment4)** | `C:\src\Platform.Classic\Segment4` | .NET Framework 4.8 / WCF | Transaction engine — Enrollment, CoverageIntent, Plans, HSA |
| **DataLayer** | `C:\src\Platform.Classic.DataLayer` | .NET Framework 4.8 | Entity definitions, dual ORM (EDM + EF6), repositories |

---

## Request Flow Patterns

### Pattern A: SPA → BEFE → Classic Internal API → WCF → SQL

Most modern employer features follow this path. Example: loading the employer dashboard.

```
UnifiedEmployer (Angular)
  → HTTP GET {apiRoot}apps/employeraccountaggregationbefe/{endpoint}
    → EmployerBEFE controller (resolves identity via IdSetFactory)
      → DataClassicRepository HTTP call to ClassicWebsite internal API
        → Classic Internal API controller (Areas/Internal/)
          → IEmployerAPIDataHelper → WCF service proxy (Segment3 or Segment4)
            → ApplicationService → Domain → EF6/EDM → SQL Server
```

**Key details:**
- BEFE passes employer IDs via `[FromHeader]` (`classicEmployerId`, `v5EmployerId`)
- BEFE authenticates to Classic via client-credentials flow with a delegated user token in the `Subject` header
- Classic controllers use `[ClientCredentialsWithEmployer("classic-internal-api")]` for auth
- BEFE wraps all external HTTP calls with Polly retry policies and audit logging

### Pattern B: Classic ASPX/Razor Page → WCF → SQL

Legacy pages still served directly from ClassicWebsite. Example: Employee Enrollment, Employee Listing.

```
Browser
  → ClassicWebsite ASPX/Razor page
    → Code-behind / MVC controller
      → WcfWrapperDi<T>.Proxy (Segment3/4 WCF service)
        → ApplicationService → Domain → SQL Server
      OR
      → IEmployerHEDataWrapper → EdmQueryDef → HEData → SQL Server
```

### Pattern C: Classic Internal API → HEData (EDM) → SQL

Some Classic endpoints bypass WCF and query the database directly via the proprietary EDM engine.

```
BEFE HTTP call → Classic Internal API controller
  → IEmployerAPIDataHelper
    → IEmployerHEDataWrapper → EdmQueryDef (slice expressions) → RequestHelper.ExecuteQuery()
      → HEData EDM → SQL Server
```

---

## Key Domain Concepts

### Employer
The root entity. Has a 7-digit ID generated by stored procedure (`GenerateEmployerIdWithObjectIDTracking`). Owns CoverageIntents, Logins, ReimbursementPlans, MajorMedicalPlan authorizations, BenefitGroups, Invoices, and AgentSpans.

### CoverageIntent
A **staging record** for employer-initiated enrollment — "intent to enroll" before (and independently of) an `ActualCoverage`. Links Employer to Member. One CoverageIntent can produce many ActualCoverage records over time (re-enrollment, benefit year changes, COBRA).

### ActualCoverage
The **active enrollment record**. Created by `XAddActualCoverage` transaction. Links a Member to a MajorMedicalPlan with coverage dates, choices, and fee schedule. `CreatedBy_Type` records the actor (Employer, HealthEquity, Agent, etc.).

### BenefitGroup
Groups of employees within an employer that share plan access and configuration. Segmented employers use benefit groups to control which plans and data are visible per login. Managed entirely in Segment3 via DDD directives.

### MajorMedicalPlan
An insurance plan. Access is gated by `MajorMedicalPlanAuthorizedUsers` (which employers/members can use which plans). The enrollment UI filters available plans through this table.

### Login
Connects to Employer via a polymorphic FK (`Reference` → `EdmObject`). Role-based access is calculated dynamically by `EmployerRolesCalculator` and stored in ASP.NET session.

---

## Two Data Access Paths in ClassicWebsite

ClassicWebsite has **two parallel data access mechanisms**:

1. **WCF Service Proxies** — `WcfWrapperDi<T>.Proxy` calls to Segment3/4 services. Used for structured business operations (BenefitGroup CRUD, enrollment, invoices).

2. **HEData (EDM) Queries** — `EdmQueryDef` with slice expressions executed via `RequestHelper.ExecuteQuery()`. Returns typed EDM collections. Used by `EmployerDataRetriever` and `EmployerHEDataWrapper` for dashboard data, employer profile, and role calculation.

A feature flag (`ModernizationHEWebsite.EmployerDataRetrievalUpgrade`) gates the transition from the legacy static `EmployerDataRetriever` to the new DI-based `IEmployerDataRetrieverService`.

---

## Two ORM Implementations in DataLayer

The DataLayer maintains **dual ORM implementations** of the same entity model:

| Aspect | EDM (HEData) | EF6 (HEDataEF) |
|---|---|---|
| Schema source | `HEObjectsSchema.xml` | EDMX + T4 templates |
| Base class | `EdmObjectDataSet` | `DbContext` |
| Collections | `EdmCollection<T>` with selector syntax | `DbSet<T>` with LINQ |
| Used by | Segment4 X/Q transactions, EDM queries in Website | Segment3 DDD repositories, some Segment4 handlers |

Shared logic lives in `.Shared.cs` files compiled into both assemblies via conditional compilation (`#if HEData`/`#else`).

---

## Segment3 vs Segment4

| Aspect | Segment3 | Segment4 |
|---|---|---|
| **Pattern** | DDD (Interfaces → AppServices → Domain → EF6) | Transaction/Query (X/Q files → custom ORM) |
| **Write mechanism** | Directives with Validators + Modifiers pipeline | X files: `HETransaction.Execute()` → `DataSet.SaveChanges()` |
| **Read mechanism** | Repository queries via EF6 DbContext | Q files: EDM Filter, direct SQL, LINQ on loaded entities |
| **Employer scope** | BenefitGroups, EmployerConfig, Invoices, Reports, Codes, Migration, Partner | Enrollment, CoverageIntent, Plans, HSA, Profile, Messaging |
| **Data access** | Per-domain `DbContext` (BenefitGroupContext, EmployerConfigurationContext, etc.) | `HEDataSet` (custom ORM), some EF via `DataSet.CreateDbSet<T>()` |
| **IoC** | Unity, convention-based registration | Unity, explicit registration |

---

## Authentication Chain

### SPA → BEFE
OIDC via `@hqy/spa-core-identity-lib`. `AuthGuardService` protects routes. `ClaimsCanActivateGuard` validates employer-specific claims.

### BEFE → Classic
Client-credentials flow with delegated user token. BEFE sends:
- `Authorization: Bearer <client-credentials JWT>` (scope: `classic-internal-api`)
- `Subject: <user-identity JWT>` (contains Classic login claims)

### Classic Internal API Auth (3 layers)
1. **ClientCredentialsAsService** — validates the client-credentials JWT
2. **ClientCredentialsWithSubject** — extracts user identity from `Subject` header, maps to Classic login via claim chain: `ClassicSupportLoginId` → `Partner` → `Broker` → `ClassicLoginId` → etc.
3. **ClientCredentialsWithEmployer** — verifies the authenticated user can access the requested employer

`AllowUnmappedUsers = true` on most BEFE-facing controllers allows service-to-service calls without a mapped Classic login.

---

## Feature Flags

| Layer | Mechanism | Details |
|---|---|---|
| **SPA** | Compile-time `FeatureFlag` enum | Defined in environment files, consumed by `FeatureToggleModule` |
| **SPA** | Runtime LaunchDarkly via BEFE | `POST {apiRoot}apps/employeraccountaggregationbefe/getFeatureFlag` |
| **BEFE** | `IFeatureEnablementWrapperService` | LaunchDarkly wrapper. Multi-project: `Apps`, `Classic`, `Common`. Employer-context targeting. |
| **ClassicWebsite** | `IFeatureEnablementClient` | LaunchDarkly Classic project. Named Unity registration: `[Dependency(Constants.FeatureFlags.LDClassic)]` |
| **Segment3** | `IEmployerPartnerService.IsFlagOn()` | Simple boolean flag check |

---

## Enrollment Flow (End-to-End)

The primary employer enrollment flow traverses all layers:

```
EnrollEmployeeController.CreateCoverageIntent()     ← ClassicWebsite MVC
  → IEmployeeEnroll.AddUpdateEnrollment()            ← Segment4 WCF service
    → XAddUpdateCoverageIntent                        ← Segment4 transaction
      ├─ Create/update CoverageIntent record
      ├─ XAddMember (if new member)
      │   ├─ Create Member, Login, Dependent, Person
      │   └─ XAddUpdateAgentSpan (if agent involved)
      └─ XAddActualCoverage (if creating coverage)
          ├─ Create ActualCoverage + Subaccount
          ├─ Set CreatedBy = authenticated user
          └─ NeedCreateActions() (email, welcome packet)
  → Post-processing (parallel):
      ├─ BenefitGroup assignment (Segment3 WCF)
      ├─ PayrollGroup assignment (async)
      ├─ Contact info update (WCF)
      └─ Flex account processing (async)
```

Key tables written: `CoverageIntent`, `Member`, `Login`, `Person`, `Dependent`, `ActualCoverage`, `Subaccount`, `Track_EnrollmentReceived`, `Track_EnrollmentCompleted`, `AgentSpan`, `Action`.

---

## Cross-Cutting Concerns

### Logging
| Layer | Framework | Style |
|---|---|---|
| BEFE | Serilog (structured templates) | `_logger.LogError("{Controller}.{Method}: ...", ...)` — **no string interpolation** |
| ClassicWebsite | Common.Logging → Serilog | `_logger.Error($"{nameof(Class)}.{nameof(Method)}: ...")` — **uses string interpolation** |
| Segment3/4 | `ILogWrapper` / Common.Logging | Varies by context |

### Error Handling
| Layer | Pattern |
|---|---|
| BEFE | Global exception handler: `ArgumentException` → 400, "No data found" → 404, else → 500 |
| ClassicWebsite | **Two patterns coexist:** (A) Envelope response (always HTTP 200, real status in body) used by BenefitGroupsApiController; (B) Direct HTTP status codes used by most other controllers |
| Segment3 | `EmployerServicesFault` via WCF `[FaultContract]` |
| Segment4 | `UserMessageException` (shown to user), `NotDisplayedUserMessageException` (logged with error code) |

### Testing
| Layer | Framework | Mocking | Naming |
|---|---|---|---|
| SPA | Jest + Cypress | ng-mocks, jest.Mocked | Standard Jasmine/Jest |
| BEFE | xUnit | Moq (loose, explicit `new Mock<T>()`) | `GIVEN_..._WHEN_..._THEN_...` |
| ClassicWebsite | NUnit 3 | Moq | `WHEN_..._THEN_...` |
| Segment3 | NUnit 3 | Moq | Nested classes per method |
| DataLayer | NUnit 3 | `TestHEDataSet` + `TestEmployer` | `TestHEDataSet.GetFakeEmployer()` pattern |

---

## Detailed References

For deep-dive information on any layer, see:

- [unifiedemployer.md](unifiedemployer.md) — Angular SPA: routing, NgRx state, API client, guards
- [employerbefe.md](employerbefe.md) — BEFE: controllers, services, Classic endpoint mapping, testing
- [classicwebsite.md](classicwebsite.md) — ClassicWebsite: ASPX pages, internal APIs, auth chain, WCF dependencies
- [segment3.md](segment3.md) — Segment3: DDD bounded contexts, WCF contracts, BenefitGroup domain
- [segment4.md](segment4.md) — Segment4: X/Q transactions, WCF services, enrollment handlers
- [datalayer.md](datalayer.md) — DataLayer: dual ORM, entity schema, repositories, test patterns
- [currentEnrollmentFlow.md](currentEnrollmentFlow.md) — Full enrollment flow: controller → transaction → database writes
