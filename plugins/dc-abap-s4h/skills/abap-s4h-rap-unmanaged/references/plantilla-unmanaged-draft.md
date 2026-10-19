# Plantilla RAP unmanaged con draft — cabecera y posición

Mismo ejemplo que la skill managed (solicitud interna → SolPed, módulo `MM`, objeto `SOLPED`), pero **tú** implementas lectura, bloqueo, numeración y grabación. Derivado del taller `YRAP_AAA_001` con sus errores corregidos.

En esta plantilla la grabación es sobre tablas Z para que sea completa y probable. En un caso real unmanaged, el método `save` del buffer llama a la **BAPI / FM / clase legada** en lugar de `MODIFY` sobre las tablas (§6).

Lo que es **igual** que en managed y no se repite aquí (leer de `../abap-s4h-rap-managed/references/`):

| Pieza | Dónde |
|---|---|
| Tablas `ZDCMM_SOLPED_H` / `_I` | `plantilla-managed-draft.md` §1 |
| CDS `ZR_DCMM_SOLPED_H` / `_I` | `plantilla-managed-draft.md` §2 |
| Entidad abstracta `ZA_DCMM_SOLPED_POPUP` | `plantilla-managed-draft.md` §4 |
| Projections, behavior projection y servicio | `plantilla-managed-draft.md` §6 y §7 |
| Autorizaciones, features, acciones, determinación y validaciones | `plantilla-managed-draft.md` §5 (con los cambios de §5 de este documento) |
| Metadata extensions | `ui-anotaciones.md` |

Orden de creación en ADT:

1. Tablas (managed §1), estructuras de control y objeto de bloqueo (§1)
2. CDS `ZR_` (managed §2)
3. Behavior definition unmanaged (§2) → quick fix para tablas draft y pool
4. Clase buffer `ZCL_DCMM_SOLPED_BUFFER` (§3)
5. Behavior pool (§4 y §5)
6. Projections, metadata extensions y servicio (managed §6–§7)

---

## 1. Objetos de diccionario propios de unmanaged

### Estructuras de control

Una por tabla, con los mismos campos (sin `client`) tipados como flag. Las usa `MAPPING … USING CONTROL` para saber qué campos cambió el usuario.

```
@EndUserText.label : 'Control: solicitud interna cabecera'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
define structure zs_dcmm_solped_h_x {
  header_uuid           : xsdboolean;
  banfn                 : xsdboolean;
  bsart                 : xsdboolean;
  ekorg                 : xsdboolean;
  ekgrp                 : xsdboolean;
  afnam                 : xsdboolean;
  attachment            : xsdboolean;
  mimetype              : xsdboolean;
  filename              : xsdboolean;
  local_created_by      : xsdboolean;
  local_created_at      : xsdboolean;
  local_last_changed_by : xsdboolean;
  local_last_changed_at : xsdboolean;
  last_changed_at       : xsdboolean;
}
```

```
@EndUserText.label : 'Control: solicitud interna posición'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
define structure zs_dcmm_solped_i_x {
  item_uuid             : xsdboolean;
  header_uuid           : xsdboolean;
  bnfpo                 : xsdboolean;
  werks                 : xsdboolean;
  lgort                 : xsdboolean;
  knttp                 : xsdboolean;
  pstyp                 : xsdboolean;
  matnr                 : xsdboolean;
  menge                 : xsdboolean;
  meins                 : xsdboolean;
  lfdat                 : xsdboolean;
  bednr                 : xsdboolean;
  text                  : xsdboolean;
  preis                 : xsdboolean;
  waers                 : xsdboolean;
  sakto                 : xsdboolean;
  kostl                 : xsdboolean;
  startdate             : xsdboolean;
  enddate               : xsdboolean;
  local_created_by      : xsdboolean;
  local_created_at      : xsdboolean;
  local_last_changed_by : xsdboolean;
  local_last_changed_at : xsdboolean;
}
```

### Objeto de bloqueo `EZDCMM_SOLPED` (SE11)

| Campo | Valor |
|---|---|
| Tabla primaria | `ZDCMM_SOLPED_H` |
| Modo de bloqueo | `E` (escritura) |
| Argumentos | `CLIENT`, `HEADER_UUID` |

Genera `ENQUEUE_EZDCMM_SOLPED` y `DEQUEUE_EZDCMM_SOLPED`. Las posiciones se bloquean a través de su cabecera (`lock dependent by _Header`).

---

## 2. Behavior definition `ZR_DCMM_SOLPED_H`

