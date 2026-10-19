# Objetos de una aplicación RAP y sus nombres ZDC

Común a `abap-s4h-rap-managed` y `abap-s4h-rap-unmanaged`. Los patrones vienen de `abap-s4h-nomenclatura`; aquí se aplican a un BO de cabecera y posición.

**Variables:** `[MOD]` = módulo (2 letras), `[OBJ]` = nombre corto del objeto de negocio. Elegir `[OBJ]` de **6 caracteres o menos** para que las tablas draft quepan en 16 (`ZDC` + `MM` + `_` + `[OBJ]` + `_H_D`).

## Catálogo

| # | Objeto | Patrón | Ejemplo (SolPed, MM) | Managed | Unmanaged |
|---|---|---|---|---|---|
| 1 | Paquete | `ZDC_[MOD]_[PROYECTO]` | `ZDC_MM_PRODAC` | ✔ | ✔ |
| 2 | Clase de mensajes | `ZDC_[MOD]` | `ZDC_MM` | ✔ | ✔ |
| 3 | Tabla cabecera | `ZDC[MOD]_[OBJ]_H` | `ZDCMM_SOLPED_H` | ✔ | ✔ |
| 4 | Tabla posición | `ZDC[MOD]_[OBJ]_I` | `ZDCMM_SOLPED_I` | ✔ | ✔ |
| 5 | Tabla draft cabecera | `ZDC[MOD]_[OBJ]_H_D` | `ZDCMM_SOLPED_H_D` | ✔ | ✔ |
| 6 | Tabla draft posición | `ZDC[MOD]_[OBJ]_I_D` | `ZDCMM_SOLPED_I_D` | ✔ | ✔ |
| 7 | Estructura de control cabecera | `ZS_DC[MOD]_[OBJ]_H_X` | `ZS_DCMM_SOLPED_H_X` | — | ✔ |
| 8 | Estructura de control posición | `ZS_DC[MOD]_[OBJ]_I_X` | `ZS_DCMM_SOLPED_I_X` | — | ✔ |
| 9 | Objeto de bloqueo | `EZDC[MOD]_[OBJ]` | `EZDCMM_SOLPED` | — | ✔ |
| 10 | CDS root (BO) | `ZR_DC[MOD]_[OBJ]_H` | `ZR_DCMM_SOLPED_H` | ✔ | ✔ |
| 11 | CDS hija (BO) | `ZR_DC[MOD]_[OBJ]_I` | `ZR_DCMM_SOLPED_I` | ✔ | ✔ |
| 12 | Access control (opcional) | mismo nombre que la CDS | `ZR_DCMM_SOLPED_H` | ✔ | ✔ |
| 13 | Behavior definition (BO) | mismo nombre que la root | `ZR_DCMM_SOLPED_H` | ✔ | ✔ |
| 14 | Behavior pool | `ZBP_R_DC[MOD]_[OBJ]_H` | `ZBP_R_DCMM_SOLPED_H` | ✔ | ✔ |
| 15 | Clase buffer | `ZCL_DC[MOD]_[OBJ]_BUFFER` | `ZCL_DCMM_SOLPED_BUFFER` | — | ✔ |
| 16 | CDS projection root | `ZC_DC[MOD]_[OBJ]_H` | `ZC_DCMM_SOLPED_H` | ✔ | ✔ |
| 17 | CDS projection hija | `ZC_DC[MOD]_[OBJ]_I` | `ZC_DCMM_SOLPED_I` | ✔ | ✔ |
| 18 | Behavior projection | mismo nombre que la projection root | `ZC_DCMM_SOLPED_H` | ✔ | ✔ |
| 19 | Metadata extension (×2) | mismo nombre que cada projection | `ZC_DCMM_SOLPED_H`, `ZC_DCMM_SOLPED_I` | ✔ | ✔ |
| 20 | Entidad abstracta (parámetros de acción) | `ZA_DC[MOD]_[OBJ]_[ACCION]` | `ZA_DCMM_SOLPED_POPUP` | opc. | opc. |
| 21 | Value help propia | `ZI_DC[MOD]_[CAMPO]_VH` | `ZI_DCMM_COUNTRY_VH` | opc. | opc. |
| 22 | Clase de elementos virtuales | `ZCL_DC[MOD]_[OBJ]_VE` | `ZCL_DCMM_SOLPED_VE` | opc. | opc. |
| 23 | Service definition UI | `ZUI_DC[MOD]_[OBJ]` | `ZUI_DCMM_SOLPED` | ✔ | ✔ |
| 24 | Service binding UI | `ZUI_DC[MOD]_[OBJ]_O4` (o `_O2`) | `ZUI_DCMM_SOLPED_O4` | ✔ | ✔ |
| 25 | Service definition API (opcional) | `ZAPI_DC[MOD]_[OBJ]` | `ZAPI_DCMM_SOLPED` | opc. | opc. |
| 26 | Service binding API (opcional) | `ZAPI_DC[MOD]_[OBJ]_O4` | `ZAPI_DCMM_SOLPED_O4` | opc. | opc. |

