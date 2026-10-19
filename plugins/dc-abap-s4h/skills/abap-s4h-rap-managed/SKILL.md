---
name: abap-s4h-rap-managed
description: Crea aplicaciones Fiori transaccionales con RAP managed y draft en SAP S/4HANA sobre tablas Z propias (cabecera-posición) — tablas, CDS R/C, behavior definition y pool, acciones, determinaciones, validaciones, autorizaciones, feature control, metadata extensions, service definition y binding — con la nomenclatura ZDC. Usar cuando haya que construir una app RAP o un BO cuya persistencia son tablas Z nuevas. Si la persistencia es una BAPI, un módulo de funciones o tablas existentes con lógica propia, usar abap-s4h-rap-unmanaged.
---

# RAP managed con draft — S/4HANA

El framework RAP lee, bloquea, numera y graba las tablas Z por ti. Tú escribes solo la lógica de negocio: acciones, determinaciones, validaciones, autorizaciones y control de campos.

Antes de generar, aplicar también:
- `abap-s4h-nomenclatura` — nombres (§5 CDS y RAP, §4 tablas ≤ 16 caracteres).
- `abap-s4h-estandares` — sintaxis, regla de verificación de objetos SAP, clean core.
- `abap-s4h-entregables` — carpeta `Code/` y post-transporte.

## ¿Managed o unmanaged?

| Situación | Skill |
|---|---|
| Los datos se guardan en **tablas Z nuevas** creadas para la app | **Esta (managed)** |
| Los datos se guardan llamando a una **BAPI, FM o clase legada**, o en tablas que ya tienen lógica de grabación propia | `abap-s4h-rap-unmanaged` |
| Hay que crear un documento estándar (SolPed, pedido…) **además** de los datos propios | Managed + acción que llama al BO liberado ([acciones-determinaciones.md](references/acciones-determinaciones.md) §3) |
| Solo lectura (lista / reporte) | No hace falta behavior: CDS `ZC_…` + `@UI` + service binding |

## Archivos de esta skill

| Archivo | Cuándo leerlo |
|---|---|
| [references/objetos-y-nombres.md](references/objetos-y-nombres.md) | Siempre, primero. Lista de objetos con nombres ZDC y mensajes a crear en `ZDC_[MOD]`. |
| [references/plantilla-managed-draft.md](references/plantilla-managed-draft.md) | Siempre. Código completo de tablas, CDS, behavior, pool, projection y servicio. |
| [references/acciones-determinaciones.md](references/acciones-determinaciones.md) | Al diseñar comportamiento: qué mecanismo usar, acción con BO estándar, popup, static, carga de archivo, autorizaciones, DCL. |
| [references/ui-anotaciones.md](references/ui-anotaciones.md) | Al escribir las metadata extensions, value helps y elementos virtuales. |

## Proceso

1. **Diseño.** A partir de la especificación funcional, definir `[MOD]`, `[OBJ]` (≤ 6 caracteres), campos de cabecera y posición, acciones, validaciones y quién puede hacer qué. Escribir la lista de objetos con [objetos-y-nombres.md](references/objetos-y-nombres.md).
2. **Persistencia.** Tablas cabecera y posición con clave `sysuuid_x16` y los 5 campos administrativos.
3. **BO.** CDS `ZR_` root + hija (composición / `to parent`), behavior definition `managed … with draft`, quick fix para tablas draft y pool.
4. **Lógica.** Handlers `lhc_header` / `lhc_item`: autorizaciones, features, acciones, determinaciones y validaciones. Saver solo si hay `with additional save`.
5. **Consumo.** Projections `ZC_`, behavior projection (`use …`), metadata extensions.
6. **Servicio.** Service definition `ZUI_…`, binding `ZUI_…_O4`, publicar y probar con *Preview*.
7. **Entrega.** Archivos en `docs/[ID]/Code/` (ver `abap-s4h-entregables`), mensajes de `ZDC_[MOD]`, pasos de configuración (catálogo/rol del launchpad) y transporte.

## Reglas