```
unmanaged implementation in class zbp_r_dcmm_solped_h unique;
strict ( 2 );
with draft;

define behavior for ZR_DCMM_SOLPED_H alias Header
draft table zdcmm_solped_h_d
early numbering
lock master total etag LastChangedAt
authorization master ( global, instance )
etag master LocalLastChangedAt
{
  create ( authorization : global );
  update ( features : instance );
  delete ( features : instance );
  association _Item { create ( features : instance ); with draft; }

  field ( readonly ) HeaderUuid, PurchaseRequisition, StatusText, StatusCriticality,
                     LocalCreatedBy, LocalCreatedAt, LocalLastChangedBy, LocalLastChangedAt, LastChangedAt;
  field ( mandatory ) PurchaseRequisitionType, PurchasingOrganization, PurchasingGroup;

  action ( features : instance ) createPurchaseRequisition result [1] $self;
  action ( features : instance ) changeDeliveryDate parameter ZA_DCMM_SOLPED_POPUP result [1] $self;
  factory action copyRequest [1];

  determination fillItemsFromFile on modify { field Attachment; }
  validation validateHeader on save { create; field PurchaseRequisitionType, PurchasingOrganization, PurchasingGroup; }

  draft action ( features : instance ) Edit;
  draft action Activate;
  draft action Discard;
  draft action Resume;
  draft determine action Prepare
  {
    validation validateHeader;
    validation Item~validateItem;
  }

  mapping for zdcmm_solped_h control zs_dcmm_solped_h_x corresponding
  {
    HeaderUuid              = header_uuid;
    PurchaseRequisition     = banfn;
    PurchaseRequisitionType = bsart;
    PurchasingOrganization  = ekorg;
    PurchasingGroup         = ekgrp;
    RequisitionerName       = afnam;
    Attachment              = attachment;
    MimeType                = mimetype;
    FileName                = filename;
    LocalCreatedBy          = local_created_by;
    LocalCreatedAt          = local_created_at;
    LocalLastChangedBy      = local_last_changed_by;
    LocalLastChangedAt      = local_last_changed_at;
    LastChangedAt           = last_changed_at;
  }
}

define behavior for ZR_DCMM_SOLPED_I alias Item
draft table zdcmm_solped_i_d
early numbering
lock dependent by _Header
authorization dependent by _Header
etag master LocalLastChangedAt
{
  update ( features : instance );
  delete ( features : instance );
  association _Header { with draft; }

  field ( readonly ) ItemUuid, HeaderUuid, PurchaseRequisitionItem, MaterialDescription, MaterialGroup,
                     LocalCreatedBy, LocalCreatedAt, LocalLastChangedBy, LocalLastChangedAt;
  field ( mandatory ) Plant, Material, RequestedQuantity, BaseUnit, DeliveryDate;

  validation validateItem on save { create; field Plant, Material, RequestedQuantity, BaseUnit, DeliveryDate; }

  mapping for zdcmm_solped_i control zs_dcmm_solped_i_x corresponding
  {
    ItemUuid                       = item_uuid;
    HeaderUuid                     = header_uuid;
    PurchaseRequisitionItem        = bnfpo;
    Plant                          = werks;
    StorageLocation                = lgort;
    AccountAssignmentCategory      = knttp;
    PurchasingDocumentItemCategory = pstyp;
    Material                       = matnr;
    RequestedQuantity              = menge;
    BaseUnit                       = meins;
    DeliveryDate                   = lfdat;
    RequirementTracking            = bednr;
    ItemText                       = text;
    PurchaseRequisitionPrice       = preis;
    PurReqnItemCurrency            = waers;
    GLAccount                      = sakto;
    CostCenter                     = kostl;
    PerformancePeriodStartDate     = startdate;
    PerformancePeriodEndDate       = enddate;
    LocalCreatedBy                 = local_created_by;
    LocalCreatedAt                 = local_created_at;
    LocalLastChangedBy             = local_last_changed_by;
    LocalLastChangedAt             = local_last_changed_at;
  }
}
```

Diferencias con managed: `unmanaged`, sin `persistent table`, `early numbering` en lugar de `numbering : managed`, `mapping … control` y sin `with additional save` (el saver propio ya existe).

Con draft, el framework gestiona solo las instancias **draft**. Los métodos `create`, `update`, `delete`, `read` y `lock` del pool se llaman para las instancias **activas** (al activar un draft, al editar, o por EML / API).

---

## 3. Clase buffer `ZCL_DCMM_SOLPED_BUFFER`

Guarda en memoria lo que cambia en la LUW y lo graba en `save`. Singleton: el pool y el saver comparten la misma instancia.

