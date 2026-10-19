# Plantilla RAP managed con draft — cabecera y posición

Ejemplo completo: **solicitud interna que genera una solicitud de pedido (SolPed)**, módulo `MM`, objeto `SOLPED`. Para otro objeto de negocio, reemplazar `MM`, `SOLPED`, los campos y la acción `createPurchaseRequisition`. La estructura, las secciones y las reglas se mantienen.

Requiere S/4HANA **2022 o superior** (`strict ( 2 )`, como el sistema donde se validó el ejemplo de referencia). En 2020/2021 quitar `strict ( 2 )` y revisar los avisos del editor.

Orden de creación en ADT (cada paso debe activar sin errores antes de seguir):

1. Tablas `ZDCMM_SOLPED_H` y `ZDCMM_SOLPED_I` (§1)
2. CDS `ZR_DCMM_SOLPED_I` y `ZR_DCMM_SOLPED_H` (§2) — activar juntas
3. Behavior definition `ZR_DCMM_SOLPED_H` (§3) → quick fix para crear las **tablas draft** y el **behavior pool**
4. Entidad abstracta `ZA_DCMM_SOLPED_POPUP` (§4)
5. Behavior pool `ZBP_R_DCMM_SOLPED_H` (§5)
6. CDS projection y behavior projection (§6)
7. Metadata extensions → ver [ui-anotaciones.md](ui-anotaciones.md)
8. Service definition, service binding y publicación (§7)

---

## 1. Tablas de persistencia

### `ZDCMM_SOLPED_H`

```
@EndUserText.label : 'Solicitud interna - cabecera'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zdcmm_solped_h {
  key client            : abap.clnt not null;
  key header_uuid       : sysuuid_x16 not null;
  banfn                 : banfn;
  bsart                 : bbsrt;
  ekorg                 : ekorg;
  ekgrp                 : ekgrp;
  afnam                 : afnam;
  attachment            : abap.rawstring(0);
  mimetype              : abap.char(128);
  filename              : abap.char(128);
  local_created_by      : abp_creation_user;
  local_created_at      : abp_creation_tstmpl;
  local_last_changed_by : abp_locinst_lastchange_user;
  local_last_changed_at : abp_locinst_lastchange_tstmpl;
  last_changed_at       : abp_lastchange_tstmpl;
}
```

### `ZDCMM_SOLPED_I`

```
@EndUserText.label : 'Solicitud interna - posición'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zdcmm_solped_i {
  key client            : abap.clnt not null;
  key item_uuid         : sysuuid_x16 not null;
  header_uuid           : sysuuid_x16 not null;
  bnfpo                 : bnfpo;
  werks                 : ewerk;
  lgort                 : lgort_d;
  knttp                 : knttp;
  pstyp                 : pstyp;
  matnr                 : matnr;
  @Semantics.quantity.unitOfMeasure : 'zdcmm_solped_i.meins'
  menge                 : bamng;
  meins                 : bamei;
  lfdat                 : eindt;
  bednr                 : bednr;
  text                  : abap.char(250);
  @Semantics.amount.currencyCode : 'zdcmm_solped_i.waers'
  preis                 : abap.curr(11,2);
  waers                 : waers;
  sakto                 : saknr;
  kostl                 : kostl;
  startdate             : abap.dats;
  enddate               : abap.dats;
  local_created_by      : abp_creation_user;
  local_created_at      : abp_creation_tstmpl;
  local_last_changed_by : abp_locinst_lastchange_user;
  local_last_changed_at : abp_locinst_lastchange_tstmpl;
}
```

> La posición no lleva `last_changed_at`: el ETag total vive solo en la cabecera.

---

## 2. CDS del BO (capa `R`)

### `ZR_DCMM_SOLPED_H` (root)

```
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Solicitud interna - cabecera'
@Metadata.ignorePropagatedAnnotations: true
define root view entity ZR_DCMM_SOLPED_H
  as select from zdcmm_solped_h
  composition [0..*] of ZR_DCMM_SOLPED_I as _Item
{
  key header_uuid           as HeaderUuid,
      banfn                 as PurchaseRequisition,
      bsart                 as PurchaseRequisitionType,
      ekorg                 as PurchasingOrganization,
      ekgrp                 as PurchasingGroup,
      afnam                 as RequisitionerName,

      @Semantics.largeObject: { mimeType: 'MimeType',
                                fileName: 'FileName',
                                contentDispositionPreference: #ATTACHMENT }
      attachment            as Attachment,
      @Semantics.mimeType: true
      mimetype              as MimeType,
      filename              as FileName,

      -- Estado calculado en la base de datos (sin clase de elementos virtuales)
      cast( case when banfn = '' then 'Pendiente'
                 else 'Con SolPed' end as abap.char( 20 ) ) as StatusText,
      cast( case when banfn = '' then 2
                 else 3 end as abap.int1 )                  as StatusCriticality,

      @Semantics.user.createdBy: true
      local_created_by      as LocalCreatedBy,
      @Semantics.systemDateTime.createdAt: true
      local_created_at      as LocalCreatedAt,
      @Semantics.user.localInstanceLastChangedBy: true
      local_last_changed_by as LocalLastChangedBy,
      @Semantics.systemDateTime.localInstanceLastChangedAt: true
      local_last_changed_at as LocalLastChangedAt,
      @Semantics.systemDateTime.lastChangedAt: true
      last_changed_at       as LastChangedAt,

      _Item
}
```

> Si el texto de estado debe traducirse, reemplazar el `case` por un dominio con valores fijos o por un elemento virtual (ver [ui-anotaciones.md](ui-anotaciones.md) §5).

### `ZR_DCMM_SOLPED_I` (hija)

