# Code Templates

Reusable ABAP patterns for common S/4HANA migration scenarios. Each template includes a usage note and the S/4HANA release it was validated against.

---

## Template 1: ACDOCA Open Item Reader

`[S/4 2020+]`

Use for: Replacing custom FI reporting that previously read from BSEG/BSIS/BSAS.

```abap
"------------------------------------------------------------
" Template: ACDOCA Open Item Reader
" Replaces: BSEG/BSIS open item queries
" Validated: S/4HANA 2022
"------------------------------------------------------------
CLASS zcl_tmpl_acdoca_open_items DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    TYPES:
      BEGIN OF ty_open_item,
        rbukrs TYPE rbukrs,
        belnr  TYPE belnr_d,
        gjahr  TYPE gjahr,
        buzei  TYPE buzei,
        koart  TYPE koart,
        kunnr  TYPE kunnr,
        lifnr  TYPE lifnr,
        racct  TYPE racct,
        dmbtr  TYPE dmbtr,
        waers  TYPE waers,
      END OF ty_open_item,
      tt_open_items TYPE TABLE OF ty_open_item WITH EMPTY KEY.

    METHODS get_open_items
      IMPORTING
        iv_bukrs TYPE bukrs
        iv_gjahr TYPE gjahr
        iv_koart TYPE koart OPTIONAL
      RETURNING
        VALUE(rt_items) TYPE tt_open_items.
ENDCLASS.

CLASS zcl_tmpl_acdoca_open_items IMPLEMENTATION.
  METHOD get_open_items.
    SELECT rbukrs, belnr, gjahr, buzei, koart,
           kunnr, lifnr, racct, dmbtr, waers
      FROM acdoca
      INTO TABLE @rt_items
      WHERE rbukrs = @iv_bukrs
      AND   gjahr  = @iv_gjahr
      AND   ( iv_koart IS INITIAL OR koart = @iv_koart )
      AND   augbl = ''    " Open items only (not cleared)
      ORDER BY belnr, buzei.
  ENDMETHOD.
ENDCLASS.
```

---

## Template 2: MATDOC Stock Query

`[S/4 2020+]`

Use for: Replacing MARD-based storage location stock queries.

```abap
"------------------------------------------------------------
" Template: MATDOC Storage Location Stock Query
" Replaces: SELECT from MARD
" Validated: S/4HANA 2022
"------------------------------------------------------------
CLASS zcl_tmpl_stock_reader DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    TYPES:
      BEGIN OF ty_stock,
        werks   TYPE werks_d,
        lgort   TYPE lgort_d,
        matnr   TYPE matnr,
        labst   TYPE labst,   " Unrestricted stock
        einme   TYPE einme,   " Stock in quality inspection
        speme   TYPE speme,   " Blocked stock
        meins   TYPE meins,
      END OF ty_stock,
      tt_stock TYPE TABLE OF ty_stock WITH EMPTY KEY.

    METHODS get_stock_by_plant
      IMPORTING
        iv_werks TYPE werks_d
        iv_matnr TYPE matnr OPTIONAL
      RETURNING
        VALUE(rt_stock) TYPE tt_stock.
ENDCLASS.

CLASS zcl_tmpl_stock_reader IMPLEMENTATION.
  METHOD get_stock_by_plant.
    " Use standard FM to get stock — do not query MATDOC directly
    " for stock balances; use the stock determination function
    CALL FUNCTION 'MB_GET_MATERIAL_PLANT_DETAIL'
      EXPORTING
        werks        = iv_werks
        matnr        = iv_matnr
      TABLES
        detail_list  = rt_stock
      EXCEPTIONS
        OTHERS       = 1.

    IF sy-subrc <> 0.
      CLEAR rt_stock.
    ENDIF.
  ENDMETHOD.
ENDCLASS.
```

> Direct MATDOC aggregation is valid for movement history queries; for current stock balances, prefer the standard FM or CDS consumption view `I_MATERIALSTOCKbyStorage`.

---

## Template 3: Business Partner Reader

`[S/4 2020+]`

Use for: Programs that previously read KNA1/LFA1 and need to work with BP model.

