# FarmaciaSystem

**A multi-tenant web platform for running the purchasing, inventory and logistics side of a multi-branch pharmacy group — built with ASP.NET Core, EF Core and SQL Server.**

> This is a showcase repository. The source code is private; this page documents what the system does and how it is built.

---

## Overview

A pharmacy group with several branches and a central warehouse runs into the same problems every
week: deciding what to buy and from whom, staying inside a purchasing budget, getting the stock
from the distribution center to the right branch, knowing which batches are about to expire, and
keeping track of patients who come back for the same medication every month.

Pharmacies in Costa Rica commonly run a point-of-sale system such as SECE, which records sales but does not cover any of that.
FarmaciaSystem is designed to sit next to it: every night it pulls the product catalog and the sales from each
branch's SECE database, and on top of that data it provides the operational modules the POS lacks —
purchase planning, purchase orders and supplier invoices, distribution-center dispatches, batch
expiry tracking, chronic-patient follow-up, lab loyalty programs and sales trends.

It is multi-tenant from the ground up: one deployment serves several independent pharmacy groups,
each with its own branches, users, catalog and data.

It is a personal project, deployed on Railway.

## Key features

**Platform**
- **Multi-tenancy** — every business table is scoped by tenant; the tenant comes from the JWT and is enforced by middleware on every request. A SuperAdmin panel manages tenants, plans and their expiry dates.
- **Role- and permission-based access** — 9 business roles (purchasing, distribution center, chronic patients, branch supervisor, etc.), fine-grained permissions per role, and per-user grants or revocations on top. Users are assigned to one or more branches.

**Catalog & stock**
- **Product catalog** with barcodes, tax codes, price history and supplier deals ("buy X get Y free", volume bonuses).
- **Excel import** of the catalog (ClosedXML), creating missing distributors and laboratories as it goes.
- **Per-branch stock** and a **calculated minimum stock** per product and branch, based on sales and days of coverage, with manual override.
- **Nightly POS sync** — a Hangfire job reads products and sales from each branch's SECE database (SQL Server, via Dapper) and keeps a log of every sync run.

**Purchasing**
- **Consolidated purchase needs** across all branches.
- **Purchase orders** to distributors, with lines assigned to destination branches and free units tracked.
- **Goods receipt with a barcode scanner** using the browser's camera.
- **Supplier invoices** with discounts, VAT, currency and exchange rate, optionally updating catalog costs.
- **Weekly purchasing budget** with per-supplier limits.
- **Supplier follow-ups** for items a distributor failed to deliver.

**Logistics**
- **Distribution center dispatches** from the central warehouse to branches.
- **Branch requests** for special orders, with an approval workflow.
- **Batch and expiry-date tracking**, with an expirations view driven by a configurable warning window.

**Customer-facing operations**
- **Chronic patients** — monthly medication plans, purchase history and dispatch orders to the patient's branch.
- **Special orders** for customers, with deposits and a notes timeline.
- **Laboratory loyalty programs** — registering qualifying purchases and processing the free-unit redemptions.
- **Sales trends** — product groups and trend analysis over the synced sales.
- **Real-time internal messaging** between users, pushed over SignalR.

## Tech stack

| Layer | Technology |
|---|---|
| Language | C# |
| Backend | ASP.NET Core (.NET 10), REST controllers |
| ORM | Entity Framework Core 10 (code-first, migrations) |
| Micro-ORM | Dapper — reads the external SECE POS databases |
| Database | SQL Server · SQLite for local development |
| Background jobs | Hangfire (SQL Server storage) |
| Real time | SignalR |
| Authentication | JWT bearer tokens · BCrypt password hashing |
| Excel | ClosedXML |
| Frontend | HTML, CSS and vanilla JavaScript (no framework) · QuaggaJS barcode scanner |
| Deployment | Docker · Railway |

## In numbers