```
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Solicitud interna - posición'
@Metadata.ignorePropagatedAnnotations: true
define view entity ZR_DCMM_SOLPED_I
  as select from zdcmm_solped_i
  association        to parent ZR_DCMM_SOLPED_H as _Header             on $projection.HeaderUuid = _Header.HeaderUuid
  association [0..1] to I_Product               as _Product            on $projection.Material = _Product.Product
  association [0..*] to I_ProductDescription    as _ProductDescription on $projection.Material = _ProductDescription.Product
  association [0..1] to I_UnitOfMeasure         as _UnitOfMeasure      on $projection.BaseUnit = _UnitOfMeasure.UnitOfMeasure
  association [0..1] to I_Currency              as _Currency           on $projection.PurReqnItemCurrency = _Currency.Currency
{
  key item_uuid             as ItemUuid,
      header_uuid           as HeaderUuid,
      bnfpo                 as PurchaseRequisitionItem,
      werks                 as Plant,
      lgort                 as StorageLocation,
      knttp                 as AccountAssignmentCategory,
      pstyp                 as PurchasingDocumentItemCategory,
      @ObjectModel.text.element: [ 'MaterialDescription' ]
      matnr                 as Material,
      _ProductDescription[1: Language = $session.system_language].ProductDescription as MaterialDescription,
      _Product.ProductGroup as MaterialGroup,
      @Semantics.quantity.unitOfMeasure: 'BaseUnit'
      menge                 as RequestedQuantity,
      @ObjectModel.foreignKey.association: '_UnitOfMeasure'
      meins                 as BaseUnit,
      lfdat                 as DeliveryDate,
      bednr                 as RequirementTracking,
      text                  as ItemText,
      @Semantics.amount.currencyCode: 'PurReqnItemCurrency'
      preis                 as PurchaseRequisitionPrice,
      @ObjectModel.foreignKey.association: '_Currency'
      waers                 as PurReqnItemCurrency,
      sakto                 as GLAccount,
      kostl                 as CostCenter,
      startdate             as PerformancePeriodStartDate,
      enddate               as PerformancePeriodEndDate,

      @Semantics.user.createdBy: true
      local_created_by      as LocalCreatedBy,
      @Semantics.systemDateTime.createdAt: true
      local_created_at      as LocalCreatedAt,
      @Semantics.user.localInstanceLastChangedBy: true
      local_last_changed_by as LocalLastChangedBy,
      @Semantics.systemDateTime.localInstanceLastChangedAt: true
      local_last_changed_at as LocalLastChangedAt,

      _Header,
      _Product,
      _ProductDescription,
      _UnitOfMeasure,
      _Currency
}
```

---

## 3. Behavior definition `ZR_DCMM_SOLPED_H`

```
managed implementation in class zbp_r_dcmm_solped_h unique;
strict ( 2 );
with draft;

define behavior for ZR_DCMM_SOLPED_H alias Header
persistent table zdcmm_solped_h
draft table zdcmm_solped_h_d
etag master LocalLastChangedAt
lock master total etag LastChangedAt
authorization master ( global, instance )
with additional save
{
  create ( authorization : global );
  update ( features : instance );
  delete ( features : instance );
  association _Item { create ( features : instance ); with draft; }

  field ( numbering : managed, readonly ) HeaderUuid;
  field ( readonly ) PurchaseRequisition, StatusText, StatusCriticality,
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

  mapping for zdcmm_solped_h corresponding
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
persistent table zdcmm_solped_i
draft table zdcmm_solped_i_d
etag master LocalLastChangedAt
lock dependent by _Header
authorization dependent by _Header
{
  update ( features : instance );
  delete ( features : instance );
  association _Header { with draft; }

  field ( numbering : managed, readonly ) ItemUuid;
  field ( readonly ) HeaderUuid, PurchaseRequisitionItem, MaterialDescription, MaterialGroup,
                     LocalCreatedBy, LocalCreatedAt, LocalLastChangedBy, LocalLastChangedAt;
  field ( mandatory ) Plant, Material, RequestedQuantity, BaseUnit, DeliveryDate;

  validation validateItem on save { create; field Plant, Material, RequestedQuantity, BaseUnit, DeliveryDate; }

  mapping for zdcmm_solped_i corresponding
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

Después de activar, usar los quick fix de ADT sobre `draft table` para generar `ZDCMM_SOLPED_H_D` y `ZDCMM_SOLPED_I_D` (no escribirlas a mano: deben contener todos los elementos de la CDS, incluidos `StatusText` y `StatusCriticality`) y sobre `implementation in class` para generar el pool.

`with additional save` solo es necesario porque la acción crea una SolPed con numeración tardía y hay que guardar su número (§5, saver). Si el BO no llama a otro BO, quitarlo junto con el saver.

---

## 4. Entidad abstracta `ZA_DCMM_SOLPED_POPUP`

Parámetros que Fiori muestra en un popup al ejecutar `changeDeliveryDate`.

```
@EndUserText.label: 'Parámetros: cambiar fecha de entrega'
define abstract entity ZA_DCMM_SOLPED_POPUP
{
  @EndUserText.label: 'Nueva fecha de entrega'
  NewDeliveryDate : abap.dats;
  @EndUserText.label: 'Solo posiciones sin fecha'
  OnlyEmpty       : abap_boolean;
}
```

---

## 5. Behavior pool `ZBP_R_DCMM_SOLPED_H`

### Clase global (generada)

```abap
CLASS zbp_r_dcmm_solped_h DEFINITION PUBLIC ABSTRACT FINAL FOR BEHAVIOR OF zr_dcmm_solped_h.
ENDCLASS.

CLASS zbp_r_dcmm_solped_h IMPLEMENTATION.
ENDCLASS.
```

### Local types (`Local Types` / `locals_imp`)

```abap
*"* Buffer de la SolPed creada en la acción: su número se conoce recién en el save
CLASS lcl_buffer DEFINITION FINAL.
  PUBLIC SECTION.
    TYPES: BEGIN OF ty_pr_header,
             header_uuid TYPE sysuuid_x16,
             pid         TYPE abp_behv_pid,
           END OF ty_pr_header,
           BEGIN OF ty_pr_item,
             item_uuid TYPE sysuuid_x16,
             pid       TYPE abp_behv_pid,
           END OF ty_pr_item.

    CLASS-DATA: gt_pr_header TYPE STANDARD TABLE OF ty_pr_header WITH EMPTY KEY,
                gt_pr_item   TYPE STANDARD TABLE OF ty_pr_item WITH EMPTY KEY.
