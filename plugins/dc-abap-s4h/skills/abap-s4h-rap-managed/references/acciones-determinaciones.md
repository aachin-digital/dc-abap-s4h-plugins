# Acciones, determinaciones, validaciones y control de acceso

Patrones de comportamiento para BOs RAP. Común a managed y unmanaged: el código vive en el handler (`lhc_…`) y usa EML `IN LOCAL MODE` sobre el propio BO. El código completo de cada patrón está en [plantilla-managed-draft.md](plantilla-managed-draft.md) §5.

## 1. ¿Qué mecanismo usar?

| Necesidad | Mecanismo | Ejemplo en la plantilla |
|---|---|---|
| Calcular o completar datos cuando el usuario cambia un campo | `determination … on modify { field X; }` | `fillItemsFromFile` |
| Completar datos justo antes de grabar (números, valores por defecto) | `determination … on save { create; }` | — |
| Impedir grabar datos incorrectos | `validation … on save { create; field X; }` | `validateHeader`, `validateItem` |
| Operación de negocio que el usuario lanza con un botón | `action` (instancia) | `createPurchaseRequisition` |
| Botón que pide datos antes de ejecutar | `action … parameter ZA_…` | `changeDeliveryDate` |
| Crear un objeto nuevo a partir de otro | `factory action … [1]` | `copyRequest` |
| Botón que no depende de una fila seleccionada | `static action` (§5) | — |
| Habilitar o deshabilitar campos, botones o la edición según el estado | `( features : instance )` + `get_instance_features` | cabecera y posición |
| Quién puede crear, modificar, borrar o ejecutar | `authorization master ( global, instance )` | `get_*_authorizations` |
| Restringir qué filas ve cada usuario | Access control (DCL) (§7) | — |

## 2. Reglas generales

1. Todo acceso al propio BO dentro del handler usa **EML `IN LOCAL MODE`** (`READ ENTITIES` / `MODIFY ENTITIES`). Nada de `SELECT` ni `UPDATE` directos sobre las tablas del BO en la fase de interacción.
2. Siempre trabajar **en masa**: leer todas las `keys` de una vez, construir una tabla y hacer un solo `MODIFY`.
3. Usar `%tky` (clave + `%is_draft`) para leer y escribir; nunca `%key` en un BO con draft.
4. **Mensajes** solo con `new_message( id = 'ZDC_[MOD]' number = … )`. Nunca `new_message_with_text` con textos fijos.
5. Un **error** va en `failed-[entidad]` **y** en `reported-[entidad]`. Un mensaje de éxito o aviso va solo en `reported`.
6. Las validaciones limpian sus mensajes previos agregando una línea a `reported` con `%state_area` y sin `%msg`. En hijas, informar `%path` con la clave del padre para que Fiori ubique el mensaje.
7. Las determinaciones no deben fallar: informan con `reported`, nunca con `failed`.
8. Nunca un `COMMIT WORK` ni `ROLLBACK WORK` en un handler o saver: el framework controla la LUW.

## 3. Acción que crea un documento estándar con un BO liberado

Caso: crear una SolPed (`I_PurchaseRequisitionTP`) desde la solicitud interna. El mismo patrón sirve para pedidos, entregas o cualquier BO estándar con numeración tardía.

1. **En la acción** (fase de interacción): `MODIFY ENTITIES OF i_purchaserequisitiontp …` con `%cid` = UUID propio convertido a `abp_behv_cid`, para poder enlazar después.
2. Si `FAILED` no está vacío, marcar las `keys` en `failed`, reenviar los `%msg` del BO estándar a `reported` y salir.
3. Guardar `%cid` → `%pid` de `MAPPED` en un buffer local (`lcl_buffer`). En esta fase el número del documento **todavía no existe**.
4. **En el saver** (`save_modified` con `with additional save` en managed; `save` en unmanaged): `CONVERT KEY OF i_purchaserequisitiontp FROM pid TO DATA(key)` y grabar el número en la tabla propia.
5. Limpiar el buffer en el saver y en `cleanup_finalize`.

Antes de usar un BO estándar, comprobar en ADT que está **liberado** (*API State: Released*) en la versión del cliente y qué campos acepta en `CREATE`. Marcar con `TODO` lo que no se haya verificado.

## 4. Factory action (copiar)