| | |
|---|---|
| Database tables | **41** (13 EF Core migrations) |
| REST API endpoints | **134**, across 23 controllers |
| SignalR hubs | 1 |
| Recurring background jobs | 1 (nightly POS sync) |
| Frontend screens | 19 |
| Business roles | 9 |

Endpoints by area:

| Area | Endpoints |
|---|---|
| Platform (auth, tenants, permissions, settings, audit) | 26 |
| Catalog, stock & POS sync | 19 |
| Purchasing (needs, orders, receipt, invoices, budget, follow-ups) | 35 |
| Distribution center logistics & branch requests | 12 |
| Chronic patients & special orders | 16 |
| Lab programs, sales trends & messaging | 26 |

## Architecture

```mermaid
flowchart LR
    subgraph Client["Browser"]
        UI["HTML / CSS / vanilla JS<br/>19 screens · camera barcode scanner"]
    end

    subgraph Railway["Railway (Docker container)"]
        direction TB
        MW["JWT auth · tenant middleware<br/>roles & permissions"]
        API["ASP.NET Core REST API<br/>23 controllers · 134 endpoints"]
        SVC["Services & repositories"]
        HUB["SignalR hub<br/>/hubs/mensajes"]
        JOB["Hangfire<br/>nightly POS sync"]
        MW --> API --> SVC
    end

    DB[("SQL Server<br/>41 tables")]
    SECE[("SECE POS databases<br/>one per branch")]

    UI -- "HTTPS / JSON" --> MW
    UI <-- "WebSocket" --> HUB
    SVC -- "EF Core" --> DB
    JOB -- "Dapper (read-only)" --> SECE
    JOB -- "EF Core upserts" --> DB
    API -. "new messages" .-> HUB
```

- The API serves both the REST endpoints and the static frontend.
- Every request goes through JWT authentication and a tenant middleware, so a user only ever sees their own pharmacy group's data.
- EF Core handles the application's own database; Dapper is used only to read the external POS databases, whose schema the system does not own.
- Hangfire runs the nightly sync and stores its state in SQL Server.

## Database model

41 tables in six modules. Names are the real (Spanish) schema names; only primary keys, foreign
keys and the most important columns are shown. The same diagrams are in
[database-diagram.md](database-diagram.md).

<details>
<summary><b>1. Tenancy, users & security</b></summary>

```mermaid
erDiagram
    Tenants ||--o{ Farmacias : owns
    Tenants ||--o{ Usuarios : employs
    Tenants ||--|| ConfiguracionesSistema : "configured by"
    Tenants ||--o{ AuditoriaLogs : records
    Usuarios ||--o{ UsuarioRoles : has
    Roles ||--o{ UsuarioRoles : "assigned in"
    Usuarios ||--o{ UsuarioFarmacias : "works at"
    Farmacias ||--o{ UsuarioFarmacias : staffs
    Roles ||--o{ RolPermisos : grants
    Permisos ||--o{ RolPermisos : "granted in"
    Usuarios ||--o{ UsuarioPermisos : overrides
    Permisos ||--o{ UsuarioPermisos : "overridden in"
    Usuarios ||--o{ AuditoriaLogs : performs

    Tenants {
        int Id PK
        string Nombre
        string TipoTenant
        int Plan
        bool Activo
        datetime FechaVencimiento
    }
    Farmacias {
        int Id PK
        int TenantId FK
        string Nombre
        bool EsCedi "distribution center"
        bool EsMatriz "head office"
    }
    Usuarios {
        int Id PK
        int TenantId FK "null for SuperAdmin"
        string Nombre
        string Email UK
        string PasswordHash "BCrypt"
        bool EsSuperAdmin
    }
    Roles {
        int Id PK
        string Nombre
    }
    UsuarioRoles {
        int UsuarioId PK, FK
        int RolId PK, FK
    }
    UsuarioFarmacias {
        int UsuarioId PK, FK
        int FarmaciaId PK, FK
    }
    Permisos {
        int Id PK
        string Codigo UK
        string Modulo
    }
    RolPermisos {
        int RolId PK, FK
        int PermisoId PK, FK
    }
    UsuarioPermisos {
        int UsuarioId PK, FK
        int PermisoId PK, FK
        bool Concedido "grant or revoke"
    }
    ConfiguracionesSistema {
        int Id PK
        int TenantId FK, UK
        int DiasCobertura
        int DiasAlertaVencimiento
        bool StockMinimoAutoActivo
    }
    AuditoriaLogs {
        int Id PK
        int TenantId FK
        int UsuarioId FK
        string Accion
        string TablaAfectada
        string ValorAnterior
        string ValorNuevo
        datetime Fecha
    }
```

