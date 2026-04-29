# BOPF to RAP Migration

`[S/4 2021+]` `[Strategic — not always required for initial go-live]`

---

## Overview

BOPF (Business Object Processing Framework) is the ECC/early S/4HANA framework for building transactional business objects. RAP (ABAP RESTful Application Programming Model) is its successor and the mandatory model for new development in S/4HANA cloud and the strategic direction for on-premise.

**Critical point:** BOPF objects that exist in ECC will still work in S/4HANA on-premise. This migration is **strategic, not mandatory** for initial conversion. Prioritize it for objects that need new capabilities (Fiori, OData V4, ABAP Cloud) or that are actively maintained.

---

## Conceptual Mapping: BOPF → RAP

| BOPF Concept | RAP Equivalent |
|---|---|
| Business Object (BO) | Business Object (CDS-based) |
| Node | Entity |
| Action | Action |
| Determination | Determination |
| Validation | Validation |
| Association | Association / Composition |
| Query | CDS View Entity + SELECT |
| `IF_BOPF_BUSINESS_OBJECT_M` | Behavior Implementation Class |
| Service Manager (`/BOBF/CL_SRV_MGR`) | EML (Entity Manipulation Language) |

---

## RAP Object Structure

A RAP business object consists of:

```
CDS View Entity (Data Model)
    └── Behavior Definition (BDEF) — declares actions, validations, determinations
            └── Behavior Implementation Class (ABAP Class)
                    └── Local handler classes per entity
```

---

## Minimal RAP Implementation Example

### 1. CDS View Entity

```cds
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Sales Order Item'
define view entity ZI_SalesOrderItem
  as select from vbap
{
  key vbeln as SalesOrder,
  key posnr as SalesOrderItem,
      matnr as Material,
      kwmeng as OrderQuantity,
      vrkme as UnitOfMeasure,
      netwr as NetValue
}
```

### 2. Behavior Definition

```cds
managed implementation in class zbp_i_salesorderitem unique;
strict ( 2 );

define behavior for ZI_SalesOrderItem alias Item
persistent table vbap
lock master
authorization master ( instance )
{
  create;
  update;
  delete;

  action recalculatePrice result [1] $self;
  validation validateQuantity on save { create; update; }
  determination setDefaultValues on modify { create; }

  mapping for vbap {
    SalesOrder     = vbeln;
    SalesOrderItem = posnr;
    Material       = matnr;
    OrderQuantity  = kwmeng;
  }
}
```

### 3. Behavior Implementation Class

```abap
CLASS lhc_item DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    METHODS validateQuantity FOR VALIDATE ON SAVE
      IMPORTING keys FOR item~validatequantity.
    METHODS recalculateprice FOR MODIFY
      IMPORTING keys FOR ACTION item~recalculateprice RESULT result.
ENDCLASS.

CLASS lhc_item IMPLEMENTATION.
  METHOD validateQuantity.
    READ ENTITIES OF zi_salesorderitem IN LOCAL MODE
      ENTITY item
        FIELDS ( orderquantity )
        WITH CORRESPONDING #( keys )
      RESULT DATA(lt_items).

    LOOP AT lt_items INTO DATA(ls_item).
      IF ls_item-orderquantity <= 0.
        APPEND VALUE #(
          %tky = ls_item-%tky
          %msg = new_message_with_text(
            severity = if_abap_behv_message=>severity-error
            text     = 'Order quantity must be greater than zero' )
        ) TO reported-item.
        APPEND VALUE #( %tky = ls_item-%tky ) TO failed-item.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.
ENDCLASS.
```

---

## EML: Replacing Service Manager Calls

```abap
" ❌ BOPF pattern — Service Manager
DATA(lo_svc_mgr) = /bobf/cl_tra_serv_mgr_factory=>get_service_manager(
  iv_bo_key = zif_my_bo_c=>sc_bo_key ).

lo_svc_mgr->do_action(
  EXPORTING
    iv_act_key = zif_my_bo_c=>sc_action-root-my_action
    it_keys    = lt_keys ).

" ✅ RAP EML — Entity Manipulation Language
MODIFY ENTITIES OF zi_salesorderitem
  ENTITY item
  EXECUTE recalculateprice
  FROM CORRESPONDING #( lt_keys )
  RESULT DATA(lt_result)
  REPORTED DATA(lt_reported)
  FAILED DATA(lt_failed).
```

---

## Migration Decision: When to Prioritize BOPF → RAP

| Factor | Priority |
|---|---|
| Object exposed via OData V4 needed | High — RAP required |
| Object runs in ABAP Cloud / side-by-side | High — RAP required |
| Active development; new features planned | Medium |
| Stable, rarely changed object | Low — defer post-go-live |
| Object will be retired within 2 years | Skip entirely |