- Declaración: `factory action copyRequest [1];` y en la projection `use action copyRequest;`.
- Las `keys` traen `%cid` (el que debe devolverse en `mapped`) y `%param-%is_draft` (si la copia nace como draft).
- Crear cabecera y posiciones en **un** `MODIFY … CREATE … CREATE BY \_Item`, con `%cid_ref` = `%cid` de la key.
- Devolver `mapped-header = ls_mapped-header`. No copiar los campos que identifican el documento resultante (número de SolPed, estado).
- Nunca pedir confirmación con un mensaje de severidad error: bloquea la acción (era un fallo del ejemplo de referencia). Si se necesita confirmar, usar una acción con parámetro (§5).

## 5. Acción con popup y acción estática

**Instancia con parámetro** (en la plantilla):

```
action ( features : instance ) changeDeliveryDate parameter ZA_DCMM_SOLPED_POPUP result [1] $self;
```

Los valores llegan en `ls_key-%param-[campo]`. Validar los obligatorios en el método y responder con `failed` + `reported` si faltan.

**Estática** (no depende de filas seleccionadas):

```
static action massChangeDeliveryDate parameter ZA_DCMM_SOLPED_POPUP;
```

```abap
    METHODS massChangeDeliveryDate FOR MODIFY
      IMPORTING keys FOR ACTION Header~massChangeDeliveryDate.
```

En una acción estática las `keys` solo traen `%cid` y `%param`; la propia acción decide qué instancias leer (por ejemplo, todas las abiertas del usuario). En la UI se declara en `lineItem` de cualquier campo con `type: #FOR_ACTION` y aparece sin necesidad de seleccionar filas.

La entidad abstracta se nombra `ZA_DC[MOD]_[OBJ]_[ACCION]` y sus campos llevan `@EndUserText.label`. Para una ayuda de búsqueda en el popup, anotar el campo con `@Consumption.valueHelpDefinition`.

## 6. Carga de archivo adjunto

- La cabecera tiene `attachment` (`rawstring`), `mimetype` y `filename`; la CDS anota `@Semantics.largeObject` y `@Semantics.mimeType`.
- Determinación `on modify { field Attachment; }` que:
  1. convierte con `cl_abap_conv_codepage=>create_in( )->convert( )` y captura `cx_sy_conversion_codepage`;
  2. normaliza saltos de línea (`cr_lf` → `newline`) y salta la fila de títulos;
  3. valida cada fila (número de columnas, fechas, números) e informa la fila con error con el mensaje `004`;
  4. convierte material con `CONVERSION_EXIT_MATN1_INPUT` (nunca recortar a 18) y unidades con `CONVERSION_EXIT_CUNIT_INPUT`;
  5. **reemplaza** las posiciones del draft (borra las anteriores y crea las nuevas) en un solo `MODIFY`.
- Solo para archivos CSV. Para Excel `.xlsx` usar `cl_fdt_xl_spreadsheet` y marcarlo con `TODO` según la regla de verificación.

## 7. Autorizaciones

**Global** (`create`): `AUTHORITY-CHECK` sin datos de instancia; en el ejemplo, `M_BANF_EKO` con `ACTVT = 01`.

**Instancia** (`update`, `delete`, `Edit` y las acciones de instancia): leer los campos de autorización de cada instancia y devolver `auth-allowed` / `auth-unauthorized` por operación.

**Lectura (DCL):** si el usuario solo debe ver ciertas organizaciones, cambiar la CDS a `@AccessControl.authorizationCheck: #CHECK` y crear el access control con el mismo nombre:

```
@EndUserText.label: 'Acceso a solicitudes internas'
@MappingRole: true
define role ZR_DCMM_SOLPED_H {
  grant select on ZR_DCMM_SOLPED_H
    where ( PurchasingOrganization ) = aspect pfcg_auth( M_BANF_EKO, EKORG, ACTVT = '03' );
}
```

El objeto `M_BANF_EKO` y sus campos son un ejemplo: verificar en SU21 cuál corresponde y marcar `TODO` si no está confirmado. Las projections heredan la restricción si también usan `#CHECK` y un DCL `inheriting conditions from entity`.

## 8. Feature control

- `get_instance_features` lee el estado del documento y devuelve `fc-o-enabled` / `fc-o-disabled` para `%update`, `%delete`, `%assoc-_Item`, `%action-Edit` y cada acción con `( features : instance )`.
- Las acciones que llaman a otros BOs o generan documentos se habilitan solo en la versión activa (`%is_draft = if_abap_behv=>mk-off`).
- En la hija, leer el padre con `BY \_Header … LINK` y decidir por fila.
- Para campos obligatorios o de solo lectura fijos, usar la behavior definition (`field ( mandatory )`, `field ( readonly )`), no código.
