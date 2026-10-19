# Anotaciones de UI (Fiori Elements) para un BO RAP

Común a managed y unmanaged. Las anotaciones de UI van **solo en metadata extensions** (`@Metadata.layer: #CORE`) sobre las projections `ZC_…`, nunca en las CDS `ZR_…`. La projection lleva `@Metadata.allowExtensions: true`.

## 1. Metadata extension de la cabecera `ZC_DCMM_SOLPED_H`

```
@Metadata.layer: #CORE
@UI: {
  headerInfo: {
    typeName: 'Solicitud interna',
    typeNamePlural: 'Solicitudes internas',
    title:       { type: #STANDARD, value: 'PurchaseRequisitionType' },
    description: { type: #STANDARD, value: 'PurchaseRequisition' }
  },
  presentationVariant: [{
    sortOrder: [{ by: 'LocalCreatedAt', direction: #DESC }],
    visualizations: [{ type: #AS_LINEITEM }]
  }]
}
annotate entity ZC_DCMM_SOLPED_H with
{
  @UI.facet: [
    { id: 'GENERAL',     type: #COLLECTION,                label: 'Información general', position: 10 },
    { id: 'HEADER',      parentId: 'GENERAL', type: #IDENTIFICATION_REFERENCE,
                         targetQualifier: 'HEADER',        label: 'Cabecera',            position: 10 },
    { id: 'FILE',        parentId: 'GENERAL', type: #FIELDGROUP_REFERENCE,
                         targetQualifier: 'FILE',          label: 'Carga de posiciones', position: 20 },
    { id: 'AUDIT',       parentId: 'GENERAL', type: #FIELDGROUP_REFERENCE,
                         targetQualifier: 'AUDIT',         label: 'Auditoría',           position: 30 },
    { id: 'ITEMS',       type: #LINEITEM_REFERENCE,
                         targetElement: '_Item',           label: 'Posiciones',          position: 20 }
  ]

  @UI.hidden: true
  HeaderUuid;

  @UI: { lineItem:       [ { position: 10, importance: #HIGH, type: #WITH_INTENT_BASED_NAVIGATION,
                             semanticObject: 'PurchaseRequisition', semanticObjectAction: 'manage' },
                           { type: #FOR_ACTION, dataAction: 'copyRequest', label: 'Copiar' } ],
         identification: [ { position: 10, qualifier: 'HEADER' },
                           { type: #FOR_ACTION, dataAction: 'createPurchaseRequisition', label: 'Crear SolPed' },
                           { type: #FOR_ACTION, dataAction: 'changeDeliveryDate',        label: 'Cambiar fecha de entrega' } ],
         selectionField: [ { position: 10 } ] }
  PurchaseRequisition;

  @UI: { lineItem:       [ { position: 20, importance: #HIGH, criticality: 'StatusCriticality',
                             criticalityRepresentation: #WITH_ICON } ],
         identification: [ { position: 20, qualifier: 'HEADER', criticality: 'StatusCriticality',
                             criticalityRepresentation: #WITH_ICON } ] }
  @EndUserText.label: 'Estado'
  StatusText;

  @UI.hidden: true
  StatusCriticality;

  @UI: { lineItem:       [ { position: 30, importance: #HIGH } ],
         identification: [ { position: 30, qualifier: 'HEADER' } ],
         selectionField: [ { position: 20 } ] }
  @Consumption.valueHelpDefinition: [{ entity: { name: 'I_PurchaseRequisitionType', element: 'PurchaseRequisitionType' } }]
  PurchaseRequisitionType;

  @UI: { lineItem:       [ { position: 40, importance: #HIGH } ],
         identification: [ { position: 40, qualifier: 'HEADER' } ],
         selectionField: [ { position: 30 } ] }
  @Consumption.valueHelpDefinition: [{ entity: { name: 'I_PurchasingOrganization', element: 'PurchasingOrganization' } }]
  PurchasingOrganization;

  @UI: { lineItem:       [ { position: 50, importance: #MEDIUM } ],
         identification: [ { position: 50, qualifier: 'HEADER' } ],
         selectionField: [ { position: 40 } ] }
  @Consumption.valueHelpDefinition: [{ entity: { name: 'I_PurchasingGroup', element: 'PurchasingGroup' } }]
  PurchasingGroup;

  @UI: { lineItem:       [ { position: 60, importance: #MEDIUM } ],
         identification: [ { position: 60, qualifier: 'HEADER' } ] }
  RequisitionerName;

  @UI.fieldGroup: [ { position: 10, qualifier: 'FILE', label: 'Archivo CSV' } ]
  Attachment;

  @UI.hidden: true
  MimeType;

  @UI.hidden: true
  FileName;

  @UI: { lineItem:   [ { position: 90, importance: #LOW } ],
         fieldGroup: [ { position: 10, qualifier: 'AUDIT' } ] }
  LocalCreatedBy;

  @UI: { lineItem:   [ { position: 100, importance: #LOW } ],
         fieldGroup: [ { position: 20, qualifier: 'AUDIT' } ],
         selectionField: [ { position: 50 } ] }
  LocalCreatedAt;

  @UI.fieldGroup: [ { position: 30, qualifier: 'AUDIT' } ]
  LocalLastChangedBy;

  @UI.fieldGroup: [ { position: 40, qualifier: 'AUDIT' } ]
  LocalLastChangedAt;

  @UI.hidden: true
  LastChangedAt;
}
```