```abap
CLASS zcl_dcmm_solped_buffer DEFINITION PUBLIC FINAL CREATE PRIVATE.
  PUBLIC SECTION.
    TYPES: tt_header_create TYPE TABLE FOR CREATE zr_dcmm_solped_h\\Header,
           tt_header_update TYPE TABLE FOR UPDATE zr_dcmm_solped_h\\Header,
           tt_header_delete TYPE TABLE FOR DELETE zr_dcmm_solped_h\\Header,
           tt_header_read   TYPE TABLE FOR READ IMPORT zr_dcmm_solped_h\\Header,
           tt_header_result TYPE TABLE FOR READ RESULT zr_dcmm_solped_h\\Header,
           tt_item_create   TYPE TABLE FOR CREATE zr_dcmm_solped_h\\Header\_Item,
           tt_item_update   TYPE TABLE FOR UPDATE zr_dcmm_solped_h\\Item,
           tt_item_delete   TYPE TABLE FOR DELETE zr_dcmm_solped_h\\Item,
           tt_item_read     TYPE TABLE FOR READ IMPORT zr_dcmm_solped_h\\Item,
           tt_item_result   TYPE TABLE FOR READ RESULT zr_dcmm_solped_h\\Item,
           tt_item_rba      TYPE TABLE FOR READ IMPORT zr_dcmm_solped_h\\Header\_Item,
           tt_item_rba_res  TYPE TABLE FOR READ RESULT zr_dcmm_solped_h\\Header\_Item,
           tt_item_links    TYPE TABLE FOR READ LINK zr_dcmm_solped_h\\Header\_Item,
           tt_header_rba    TYPE TABLE FOR READ IMPORT zr_dcmm_solped_h\\Item\_Header,
           tt_header_rba_res TYPE TABLE FOR READ RESULT zr_dcmm_solped_h\\Item\_Header,
           tt_header_links  TYPE TABLE FOR READ LINK zr_dcmm_solped_h\\Item\_Header,
           ty_mapped        TYPE RESPONSE FOR MAPPED EARLY zr_dcmm_solped_h,
           ty_failed        TYPE RESPONSE FOR FAILED EARLY zr_dcmm_solped_h,
           ty_reported      TYPE RESPONSE FOR REPORTED EARLY zr_dcmm_solped_h,
           ty_reported_late TYPE RESPONSE FOR REPORTED LATE zr_dcmm_solped_h.

    CLASS-METHODS get_instance
      RETURNING VALUE(ro_instance) TYPE REF TO zcl_dcmm_solped_buffer.

    METHODS earlynumbering_header
      IMPORTING it_entities TYPE tt_header_create
      CHANGING  cs_mapped   TYPE ty_mapped
                cs_failed   TYPE ty_failed.

    METHODS earlynumbering_item
      IMPORTING it_entities TYPE tt_item_create
      CHANGING  cs_mapped   TYPE ty_mapped
                cs_failed   TYPE ty_failed.

    METHODS create_header
      IMPORTING it_entities TYPE tt_header_create
      CHANGING  cs_mapped   TYPE ty_mapped.

    METHODS update_header
      IMPORTING it_entities TYPE tt_header_update
      CHANGING  cs_failed   TYPE ty_failed.

    METHODS delete_header
      IMPORTING it_keys TYPE tt_header_delete.

    METHODS read_header
      IMPORTING it_keys   TYPE tt_header_read
      CHANGING  ct_result TYPE tt_header_result
                cs_failed TYPE ty_failed.

    METHODS create_item
      IMPORTING it_entities TYPE tt_item_create
      CHANGING  cs_mapped   TYPE ty_mapped.

    METHODS update_item
      IMPORTING it_entities TYPE tt_item_update
      CHANGING  cs_failed   TYPE ty_failed.

    METHODS delete_item
      IMPORTING it_keys TYPE tt_item_delete.

    METHODS read_item
      IMPORTING it_keys   TYPE tt_item_read
      CHANGING  ct_result TYPE tt_item_result
                cs_failed TYPE ty_failed.

    METHODS read_items_of_header
      IMPORTING it_keys             TYPE tt_item_rba
                iv_result_requested TYPE abp_behv_flag
      CHANGING  ct_result           TYPE tt_item_rba_res
                ct_links            TYPE tt_item_links.

    METHODS read_header_of_item
      IMPORTING it_keys             TYPE tt_header_rba
                iv_result_requested TYPE abp_behv_flag
      CHANGING  ct_result           TYPE tt_header_rba_res
                ct_links            TYPE tt_header_links
                cs_failed           TYPE ty_failed.

    METHODS add_pr_link
      IMPORTING iv_header_uuid TYPE sysuuid_x16 OPTIONAL
                iv_item_uuid   TYPE sysuuid_x16 OPTIONAL
                iv_pid         TYPE abp_behv_pid.

    METHODS save.
    METHODS cleanup.

  PRIVATE SECTION.
    TYPES: tt_db_header TYPE STANDARD TABLE OF zdcmm_solped_h WITH EMPTY KEY,
           tt_db_item   TYPE STANDARD TABLE OF zdcmm_solped_i WITH EMPTY KEY,
           tt_uuid      TYPE STANDARD TABLE OF sysuuid_x16 WITH EMPTY KEY,
           BEGIN OF ty_pr_link,
             header_uuid TYPE sysuuid_x16,
             item_uuid   TYPE sysuuid_x16,
             pid         TYPE abp_behv_pid,
           END OF ty_pr_link,
           tt_pr_link TYPE STANDARD TABLE OF ty_pr_link WITH EMPTY KEY.

    CLASS-DATA go_instance TYPE REF TO zcl_dcmm_solped_buffer.

    DATA: mt_header     TYPE tt_db_header,   " Estado final de cabeceras creadas o modificadas
          mt_item       TYPE tt_db_item,     " Estado final de posiciones creadas o modificadas
          mt_header_del TYPE tt_uuid,
          mt_item_del   TYPE tt_uuid,
          mt_pr_link    TYPE tt_pr_link.

    METHODS merge_fields
      IMPORTING is_new     TYPE any
                is_control TYPE any
      CHANGING  cs_target  TYPE any.

    METHODS get_header_base
      IMPORTING iv_header_uuid TYPE sysuuid_x16
      RETURNING VALUE(rs_db)   TYPE zdcmm_solped_h.

    METHODS get_item_base
      IMPORTING iv_item_uuid TYPE sysuuid_x16
      RETURNING VALUE(rs_db) TYPE zdcmm_solped_i.
ENDCLASS.


CLASS zcl_dcmm_solped_buffer IMPLEMENTATION.

  METHOD get_instance.
    IF go_instance IS NOT BOUND.
      go_instance = NEW #( ).
    ENDIF.
    ro_instance = go_instance.
  ENDMETHOD.

  METHOD earlynumbering_header.
    " Un UUID por instancia (el ejemplo original asignaba el mismo a todas)
    LOOP AT it_entities INTO DATA(ls_entity).
      IF ls_entity-HeaderUuid IS NOT INITIAL.
        APPEND VALUE #( %cid       = ls_entity-%cid
                        %is_draft  = ls_entity-%is_draft
                        HeaderUuid = ls_entity-HeaderUuid ) TO cs_mapped-header.
        CONTINUE.
      ENDIF.

      TRY.
          DATA(lv_uuid) = cl_system_uuid=>create_uuid_x16_static( ).
        CATCH cx_uuid_error.
          APPEND VALUE #( %cid      = ls_entity-%cid
                          %is_draft = ls_entity-%is_draft ) TO cs_failed-header.
          CONTINUE.
      ENDTRY.

      APPEND VALUE #( %cid       = ls_entity-%cid
                      %is_draft  = ls_entity-%is_draft
                      HeaderUuid = lv_uuid ) TO cs_mapped-header.
    ENDLOOP.
  ENDMETHOD.

  METHOD earlynumbering_item.
    " Se agrega a mapped por cada posición (el original sobrescribía y dejaba solo la última)
    LOOP AT it_entities INTO DATA(ls_entity).
      LOOP AT ls_entity-%target INTO DATA(ls_target).
        IF ls_target-ItemUuid IS NOT INITIAL.
          APPEND VALUE #( %cid      = ls_target-%cid
                          %is_draft = ls_target-%is_draft
                          ItemUuid  = ls_target-ItemUuid ) TO cs_mapped-item.
          CONTINUE.
        ENDIF.

        TRY.
            DATA(lv_uuid) = cl_system_uuid=>create_uuid_x16_static( ).
          CATCH cx_uuid_error.
            APPEND VALUE #( %cid      = ls_target-%cid
                            %is_draft = ls_target-%is_draft ) TO cs_failed-item.
            CONTINUE.
        ENDTRY.

        APPEND VALUE #( %cid      = ls_target-%cid
                        %is_draft = ls_target-%is_draft
                        ItemUuid  = lv_uuid ) TO cs_mapped-item.
      ENDLOOP.
    ENDLOOP.
  ENDMETHOD.

  METHOD create_header.
    GET TIME STAMP FIELD DATA(lv_now).

    LOOP AT it_entities INTO DATA(ls_entity).
      DATA(ls_db) = CORRESPONDING zdcmm_solped_h( ls_entity MAPPING FROM ENTITY ).

      " En unmanaged los campos administrativos no se llenan solos
      ls_db-local_created_by      = COND #( WHEN ls_db-local_created_by IS INITIAL THEN sy-uname ELSE ls_db-local_created_by ).
      ls_db-local_created_at      = COND #( WHEN ls_db-local_created_at IS INITIAL THEN lv_now ELSE ls_db-local_created_at ).
      ls_db-local_last_changed_by = sy-uname.
      ls_db-local_last_changed_at = lv_now.
      ls_db-last_changed_at       = lv_now.

      DELETE mt_header WHERE header_uuid = ls_db-header_uuid.
      APPEND ls_db TO mt_header.   " Se acumula: nunca reemplazar el buffer completo

      APPEND VALUE #( %cid       = ls_entity-%cid
                      HeaderUuid = ls_db-header_uuid ) TO cs_mapped-header.
    ENDLOOP.
  ENDMETHOD.

  METHOD update_header.
    GET TIME STAMP FIELD DATA(lv_now).

    LOOP AT it_entities INTO DATA(ls_entity).
      DATA(ls_db) = get_header_base( ls_entity-HeaderUuid ).
      IF ls_db IS INITIAL.
        APPEND VALUE #( %tky        = ls_entity-%tky
                        %fail-cause = if_abap_behv=>cause-not_found ) TO cs_failed-header.
        CONTINUE.
      ENDIF.

      merge_fields( EXPORTING is_new     = CORRESPONDING zdcmm_solped_h( ls_entity MAPPING FROM ENTITY )
                              is_control = CORRESPONDING zs_dcmm_solped_h_x( ls_entity MAPPING FROM ENTITY USING CONTROL )
                    CHANGING  cs_target  = ls_db ).

      ls_db-local_last_changed_by = sy-uname.
      ls_db-local_last_changed_at = lv_now.
      ls_db-last_changed_at       = lv_now.

      DELETE mt_header WHERE header_uuid = ls_db-header_uuid.
      APPEND ls_db TO mt_header.
    ENDLOOP.
  ENDMETHOD.

  METHOD delete_header.
    LOOP AT it_keys INTO DATA(ls_key).
      DELETE mt_header WHERE header_uuid = ls_key-HeaderUuid.
      DELETE mt_item WHERE header_uuid = ls_key-HeaderUuid.
      APPEND ls_key-HeaderUuid TO mt_header_del.
    ENDLOOP.
  ENDMETHOD.

  METHOD read_header.
    LOOP AT it_keys INTO DATA(ls_key).
      DATA(ls_db) = get_header_base( ls_key-HeaderUuid ).
      IF ls_db IS INITIAL.
        APPEND VALUE #( %tky        = ls_key-%tky
                        %fail-cause = if_abap_behv=>cause-not_found ) TO cs_failed-header.
        CONTINUE.
      ENDIF.
      APPEND CORRESPONDING #( ls_db MAPPING TO ENTITY ) TO ct_result.
    ENDLOOP.
  ENDMETHOD.

  METHOD create_item.
    GET TIME STAMP FIELD DATA(lv_now).

    LOOP AT it_entities INTO DATA(ls_entity).
      LOOP AT ls_entity-%target INTO DATA(ls_target).
        DATA(ls_db) = CORRESPONDING zdcmm_solped_i( ls_target MAPPING FROM ENTITY ).
        ls_db-header_uuid           = ls_entity-HeaderUuid.
        ls_db-local_created_by      = sy-uname.
        ls_db-local_created_at      = lv_now.
        ls_db-local_last_changed_by = sy-uname.
        ls_db-local_last_changed_at = lv_now.

        DELETE mt_item WHERE item_uuid = ls_db-item_uuid.
        APPEND ls_db TO mt_item.

        APPEND VALUE #( %cid     = ls_target-%cid
                        ItemUuid = ls_db-item_uuid ) TO cs_mapped-item.
      ENDLOOP.
    ENDLOOP.
  ENDMETHOD.

  METHOD update_item.
    GET TIME STAMP FIELD DATA(lv_now).

    LOOP AT it_entities INTO DATA(ls_entity).
      DATA(ls_db) = get_item_base( ls_entity-ItemUuid ).
      IF ls_db IS INITIAL.
        APPEND VALUE #( %tky        = ls_entity-%tky
                        %fail-cause = if_abap_behv=>cause-not_found ) TO cs_failed-item.
        CONTINUE.
      ENDIF.

      merge_fields( EXPORTING is_new     = CORRESPONDING zdcmm_solped_i( ls_entity MAPPING FROM ENTITY )
                              is_control = CORRESPONDING zs_dcmm_solped_i_x( ls_entity MAPPING FROM ENTITY USING CONTROL )
                    CHANGING  cs_target  = ls_db ).

      ls_db-local_last_changed_by = sy-uname.
      ls_db-local_last_changed_at = lv_now.

      DELETE mt_item WHERE item_uuid = ls_db-item_uuid.
      APPEND ls_db TO mt_item.
    ENDLOOP.
  ENDMETHOD.

  METHOD delete_item.
    LOOP AT it_keys INTO DATA(ls_key).
      DELETE mt_item WHERE item_uuid = ls_key-ItemUuid.
      APPEND ls_key-ItemUuid TO mt_item_del.
    ENDLOOP.
  ENDMETHOD.

  METHOD read_item.
    LOOP AT it_keys INTO DATA(ls_key).
      DATA(ls_db) = get_item_base( ls_key-ItemUuid ).
      IF ls_db IS INITIAL.
        APPEND VALUE #( %tky        = ls_key-%tky
                        %fail-cause = if_abap_behv=>cause-not_found ) TO cs_failed-item.
        CONTINUE.
      ENDIF.
      APPEND CORRESPONDING #( ls_db MAPPING TO ENTITY ) TO ct_result.
    ENDLOOP.
  ENDMETHOD.

  METHOD read_items_of_header.
    DATA lt_items TYPE tt_db_item.

    IF it_keys IS INITIAL.
      RETURN.
    ENDIF.

    SELECT * FROM zdcmm_solped_i                       " fila completa: se devuelve entera
      FOR ALL ENTRIES IN @it_keys
      WHERE header_uuid = @it_keys-HeaderUuid
      INTO TABLE @lt_items.

    " Superponer lo pendiente de grabar en esta LUW
    LOOP AT mt_item INTO DATA(ls_buffered).
      IF line_exists( it_keys[ HeaderUuid = ls_buffered-header_uuid ] ).
        DELETE lt_items WHERE item_uuid = ls_buffered-item_uuid.
        APPEND ls_buffered TO lt_items.
      ENDIF.
    ENDLOOP.
    LOOP AT mt_item_del INTO DATA(lv_deleted).
      DELETE lt_items WHERE item_uuid = lv_deleted.
    ENDLOOP.

    LOOP AT lt_items INTO DATA(ls_item).
      APPEND VALUE #( source-HeaderUuid = ls_item-header_uuid
                      target-ItemUuid   = ls_item-item_uuid ) TO ct_links.
      IF iv_result_requested = abap_true.
        APPEND CORRESPONDING #( ls_item MAPPING TO ENTITY ) TO ct_result.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.

  METHOD read_header_of_item.
    LOOP AT it_keys INTO DATA(ls_key).
      DATA(ls_item) = get_item_base( ls_key-ItemUuid ).
      DATA(ls_header) = get_header_base( ls_item-header_uuid ).
      IF ls_header IS INITIAL.
        APPEND VALUE #( %tky        = ls_key-%tky
                        %fail-cause = if_abap_behv=>cause-not_found ) TO cs_failed-item.
        CONTINUE.
      ENDIF.

      APPEND VALUE #( source-ItemUuid   = ls_item-item_uuid
                      target-HeaderUuid = ls_header-header_uuid ) TO ct_links.
      IF iv_result_requested = abap_true.
        APPEND CORRESPONDING #( ls_header MAPPING TO ENTITY ) TO ct_result.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.

  METHOD add_pr_link.
    APPEND VALUE #( header_uuid = iv_header_uuid
                    item_uuid   = iv_item_uuid
                    pid         = iv_pid ) TO mt_pr_link.
  ENDMETHOD.

  METHOD save.
    DATA: lt_item_del   TYPE tt_db_item,
          lt_header_del TYPE tt_db_header,
          lt_header_rng TYPE RANGE OF sysuuid_x16.

    " >>> En un unmanaged real, aquí se llama a la BAPI / FM / clase legada en lugar de MODIFY
    IF mt_header IS NOT INITIAL.
      MODIFY zdcmm_solped_h FROM TABLE @mt_header.
    ENDIF.

    IF mt_item IS NOT INITIAL.
      MODIFY zdcmm_solped_i FROM TABLE @mt_item.
    ENDIF.

    IF mt_item_del IS NOT INITIAL.
      lt_item_del = VALUE #( FOR lv_uuid IN mt_item_del ( item_uuid = lv_uuid ) ).
      DELETE zdcmm_solped_i FROM TABLE @lt_item_del.
    ENDIF.

    IF mt_header_del IS NOT INITIAL.
      lt_header_del = VALUE #( FOR lv_uuid IN mt_header_del ( header_uuid = lv_uuid ) ).
      lt_header_rng = VALUE #( FOR lv_uuid IN mt_header_del ( sign = 'I' option = 'EQ' low = lv_uuid ) ).
      DELETE zdcmm_solped_h FROM TABLE @lt_header_del.
      DELETE FROM zdcmm_solped_i WHERE header_uuid IN @lt_header_rng.
    ENDIF.
    " <<<

    " Número de la SolPed creada en la acción (numeración tardía del BO estándar)
    LOOP AT mt_pr_link INTO DATA(ls_link).
      IF ls_link-header_uuid IS NOT INITIAL.
        CONVERT KEY OF i_purchaserequisitiontp FROM ls_link-pid TO DATA(ls_pr_key).
        UPDATE zdcmm_solped_h SET banfn = @ls_pr_key-purchaserequisition
          WHERE header_uuid = @ls_link-header_uuid.
      ELSE.
        " TODO: confirmar en ADT que la posición también usa numeración tardía (%pid)
        CONVERT KEY OF i_purchasereqnitemtp FROM ls_link-pid TO DATA(ls_pr_item_key).
        UPDATE zdcmm_solped_i SET bnfpo = @ls_pr_item_key-purchaserequisitionitem
          WHERE item_uuid = @ls_link-item_uuid.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.

  METHOD cleanup.
    " Sin esto, el buffer sobrevive a la LUW y se vuelve a grabar en la siguiente
    CLEAR: mt_header, mt_item, mt_header_del, mt_item_del, mt_pr_link.
  ENDMETHOD.

  METHOD merge_fields.
    " Copia a cs_target solo los campos marcados en la estructura de control
    DATA(lo_struct) = CAST cl_abap_structdescr( cl_abap_typedescr=>describe_by_data( is_control ) ).

    LOOP AT lo_struct->components INTO DATA(ls_component).
      ASSIGN COMPONENT ls_component-name OF STRUCTURE is_control TO FIELD-SYMBOL(<lv_flag>).
      IF sy-subrc <> 0 OR <lv_flag> <> abap_true.
        CONTINUE.
      ENDIF.

      ASSIGN COMPONENT ls_component-name OF STRUCTURE is_new TO FIELD-SYMBOL(<lv_new>).
      IF sy-subrc <> 0.
        CONTINUE.
      ENDIF.
      ASSIGN COMPONENT ls_component-name OF STRUCTURE cs_target TO FIELD-SYMBOL(<lv_target>).
      IF sy-subrc <> 0.
        CONTINUE.
      ENDIF.

      <lv_target> = <lv_new>.
    ENDLOOP.
  ENDMETHOD.

  METHOD get_header_base.
    IF line_exists( mt_header_del[ table_line = iv_header_uuid ] ).
      RETURN.
    ENDIF.

    rs_db = VALUE #( mt_header[ header_uuid = iv_header_uuid ] OPTIONAL ).
    IF rs_db IS INITIAL.
      SELECT SINGLE * FROM zdcmm_solped_h                 " fila completa: base para mezclar
        WHERE header_uuid = @iv_header_uuid
        INTO @rs_db.
    ENDIF.
  ENDMETHOD.

  METHOD get_item_base.
    IF line_exists( mt_item_del[ table_line = iv_item_uuid ] ).
      RETURN.
    ENDIF.

    rs_db = VALUE #( mt_item[ item_uuid = iv_item_uuid ] OPTIONAL ).
    IF rs_db IS INITIAL.
      SELECT SINGLE * FROM zdcmm_solped_i                 " fila completa: base para mezclar
        WHERE item_uuid = @iv_item_uuid
        INTO @rs_db.
    ENDIF.
  ENDMETHOD.

ENDCLASS.
```