**Reglas de nombres dentro del BO**

- Alias de entidades en la behavior definition: `Header` e `Item` (en inglés, como los usa SAP). Las asociaciones: `_Item` y `_Header`.
- Campos de la CDS en *CamelCase* inglés, reutilizando el nombre que SAP usa en sus CDS liberadas cuando existe (`PurchasingOrganization`, `Plant`, `RequestedQuantity`).
- Claves técnicas: `HeaderUuid` / `ItemUuid` (`sysuuid_x16`). Campos de tabla en *snake_case* (`header_uuid`).
- Acciones, determinaciones y validaciones en *lowerCamelCase* con verbo: `createPurchaseRequisition`, `copyRequest`, `fillItemsFromFile`, `validateHeader`.
- Clases locales del pool: `lhc_header`, `lhc_item` (handlers), `lsc_[root]` (saver), `lcl_buffer` (buffer local, solo managed).
- La API (`ZAPI_…`) tiene su **propia** service definition. No reutilizar la de UI para un binding de API.

## Campos administrativos (obligatorios en ambas tablas)

| Campo tabla | Elemento de datos | Campo CDS | Anotación |
|---|---|---|---|
| `local_created_by` | `abp_creation_user` | `LocalCreatedBy` | `@Semantics.user.createdBy: true` |
| `local_created_at` | `abp_creation_tstmpl` | `LocalCreatedAt` | `@Semantics.systemDateTime.createdAt: true` |
| `local_last_changed_by` | `abp_locinst_lastchange_user` | `LocalLastChangedBy` | `@Semantics.user.localInstanceLastChangedBy: true` |
| `local_last_changed_at` | `abp_locinst_lastchange_tstmpl` | `LocalLastChangedAt` | `@Semantics.systemDateTime.localInstanceLastChangedAt: true` |
| `last_changed_at` | `abp_lastchange_tstmpl` | `LastChangedAt` | `@Semantics.systemDateTime.lastChangedAt: true` (solo root; ETag total) |

En managed, el framework los llena solo gracias a las anotaciones. En unmanaged hay que llenarlos en el buffer.

## Mensajes de la clase `ZDC_[MOD]` usados por las plantillas

Crear estos números (o los siguientes libres) en la clase de mensajes del módulo:

| Nº | Texto sugerido |
|---|---|
| 001 | Complete el campo &1 |
| 002 | La solicitud ya tiene solicitud de pedido &1; no se puede modificar |
| 003 | No se pudo leer el archivo: &1 |
| 004 | Línea &1 del archivo: valor no válido en &2 |
| 005 | Se crearon &1 posiciones desde el archivo |
| 006 | Solicitud de pedido creada |
| 007 | El objeto está bloqueado por el usuario &1 |
| 008 | No tiene autorización para &1 |