## 2. Metadata extension de la posición `ZC_DCMM_SOLPED_I`

```
@Metadata.layer: #CORE
@UI: {
  headerInfo: {
    typeName: 'Posición',
    typeNamePlural: 'Posiciones',
    title:       { type: #STANDARD, value: 'Material' },
    description: { type: #STANDARD, value: 'MaterialDescription' }
  }
}
annotate entity ZC_DCMM_SOLPED_I with
{
  @UI.facet: [
    { id: 'ITEM',  type: #IDENTIFICATION_REFERENCE, targetQualifier: 'ITEM', label: 'Datos',          position: 10 },
    { id: 'ACCT',  type: #FIELDGROUP_REFERENCE,     targetQualifier: 'ACCT', label: 'Imputación',     position: 20 },
    { id: 'AUDIT', type: #FIELDGROUP_REFERENCE,     targetQualifier: 'AUDIT', label: 'Auditoría',     position: 30 }
  ]

  @UI.hidden: true
  ItemUuid;

  @UI.hidden: true
  HeaderUuid;

  @UI: { lineItem: [ { position: 10, importance: #HIGH } ], identification: [ { position: 10, qualifier: 'ITEM' } ] }
  PurchaseRequisitionItem;

  @UI: { lineItem: [ { position: 20, importance: #HIGH } ], identification: [ { position: 20, qualifier: 'ITEM' } ] }
  @Consumption.valueHelpDefinition: [{ entity: { name: 'I_PlantStdVH', element: 'Plant' } }]
  Plant;

  @UI: { lineItem: [ { position: 30, importance: #MEDIUM } ], identification: [ { position: 30, qualifier: 'ITEM' } ] }
  @Consumption.valueHelpDefinition: [{ entity: { name: 'I_StorageLocationStdVH', element: 'StorageLocation' },
                                       additionalBinding: [{ element: 'Plant', localElement: 'Plant', usage: #FILTER }] }]
  StorageLocation;

  @UI: { lineItem: [ { position: 40, importance: #HIGH } ], identification: [ { position: 40, qualifier: 'ITEM' } ] }
  @Consumption.valueHelpDefinition: [{ entity: { name: 'I_ProductStdVH', element: 'Product' } }]
  Material;

  @UI.hidden: true
  MaterialDescription;

  @UI: { identification: [ { position: 50, qualifier: 'ITEM' } ] }
  MaterialGroup;

  @UI: { lineItem: [ { position: 60, importance: #HIGH } ], identification: [ { position: 60, qualifier: 'ITEM' } ] }
  RequestedQuantity;

  @Consumption.valueHelpDefinition: [{ entity: { name: 'I_UnitOfMeasureStdVH', element: 'UnitOfMeasure' } }]
  BaseUnit;

  @UI: { lineItem: [ { position: 70, importance: #HIGH } ], identification: [ { position: 70, qualifier: 'ITEM' } ] }
  DeliveryDate;

  @UI: { lineItem: [ { position: 80, importance: #MEDIUM } ], identification: [ { position: 80, qualifier: 'ITEM' } ] }
  @EndUserText.label: 'Precio'
  PurchaseRequisitionPrice;

  @Consumption.valueHelpDefinition: [{ entity: { name: 'I_CurrencyStdVH', element: 'Currency' } }]
  PurReqnItemCurrency;

  @UI: { identification: [ { position: 90, qualifier: 'ITEM' } ] }
  RequirementTracking;

  @UI: { identification: [ { position: 100, qualifier: 'ITEM' } ] }
  ItemText;

  @UI.fieldGroup: [ { position: 10, qualifier: 'ACCT' } ]
  AccountAssignmentCategory;

  @UI.fieldGroup: [ { position: 20, qualifier: 'ACCT' } ]
  PurchasingDocumentItemCategory;

  @UI.fieldGroup: [ { position: 30, qualifier: 'ACCT' } ]
  CostCenter;

  @UI.fieldGroup: [ { position: 40, qualifier: 'ACCT' } ]
  GLAccount;

  @UI.fieldGroup: [ { position: 50, qualifier: 'ACCT' } ]
  @EndUserText.label: 'Inicio del servicio'
  PerformancePeriodStartDate;

  @UI.fieldGroup: [ { position: 60, qualifier: 'ACCT' } ]
  @EndUserText.label: 'Fin del servicio'
  PerformancePeriodEndDate;

  @UI.fieldGroup: [ { position: 10, qualifier: 'AUDIT' } ]
  LocalCreatedBy;

  @UI.fieldGroup: [ { position: 20, qualifier: 'AUDIT' } ]
  LocalCreatedAt;

  @UI.fieldGroup: [ { position: 30, qualifier: 'AUDIT' } ]
  LocalLastChangedBy;

  @UI.fieldGroup: [ { position: 40, qualifier: 'AUDIT' } ]
  LocalLastChangedAt;
}
```