</details>

<details>
<summary><b>2. Catalog, stock & POS sync</b></summary>

```mermaid
erDiagram
    Productos ||--o{ ExistenciasPorFarmacia : "stocked as"
    Farmacias ||--o{ ExistenciasPorFarmacia : holds
    Productos ||--o{ StockMinimosPorFarmacia : "minimum for"
    Farmacias ||--o{ StockMinimosPorFarmacia : "minimum at"
    Productos ||--o{ HistorialPrecios : "price changes"
    Usuarios ||--o{ HistorialPrecios : "changed by"
    Laboratorios |o--o{ Productos : manufactures
    Distribuidores |o--o{ Productos : "preferred supplier"
    Farmacias ||--o{ VentasSece : "sales lines"
    Farmacias ||--o{ SyncLogs : "sync runs"

    Productos {
        int Id PK
        int TenantId FK
        string CodigoBarras
        string Nombre
        string CabYs "tax catalog code"
        decimal CostoProveedor
        decimal PrecioVenta
        decimal Iva
        int LaboratorioId FK
        int DistribuidorPrefId FK
        bool TieneEscala "buy X get Y deal"
        bool Activo
    }
    ExistenciasPorFarmacia {
        int ProductoId PK, FK
        int FarmaciaId PK, FK
        int Existencia
    }
    StockMinimosPorFarmacia {
        int ProductoId PK, FK
        int FarmaciaId PK, FK
        int StockMinimo
        int DiasCobertura
        datetime FechaCalculo
    }
    HistorialPrecios {
        int Id PK
        int ProductoId FK
        int UsuarioId FK
        decimal PrecioAnterior
        decimal PrecioNuevo
    }
    Laboratorios {
        int Id PK
        int TenantId FK
        string Nombre
    }
    Distribuidores {
        int Id PK
        int TenantId FK "null when global"
        string Nombre
        bool EsGlobal
    }
    VentasSece {
        int Id PK
        int TenantId FK
        int FarmaciaId FK
        datetime FechaFactura
        string CodigoArticulo
        int Cantidad
        decimal Monto
    }
    SyncLogs {
        int Id PK
        int TenantId FK
        int FarmaciaId FK
        datetime FechaIntento
        bool Exitosa
        int ProductosSincronizados
        int VentasSincronizadas
    }
```

</details>

<details>
<summary><b>3. Purchasing</b></summary>