1. **Clave técnica UUID** (`sysuuid_x16`) con `field ( numbering : managed, readonly )`. Si el negocio necesita un número legible, agregarlo como campo aparte asignado con una determinación `on save` y un rango de números, nunca como clave.
2. **ETag y bloqueo:** root con `lock master total etag LastChangedAt` y `etag master LocalLastChangedAt`; hijas con `lock dependent by _Header`, `authorization dependent by _Header` y su propio `etag master LocalLastChangedAt`.
3. **`strict ( 2 )`** siempre (S/4HANA 2022+).
4. **Mapping explícito** campo CDS ↔ columna en la behavior definition; no depender de nombres iguales.
5. **Draft:** tablas draft generadas por quick fix, `draft determine action Prepare` con todas las validaciones del BO.
6. **Feature control** para bloquear la edición cuando el documento ya generó su resultado (SolPed creada, aprobado, etc.).
7. **Autorizaciones implementadas**, nunca métodos vacíos: global para `create`, instancia para el resto.
8. **Mensajes** de la clase `ZDC_[MOD]` con `new_message`; ningún texto fijo en el código.
9. **UI solo en metadata extensions**; las CDS `ZR_` no llevan anotaciones `@UI`.
10. **Lógica calculada en la CDS** (`case`, asociaciones) antes que elementos virtuales; los virtuales nunca hacen `SELECT` por fila.
11. **Nada de `COMMIT WORK`, `ROLLBACK WORK`, `SELECT`/`UPDATE` directos** sobre las tablas del BO en los handlers. La única excepción es el saver, para datos que el framework no conoce (número de un documento creado con otro BO).
12. **BOs estándar** solo liberados (*Released*); marcar con `TODO` lo no verificado.

## Antipatrones del ejemplo de referencia (no copiar)

El taller del que se derivó esta skill (`YRAP_AAA_001`) tenía estos problemas; la plantilla ya los corrige:

| Problema | Corrección en la plantilla |
|---|---|
| Prefijos mezclados (`YAA_`, `ZBP_AA_`) y abstracta con prefijo `I_` | Nomenclatura ZDC completa; abstracta `ZA_` |
| Métodos de autorización y `lock` vacíos | Autorizaciones implementadas; bloqueo lo hace el framework (managed) |
| Mensajes con `new_message_with_text` en inglés | Clase de mensajes `ZDC_MM` |
| La copia lanzaba siempre un mensaje de **error** | Copia sin mensaje bloqueante |
| La carga de archivo recortaba `MATNR` a 18 y tragaba errores con `CATCH cx_root` | `CONVERSION_EXIT_MATN1_INPUT`, errores por fila con mensaje |
| La carga sobrescribía la cabecera con cada fila | El archivo trae solo posiciones |
| Elemento virtual con `SELECT SINGLE` en `LOOP` | Estado calculado con `case` en la CDS |
| Binding de API sobre la service definition de UI | `ZAPI_…` con su propia service definition |
| Imagen de un sitio externo en `headerInfo` | Eliminada |

## Checklist

- [ ] Todos los nombres según [objetos-y-nombres.md](references/objetos-y-nombres.md) y dentro de su longitud máxima.
- [ ] Tablas con UUID, campos administrativos y referencias de cantidad/moneda.
- [ ] Behavior definition con `strict ( 2 )`, draft, ETag total, mapping completo y `Prepare` con todas las validaciones.
- [ ] Tablas draft generadas por quick fix después del último cambio de campos de la CDS.
- [ ] Autorización global e instancia implementadas; feature control coherente con el estado.
- [ ] Mensajes creados en `ZDC_[MOD]` y usados con `new_message`.
- [ ] BOs estándar verificados como liberados; `TODO` en lo pendiente.
- [ ] Metadata extensions con facets, value helps estándar y textos en español.
- [ ] Service binding publicado y probado con *Preview* (crear, editar, activar, acción, copia, borrar).
- [ ] Entrega con lista de objetos, nivel de clean core y pasos de launchpad / rol.