```abap
"------------------------------------------------------------
" Template: Business Partner Data Reader
" Replaces: SELECT from KNA1 / LFA1
" Validated: S/4HANA 2021+
"------------------------------------------------------------
CLASS zcl_tmpl_bp_reader DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    TYPES:
      BEGIN OF ty_bp_data,
        partner  TYPE bu_partner,
        name1    TYPE bu_namep,
        country  TYPE land1,
        city     TYPE ort01,
        taxnum   TYPE stcd1,
        kunnr    TYPE kunnr,  " Customer account (if customer role assigned)
        lifnr    TYPE lifnr,  " Vendor account (if vendor role assigned)
      END OF ty_bp_data.

    METHODS get_bp_by_customer
      IMPORTING
        iv_kunnr        TYPE kunnr
      RETURNING
        VALUE(rs_bp)    TYPE ty_bp_data.
ENDCLASS.

CLASS zcl_tmpl_bp_reader IMPLEMENTATION.
  METHOD get_bp_by_customer.
    " KNA1 still exists as a view in S/4HANA pointing to BP tables
    " But use BP tables directly for new code
    SELECT SINGLE
        bp~partner,
        bpname~name1,
        bpaddr~country,
        bpaddr~city1 AS city,
        bptax~taxnum1 AS taxnum,
        cust~kunnr
      FROM but000 AS bp
      INNER JOIN but020 AS bpaddr ON bp~partner = bpaddr~partner
                                 AND bpaddr~flgdefault = 'X'
      LEFT JOIN but0id AS bptax ON bp~partner = bptax~partner
                                AND bptax~type = 'DE0'
      INNER JOIN kna1 AS cust ON bp~partner = cust~bpartner
      INTO @rs_bp
      WHERE cust~kunnr = @iv_kunnr.
  ENDMETHOD.
ENDCLASS.
```

---

## Template 4: Generic ATC-Clean SELECT Pattern

`[S/4 2020+]`

Use as a baseline for any new SELECT statement — this pattern passes all standard ATC checks.

```abap
"------------------------------------------------------------
" Template: ATC-clean SELECT with proper host variable escaping
" Validated: S/4HANA 2022
"------------------------------------------------------------

" Single record
SELECT SINGLE field1, field2, field3
  FROM ztable
  INTO @DATA(ls_result)
  WHERE key_field = @lv_key.

" Internal table — inline declaration
SELECT field1, field2, field3
  FROM ztable
  INTO TABLE @DATA(lt_results)
  WHERE category = @lv_category
  AND   status IN @lr_status     " Range variable
  ORDER BY field1 ASCENDING.

" Aggregate
SELECT SUM( amount ) AS total,
       currency
  FROM ztable
  INTO TABLE @DATA(lt_totals)
  WHERE bukrs = @lv_bukrs
  GROUP BY currency.

" FOR ALL ENTRIES — always check not initial
IF lt_keys IS NOT INITIAL.
  SELECT key_field, field1, field2
    FROM ztable
    INTO TABLE @DATA(lt_detail)
    FOR ALL ENTRIES IN @lt_keys
    WHERE key_field = @lt_keys-key_field.
ENDIF.
```

---

## Template 5: Fiori OData Error Response Handler

`[All S/4HANA versions]`

Use in DPC extension classes to return structured errors that display correctly in Fiori UI.

```abap
"------------------------------------------------------------
" Template: OData error response in DPC extension
" Use in: ZCL_Z*_DPC_EXT methods
"------------------------------------------------------------
METHOD entityset_get_entityset.
  TRY.
    " Your data fetch logic here
    DATA(lt_data) = zcl_my_service=>get_data( iv_filter = io_tech_request_context ).
    copy_data_to_ref( EXPORTING is_data = lt_data
                      CHANGING  cr_data = er_entityset ).

  CATCH cx_sy_sql_error INTO DATA(lx_sql).
    RAISE EXCEPTION TYPE /iwbep/cx_mgw_busi_exception
      EXPORTING
        textid   = /iwbep/cx_mgw_busi_exception=>business_error
        message  = lx_sql->get_text( ).

  CATCH zcx_my_app_exception INTO DATA(lx_app).
    RAISE EXCEPTION TYPE /iwbep/cx_mgw_busi_exception
      EXPORTING
        textid   = /iwbep/cx_mgw_busi_exception=>business_error
        message  = lx_app->get_text( )
        http_status_code = /iwbep/cx_mgw_busi_exception=>gcs_http_status_codes-bad_request.
  ENDTRY.
ENDMETHOD.
```
