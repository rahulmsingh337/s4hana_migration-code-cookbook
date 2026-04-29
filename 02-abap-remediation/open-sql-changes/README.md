# Open SQL Changes for S/4HANA / HANA

`[S/4 2020+]`

---

## Overview

Moving from ECC on traditional RDBMS (Oracle, DB2, MSSQL) to S/4HANA on HANA requires understanding which SQL patterns are now suboptimal or invalid, and which new patterns you should adopt.

HANA is a columnar, in-memory database. SQL that was "good enough" on Oracle often performs poorly or differently on HANA.

---

## 1. Inline Data Declarations (New OpenSQL Style)

```abap
" ❌ Old style — separate declaration
DATA: lt_items TYPE TABLE OF vbap.
SELECT * FROM vbap INTO TABLE lt_items WHERE vbeln = lv_vbeln.

" ✅ New style — inline declaration
SELECT * FROM vbap INTO TABLE @DATA(lt_items) WHERE vbeln = @lv_vbeln.
```

> The `@` escape character is **mandatory** for host variables in new Open SQL. Missing it causes syntax errors.

---

## 2. Avoid SELECT * in Production Code

HANA column store is efficient for column-selective reads. SELECT * defeats this advantage.

```abap
" ❌ Reads all columns from column store — expensive
SELECT * FROM acdoca INTO TABLE @DATA(lt_acdoca) WHERE rbukrs = @lv_bukrs.

" ✅ Select only what you need
SELECT rbukrs, gjahr, belnr, kunnr, wrbtr
  FROM acdoca
  INTO TABLE @DATA(lt_acdoca)
  WHERE rbukrs = @lv_bukrs
  AND   gjahr  = @lv_gjahr.
```

---

## 3. Avoid SELECT in Loops

Classic nested SELECT in a LOOP is catastrophic on HANA at scale. Use JOINs or FOR ALL ENTRIES.

```abap
" ❌ N+1 query pattern — do not do this
LOOP AT lt_orders INTO DATA(ls_order).
  SELECT SINGLE * FROM vbap
    INTO ls_item
    WHERE vbeln = ls_order-vbeln.
  " process
ENDLOOP.

" ✅ Single query with JOIN
SELECT a~vbeln, a~posnr, a~matnr, b~netwr
  FROM vbak AS a
  INNER JOIN vbap AS b ON a~vbeln = b~vbeln
  INTO TABLE @DATA(lt_result)
  WHERE a~vkorg = @lv_vkorg.
```

---

## 4. FOR ALL ENTRIES — Use Correctly

```abap
" ❌ FOR ALL ENTRIES on empty table = full table scan
" Always check before using it
IF lt_orders IS NOT INITIAL.
  SELECT vbeln, posnr, matnr
    FROM vbap
    INTO TABLE @DATA(lt_items)
    FOR ALL ENTRIES IN @lt_orders
    WHERE vbeln = @lt_orders-vbeln.
ENDIF.
```

> If `lt_orders` is empty and you don't check, `FOR ALL ENTRIES` returns the entire table. This is an ECC bug that becomes a HANA performance disaster.

---

## 5. Use ACDOCA Instead of BSEG for FI Queries

`BSEG` is a compatibility view in S/4HANA. Querying it for large datasets will be slow. Query `ACDOCA` directly.

```abap
" ❌ BSEG on S/4HANA — compatibility view, slow for reporting
SELECT bukrs, belnr, gjahr, koart, dmbtr
  FROM bseg
  INTO TABLE @DATA(lt_fi)
  WHERE bukrs = @lv_bukrs AND gjahr = @lv_gjahr.

" ✅ ACDOCA — native S/4HANA universal journal
SELECT rbukrs, belnr, gjahr, koart, dmbtr
  FROM acdoca
  INTO TABLE @DATA(lt_fi)
  WHERE rbukrs = @lv_bukrs AND gjahr = @lv_gjahr.
```

> Field names differ between BSEG and ACDOCA. Check the mapping — `bukrs` → `rbukrs`, for example.

---

## 6. HANA-Specific: Push Aggregations Down

Let HANA aggregate — don't bring records into ABAP to sum them.

```abap
" ❌ Aggregating in ABAP
SELECT * FROM acdoca INTO TABLE @DATA(lt_all) WHERE ...
LOOP AT lt_all INTO DATA(ls_line).
  lv_total = lv_total + ls_line-dmbtr.
ENDLOOP.

" ✅ Aggregate in the SELECT
SELECT SUM( dmbtr ) AS total
  FROM acdoca
  INTO @DATA(lv_total)
  WHERE rbukrs = @lv_bukrs AND gjahr = @lv_gjahr.
```

---

## 7. CDS Views — When to Use Them Instead of ABAP SQL

If a query is reused across multiple programs or exposed via OData, build a **CDS view** instead of repeating the SQL.

```abap
" In ABAP, consume the CDS view
SELECT * FROM z_fi_open_items_cds
  INTO TABLE @DATA(lt_open)
  WHERE bukrs = @lv_bukrs.
```

Benefits:
- Query defined once, used everywhere
- CDS annotations drive OData exposure automatically
- HANA query engine can optimize CDS-defined views more effectively

---

## Performance Anti-Patterns Summary

| Anti-Pattern | Risk | Fix |
|---|---|---|
| SELECT * on ACDOCA/MATDOC | Full column read, slow | Select specific fields |
| SELECT in LOOP | N+1 queries | JOIN or FOR ALL ENTRIES |
| FOR ALL ENTRIES without empty check | Full table scan | Check IS NOT INITIAL |
| BSEG for reporting | Compatibility view overhead | Use ACDOCA |
| ABAP-side aggregation | Unnecessary data transfer | Push to SELECT SUM/COUNT |
| Implicit client handling | Potential cross-client reads | Always specify MANDT or use CDS |
