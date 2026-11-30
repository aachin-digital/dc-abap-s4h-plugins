---
name: abap-s4h-entregables
description: Estructura de carpetas y archivos del código ABAP por tipo RICEF en SAP S/4HANA (reports, interfaces, cargas, ampliaciones, formularios, CDS/RAP), plantilla del documento de configuración (CONFIG), convención de descripción de órdenes de transporte (OT workbench/customizing de 60 caracteres "[DC] ID Descripción (WB)....001") e instrucciones de transporte y activación post-transporte. Usar al entregar código ABAP de un requerimiento, al preparar su configuración y transporte, o al crear, nombrar o revisar una orden de transporte (OT).
---

# Entregables de desarrollo ABAP — S/4HANA

Todos los entregables de un requerimiento viven en `docs/[ID-REQUERIMIENTO]/`. El código va en la subcarpeta `Code/`.
El `[ID-REQUERIMIENTO]` (ej. `PRODAC-SD003`) llega en el pedido. Si el proyecto define otra ruta, usar la del proyecto.

Nombres de objetos y extensiones de archivo: skill `abap-s4h-nomenclatura` (§10).

## 1. Estructura de `Code/` por tipo RICEF

### Report (R)
```
docs/[ID]/Code/
  ├── zdc[mod]_[nombre].abap          → Programa principal (cabecera + REPORT + INCLUDEs)
  ├── zdc[mod]_[nombre]_top.abap      → Tipos y estructura gs_selec
  ├── zdc[mod]_[nombre]_def.abap      → Definición de clases
  ├── zdc[mod]_[nombre]_imp.abap      → Implementación de clases
  ├── zdc[mod]_[nombre]_sel.abap      → Pantalla de selección
  ├── zdc[mod]_[nombre]_mai.abap      → Eventos
  ├── zdc[mod]_[nombre]_f01.abap      → Stub vacío
  └── zdc[mod]_[nombre]_txt.abap      → Catálogo de textos
```

### Interface (I)
```
docs/[ID]/Code/
  ├── zcl_dc[mod]_[nombre].abap       → Clase de procesamiento
  ├── zdc[mod]_fm_[nombre].abap       → Módulo de funciones RFC (si aplica)
  ├── zi_dc[mod]_[nombre].ddls.asddls → CDS de exposición (si aplica)
  ├── zui_dc[mod]_[nombre].srvd.srvdsrv / zapi_… → Service definition OData (si aplica)
  └── zdc[mod]_idoc_[nombre].abap     → Procesamiento IDoc (si aplica)
```

### Conversion (C)
```
docs/[ID]/Code/
  ├── zdc[mod]_conv_[nombre].abap        → Programa principal + includes (_TOP … _TXT, igual que R)
  ├── zdc[mod]_conv_[nombre]_tmpl.md     → Descripción de la plantilla de carga (columnas, formato)
  └── zdc[mod]_conv_[nombre]_map.md      → Mapeo campo origen → campo SAP / parámetro BAPI
```
Antes de programar una carga, confirmar que el **Migration Cockpit** (LTMC / *Migrate Your Data*) no cubre el objeto.

### Enhancement (E)
```
docs/[ID]/Code/
  ├── zcl_dc[mod]_badi_[nombre].abap  → Clase de implementación de BAdI
  ├── zcl_dc[mod]_[nombre].abap       → Lógica reutilizable llamada desde la BAdI
  └── zei_dc[mod]_[nombre].md         → Enhancement implementation: spot, BAdI, filtros y activación
```
No se usan user exits (SMOD/CMOD) ni enhancement points implícitos en desarrollos nuevos, salvo que no exista BAdI y el arquitecto lo apruebe.

### Form (F)
```
docs/[ID]/Code/
  ├── zdc[mod]_afi_[nombre].md        → Interfaz del formulario Adobe (parámetros, código de inicialización)
  ├── zdc[mod]_af_[nombre]_layout.md  → Descripción del layout (secciones, campos, condiciones)
  └── zcl_dc[mod]_[nombre]_out.abap   → Clase/programa de impresión o lógica de Output Management
```