```mermaid
erDiagram
    Distribuidores ||--o{ Pedidos : "ordered from"
    Pedidos ||--o{ LineasPedido : contains
    Productos ||--o{ LineasPedido : "ordered as"
    Farmacias |o--o{ LineasPedido : "destined to"
    Pedidos |o--o{ Compras : "invoiced as"
    Distribuidores |o--o{ Compras : "billed by"
    Farmacias ||--o{ Compras : receives
    Compras ||--o{ LineasCompra : contains
    Productos ||--o{ LineasCompra : "purchased as"
    Productos ||--o{ Seguimientos : "followed up"
    Distribuidores ||--o{ Seguimientos : "followed up with"
    PresupuestosSemanales ||--o{ PresupuestosProveedor : "split into"
    Distribuidores ||--o{ PresupuestosProveedor : "limited by"

    Pedidos {
        int Id PK
        int TenantId FK
        int DistribuidorId FK
        int UsuarioId FK
        string Estado
        datetime FechaCreacion
        datetime FechaRecibido
    }
    LineasPedido {
        int Id PK
        int PedidoId FK
        int ProductoId FK
        int FarmaciaDestinoId FK
        int CantidadSolicitada
        int CantidadRecibida
        int CantidadGratis
        string Estado
    }
    Compras {
        int Id PK
        int TenantId FK
        int FarmaciaId FK
        int PedidoId FK
        int DistribuidorId FK
        string NumeroDocumento "supplier invoice"
        string Moneda
        decimal TipoCambio
        decimal MontoDescuento
        decimal MontoIva
        decimal Total
        string Estado
    }
    LineasCompra {
        int Id PK
        int CompraId FK
        int ProductoId FK
        decimal Cantidad
        decimal CostoUnitario
        decimal PorcentajeDescuento
        decimal PorcentajeIva
        decimal Total
        bool ActualizarCatalogo
    }
    Seguimientos {
        int Id PK
        int TenantId FK
        int ProductoId FK
        int DistribuidorId FK
        string Estado
        datetime FechaResolucion
    }
    PresupuestosSemanales {
        int Id PK
        int TenantId FK
        decimal MontoGeneral
        bool Activo
    }
    PresupuestosProveedor {
        int Id PK
        int PresupuestoSemanalId FK
        int DistribuidorId FK
        decimal MontoLimite
    }
```

</details>

<details>
<summary><b>4. Distribution center logistics</b></summary>

```mermaid
erDiagram
    Pedidos ||--o{ DespachosCedi : "distributed by"
    Farmacias ||--o{ DespachosCedi : "ships to"
    Productos ||--o{ DespachosCedi : ships
    Pedidos ||--o{ LotesProductos : "received as"
    Productos ||--o{ LotesProductos : "batch of"
    Farmacias ||--o{ LotesProductos : stores
    Farmacias ||--o{ OrdenesPedido : requests
    Productos ||--o{ OrdenesPedido : requested
    Usuarios ||--o{ OrdenesPedido : "requested by"

    DespachosCedi {
        int Id PK
        int TenantId FK
        int PedidoId FK
        int FarmaciaDestinoId FK
        int ProductoId FK
        int CantidadAsignada
        int CantidadEnviada
        string Estado
    }
    LotesProductos {
        int Id PK
        int TenantId FK
        int FarmaciaId FK
        int ProductoId FK
        int PedidoId FK
        string NumeroLote
        date FechaVencimiento "expiry date"
        int CantidadDisponible
    }
    OrdenesPedido {
        int Id PK
        int TenantId FK
        int FarmaciaOrigenId FK
        int UsuarioSolicitaId FK
        int ProductoId FK
        int Cantidad
        string Urgencia
        string Estado "approval workflow"
    }
```

</details>

<details>
<summary><b>5. Patient services</b></summary>

```mermaid
erDiagram
    ClientesCronicos ||--o{ MedicamentosCronicos : "takes monthly"
    Productos ||--o{ MedicamentosCronicos : prescribed
    Farmacias |o--o{ MedicamentosCronicos : "assigned branch"
    ClientesCronicos ||--o{ HistorialComprasCronicos : bought
    ClientesCronicos ||--o{ OrdenesDespachosCronicos : "shipped to"
    Farmacias ||--o{ OrdenesDespachosCronicos : "delivered at"
    Encargos ||--o{ NotasEncargo : "tracked by"
    Farmacias ||--o{ Encargos : takes

    ClientesCronicos {
        int Id PK
        int TenantId FK
        string Cedula "unique per tenant"
        string Nombre
        bool Activo
    }
    MedicamentosCronicos {
        int Id PK
        int ClienteId FK
        int ProductoId FK
        int FarmaciaAsignadaId FK
        int CantidadMensual
        bool CompraEsteMes
    }
    HistorialComprasCronicos {
        int Id PK
        int ClienteId FK
        int ProductoId FK
        int FarmaciaId FK
        date Fecha
        int Cantidad
    }
    OrdenesDespachosCronicos {
        int Id PK
        int TenantId FK
        int ClienteId FK
        int ProductoId FK
        int FarmaciaDestinoId FK
        int Cantidad
        string Estado
    }
    Encargos {
        int Id PK
        int TenantId FK
        int FarmaciaId FK
        int UsuarioRegistroId FK
        string ProductoNombre
        int Cantidad
        string Estado
        decimal MontoAdelanto "deposit"
    }
    NotasEncargo {
        int Id PK
        int EncargoId FK
        int UsuarioId FK
        string Tipo
        string Texto
    }
```