> `SELECT *` se admite aquí porque el buffer necesita la fila completa para mezclarla y devolverla; es la única excepción a la regla de `abap-s4h-estandares`.
> `update_header` y `update_item` leen de a una fila (`SELECT SINGLE` dentro del `LOOP`). Para cargas masivas por API, precargar con un `SELECT … FOR ALL ENTRIES` antes del bucle.

---

## 4. Behavior pool: operaciones estándar

En `locals_imp` de `ZBP_R_DCMM_SOLPED_H`. El handler solo delega en el buffer; el bloqueo y sus mensajes se hacen aquí porque `new_message` solo existe en el handler.

```abap
CLASS lhc_header DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    CONSTANTS: gc_msgid        TYPE symsgid VALUE 'ZDC_MM',
               gc_state_header TYPE string VALUE 'VALIDATE_HEADER',
               gc_separator    TYPE c LENGTH 1 VALUE ';',
               gc_file_columns TYPE i VALUE 10.

    METHODS earlynumbering_create FOR NUMBERING
      IMPORTING entities FOR CREATE Header.

    METHODS create FOR MODIFY
      IMPORTING entities FOR CREATE Header.

    METHODS update FOR MODIFY
      IMPORTING entities FOR UPDATE Header.

    METHODS delete FOR MODIFY
      IMPORTING keys FOR DELETE Header.

    METHODS read FOR READ
      IMPORTING keys FOR READ Header RESULT result.

    METHODS lock FOR LOCK
      IMPORTING keys FOR LOCK Header.

    METHODS earlynumbering_cba_Item FOR NUMBERING
      IMPORTING entities FOR CREATE Header\_Item.

    METHODS cba_Item FOR MODIFY
      IMPORTING entities_cba FOR CREATE Header\_Item.

    METHODS rba_Item FOR READ
      IMPORTING keys_rba FOR READ Header\_Item FULL result_requested RESULT result LINK association_links.

    " + métodos de autorización, features, acciones, determinación y validación (§5)
ENDCLASS.

CLASS lhc_header IMPLEMENTATION.

  METHOD earlynumbering_create.
    zcl_dcmm_solped_buffer=>get_instance( )->earlynumbering_header(
      EXPORTING it_entities = entities
      CHANGING  cs_mapped   = mapped
                cs_failed   = failed ).
  ENDMETHOD.

  METHOD create.
    zcl_dcmm_solped_buffer=>get_instance( )->create_header(
      EXPORTING it_entities = entities
      CHANGING  cs_mapped   = mapped ).
  ENDMETHOD.

  METHOD update.
    zcl_dcmm_solped_buffer=>get_instance( )->update_header(
      EXPORTING it_entities = entities
      CHANGING  cs_failed   = failed ).
  ENDMETHOD.

  METHOD delete.
    zcl_dcmm_solped_buffer=>get_instance( )->delete_header( keys ).
  ENDMETHOD.

  METHOD read.
    zcl_dcmm_solped_buffer=>get_instance( )->read_header(
      EXPORTING it_keys   = keys
      CHANGING  ct_result = result
                cs_failed = failed ).
  ENDMETHOD.

  METHOD lock.
    " El ejemplo original no bloqueaba: dos usuarios podían editar a la vez
    LOOP AT keys INTO DATA(ls_key).
      CALL FUNCTION 'ENQUEUE_EZDCMM_SOLPED'
        EXPORTING
          header_uuid    = ls_key-HeaderUuid
        EXCEPTIONS
          foreign_lock   = 1
          system_failure = 2
          OTHERS         = 3.
      IF sy-subrc <> 0.
        APPEND VALUE #( HeaderUuid  = ls_key-HeaderUuid
                        %fail-cause = if_abap_behv=>cause-locked ) TO failed-header.
        APPEND VALUE #( HeaderUuid = ls_key-HeaderUuid
                        %msg       = new_message( id       = gc_msgid
                                                  number   = '007'
                                                  severity = if_abap_behv_message=>severity-error
                                                  v1       = sy-msgv1 ) ) TO reported-header.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.

  METHOD earlynumbering_cba_Item.
    zcl_dcmm_solped_buffer=>get_instance( )->earlynumbering_item(
      EXPORTING it_entities = entities
      CHANGING  cs_mapped   = mapped
                cs_failed   = failed ).
  ENDMETHOD.

  METHOD cba_Item.
    zcl_dcmm_solped_buffer=>get_instance( )->create_item(
      EXPORTING it_entities = entities_cba
      CHANGING  cs_mapped   = mapped ).
  ENDMETHOD.

  METHOD rba_Item.
    zcl_dcmm_solped_buffer=>get_instance( )->read_items_of_header(
      EXPORTING it_keys             = keys_rba
                iv_result_requested = result_requested
      CHANGING  ct_result           = result
                ct_links            = association_links ).
  ENDMETHOD.

  " + implementación de §5

ENDCLASS.

CLASS lhc_item DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    CONSTANTS: gc_msgid      TYPE symsgid VALUE 'ZDC_MM',
               gc_state_item TYPE string VALUE 'VALIDATE_ITEM'.

    METHODS update FOR MODIFY
      IMPORTING entities FOR UPDATE Item.

    METHODS delete FOR MODIFY
      IMPORTING keys FOR DELETE Item.

    METHODS read FOR READ
      IMPORTING keys FOR READ Item RESULT result.

    METHODS rba_Header FOR READ
      IMPORTING keys_rba FOR READ Item\_Header FULL result_requested RESULT result LINK association_links.

    " + get_instance_features y validateItem (§5)
ENDCLASS.

CLASS lhc_item IMPLEMENTATION.

  METHOD update.
    zcl_dcmm_solped_buffer=>get_instance( )->update_item(
      EXPORTING it_entities = entities
      CHANGING  cs_failed   = failed ).
  ENDMETHOD.

  METHOD delete.
    zcl_dcmm_solped_buffer=>get_instance( )->delete_item( keys ).
  ENDMETHOD.

  METHOD read.
    zcl_dcmm_solped_buffer=>get_instance( )->read_item(
      EXPORTING it_keys   = keys
      CHANGING  ct_result = result
                cs_failed = failed ).
  ENDMETHOD.

  METHOD rba_Header.
    " El ejemplo original lo dejaba vacío: la navegación posición → cabecera no funcionaba por EML
    zcl_dcmm_solped_buffer=>get_instance( )->read_header_of_item(
      EXPORTING it_keys             = keys_rba
                iv_result_requested = result_requested
      CHANGING  ct_result           = result
                ct_links            = association_links
                cs_failed           = failed ).
  ENDMETHOD.

  " + implementación de §5

ENDCLASS.

CLASS lsc_zr_dcmm_solped_h DEFINITION INHERITING FROM cl_abap_behavior_saver.
  PROTECTED SECTION.
    METHODS finalize REDEFINITION.
    METHODS check_before_save REDEFINITION.
    METHODS save REDEFINITION.
    METHODS cleanup REDEFINITION.
    METHODS cleanup_finalize REDEFINITION.
ENDCLASS.

CLASS lsc_zr_dcmm_solped_h IMPLEMENTATION.

  METHOD finalize.
  ENDMETHOD.

  METHOD check_before_save.
  ENDMETHOD.

  METHOD save.
    zcl_dcmm_solped_buffer=>get_instance( )->save( ).
  ENDMETHOD.

  METHOD cleanup.
    zcl_dcmm_solped_buffer=>get_instance( )->cleanup( ).
  ENDMETHOD.

  METHOD cleanup_finalize.
    zcl_dcmm_solped_buffer=>get_instance( )->cleanup( ).
  ENDMETHOD.

ENDCLASS.
```