### CDS / RAP (aplicaciones Fiori y APIs)
```
docs/[ID]/Code/
  ├── zdc[mod]_[obj]_h.md / _i.md            → Tablas persistentes (fuente DDL); las draft se generan por quick fix
  ├── zs_dc[mod]_[obj]_h_x.md / _i_x.md       → Estructuras de control (solo unmanaged)
  ├── ezdc[mod]_[obj].md                      → Objeto de bloqueo (solo unmanaged)
  ├── zr_dc[mod]_[obj]_h.ddls.asddls          → CDS root
  ├── zr_dc[mod]_[obj]_i.ddls.asddls          → CDS hija
  ├── zr_dc[mod]_[obj]_h.bdef.asbdef          → Behavior definition
  ├── zbp_r_dc[mod]_[obj]_h.abap              → Behavior pool (clase global + locals_imp)
  ├── zcl_dc[mod]_[obj]_buffer.abap           → Clase buffer (solo unmanaged)
  ├── za_dc[mod]_[obj]_[accion].ddls.asddls   → Entidad abstracta (si hay acción con parámetros)
  ├── zc_dc[mod]_[obj]_h.ddls.asddls / _i     → Projections
  ├── zc_dc[mod]_[obj]_h.bdef.asbdef          → Behavior projection
  ├── zc_dc[mod]_[obj]_h.ddlx.asddlxs / _i    → Metadata extensions (UI)
  ├── zui_dc[mod]_[obj].srvd.srvdsrv          → Service definition
  ├── zui_dc[mod]_[obj]_o4.md                 → Service binding (tipo, versión OData, publicación)
  └── zdc_[mod]_mensajes.md                   → Mensajes a crear en la clase ZDC_[MOD]
```
Detalle y plantillas: skills `abap-s4h-rap-managed` y `abap-s4h-rap-unmanaged`.

## 2. Entrega del código

Para cada archivo:
1. Código completo y que compile; nunca pseudocódigo.
2. Comentarios en la lógica compleja, con referencia a la regla de negocio (`" RN-003`).
3. Objetos SAP no confirmados marcados con `TODO` / `PENDIENTE` (regla de verificación de `abap-s4h-estandares`).
4. Al final, una tabla con todos los objetos creados: nombre, tipo, paquete y nivel de clean core.

## 3. Documento de configuración

**Ruta:** `docs/[ID]/CONFIG-[ID]-configuracion.md`

```markdown
## Pasos de Configuración

### Paso 1: [Título]
- **Transacción / App**: [SPRO / SM30 / SE93 / SE41 / app Fiori]
- **Ruta IMG**: [ruta completa si aplica]
- **Vista/Tabla**: [nombre]
- **Acción**: [Crear/Modificar entrada]
- **Valores**:
  | Campo | Valor | Descripción |
  |-------|-------|-------------|
  | [campo1] | [valor1] | [desc] |
```

Incluir siempre lo que el código necesita y no se transporta solo: transacción (SE93), status GUI (SE41), elementos de texto (si se crean a mano), objeto de log (SLG0), variantes y jobs (SM36).

## 4. Instrucciones de transporte

### 4.1 Descripción de la orden de transporte (OT)

Toda OT lleva una descripción de **exactamente 60 caracteres**, el máximo del texto de la orden (`E07T-AS4TEXT`):

```
[DC] <ID> <Descripción> (<WB|CU>)<relleno con puntos><NNN>
└────────────── texto base: hasta 57 caracteres ──────────────┘└3┘ = 60
```

| Elemento | Regla |
|---|---|
| Prefijo | `[DC] ` fijo (con el espacio). |
| ID | Código del requerimiento: `PP011`, `LOC01B`, rangos `PP015-PP016`. `FIXXX` si aún no tiene número. Se omite en OTs transversales que no pertenecen a un requerimiento (paquetes, herramientas, configuración técnica). |
| Descripción | Nombre del requerimiento según la especificación. La WB y la CU del mismo requerimiento usan el mismo texto salvo que el contenido sea distinto (ej. MM031: programa y formulario en WB, app Fiori en CU). |
| Tipo | `(WB)` orden workbench, `(CU)` orden customizing. Siempre con un espacio antes. |
| Relleno | Puntos `.` pegados al `)` hasta completar 57 caracteres. Sin espacios entre `)` y los puntos. Si el texto base mide 57, no lleva puntos. |
| Correlativo | Tres dígitos: `001` para la primera OT del requerimiento y tipo. `002`, `003`… para las siguientes del mismo requerimiento y tipo (ej. una segunda entrega después de liberar la primera). WB y CU numeran por separado. |