ENDCLASS.

*"* Handler de la cabecera
CLASS lhc_header DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    CONSTANTS: gc_msgid        TYPE symsgid VALUE 'ZDC_MM',
               gc_state_header TYPE string VALUE 'VALIDATE_HEADER',
               gc_separator    TYPE c LENGTH 1 VALUE ';',
               gc_file_columns TYPE i VALUE 10.

    METHODS get_global_authorizations FOR GLOBAL AUTHORIZATION
      IMPORTING REQUEST requested_authorizations FOR Header RESULT result.

    METHODS get_instance_authorizations FOR INSTANCE AUTHORIZATION
      IMPORTING keys REQUEST requested_authorizations FOR Header RESULT result.

    METHODS get_instance_features FOR INSTANCE FEATURES
      IMPORTING keys REQUEST requested_features FOR Header RESULT result.

    METHODS createPurchaseRequisition FOR MODIFY
      IMPORTING keys FOR ACTION Header~createPurchaseRequisition RESULT result.

    METHODS changeDeliveryDate FOR MODIFY
      IMPORTING keys FOR ACTION Header~changeDeliveryDate RESULT result.

    METHODS copyRequest FOR MODIFY
      IMPORTING keys FOR ACTION Header~copyRequest.

    METHODS fillItemsFromFile FOR DETERMINE ON MODIFY
      IMPORTING keys FOR Header~fillItemsFromFile.

    METHODS validateHeader FOR VALIDATE ON SAVE
      IMPORTING keys FOR Header~validateHeader.
ENDCLASS.

