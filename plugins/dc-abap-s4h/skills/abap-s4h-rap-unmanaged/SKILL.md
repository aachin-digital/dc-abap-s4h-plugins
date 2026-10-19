---
name: abap-s4h-rap-unmanaged
description: Crea aplicaciones Fiori transaccionales con RAP unmanaged y draft en SAP S/4HANA cuando la grabación la controla el desarrollador — clase buffer singleton, early numbering, lock con objeto de bloqueo, mapping con estructuras de control, read/rba, saver y llamada a BAPI o código legado en el save — con la nomenclatura ZDC. Usar cuando la persistencia es una BAPI, un módulo de funciones, una clase legada o tablas existentes con lógica de grabación propia. Para tablas Z nuevas sin lógica legada, usar abap-s4h-rap-managed.
---

# RAP unmanaged con draft — S/4HANA

En unmanaged el framework sigue gestionando el draft, la UI y el EML, pero **tú** implementas para las instancias activas: numeración, lectura, bloqueo, creación, modificación, borrado y grabación. El patrón es un **buffer** en memoria que acumula los cambios de la LUW y los graba en `save`.

Antes de generar, aplicar también:
- `abap-s4h-rap-managed` — se reutilizan sus referencias (objetos, CDS, projections, UI, acciones).
- `abap-s4h-nomenclatura`, `abap-s4h-estandares`, `abap-s4h-entregables`.

## ¿Cuándo unmanaged?

| Situación | Elección |
|---|---|
| Grabar llamando a una **BAPI / FM / clase legada** (`BAPI_*_CREATE`, lógica Z existente) | **Unmanaged** |
| Tablas que ya tienen programas de grabación con reglas que deben respetarse | **Unmanaged** |
| Tablas Z nuevas creadas para la app | `abap-s4h-rap-managed` (menos código, menos riesgo) |
| Tablas Z nuevas + crear un documento estándar | `abap-s4h-rap-managed` + acción con BO liberado |

Si dudas, managed. Unmanaged duplica el código y los errores típicos (buffer, bloqueo, numeración) son responsabilidad tuya.

## Archivos

| Archivo | Cuándo leerlo |
|---|---|
| [references/plantilla-unmanaged-draft.md](references/plantilla-unmanaged-draft.md) | Siempre. Estructuras de control, objeto de bloqueo, behavior definition, clase buffer, pool, saver y adaptación a BAPI. |
| [../abap-s4h-rap-managed/references/objetos-y-nombres.md](../abap-s4h-rap-managed/references/objetos-y-nombres.md) | Siempre, primero. Objetos (columna *Unmanaged*) y mensajes de `ZDC_[MOD]`. |
| [../abap-s4h-rap-managed/references/plantilla-managed-draft.md](../abap-s4h-rap-managed/references/plantilla-managed-draft.md) | Tablas, CDS, abstracta, projections, servicio y métodos de lógica (§1, §2, §4, §5, §6, §7). |
| [../abap-s4h-rap-managed/references/acciones-determinaciones.md](../abap-s4h-rap-managed/references/acciones-determinaciones.md) | Diseño de acciones, determinaciones, validaciones y autorizaciones. |
| [../abap-s4h-rap-managed/references/ui-anotaciones.md](../abap-s4h-rap-managed/references/ui-anotaciones.md) | Metadata extensions y value helps. |

## Proceso

1. **Diseño.** Igual que managed, más: qué BAPI / FM graba, cómo se valida antes de grabar, quién asigna el número (early o late) y qué objeto de bloqueo usar.
2. **Diccionario.** Tablas (si hay), estructuras de control `ZS_…_X` y objeto de bloqueo `EZ…`.
3. **BO.** CDS `ZR_`, behavior definition `unmanaged … with draft` con `early numbering` y `mapping … control`; quick fix para tablas draft y pool.
4. **Buffer.** `ZCL_DC[MOD]_[OBJ]_BUFFER` con create / update / delete / read / rba / save / cleanup.
5. **Pool.** Handlers que delegan en el buffer, `lock` con `ENQUEUE`, lógica de negocio copiada de managed y saver que llama a `save` y `cleanup`.
6. **Consumo y servicio.** Igual que managed.

## Reglas del buffer (los errores del ejemplo de referencia)

1. **Acumular, nunca reemplazar.** Cada create/update agrega o sustituye **su** fila; el ejemplo hacía `gt_header = …` y perdía las anteriores.
2. **Un UUID por instancia** en la numeración temprana; el ejemplo asignaba el mismo a todas las cabeceras.
3. **`mapped` se agrega por cada fila**; el ejemplo lo sobrescribía en cada vuelta y devolvía solo la última posición.
4. **`update` mezcla solo los campos marcados** en `%control` (estructura de control), partiendo de lo ya modificado en la LUW o, si no hay, de la base de datos.
5. **`read` y `rba` superponen el buffer** a la base de datos y excluyen lo borrado; el ejemplo leía solo de BD y no devolvía el adjunto.
6. **`rba` del hijo al padre implementado**; el ejemplo lo dejaba vacío.
7. **`lock` implementado** con el objeto de bloqueo; el ejemplo lo dejaba vacío.
8. **`cleanup` vacía el buffer**; sin eso, los cambios de una LUW se vuelven a grabar en la siguiente.
9. **Atributos de instancia**, no `CLASS-DATA`, en el buffer (salvo la referencia singleton).
10. **Campos administrativos** llenados en el buffer; en unmanaged las anotaciones `@Semantics` no los llenan.
11. **Nada de `COMMIT WORK` ni `BAPI_TRANSACTION_COMMIT`**: el framework hace el commit después de `save`.
12. Validar la BAPI en **`check_before_save`** (modo test); en `save` ya no se puede cancelar.

Las reglas generales de RAP (strict 2, ETag, autorizaciones, mensajes, UI en metadata extensions) son las mismas de `abap-s4h-rap-managed`.

## Checklist

- [ ] Elección justificada: la persistencia es BAPI / legado / tablas con lógica propia.
- [ ] Estructuras de control con los mismos campos que la tabla (sin `client`) y objeto de bloqueo creado.
- [ ] Behavior definition con `unmanaged`, `strict ( 2 )`, draft, `early numbering`, ETag total y `mapping … control`.
- [ ] Buffer: acumula, UUID por instancia, `mapped` completo, merge por `%control`, read/rba con buffer, `cleanup`.
- [ ] `lock` con `ENQUEUE` y mensaje `007`; `rba_Header` implementado.
- [ ] Saver con `save` y `cleanup` delegando en el buffer; validación previa en `check_before_save` si hay BAPI.
- [ ] Lógica de negocio copiada de managed con el cambio de `lcl_buffer` → `add_pr_link`.
- [ ] Prueba en *Preview*: crear, editar (dos usuarios a la vez para el bloqueo), activar, borrar, acción y copia.