---

## 5. Autorizaciones, features, acciones, determinación y validaciones

Copiar de `../abap-s4h-rap-managed/references/plantilla-managed-draft.md` §5 los métodos de `lhc_header` y `lhc_item` (`get_global_authorizations`, `get_instance_authorizations`, `get_instance_features`, `createPurchaseRequisition`, `changeDeliveryDate`, `copyRequest`, `fillItemsFromFile`, `validateHeader`, `validateItem`) con **dos cambios**:

1. **No existe `lcl_buffer`.** En `createPurchaseRequisition`, reemplazar los dos `APPEND … TO lcl_buffer=>gt_pr_header / gt_pr_item` por:

   ```abap
       LOOP AT ls_mapped_pr-purchaserequisition INTO DATA(ls_map_h).
         zcl_dcmm_solped_buffer=>get_instance( )->add_pr_link(
           iv_header_uuid = CONV sysuuid_x16( ls_map_h-%cid )
           iv_pid         = ls_map_h-%pid ).
       ENDLOOP.
       LOOP AT ls_mapped_pr-purchaserequisitionitem INTO DATA(ls_map_i).
         zcl_dcmm_solped_buffer=>get_instance( )->add_pr_link(
           iv_item_uuid = CONV sysuuid_x16( ls_map_i-%cid )
           iv_pid       = ls_map_i-%pid ).
       ENDLOOP.
   ```