</details>

<details>
<summary><b>6. Lab programs, sales trends & messaging</b></summary>

```mermaid
erDiagram
    Laboratorios ||--o{ MedicamentosCanjes : sponsors
    Productos ||--o{ MedicamentosCanjes : "eligible product"
    MedicamentosCanjes ||--o{ RegistrosCanjes : "qualifying purchases"
    MedicamentosCanjes ||--o{ TramitesCanjes : "redemptions"
    TramitesCanjes |o--o{ RegistrosCanjes : redeems
    GruposTendencia ||--o{ GruposTendenciaProductos : contains
    Productos ||--o{ GruposTendenciaProductos : "grouped in"
    Usuarios ||--o{ Mensajes : sends
    Usuarios ||--o{ Mensajes : receives

    MedicamentosCanjes {
        int Id PK
        int TenantId FK
        int LaboratorioId FK
        int ProductoId FK
        int CompraX "buy X"
        int RegaliaY "get Y free"
        date FechaInicio
        date FechaFin
    }
    RegistrosCanjes {
        int Id PK
        int TenantId FK
        int MedicamentoCanjeId FK
        int TramiteCanjeId FK
        int RegistradoPorId FK
        string NumeroFactura
        int Cantidad
        string Estado
    }
    TramitesCanjes {
        int Id PK
        int TenantId FK
        int MedicamentoCanjeId FK
        int UsuarioId FK
        date FechaTramite
        int CantidadRegalias
        string Estado
    }
    GruposTendencia {
        int Id PK
        int TenantId FK
        int UsuarioCreadorId FK
        string Nombre
    }
    GruposTendenciaProductos {
        int Id PK
        int GrupoId FK
        int ProductoId FK
    }
    Mensajes {
        int Id PK
        int TenantId FK
        int RemitenteId FK
        int DestinatarioId FK
        string Texto
        bool Leido
        bool EsAutomatico "system notification"
    }
```

</details>

## Screenshots

All screenshots were taken from a local instance filled with made-up demo data (fictional pharmacy group, branches, suppliers and laboratories). The interface is in Spanish.

| | |
|---|---|
| **Consolidated purchase needs** (landing screen) — stock vs. minimum per branch, suggested quantities and distribution<br/>![Consolidated purchase needs](screenshots/01-consolidated.png) | **Product catalog & stock alerts**<br/>![Products](screenshots/02-products.png) |
| **Purchase orders by distributor**<br/>![Purchase orders](screenshots/03-purchase-orders.png) | **Expiring batches** — critical, urgent and upcoming<br/>![Expirations](screenshots/04-expirations.png) |
| **Supplier invoices**<br/>![Purchases](screenshots/05-purchases.png) | **Purchase order detail** — requested, received and free units<br/>![Purchase order detail](screenshots/06-purchase-order-detail.png) |

## About

Built by **Dagoberto González Sánchez**, Systems Engineering student.

- LinkedIn: [linkedin.com/in/dagoberto-gonzalez](https://www.linkedin.com/in/dagoberto-gonzalez)
- GitHub: [github.com/dagoberto-gonzalez](https://github.com/dagoberto-gonzalez)

Source code is private; code walkthrough available on request.