CLASS lhc_header IMPLEMENTATION.

  METHOD get_global_authorizations.
    IF requested_authorizations-%create = if_abap_behv=>mk-on.
      " TODO: verificar objeto y campos en SU21 según el concepto de autorizaciones del cliente
      AUTHORITY-CHECK OBJECT 'M_BANF_EKO'
        ID 'ACTVT' FIELD '01'
        ID 'EKORG' DUMMY.
      result-%create = COND #( WHEN sy-subrc = 0
                               THEN if_abap_behv=>auth-allowed
                               ELSE if_abap_behv=>auth-unauthorized ).
    ENDIF.
  ENDMETHOD.

  METHOD get_instance_authorizations.
    READ ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
      ENTITY Header
        FIELDS ( PurchasingOrganization ) WITH CORRESPONDING #( keys )
      RESULT DATA(lt_header)
      FAILED failed.

    LOOP AT lt_header INTO DATA(ls_header).
      " TODO: verificar objeto y campos en SU21
      AUTHORITY-CHECK OBJECT 'M_BANF_EKO'
        ID 'ACTVT' FIELD '02'
        ID 'EKORG' FIELD ls_header-PurchasingOrganization.
      DATA(lv_change) = COND #( WHEN sy-subrc = 0
                                THEN if_abap_behv=>auth-allowed
                                ELSE if_abap_behv=>auth-unauthorized ).

      AUTHORITY-CHECK OBJECT 'M_BANF_EKO'
        ID 'ACTVT' FIELD '06'
        ID 'EKORG' FIELD ls_header-PurchasingOrganization.
      DATA(lv_delete) = COND #( WHEN sy-subrc = 0
                                THEN if_abap_behv=>auth-allowed
                                ELSE if_abap_behv=>auth-unauthorized ).

      APPEND VALUE #( %tky                              = ls_header-%tky
                      %update                           = lv_change
                      %delete                           = lv_delete
                      %action-Edit                      = lv_change
                      %action-createPurchaseRequisition = lv_change
                      %action-changeDeliveryDate        = lv_change
                      %action-copyRequest               = lv_change ) TO result.
    ENDLOOP.
  ENDMETHOD.

  METHOD get_instance_features.
    READ ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
      ENTITY Header
        FIELDS ( PurchaseRequisition ) WITH CORRESPONDING #( keys )
      RESULT DATA(lt_header)
      FAILED failed.

    LOOP AT lt_header INTO DATA(ls_header).
      " Con SolPed creada, el documento queda de solo lectura
      DATA(lv_open) = COND #( WHEN ls_header-PurchaseRequisition IS INITIAL
                              THEN if_abap_behv=>fc-o-enabled
                              ELSE if_abap_behv=>fc-o-disabled ).

      APPEND VALUE #( %tky                                        = ls_header-%tky
                      %features-%update                           = lv_open
                      %features-%delete                           = lv_open
                      %features-%assoc-_Item                      = lv_open
                      %features-%action-Edit                      = lv_open
                      %features-%action-changeDeliveryDate        = lv_open
                      " La SolPed se crea solo desde la versión activa
                      %features-%action-createPurchaseRequisition = COND #( WHEN ls_header-%is_draft = if_abap_behv=>mk-off
                                                                            THEN lv_open
                                                                            ELSE if_abap_behv=>fc-o-disabled )
                    ) TO result.
    ENDLOOP.
  ENDMETHOD.

  METHOD createPurchaseRequisition.
    DATA: lt_pr      TYPE TABLE FOR CREATE i_purchaserequisitiontp,
          lt_pr_item TYPE TABLE FOR CREATE i_purchaserequisitiontp\_purchaserequisitionitem,
          lt_pr_acct TYPE TABLE FOR CREATE i_purchasereqnitemtp\_purchasereqnacctassgmt.

    READ ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
      ENTITY Header
        ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(lt_header)
      ENTITY Header BY \_Item
        ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(lt_item).

    LOOP AT lt_header INTO DATA(ls_header).
      " El %cid de la SolPed es el UUID propio: así se enlaza en el save
      DATA(lv_cid_h) = CONV abp_behv_cid( ls_header-HeaderUuid ).

      APPEND VALUE #( %cid                    = lv_cid_h
                      purchaserequisitiontype = ls_header-PurchaseRequisitionType ) TO lt_pr.

      LOOP AT lt_item INTO DATA(ls_item) WHERE HeaderUuid = ls_header-HeaderUuid.
        DATA(lv_cid_i) = CONV abp_behv_cid( ls_item-ItemUuid ).

        APPEND VALUE #( %cid_ref = lv_cid_h
                        %target  = VALUE #( ( %cid                           = lv_cid_i
                                              plant                          = ls_item-Plant
                                              storagelocation                = ls_item-StorageLocation
                                              accountassignmentcategory      = ls_item-AccountAssignmentCategory
                                              purchasingdocumentitemcategory = ls_item-PurchasingDocumentItemCategory
                                              material                       = ls_item-Material
                                              requestedquantity              = ls_item-RequestedQuantity
                                              baseunit                       = ls_item-BaseUnit
                                              purchasinggroup                = ls_header-PurchasingGroup
                                              purchasingorganization         = ls_header-PurchasingOrganization
                                              deliverydate                   = ls_item-DeliveryDate
                                              requisitionername              = ls_header-RequisitionerName
                                              requirementtracking            = ls_item-RequirementTracking
                                              purchaserequisitionprice       = ls_item-PurchaseRequisitionPrice
                                              purreqnitemcurrency            = ls_item-PurReqnItemCurrency
                                              performanceperiodstartdate     = ls_item-PerformancePeriodStartDate
                                              performanceperiodenddate       = ls_item-PerformancePeriodEndDate ) )
                      ) TO lt_pr_item.

        IF ls_item-CostCenter IS NOT INITIAL OR ls_item-GLAccount IS NOT INITIAL.
          APPEND VALUE #( %cid_ref = lv_cid_i
                          %target  = VALUE #( ( %cid       = |A{ lv_cid_i }|
                                                costcenter = ls_item-CostCenter
                                                glaccount  = ls_item-GLAccount ) )
                        ) TO lt_pr_acct.
        ENDIF.
      ENDLOOP.
    ENDLOOP.

    " BO liberado de SAP. TODO: confirmar en ADT (API State = Released) para la versión del cliente
    MODIFY ENTITIES OF i_purchaserequisitiontp
      ENTITY purchaserequisition
        CREATE FIELDS ( purchaserequisitiontype )
          WITH lt_pr
        CREATE BY \_purchaserequisitionitem
          FIELDS ( plant storagelocation accountassignmentcategory purchasingdocumentitemcategory
                   material requestedquantity baseunit purchasinggroup purchasingorganization
                   deliverydate requisitionername requirementtracking purchaserequisitionprice
                   purreqnitemcurrency performanceperiodstartdate performanceperiodenddate )
          WITH lt_pr_item
      ENTITY purchaserequisitionitem
        CREATE BY \_purchasereqnacctassgmt
          FIELDS ( costcenter glaccount )
          WITH lt_pr_acct
      MAPPED DATA(ls_mapped_pr)
      FAILED DATA(ls_failed_pr)
      REPORTED DATA(ls_reported_pr).

    IF ls_failed_pr IS NOT INITIAL.
      LOOP AT keys INTO DATA(ls_key).
        APPEND VALUE #( %tky = ls_key-%tky ) TO failed-header.
      ENDLOOP.
      " Reenviar al usuario los mensajes del BO estándar
      LOOP AT ls_reported_pr-purchaserequisition INTO DATA(ls_rep_h).
        APPEND VALUE #( %msg = ls_rep_h-%msg ) TO reported-header.
      ENDLOOP.
      LOOP AT ls_reported_pr-purchaserequisitionitem INTO DATA(ls_rep_i).
        APPEND VALUE #( %msg = ls_rep_i-%msg ) TO reported-header.
      ENDLOOP.
      RETURN.
    ENDIF.

    " Numeración tardía: se guarda el %pid y se convierte en el save
    LOOP AT ls_mapped_pr-purchaserequisition INTO DATA(ls_map_h).
      APPEND VALUE #( header_uuid = CONV sysuuid_x16( ls_map_h-%cid )
                      pid         = ls_map_h-%pid ) TO lcl_buffer=>gt_pr_header.
    ENDLOOP.
    LOOP AT ls_mapped_pr-purchaserequisitionitem INTO DATA(ls_map_i).
      APPEND VALUE #( item_uuid = CONV sysuuid_x16( ls_map_i-%cid )
                      pid       = ls_map_i-%pid ) TO lcl_buffer=>gt_pr_item.
    ENDLOOP.

    result = VALUE #( FOR ls_res IN lt_header
                      ( %tky   = ls_res-%tky
                        %param = CORRESPONDING #( ls_res ) ) ).

    reported-header = VALUE #( BASE reported-header
                               FOR ls_res IN lt_header
                               ( %tky = ls_res-%tky
                                 %msg = new_message( id       = gc_msgid
                                                     number   = '006'
                                                     severity = if_abap_behv_message=>severity-success ) ) ).
  ENDMETHOD.

  METHOD changeDeliveryDate.
    DATA lt_update TYPE TABLE FOR UPDATE zr_dcmm_solped_h\\Item.

    READ ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
      ENTITY Header BY \_Item
        FIELDS ( HeaderUuid DeliveryDate ) WITH CORRESPONDING #( keys )
      RESULT DATA(lt_item).

    LOOP AT keys INTO DATA(ls_key).
      IF ls_key-%param-NewDeliveryDate IS INITIAL.
        APPEND VALUE #( %tky = ls_key-%tky ) TO failed-header.
        APPEND VALUE #( %tky = ls_key-%tky
                        %msg = new_message( id       = gc_msgid
                                            number   = '001'
                                            severity = if_abap_behv_message=>severity-error
                                            v1       = 'Nueva fecha de entrega' ) ) TO reported-header.
        CONTINUE.
      ENDIF.

      LOOP AT lt_item INTO DATA(ls_item) WHERE HeaderUuid = ls_key-HeaderUuid
                                           AND %is_draft  = ls_key-%is_draft.
        IF ls_key-%param-OnlyEmpty = abap_true AND ls_item-DeliveryDate IS NOT INITIAL.
          CONTINUE.
        ENDIF.
        APPEND VALUE #( %tky         = ls_item-%tky
                        DeliveryDate = ls_key-%param-NewDeliveryDate ) TO lt_update.
      ENDLOOP.
    ENDLOOP.

    IF lt_update IS NOT INITIAL.
      MODIFY ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
        ENTITY Item
          UPDATE FIELDS ( DeliveryDate ) WITH lt_update
        FAILED DATA(ls_failed)
        REPORTED DATA(ls_reported).
    ENDIF.

    READ ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
      ENTITY Header
        ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(lt_header).

    result = VALUE #( FOR ls_res IN lt_header
                      ( %tky   = ls_res-%tky
                        %param = CORRESPONDING #( ls_res ) ) ).
  ENDMETHOD.

  METHOD copyRequest.
    DATA: lt_create_h TYPE TABLE FOR CREATE zr_dcmm_solped_h\\Header,
          lt_create_i TYPE TABLE FOR CREATE zr_dcmm_solped_h\\Header\_Item.

    READ ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
      ENTITY Header
        ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(lt_header)
      ENTITY Header BY \_Item
        ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(lt_item)
      FAILED failed.

    LOOP AT lt_header INTO DATA(ls_header).
      DATA(ls_key) = keys[ KEY id %tky = ls_header-%tky ].

      " La copia nace como draft nuevo, sin número de SolPed
      APPEND VALUE #( %cid                    = ls_key-%cid
                      %is_draft               = ls_key-%param-%is_draft
                      PurchaseRequisitionType = ls_header-PurchaseRequisitionType
                      PurchasingOrganization  = ls_header-PurchasingOrganization
                      PurchasingGroup         = ls_header-PurchasingGroup
                      RequisitionerName       = ls_header-RequisitionerName ) TO lt_create_h.

      APPEND VALUE #( %cid_ref  = ls_key-%cid
                      %is_draft = ls_key-%param-%is_draft
                      %target   = VALUE #( FOR ls_item IN lt_item INDEX INTO lv_idx
                                           WHERE ( HeaderUuid = ls_header-HeaderUuid )
                                           ( %cid                           = |ITEM{ lv_idx }|
                                             %is_draft                      = ls_key-%param-%is_draft
                                             Plant                          = ls_item-Plant
                                             StorageLocation                = ls_item-StorageLocation
                                             AccountAssignmentCategory      = ls_item-AccountAssignmentCategory
                                             PurchasingDocumentItemCategory = ls_item-PurchasingDocumentItemCategory
                                             Material                       = ls_item-Material
                                             RequestedQuantity              = ls_item-RequestedQuantity
                                             BaseUnit                       = ls_item-BaseUnit
                                             DeliveryDate                   = ls_item-DeliveryDate
                                             RequirementTracking            = ls_item-RequirementTracking
                                             ItemText                       = ls_item-ItemText
                                             PurchaseRequisitionPrice       = ls_item-PurchaseRequisitionPrice
                                             PurReqnItemCurrency            = ls_item-PurReqnItemCurrency
                                             GLAccount                      = ls_item-GLAccount
                                             CostCenter                     = ls_item-CostCenter
                                             PerformancePeriodStartDate     = ls_item-PerformancePeriodStartDate
                                             PerformancePeriodEndDate       = ls_item-PerformancePeriodEndDate ) )
                    ) TO lt_create_i.
    ENDLOOP.

    MODIFY ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
      ENTITY Header
        CREATE FIELDS ( PurchaseRequisitionType PurchasingOrganization PurchasingGroup RequisitionerName )
          WITH lt_create_h
        CREATE BY \_Item
          FIELDS ( Plant StorageLocation AccountAssignmentCategory PurchasingDocumentItemCategory
                   Material RequestedQuantity BaseUnit DeliveryDate RequirementTracking ItemText
                   PurchaseRequisitionPrice PurReqnItemCurrency GLAccount CostCenter
                   PerformancePeriodStartDate PerformancePeriodEndDate )
          WITH lt_create_i
      MAPPED DATA(ls_mapped)
      FAILED DATA(ls_failed)
      REPORTED DATA(ls_reported).

    mapped-header = ls_mapped-header.
    failed-header = VALUE #( BASE failed-header FOR ls_f IN ls_failed-header ( CORRESPONDING #( ls_f ) ) ).
  ENDMETHOD.

  METHOD fillItemsFromFile.
    " Archivo CSV separado por ';' con fila de cabecera. Columnas:
    "  1 Centro | 2 Almacén | 3 Material | 4 Cantidad | 5 Unidad | 6 Fecha entrega (AAAAMMDD)
    "  7 Precio | 8 Moneda  | 9 Centro de coste | 10 Cuenta de mayor
    DATA: lt_create_i TYPE TABLE FOR CREATE zr_dcmm_solped_h\\Header\_Item,
          lt_delete_i TYPE TABLE FOR DELETE zr_dcmm_solped_h\\Item,
          lv_material TYPE matnr,
          lv_unit     TYPE meins,
          lv_counter  TYPE i.

    READ ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
      ENTITY Header
        FIELDS ( Attachment ) WITH CORRESPONDING #( keys )
      RESULT DATA(lt_header)
      ENTITY Header BY \_Item
        FIELDS ( HeaderUuid ) WITH CORRESPONDING #( keys )
      RESULT DATA(lt_item_old).

    LOOP AT lt_header INTO DATA(ls_header) WHERE Attachment IS NOT INITIAL.

      TRY.
          DATA(lv_content) = cl_abap_conv_codepage=>create_in( )->convert( ls_header-Attachment ).
        CATCH cx_sy_conversion_codepage INTO DATA(lx_conv).
          APPEND VALUE #( %tky = ls_header-%tky
                          %msg = new_message( id       = gc_msgid
                                              number   = '003'
                                              severity = if_abap_behv_message=>severity-error
                                              v1       = CONV symsgv( lx_conv->get_text( ) ) ) ) TO reported-header.
          CONTINUE.
      ENDTRY.

      REPLACE ALL OCCURRENCES OF cl_abap_char_utilities=>cr_lf IN lv_content WITH cl_abap_char_utilities=>newline.
      SPLIT lv_content AT cl_abap_char_utilities=>newline INTO TABLE DATA(lt_lines).

      " El archivo reemplaza las posiciones que tenga el draft
      lt_delete_i = VALUE #( BASE lt_delete_i
                             FOR ls_old IN lt_item_old
                             WHERE ( HeaderUuid = ls_header-HeaderUuid AND %is_draft = ls_header-%is_draft )
                             ( %tky = ls_old-%tky ) ).

      APPEND VALUE #( %tky = ls_header-%tky ) TO lt_create_i ASSIGNING FIELD-SYMBOL(<ls_create>).

      LOOP AT lt_lines INTO DATA(lv_line) FROM 2.
        DATA(lv_row) = sy-tabix.
        IF lv_line IS INITIAL.
          CONTINUE.
        ENDIF.

        SPLIT lv_line AT gc_separator INTO TABLE DATA(lt_col).
        IF lines( lt_col ) < gc_file_columns.
          APPEND VALUE #( %tky = ls_header-%tky
                          %msg = new_message( id       = gc_msgid
                                              number   = '004'
                                              severity = if_abap_behv_message=>severity-error
                                              v1       = lv_row
                                              v2       = 'número de columnas' ) ) TO reported-header.
          CONTINUE.
        ENDIF.

        DATA(lv_date) = lt_col[ 6 ].
        IF strlen( lv_date ) <> 8 OR lv_date CN '0123456789'.
          APPEND VALUE #( %tky = ls_header-%tky
                          %msg = new_message( id       = gc_msgid
                                              number   = '004'
                                              severity = if_abap_behv_message=>severity-error
                                              v1       = lv_row
                                              v2       = 'fecha de entrega' ) ) TO reported-header.
          CONTINUE.
        ENDIF.

        TRY.
            DATA(lv_quantity) = CONV bamng( lt_col[ 4 ] ).
            DATA(lv_price)    = CONV zdcmm_solped_i-preis( lt_col[ 7 ] ).
          CATCH cx_sy_conversion_error.
            APPEND VALUE #( %tky = ls_header-%tky
                            %msg = new_message( id       = gc_msgid
                                                number   = '004'
                                                severity = if_abap_behv_message=>severity-error
                                                v1       = lv_row
                                                v2       = 'cantidad o precio' ) ) TO reported-header.
            CONTINUE.
        ENDTRY.

        " MATNR de 40 caracteres: usar la conversión de S/4HANA, nunca recortar a 18
        DATA(lv_material_in) = lt_col[ 3 ].
        CALL FUNCTION 'CONVERSION_EXIT_MATN1_INPUT'
          EXPORTING
            input        = lv_material_in
          IMPORTING
            output       = lv_material
          EXCEPTIONS
            length_error = 1
            OTHERS       = 2.
        IF sy-subrc <> 0.
          APPEND VALUE #( %tky = ls_header-%tky
                          %msg = new_message( id       = gc_msgid
                                              number   = '004'
                                              severity = if_abap_behv_message=>severity-error
                                              v1       = lv_row
                                              v2       = 'material' ) ) TO reported-header.
          CONTINUE.
        ENDIF.

        DATA(lv_unit_in) = lt_col[ 5 ].
        CALL FUNCTION 'CONVERSION_EXIT_CUNIT_INPUT'
          EXPORTING
            input          = lv_unit_in
            language       = sy-langu
          IMPORTING
            output         = lv_unit
          EXCEPTIONS
            unit_not_found = 1
            OTHERS         = 2.
        IF sy-subrc <> 0.
          APPEND VALUE #( %tky = ls_header-%tky
                          %msg = new_message( id       = gc_msgid
                                              number   = '004'
                                              severity = if_abap_behv_message=>severity-error
                                              v1       = lv_row
                                              v2       = 'unidad' ) ) TO reported-header.
          CONTINUE.
        ENDIF.

        DATA(lv_costcenter) = CONV kostl( lt_col[ 9 ] ).
        DATA(lv_glaccount)  = CONV saknr( lt_col[ 10 ] ).
        lv_counter = lv_counter + 1.

        APPEND VALUE #( %cid                     = |FILE{ lv_counter }|
                        %is_draft                = ls_header-%is_draft
                        Plant                    = lt_col[ 1 ]
                        StorageLocation          = lt_col[ 2 ]
                        Material                 = lv_material
                        RequestedQuantity        = lv_quantity
                        BaseUnit                 = lv_unit
                        DeliveryDate             = lv_date
                        PurchaseRequisitionPrice = lv_price
                        PurReqnItemCurrency      = lt_col[ 8 ]
                        CostCenter               = |{ lv_costcenter ALPHA = IN }|
                        GLAccount                = |{ lv_glaccount ALPHA = IN }| ) TO <ls_create>-%target.
      ENDLOOP.

      APPEND VALUE #( %tky = ls_header-%tky
                      %msg = new_message( id       = gc_msgid
                                          number   = '005'
                                          severity = if_abap_behv_message=>severity-success
                                          v1       = lines( <ls_create>-%target ) ) ) TO reported-header.
    ENDLOOP.

    IF lt_create_i IS INITIAL.
      RETURN.
    ENDIF.

    MODIFY ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
      ENTITY Item
        DELETE FROM lt_delete_i
      ENTITY Header
        CREATE BY \_Item
          FIELDS ( Plant StorageLocation Material RequestedQuantity BaseUnit DeliveryDate
                   PurchaseRequisitionPrice PurReqnItemCurrency CostCenter GLAccount )
          WITH lt_create_i
      REPORTED DATA(ls_reported).

    reported = CORRESPONDING #( DEEP APPENDING BASE ( reported ) ls_reported ).
  ENDMETHOD.

  METHOD validateHeader.
    READ ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
      ENTITY Header
        FIELDS ( PurchaseRequisitionType PurchasingOrganization PurchasingGroup ) WITH CORRESPONDING #( keys )
      RESULT DATA(lt_header).

    LOOP AT lt_header INTO DATA(ls_header).
      " Limpia los mensajes de estado de una validación anterior
      APPEND VALUE #( %tky = ls_header-%tky %state_area = gc_state_header ) TO reported-header.

      IF ls_header-PurchaseRequisitionType IS INITIAL.
        APPEND VALUE #( %tky = ls_header-%tky ) TO failed-header.
        APPEND VALUE #( %tky                             = ls_header-%tky
                        %state_area                      = gc_state_header
                        %msg                             = new_message( id       = gc_msgid
                                                                        number   = '001'
                                                                        severity = if_abap_behv_message=>severity-error
                                                                        v1       = 'Clase de documento' )
                        %element-PurchaseRequisitionType = if_abap_behv=>mk-on ) TO reported-header.
      ENDIF.

      IF ls_header-PurchasingOrganization IS INITIAL.
        APPEND VALUE #( %tky = ls_header-%tky ) TO failed-header.
        APPEND VALUE #( %tky                            = ls_header-%tky
                        %state_area                     = gc_state_header
                        %msg                            = new_message( id       = gc_msgid
                                                                       number   = '001'
                                                                       severity = if_abap_behv_message=>severity-error
                                                                       v1       = 'Organización de compras' )
                        %element-PurchasingOrganization = if_abap_behv=>mk-on ) TO reported-header.
      ENDIF.

      IF ls_header-PurchasingGroup IS INITIAL.
        APPEND VALUE #( %tky = ls_header-%tky ) TO failed-header.
        APPEND VALUE #( %tky                     = ls_header-%tky
                        %state_area              = gc_state_header
                        %msg                     = new_message( id       = gc_msgid
                                                                number   = '001'
                                                                severity = if_abap_behv_message=>severity-error
                                                                v1       = 'Grupo de compras' )
                        %element-PurchasingGroup = if_abap_behv=>mk-on ) TO reported-header.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.