Construcción: `texto_base.ljust(57, '.') + f'{n:03}'` (Python) o `$base.PadRight(57,'.') + '{0:D3}' -f $n` (PowerShell). Contar los caracteres antes de crear la OT: las tildes cuentan como un carácter.

**Si el texto base pasa de 57 caracteres**, abreviar la descripción y mantener intactos el prefijo, el ID y el tipo: quitar artículos y preposiciones ("de", "la"), usar abreviaturas habituales (`Rep.`, `Config`, `Prod.`, `Cta.`). Nunca cortar el `(WB)`/`(CU)` ni el correlativo.

Ejemplos correctos:
```
[DC] PP011 Control de producción y consumo turno (WB)....001
[DC] PP011 Control de producción y consumo turno (CU)....001
[DC] PP013 Vista de lectura de etiquetas (WB)............002
[DC] PP015-PP016 Interfaces BI producción diaria (WB)....001
[DC] MM031 Programa y formulario ingreso materiales (WB).001
[DC] MM031 App Fiori Impresión etiqueta (CU).............001
[DC] Creación de Paquetes de Desarrollo (WB).............001
[DC] Google: Config SLT BigQuery (CU)....................001
```

Errores frecuentes:

| Incorrecto | Problema |
|---|---|
| `[DC] QM001 Réplica de ZQMP002 ECC (WB).001` | Sin relleno: no llega a 60 |
| `[DC] SD035 Liberación de Créditos (WB) ..................001` | Espacio entre `)` y los puntos |
| `[DC] SD027 Recargo condicion de pago mayor 35 dias(WB) ..001` | Sin espacio antes del tipo; espacio antes de los puntos |
| `[DC] PP010 Formulario para instructivo de fabricacion ...001` | Sin `(WB)`: el tipo se cortó al no abreviar |
| `[DC] PP010 Instructivo de fabricacion (CU)` | Sin relleno ni correlativo |
| `[DC] SD025 Determinación de factura (Ventas) (WB).......001` | 59 caracteres: falta un punto |

Antes de crear una OT, revisar las órdenes existentes del requerimiento (SE09/SE10 o la herramienta de transportes del MCP) para reutilizar una abierta o tomar el siguiente correlativo. No crear una OT nueva si ya hay una modificable del mismo requerimiento y tipo.

### 4.2 Contenido de cada orden

Documentar:
- **Orden workbench (WB)**: objetos de repositorio, independientes de mandante: paquete, diccionario, vistas de actualización SM30, CDS, clases, programas, transacciones SE93, status GUI, clases de mensajes, formularios, servicios y bindings.
- **Orden customizing (CU)**: entradas dependientes de mandante: SPRO, entradas en tablas Z de configuración (clase de entrega C), Output Management, contenido de launchpad específico de mandante.
- **Secuencia de importación** cuando hay dependencias (diccionario antes que programas; CDS antes que behavior y servicio).
- **Actividades post-transporte** en S/4HANA:

| Objeto | Actividad | Dónde |
|---|---|---|
| Servicio OData V2 (SEGW o binding V2) | Registrar y activar el servicio | `/IWFND/MAINT_SERVICE` |
| Servicio OData V4 (binding V4) | Publicar el grupo de servicios | `/IWFND/V4_ADMIN` |
| Service binding RAP | Publicar en el sistema destino si no viaja publicado | ADT o la transacción correspondiente según versión |
| App Fiori | Catálogo, grupo/espacio y rol en el launchpad | Launchpad Designer / Content Manager, `PFCG` |
| Transacción | Asignar a roles | `PFCG` |
| Jobs | Programar con variante | `SM36` |

Verificar los nombres de transacciones de administración en la versión del cliente; varían entre releases.
