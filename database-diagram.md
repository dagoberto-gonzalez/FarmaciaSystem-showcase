# FarmaciaSystem — Database model

41 tables, generated from the EF Core entities and their relationships. Table and column names are
the real (Spanish) schema names; each diagram shows primary keys, foreign keys and the most
important columns only. Tables owned by another module appear as plain boxes (no columns) where a
relationship crosses modules.

Almost every business table carries a `TenantId`: one database serves several pharmacy groups, and
the API scopes every query to the tenant in the caller's token.

| Module | Tables |
|---|---|
| 1. Tenancy, users & security | 11 |
| 2. Catalog, stock & POS sync | 8 |
| 3. Purchasing | 7 |
| 4. Distribution center logistics | 3 |
| 5. Patient services (chronic patients & special orders) | 6 |
| 6. Lab programs, sales trends & messaging | 6 |
| **Total** | **41** |

## 1. Tenancy, users & security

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

## 2. Catalog, stock & POS sync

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

## 3. Purchasing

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

## 4. Distribution center logistics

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

## 5. Patient services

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

## 6. Lab programs, sales trends & messaging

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
