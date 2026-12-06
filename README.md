# Solución de Inteligencia de Negocios BikeStores

**Proyecto 3 – Bases de Datos 2**

Solución de Inteligencia de Negocios sobre la base de datos de ejemplo **BikeStores** de SQL Server, enfocada en las ventas e inventario de la empresa. Toda la solución usa productos Microsoft: un **ETL en SSIS** carga un **Data Warehouse** en SQL Server, un **job de SQL Server Agent** lo ejecuta todos los días, un **cubo en SSAS** permite analizar los datos y dos **dashboards en Power BI** muestran las ventas y el inventario.

---

## Estado Proyecto

Terminado 100%

---

| Entregable | Valor | Estado |
|------------|-------|--------|
| Transformaciones (ETL) | 30 | Terminado |
| Orquestador | 20 | Terminado |
| Modelado del DW | 30 | Terminado |
| Dashboard de Ventas | 10 | Terminado |
| Dashboard de Inventario | 10 | Terminado |
| Cubo SSAS | — | Terminado |

---

## Integrantes

| Nombre | Carné |
|--------|-------|
| Poll Garro Vargas | 2024129001 |
| Angelo Piedra Castro | 2024101262 |

---

## Contenido

1. [Arquitectura](#arquitectura)
2. [Tecnologías utilizadas](#tecnologías-utilizadas)
3. [Estructura del repositorio](#estructura-del-repositorio)
4. [Instalación y ejecución](#instalación-y-ejecución)
5. [Objetivos alcanzados](#objetivos-alcanzados)
6. [Evidencias](#evidencias)
7. [Objetivos no alcanzados y decisiones](#objetivos-no-alcanzados-y-decisiones)
8. [Referencia del Data Warehouse](#referencia-del-data-warehouse)

---

## Arquitectura

```
                         ┌──────────────────────┐
                         │  SQL Server Agent    │
                         │  Job diario 2:00 a.m.│
                         └──────────┬───────────┘
                                    │ ejecuta
                                    ▼
┌──────────────────┐   lee   ┌──────────────────┐  carga  ┌──────────────────┐
│  BikeStores      │ ──────► │  SSIS            │ ──────► │  BikeStoresDW    │
│  (transaccional) │         │  Maestro.dtsx    │         │  (Data Warehouse)│
└──────────────────┘         └──────────────────┘         └────────┬─────────┘
                                                                   │
                                          ┌────────────────────────┴─────────┐
                                          ▼                                  ▼
                                ┌──────────────────┐               ┌──────────────────┐
                                │  SSAS            │               │  Power BI        │
                                │  Cubo BikeStores │               │  Dashboards de   │
                                │                  │               │  Ventas e        │
                                │                  │               │  Inventario      │
                                └──────────────────┘               └──────────────────┘
```

- **BikeStores:** base de datos de origen, con las ventas, productos, clientes, empleados, tiendas e inventario.
- **SSIS:** el paquete `Maestro.dtsx` extrae los datos de BikeStores, los transforma (nombres completos, montos, estados en texto, llaves de fecha) y los carga en el Data Warehouse. Se puede ejecutar varias veces sin duplicar datos.
- **SQL Server Agent:** el job `ETL BikeStoresDW` ejecuta el paquete desde el catálogo SSISDB todos los días a las 2:00 a. m.
- **BikeStoresDW:** modelo estrella con 2 tablas de hechos y 6 dimensiones.
- **SSAS:** el cubo `BikeStores` lee el Data Warehouse y organiza las medidas por dimensiones y jerarquías.
- **Power BI:** los dashboards consultan directamente el Data Warehouse, como pide el enunciado.

---

## Tecnologías utilizadas

| Capa | Tecnología |
|------|-----------|
| Base de datos de origen | SQL Server – BikeStores |
| Data Warehouse | SQL Server 2025 (Developer Edition) |
| ETL | SQL Server Integration Services (SSIS) |
| Orquestador | SQL Server Agent + catálogo SSISDB |
| Cubo | SQL Server Analysis Services (SSAS), modo multidimensional |
| Dashboards | Power BI Desktop |
| Herramientas | Visual Studio (extensiones de SSIS y Analysis Services), SQL Server Management Studio |

---

## Estructura del repositorio

```
├── ssis/
│   └── BikeStoresETL/                   # Proyecto de Integration Services
│       ├── BikeStoresETL.slnx           # Solución para abrir en Visual Studio
│       ├── Maestro.dtsx                 # Paquete ETL: crea el DW y carga dimensiones y hechos
│       ├── localhost.BikeStores.conmgr  # Conexión a la base de origen
│       └── localhost.BikeStoresDW.conmgr# Conexión al Data Warehouse
├── ssas/
│   └── BikeStoresCubo/                  # Proyecto de Analysis Services
│       ├── BikeStoresCubo.sln           # Solución para abrir en Visual Studio
│       ├── BikeStoresDW.ds              # Origen de datos (BikeStoresDW)
│       ├── BikeStoresDW.dsv             # Vista del origen de datos
│       ├── BikeStores.cube              # Cubo con sus grupos de medidas
│       └── *.dim                        # Dimensiones: Cliente, Empleado, Fecha, Orden, Producto, Tienda
├── sql/
│   ├── orquestador/
│   │   ├── 01_crear_job_etl.sql         # Crea el job de SQL Server Agent
│   │   └── 02_verificar_etl.sql         # Consultas para revisar el job y la carga
│   └── cubo/
│       └── 01_permiso_ssas_dw.sql       # Permiso de lectura de SSAS sobre el DW
├── powerbi/
│   ├── BikeStores.pbix                  # Dashboards de Ventas e Inventario
│   └── tema/
│       └── BikeStores-tema.json         # Tema de colores y formato de los dashboards
└── docs/
    └── img/                             # Capturas de la sección Evidencias
```

---

## Instalación y ejecución

### Requisitos

- SQL Server 2025 (edición Developer o Enterprise) con Integration Services, SQL Server Agent y Analysis Services en modo multidimensional. El proyecto SSIS está configurado para SQL Server 2025 (`TargetServerVersion`); para publicarlo en una versión anterior hay que cambiar esa propiedad en las propiedades del proyecto antes del Deploy.
- Visual Studio 2022 con las extensiones *SQL Server Integration Services Projects* y *Microsoft Analysis Services Projects*
- SQL Server Management Studio (SSMS)
- Power BI Desktop
- Base de datos BikeStores ([descarga](https://www.sqlservertutorial.net/getting-started/sql-server-sample-database/))

### 1. Base de origen y Data Warehouse

1. Crear la base **BikeStores** con los scripts de la página de descarga (creación de tablas y carga de datos).
2. Crear la base vacía del Data Warehouse:

```sql
CREATE DATABASE BikeStoresDW;
```

El paquete ETL crea las tablas la primera vez que se ejecuta.

### 2. ETL

1. Abrir `ssis/BikeStoresETL/BikeStoresETL.slnx` en Visual Studio. El formato `.slnx` requiere Visual Studio 2022 17.14 o superior; en versiones anteriores, abrir directamente `ssis/BikeStoresETL/BikeStoresETL.dtproj` (**Archivo → Abrir → Proyecto o solución**).
2. Revisar que las conexiones `localhost.BikeStores` y `localhost.BikeStoresDW` apunten al servidor correcto.
3. Ejecutar `Maestro.dtsx` para hacer la primera carga.

### 3. Publicar el ETL y crear el orquestador

1. En SSMS, crear el catálogo: **Integration Services Catalogs → clic derecho → Create Catalog**.
2. Dentro del catálogo, crear la carpeta **BikeStores**.
3. En Visual Studio, clic derecho sobre el proyecto **BikeStoresETL → Deploy** y publicarlo en `\SSISDB\BikeStores`.
4. Iniciar el servicio **SQL Server Agent**.
5. Ejecutar `sql/orquestador/01_crear_job_etl.sql` en SSMS. Crea el job `ETL BikeStoresDW`, que corre todos los días a las 2:00 a. m.
6. Para ejecutarlo de inmediato:

```sql
EXEC msdb.dbo.sp_start_job @job_name = N'ETL BikeStoresDW';
```

7. Para revisar el resultado, ejecutar `sql/orquestador/02_verificar_etl.sql`. Muestra el historial del job, las ejecuciones en SSISDB, los errores si los hubo y compara la cantidad de filas del origen con las del DW.

### 4. Cubo

1. Ejecutar `sql/cubo/01_permiso_ssas_dw.sql` en SSMS. Le da a la cuenta del servicio de Analysis Services permiso de solo lectura sobre el DW.
2. Abrir `ssas/BikeStoresCubo/BikeStoresCubo.sln` en Visual Studio.
3. Clic derecho sobre el proyecto → **Deploy**. Esto publica y procesa el cubo en el servidor de Analysis Services.

### 5. Dashboards

1. Abrir `powerbi/BikeStores.pbix` en Power BI Desktop.
2. Si el servidor no es `localhost`, cambiarlo en **Transform data → Data source settings**.
3. Presionar **Refresh** para cargar los datos más recientes del DW.

---

## Objetivos alcanzados

### Modelado del Data Warehouse

Modelo estrella en la base **BikeStoresDW**. La unidad mínima de tiempo es el día.

| Tabla | Tipo | Descripción |
|-------|------|-------------|
| `FactVentas` | Hechos | Una fila por línea de orden: cantidad, precio, descuento y montos |
| `FactInventario` | Hechos | Stock de cada producto en cada tienda, una foto por día |
| `DimFecha` | Dimensión | Un registro por día (2016–2026). La fila `-1` representa "Sin fecha" |
| `DimCliente` | **SCD Tipo 2** | Guarda el historial de cambios de dirección del cliente |
| `DimProducto` | **SCD Tipo 2** | Guarda el historial de cambios de precio del producto |
| `DimTienda` | SCD Tipo 1 | Sucursales |
| `DimEmpleado` | SCD Tipo 1 | Empleados, con su tienda y su jefe |
| `DimOrden` | SCD Tipo 1 | Órdenes, con su estado en texto |

- **Nombre completo:** en `DimCliente` y `DimEmpleado` el nombre y los apellidos se unen en una sola columna `NombreCompleto`, con el formato "nombre apellidos" (por ejemplo, *Pedro Pérez Palacios*).
- **Fechas de la orden:** `FactVentas` tiene tres llaves hacia `DimFecha`: fecha de emisión de la orden, fecha requerida y fecha de envío.
- **Dimensiones SCD2:** cada versión tiene `FechaInicio`, `FechaFin` y `EsActual`. Cuando cambia un atributo histórico, la versión anterior se cierra y se agrega una nueva.
- **Desnormalización:** `DimProducto` incluye la marca y la categoría, y `DimEmpleado` incluye el nombre de la tienda y del jefe, para no tener que unir más tablas al consultar.

### Transformaciones (ETL)

El paquete `Maestro.dtsx` se ejecuta en este orden:

1. **Crear tablas DW:** crea las tablas solo si no existen, así no se pierde el historial.
2. **Poblar DimFecha:** inserta los días que falten, con nombres de mes y día en español.
3. **Dimensiones SCD1:** Tienda, Empleado y Orden. Inserta los registros nuevos y actualiza los que cambiaron.
4. **Dimensiones SCD2:** Cliente y Producto, con el componente *Slowly Changing Dimension*.
5. **FactVentas:** calcula los montos, busca la llave de cada dimensión y carga solo las líneas que todavía no están en el DW.
6. **Limpiar inventario de hoy:** borra la foto del inventario del día, por si el paquete se ejecuta más de una vez el mismo día.
7. **FactInventario:** carga el stock actual de cada producto en cada tienda.

Los flujos de datos tienen `DelayValidation = True`: se validan justo antes de ejecutarse, cuando las tablas ya existen. Así el paquete funciona la primera vez, con el DW vacío.

Transformaciones principales:

| Dato | Transformación |
|------|----------------|
| Nombre de clientes y empleados | `first_name + ' ' + last_name` |
| Estado de la orden | Código numérico convertido a texto: Pendiente, En proceso, Rechazada, Completada |
| Monto bruto | `Cantidad × PrecioUnitario` |
| Monto de descuento | `Cantidad × PrecioUnitario × PorcentajeDescuento` |
| Monto neto | `Cantidad × PrecioUnitario × (1 − PorcentajeDescuento)` |
| Fechas | Convertidas a llave `AAAAMMDD`. Las órdenes sin enviar usan `-1` ("Sin fecha") |
| Marca y categoría | Unidas a `DimProducto` desde sus tablas de origen |

### Orquestador

- `sql/orquestador/01_crear_job_etl.sql` crea el job `ETL BikeStoresDW` en SQL Server Agent.
- El job ejecuta `Maestro.dtsx` desde el catálogo `\SSISDB\BikeStores\BikeStoresETL`, todos los días a las 2:00 a. m.
- Antes de crearlo, el script revisa que el paquete esté publicado en SSISDB. Si el job ya existe, no lo vuelve a crear, para no perder su historial.
- `sql/orquestador/02_verificar_etl.sql` muestra el horario del job, sus últimas ejecuciones, los errores del paquete y compara las filas del origen con las del DW.

### Cubo (SSAS)

| Dimensión | Jerarquías |
|-----------|-----------|
| Fecha (orden, requerida, envío e inventario) | Calendario: Año → Trimestre → Mes → Fecha |
| Producto | Por Categoria: Categoria → Producto. Por Marca: Marca → Producto |
| Cliente | Geografia: Estado → Ciudad → Cliente |
| Tienda | Geografia Tienda: Estado → Ciudad → Tienda |
| Empleado | Por Tienda: Tienda → Empleado |
| Orden | Por Estado: Estado Orden → Orden |

| Grupo de medidas | Medidas |
|------------------|---------|
| Ventas | Cantidad, Monto Bruto, Monto Descuento, Monto Neto |
| Facturas | Cantidad Facturas (conteo de órdenes distintas) |
| Inventario | Stock (último valor disponible en el período) |

Las particiones usan almacenamiento **MOLAP**.

### Dashboards (Power BI)

Los dos dashboards están en `powerbi/BikeStores.pbix` y se conectan directamente a **BikeStoresDW**.

**Diseño:** las dos páginas miden 1920×1080 y comparten el mismo formato:

- Encabezado con el título de la página, su descripción y botones para cambiar entre Ventas e Inventario.
- Visuales organizados en una cuadrícula: filtros arriba, luego los totales generales, los gráficos y las tablas de detalle.
- Tema propio (`powerbi/tema/BikeStores-tema.json`) con la paleta de colores, los fondos, bordes y sombras de los visuales y el formato de las tablas. Se aplica en **Design → Themes → Browse for themes**.

#### Dashboard de Ventas

- **Filtros:** rango de fechas (inicio y fin), cliente (lista con búsqueda) y marca.
- **Totales generales:** Total Vendido, Unidades Vendidas, Facturas Emitidas y Total Descuentos.
- **Tendencia de ventas por mes:** total vendido por mes según la fecha de la orden; al pasar el mouse muestra también las facturas y unidades del mes.
- **Gráficos de columnas y línea:** total vendido (columnas) y unidades (línea) por categoría y por tienda.
- **Ventas por empleado:** barras horizontales con el total vendido de cada empleado.
- **Tablas:** ventas y unidades por producto y por cliente, ordenadas de mayor a menor, con fila de total general.

#### Dashboard de Inventario

- **Filtros:** sucursal y categoría.
- **Totales generales:** Stock Total, Valor del Inventario (stock × precio de lista), Productos con Stock y Agotados (combinaciones producto-tienda con stock 0).
- **Gráficos:** stock por categoría (barras), por marca (columnas) y por tienda (anillo con el porcentaje de cada sucursal).
- **Matriz:** stock de cada categoría en cada tienda, con totales por fila y por columna.
- **Detalle de stock por producto:** producto, marca, categoría y stock, ordenado de mayor a menor.

#### Medidas

| Medida | Fórmula (DAX) |
|--------|---------------|
| Total Vendido | `SUM(FactVentas[MontoNeto])` |
| Unidades Vendidas | `SUM(FactVentas[Cantidad])` |
| Total Descuentos | `SUM(FactVentas[MontoDescuento])` |
| Facturas Emitidas | `DISTINCTCOUNT(FactVentas[OrderID])` |
| Stock | Suma de `FactInventario[Cantidad]` solo en la fecha de carga más reciente |
| Valor Inventario | Suma de `Cantidad × DimProducto[PrecioLista]` en la fecha de carga más reciente |
| Productos en Stock | Productos distintos con `Cantidad > 0` en la fecha de carga más reciente |
| Productos Agotados | Filas con `Cantidad = 0` (producto-tienda) en la fecha de carga más reciente |

Las medidas de inventario usan la fecha de carga más reciente por la misma razón que `Stock`: el ETL guarda una foto por día y sumar todas las fotos contaría el stock varias veces.

El modelo también tiene la columna calculada `DimFecha[AnioMes]` (`FORMAT(DimFecha[Fecha], "yyyy-MM")`), que es el eje de la tendencia mensual. Como el texto `AAAA-MM` se ordena igual que las fechas, los meses aparecen en orden cronológico.

---

## Evidencias

Capturas tomadas en el servidor del proyecto (SQL Server 2025 Developer) con la solución publicada y funcionando.

### 1. El orquestador ejecuta el ETL todos los días

![Historial del job ETL BikeStoresDW](docs/img/01-job-agent.png)

Historial del job `ETL BikeStoresDW` en SQL Server Agent. Las ejecuciones del 29/11, 1/12, 2/12 y 3/12 empezaron a las 2:00 a. m. porque las lanzó el horario del job, sin intervención manual. Todas terminaron con éxito.

### 2. El paquete se ejecuta desde el catálogo SSISDB

![Ejecuciones de Maestro.dtsx en SSISDB](docs/img/02-ssisdb-ejecuciones.png)

Reporte *Todas las ejecuciones* del catálogo SSISDB (última semana): `Maestro.dtsx` del proyecto `BikeStoresETL`, carpeta `BikeStores`, con 4 ejecuciones correctas y 0 errores, entre 8 y 48 segundos cada una.

### 3. El Data Warehouse cuadra con el origen

![Resultado de 02_verificar_etl.sql](docs/img/03-verificacion-etl.png)

Resultado de `sql/orquestador/02_verificar_etl.sql`:

- Las 8 tablas del DW tienen datos. Hay 1615 órdenes, 1445 clientes y 321 productos, igual que en BikeStores.
- **Líneas de orden:** 4722 en el origen y 4722 en `FactVentas`. El ETL se ejecutó varias veces y no duplicó ninguna venta.
- **Registros de stock:** 939 en el origen y 5634 en `FactInventario`. No es un descuadre: el DW guarda una foto del inventario por día, y al momento de la captura había 6 fotos (6 × 939 = 5634). Las medidas de stock usan solo la foto más reciente.

### 4. Modelo estrella del Data Warehouse

![Modelo del Data Warehouse](docs/img/04-modelo-dw.png)

Vista del origen de datos del cubo con las 8 tablas de `BikeStoresDW` y sus 11 relaciones. `FactVentas` se relaciona con las 6 dimensiones y tiene 3 relaciones con `DimFecha` (fecha de la orden, requerida y de envío). `FactInventario` se relaciona con Producto, Tienda y Fecha.

### 5. El cubo está publicado y procesado

![Consulta al cubo BikeStores](docs/img/05-cubo.png)

Consulta al cubo `BikeStores` en Analysis Services, por año de la orden. Los valores coinciden con el Data Warehouse: 635, 688 y 292 facturas, que suman 1615, y el monto bruto suma 8.578.988,88. El explorador de SSMS muestra los valores sin el formato de moneda del cubo, por eso aparecen los decimales completos.

### 6. Dashboard de Ventas

![Dashboard de Ventas](docs/img/06-dashboard-ventas.png)

Totales generales, tendencia mensual, ventas por categoría, tienda y empleado, y las tablas por producto y por cliente. Los filtros de rango de fechas, cliente y marca afectan a toda la página.

### 7. Dashboard de Inventario

![Dashboard de Inventario](docs/img/07-dashboard-inventario.png)

Stock total, valor del inventario, productos con stock y agotados; stock por categoría, marca y tienda; la matriz categoría × tienda y el detalle por producto. Los filtros de tienda y categoría afectan a toda la página.

---

## Objetivos no alcanzados y decisiones

- **Inventario como tabla de hechos:** el enunciado habla de una "dimensión de inventario". El inventario se modeló como `FactInventario` porque guarda una cantidad (el stock) que se suma y se analiza por producto, tienda y fecha. Eso es una tabla de hechos, no una dimensión. Las dimensiones que lo describen son Producto, Tienda y Fecha.
- **Foto diaria del inventario:** BikeStores solo guarda el stock actual, sin historial. Por eso el ETL guarda una foto por día en `FactInventario`. Como sumar varias fotos contaría el mismo stock más de una vez, la medida `Stock` de Power BI toma solo la foto más reciente, y en el cubo la medida usa *LastNonEmpty*.
- **Facturas emitidas:** BikeStores no tiene una tabla de facturas. Cada orden se considera una factura, así que la cantidad de facturas es la cantidad de órdenes distintas.
- **Órdenes sin enviar:** las órdenes que todavía no tienen fecha de envío apuntan a la fila `-1` ("Sin fecha") de `DimFecha`, para no perder la venta.
- **Versión de las dimensiones SCD2 en las ventas:** cada venta se une con la versión vigente del cliente y del producto al momento de cargarla. Las ventas históricas de BikeStores (2016–2018) son anteriores a la primera carga, así que todas usan la primera versión.
- **Medida Stock del cubo:** el tipo de agregación *LastNonEmpty* solo está disponible en las ediciones Enterprise y Developer de Analysis Services.
- **Tarjetas de Power BI:** las tarjetas redondean los números (por ejemplo, 1,615 facturas aparecía como "2K"). Para mostrar el valor exacto se crearon las medidas `Unidades Vendidas (texto)`, `Facturas Emitidas (texto)`, `Stock (texto)`, `Productos en Stock (texto)` y `Productos Agotados (texto)`, que devuelven el número ya formateado.
- **Rango de DimFecha:** el calendario se genera del 2016 al 2026. Hay que ampliarlo antes de 2027 para que la carga diaria del inventario siga encontrando la fecha del día.

---

## Referencia del Data Warehouse

### FactVentas

| Columna | Descripción |
|---------|-------------|
| `VentaKey` | Llave de la fila |
| `OrdenKey`, `ClienteKey`, `ProductoKey`, `TiendaKey`, `EmpleadoKey` | Llaves hacia las dimensiones |
| `FechaOrdenKey`, `FechaRequeridaKey`, `FechaEnvioKey` | Llaves hacia `DimFecha` |
| `OrderID`, `ItemID` | Identificadores de la orden y la línea en BikeStores |
| `Cantidad` | Unidades vendidas |
| `PrecioUnitario` | Precio de lista de la línea |
| `PorcentajeDescuento` | Descuento aplicado (0 a 1) |
| `MontoBruto`, `MontoDescuento`, `MontoNeto` | Montos calculados por el ETL |

### FactInventario

| Columna | Descripción |
|---------|-------------|
| `InventarioKey` | Llave de la fila |
| `ProductoKey`, `TiendaKey` | Llaves hacia las dimensiones |
| `FechaCargaKey` | Día en que se tomó la foto del inventario |
| `Cantidad` | Unidades en stock |

### Dimensiones

| Tabla | Columnas principales |
|-------|----------------------|
| `DimFecha` | `FechaKey` (AAAAMMDD), `Fecha`, `Dia`, `Mes`, `NombreMes`, `Trimestre`, `Anio`, `DiaSemana`, `NombreDia`, `EsFinDeSemana` |
| `DimCliente` | `ClienteKey`, `CustomerID`, `NombreCompleto`, `Email`, `Telefono`, `Calle`, `Ciudad`, `Estado`, `CodigoPostal`, `FechaInicio`, `FechaFin`, `EsActual` |
| `DimProducto` | `ProductoKey`, `ProductID`, `NombreProducto`, `Marca`, `Categoria`, `AnioModelo`, `PrecioLista`, `FechaInicio`, `FechaFin`, `EsActual` |
| `DimTienda` | `TiendaKey`, `StoreID`, `NombreTienda`, `Telefono`, `Email`, `Calle`, `Ciudad`, `Estado`, `CodigoPostal` |
| `DimEmpleado` | `EmpleadoKey`, `StaffID`, `NombreCompleto`, `Email`, `Telefono`, `Activo`, `NombreTienda`, `NombreJefe` |
| `DimOrden` | `OrdenKey`, `OrderID`, `CodigoEstado`, `EstadoOrden` |