ENDCLASS.

*"* Handler de la posición
CLASS lhc_item DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    CONSTANTS: gc_msgid      TYPE symsgid VALUE 'ZDC_MM',
               gc_state_item TYPE string VALUE 'VALIDATE_ITEM'.

    METHODS get_instance_features FOR INSTANCE FEATURES
      IMPORTING keys REQUEST requested_features FOR Item RESULT result.

    METHODS validateItem FOR VALIDATE ON SAVE
      IMPORTING keys FOR Item~validateItem.
ENDCLASS.

CLASS lhc_item IMPLEMENTATION.

  METHOD get_instance_features.
    READ ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
      ENTITY Item BY \_Header
        FIELDS ( PurchaseRequisition ) WITH CORRESPONDING #( keys )
      RESULT DATA(lt_header)
      LINK DATA(lt_link)
      FAILED failed.

    LOOP AT lt_link INTO DATA(ls_link).
      DATA(lv_open) = if_abap_behv=>fc-o-enabled.
      IF line_exists( lt_header[ KEY id %tky = ls_link-target-%tky ] ).
        IF lt_header[ KEY id %tky = ls_link-target-%tky ]-PurchaseRequisition IS NOT INITIAL.
          lv_open = if_abap_behv=>fc-o-disabled.
        ENDIF.
      ENDIF.

      APPEND VALUE #( %tky              = ls_link-source-%tky
                      %features-%update = lv_open
                      %features-%delete = lv_open ) TO result.
    ENDLOOP.
  ENDMETHOD.

  METHOD validateItem.
    READ ENTITIES OF zr_dcmm_solped_h IN LOCAL MODE
      ENTITY Item
        FIELDS ( Plant Material RequestedQuantity BaseUnit DeliveryDate ) WITH CORRESPONDING #( keys )
      RESULT DATA(lt_item).

    DATA(lv_today) = cl_abap_context_info=>get_system_date( ).

    LOOP AT lt_item INTO DATA(ls_item).
      APPEND VALUE #( %tky = ls_item-%tky %state_area = gc_state_item ) TO reported-item.

      IF ls_item-RequestedQuantity <= 0.
        APPEND VALUE #( %tky = ls_item-%tky ) TO failed-item.
        APPEND VALUE #( %tky                       = ls_item-%tky
                        %state_area                = gc_state_item
                        %msg                       = new_message( id       = gc_msgid
                                                                  number   = '001'
                                                                  severity = if_abap_behv_message=>severity-error
                                                                  v1       = 'Cantidad' )
                        %element-RequestedQuantity = if_abap_behv=>mk-on
                        %path                      = VALUE #( header-%is_draft  = ls_item-%is_draft
                                                              header-HeaderUuid = ls_item-HeaderUuid ) ) TO reported-item.
      ENDIF.

      IF ls_item-DeliveryDate IS INITIAL OR ls_item-DeliveryDate < lv_today.
        APPEND VALUE #( %tky = ls_item-%tky ) TO failed-item.
        APPEND VALUE #( %tky                  = ls_item-%tky
                        %state_area           = gc_state_item
                        %msg                  = new_message( id       = gc_msgid
                                                             number   = '001'
                                                             severity = if_abap_behv_message=>severity-error
                                                             v1       = 'Fecha de entrega' )
                        %element-DeliveryDate = if_abap_behv=>mk-on
                        %path                 = VALUE #( header-%is_draft  = ls_item-%is_draft
                                                         header-HeaderUuid = ls_item-HeaderUuid ) ) TO reported-item.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.