## 3. Reglas de UI

1. **Botones de acción:** `#FOR_ACTION` en `lineItem` aparece en la lista (acciones sobre filas marcadas o factory); en `identification` aparece en el Object Page. El `dataAction` es el nombre de la acción tal como está en la behavior definition.
2. **Value helps:** usar primero las `I_*StdVH` o `I_*` liberadas. Crear `ZI_DC[MOD]_[CAMPO]_VH` solo si no existe una estándar (ver §4). Con `additionalBinding` se filtra por otro campo (almacén por centro).
3. **Estado con color:** campo de texto + campo numérico de criticidad (`0` neutro, `1` rojo, `2` amarillo, `3` verde) y `criticalityRepresentation: #WITH_ICON`. Calcularlo en la CDS con `case` siempre que se pueda.
4. **Navegación a apps estándar:** `#WITH_INTENT_BASED_NAVIGATION` con el objeto semántico de SAP (`PurchaseRequisition` / `manage`). Verificar en el launchpad del cliente que el intent existe y el usuario tiene el rol.
5. **Adjuntos:** la tabla guarda `rawstring` + `mimetype` + `filename`; la CDS root anota `@Semantics.largeObject` y `@Semantics.mimeType`; en la UI se muestra solo `Attachment` (los otros dos ocultos).
6. **Textos:** etiquetas en español con `@EndUserText.label` o `label:`; sin imágenes de sitios externos (`typeImageUrl`).
7. **Campos técnicos** (`*Uuid`, criticidad, `LastChangedAt`): `@UI.hidden: true`.

## 4. Value help propia `ZI_DC[MOD]_[CAMPO]_VH`

Solo cuando no hay una estándar. Ejemplo sobre una CDS liberada:

```
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Ayuda de búsqueda: país'
@Search.searchable: true
@ObjectModel.resultSet.sizeCategory: #XS
define view entity ZI_DCMM_COUNTRY_VH
  as select from I_Country
{
      @Search.defaultSearchElement: true
      @Search.fuzzinessThreshold: 0.8
      @Search.ranking: #HIGH
      @ObjectModel.text.element: [ 'CountryName' ]
  key Country,
      @Semantics.text: true
      @Search.defaultSearchElement: true
      @Search.fuzzinessThreshold: 0.8
      @Search.ranking: #LOW
      _Text[1: Language = $session.system_language].CountryName as CountryName
}
```

`@ObjectModel.resultSet.sizeCategory: #XS` muestra la ayuda como lista desplegable; omitirlo para listas grandes.

## 5. Elementos virtuales (solo si la lógica no cabe en la CDS)

Primero intentar un `case` o una asociación en la CDS. Usar una clase solo si el cálculo necesita ABAP (llamar a una API, reglas complejas). La clase recibe las filas ya leídas: **nunca** hacer `SELECT` por fila.

**En la projection:**

```
      @ObjectModel.virtualElementCalculatedBy: 'ABAP:ZCL_DCMM_SOLPED_VE'
      @EndUserText.label: 'Días hasta la entrega'
      virtual DaysToDelivery : abap.int4,
```

**Clase `ZCL_DCMM_SOLPED_VE`:**

```abap
CLASS zcl_dcmm_solped_ve DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES if_sadl_exit.
    INTERFACES if_sadl_exit_calc_element_read.
ENDCLASS.

CLASS zcl_dcmm_solped_ve IMPLEMENTATION.

  METHOD if_sadl_exit_calc_element_read~get_calculation_info.
    " Pedir al framework los campos que el cálculo necesita, aunque la UI no los muestre
    IF iv_entity = 'ZC_DCMM_SOLPED_I'.
      et_requested_orig_elements = VALUE #( ( `DELIVERYDATE` ) ).
    ENDIF.
  ENDMETHOD.

  METHOD if_sadl_exit_calc_element_read~calculate.
    DATA lt_data TYPE STANDARD TABLE OF zc_dcmm_solped_i WITH DEFAULT KEY.

    lt_data = CORRESPONDING #( it_original_data ).
    DATA(lv_today) = cl_abap_context_info=>get_system_date( ).

    LOOP AT lt_data ASSIGNING FIELD-SYMBOL(<ls_data>) WHERE DeliveryDate IS NOT INITIAL.
      <ls_data>-DaysToDelivery = <ls_data>-DeliveryDate - lv_today.
    ENDLOOP.

    ct_calculated_data = CORRESPONDING #( lt_data ).
  ENDMETHOD.

ENDCLASS.
```

Los elementos virtuales no se pueden filtrar ni ordenar en la base de datos; no usarlos como campo de búsqueda.