2. **No hay saver de managed** (`save_modified`): el número de la SolPed lo graba `ZCL_DCMM_SOLPED_BUFFER->save`.

Los `READ ENTITIES` / `MODIFY ENTITIES … IN LOCAL MODE` de esos métodos funcionan igual: para instancias draft los atiende el framework; para activas, los métodos de §4.

---

## 6. Unmanaged sobre una BAPI o código legado

Cuando la persistencia no es una tabla Z propia:

| Pieza | Cambio |
|---|---|
| `create_*` / `update_*` / `delete_*` del buffer | Igual: solo acumulan en memoria. Nunca llamar a la BAPI aquí. |
| Validaciones previas de la BAPI | En `check_before_save` del saver, con modo test de la BAPI si existe (`TESTRUN = 'X'`), devolviendo `failed` / `reported`. |
| `save` del buffer | Llamar a la BAPI con lo acumulado. **Sin** `BAPI_TRANSACTION_COMMIT`: el commit lo hace el framework. Si la BAPI devuelve error en `save`, ya es tarde para cancelar: por eso se valida en `check_before_save`. |
| `read_*` | Leer con la BAPI `GETDETAIL` o con CDS liberadas `I_*`, no con tablas internas de SAP. |
| Numeración | Si la BAPI asigna el número, usar `late numbering` en la behavior definition y `adjust_numbers` en el saver en lugar de `early numbering`. |
| Bloqueo | El objeto de bloqueo estándar del documento (`ENQUEUE_E…`), no uno Z. Verificar el nombre en SE11. |