ENDCLASS.

*"* Saver: guarda el número de la SolPed creada en la acción
CLASS lsc_zr_dcmm_solped_h DEFINITION INHERITING FROM cl_abap_behavior_saver.
  PROTECTED SECTION.
    METHODS save_modified REDEFINITION.
    METHODS cleanup_finalize REDEFINITION.
ENDCLASS.

CLASS lsc_zr_dcmm_solped_h IMPLEMENTATION.

  METHOD save_modified.
    LOOP AT lcl_buffer=>gt_pr_header INTO DATA(ls_pr_header).
      CONVERT KEY OF i_purchaserequisitiontp FROM ls_pr_header-pid TO DATA(ls_pr_key).
      UPDATE zdcmm_solped_h SET banfn = @ls_pr_key-purchaserequisition
        WHERE header_uuid = @ls_pr_header-header_uuid.
    ENDLOOP.

    LOOP AT lcl_buffer=>gt_pr_item INTO DATA(ls_pr_item).
      " TODO: confirmar en ADT que la posición también usa numeración tardía (%pid)
      CONVERT KEY OF i_purchasereqnitemtp FROM ls_pr_item-pid TO DATA(ls_pr_item_key).
      UPDATE zdcmm_solped_i SET bnfpo = @ls_pr_item_key-purchaserequisitionitem
        WHERE item_uuid = @ls_pr_item-item_uuid.
    ENDLOOP.

    CLEAR: lcl_buffer=>gt_pr_header, lcl_buffer=>gt_pr_item.
  ENDMETHOD.

  METHOD cleanup_finalize.
    CLEAR: lcl_buffer=>gt_pr_header, lcl_buffer=>gt_pr_item.
  ENDMETHOD.

