# Deprecated ABAP Syntax

`[S/4 2020+]`

---

## Overview

S/4HANA enforces stricter ABAP syntax rules than ECC. Some constructs that compiled in ECC will throw errors or warnings in S/4HANA, particularly when running ATC with S/4HANA-relevant checks.

This page covers the most frequently encountered deprecated patterns with direct before/after replacements.

---

## 1. SELECT with Field List into Structure

**Problem:** Selecting into an internal table with a field list that doesn't match the target structure exactly.

```abap
" ❌ ECC — works but fragile; field order dependency
SELECT matnr maktx
  FROM makt
  INTO TABLE lt_makt
  WHERE spras = 'EN'.

" ✅ S/4HANA — use corresponding fields
SELECT matnr, maktx
  FROM makt
  INTO TABLE @DATA(lt_makt)
  WHERE spras = 'EN'.
```

---

## 2. MOVE-CORRESPONDING with Nested Structures

**Problem:** `MOVE-CORRESPONDING` on nested structures with components of incompatible types causes runtime issues in stricter ABAP.

```abap
" ❌ Implicit type casting across nested structures
MOVE-CORRESPONDING ls_source TO ls_target.

" ✅ Be explicit, or use CORRESPONDING operator
ls_target = CORRESPONDING #( ls_source ).

" ✅ With mapping for renamed fields
ls_target = CORRESPONDING #( ls_source MAPPING field_new = field_old ).
```

---

## 3. Obsolete SELECT Options

**Problem:** `SELECT ... BYPASSING BUFFER`, `SELECT SINGLE FOR UPDATE` in certain contexts.

```abap
" ❌ BYPASSING BUFFER — not compatible with HANA buffer behavior
SELECT SINGLE * FROM t001
  BYPASSING BUFFER
  INTO ls_t001
  WHERE bukrs = lv_bukrs.

" ✅ Remove BYPASSING BUFFER — HANA manages buffering differently
SELECT SINGLE * FROM t001
  INTO @DATA(ls_t001)
  WHERE bukrs = @lv_bukrs.
```

---

## 4. sy-subrc Checks After AUTHORITY-CHECK

**Problem:** Using `sy-subrc` after `AUTHORITY-CHECK` is still supported but flagged by ATC if not explicitly handled.

```abap
" ❌ Missing explicit subrc check
AUTHORITY-CHECK OBJECT 'S_TCODE' ID 'TCD' FIELD 'MB51'.
IF sy-subrc <> 0.
  " handle
ENDIF.

" ✅ Same pattern — but make sure the check is immediately after
" and not separated by other logic that might change sy-subrc
AUTHORITY-CHECK OBJECT 'S_TCODE' ID 'TCD' FIELD 'MB51'.
IF sy-subrc <> 0.
  RAISE EXCEPTION TYPE cx_sy_no_authority.
ENDIF.
```

---

## 5. Field Symbol Assignments to Literals

```abap
" ❌ Assigning field symbol to a literal — type issues in strict mode
FIELD-SYMBOLS: <lv_val> TYPE any.
ASSIGN 'HARDCODED' TO <lv_val>.

" ✅ Assign to a variable
DATA(lv_val) = 'HARDCODED'.
ASSIGN lv_val TO FIELD-SYMBOL(<lv_ref>).
```

---

## 6. WRITE TO (obsolete formatting)

```abap
" ❌ WRITE TO for formatting — obsolete
WRITE lv_amount TO lv_string CURRENCY 'USD'.

" ✅ Use cl_abap_format or RTTI-based formatting
" Or for currency specifically:
cl_abap_currency_tools=>convert_to_display_format(
  EXPORTING
    iv_amount   = lv_amount
    iv_currency = 'USD'
  RECEIVING
    rv_display  = lv_display ).
```

---

## 7. TYPE-POOLS (Abolished in newer ABAP)

**Problem:** `TYPE-POOLS` is obsolete. Type definitions must be in type groups defined in ABAP Dictionary or in local/global class definitions.

```abap
" ❌ ECC pattern
TYPE-POOLS: slis.
DATA: lt_fieldcat TYPE slis_t_fieldcat_alv.

" ✅ Use fully qualified type reference
DATA: lt_fieldcat TYPE TABLE OF lvc_s_fcat.
```

---

## ATC Check Reference

| Finding ID | Description | Severity |
|---|---|---|
| `S_OBSOLETE_STATEMENT` | Obsolete ABAP statement | Warning |
| `S_UNSUPPORTED_SYNTAX` | Syntax not supported in S/4HANA | Error |
| `S_HANA_INCOMPATIBLE` | Construct incompatible with HANA DB | Error |
| `S_COMPATIBILITY_VIEW` | Accessing deprecated table via view | Info |