ENDCLASS.
```

---

## 6. Capa de consumo (projection)

### `ZC_DCMM_SOLPED_H`

```
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Solicitud interna - cabecera'
@Metadata.allowExtensions: true
@ObjectModel.semanticKey: [ 'HeaderUuid' ]
@Search.searchable: true
define root view entity ZC_DCMM_SOLPED_H
  provider contract transactional_query
  as projection on ZR_DCMM_SOLPED_H
{
  key HeaderUuid,
      @Search.defaultSearchElement: true
      PurchaseRequisition,
      PurchaseRequisitionType,
      PurchasingOrganization,
      PurchasingGroup,
      @Search.defaultSearchElement: true
      RequisitionerName,
      Attachment,
      MimeType,
      FileName,
      StatusText,
      StatusCriticality,
      LocalCreatedBy,
      LocalCreatedAt,
      LocalLastChangedBy,
      LocalLastChangedAt,
      LastChangedAt,

      _Item : redirected to composition child ZC_DCMM_SOLPED_I
}
```

### `ZC_DCMM_SOLPED_I`

```
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Solicitud interna - posición'
@Metadata.allowExtensions: true
@Search.searchable: true
define view entity ZC_DCMM_SOLPED_I
  as projection on ZR_DCMM_SOLPED_I
{
  key ItemUuid,
      HeaderUuid,
      PurchaseRequisitionItem,
      Plant,
      StorageLocation,
      AccountAssignmentCategory,
      PurchasingDocumentItemCategory,
      @Search.defaultSearchElement: true
      Material,
      MaterialDescription,
      MaterialGroup,
      RequestedQuantity,
      BaseUnit,
      DeliveryDate,
      RequirementTracking,
      ItemText,
      PurchaseRequisitionPrice,
      PurReqnItemCurrency,
      GLAccount,
      CostCenter,
      PerformancePeriodStartDate,
      PerformancePeriodEndDate,
      LocalCreatedBy,
      LocalCreatedAt,
      LocalLastChangedBy,
      LocalLastChangedAt,

      _Header : redirected to parent ZC_DCMM_SOLPED_H,
      _Product,
      _ProductDescription,
      _UnitOfMeasure,
      _Currency
}
```

### Behavior projection `ZC_DCMM_SOLPED_H`

```
projection;
strict ( 2 );
use draft;

define behavior for ZC_DCMM_SOLPED_H alias Header
{
  use create;
  use update;
  use delete;

  use action Edit;
  use action Activate;
  use action Discard;
  use action Resume;
  use action Prepare;

  use action createPurchaseRequisition;
  use action changeDeliveryDate;
  use action copyRequest;

  use association _Item { create; with draft; }
}

define behavior for ZC_DCMM_SOLPED_I alias Item
{
  use update;
  use delete;

  use association _Header { with draft; }
}
```

---

## 7. Servicio

### Service definition `ZUI_DCMM_SOLPED`

```
@EndUserText.label: 'Solicitudes internas de pedido'
define service ZUI_DCMM_SOLPED {
  expose ZC_DCMM_SOLPED_H as Header;
  expose ZC_DCMM_SOLPED_I as Item;
}
```

### Service binding `ZUI_DCMM_SOLPED_O4`

En ADT: *New → Service Binding* sobre la service definition.

| Campo | Valor |
|---|---|
| Nombre | `ZUI_DCMM_SOLPED_O4` |
| Binding type | `OData V4 - UI` |
| Service definition | `ZUI_DCMM_SOLPED` |

Activar y pulsar **Publish** (local). Probar con *Preview* sobre la entidad `Header`. Si el cliente usa una versión o un launchpad que exige OData V2, crear además `ZUI_DCMM_SOLPED_O2` (`OData V2 - UI`).

Para exponerlo como API, crear una service definition **propia** `ZAPI_DCMM_SOLPED` y su binding `ZAPI_DCMM_SOLPED_O4` (`OData V4 - Web API`).
