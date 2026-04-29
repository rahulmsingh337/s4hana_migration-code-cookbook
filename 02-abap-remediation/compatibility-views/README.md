# Compatibility Views

`[Brownfield / In-Place Conversion]`

---

## What They Are

Compatibility views are SAP-provided database views that make deleted or restructured tables appear to exist with their original names and field structures. They allow existing custom code to continue working after conversion without immediate remediation.

They are a **migration bridge**, not a target architecture.

---

## Key Compatibility Views

| Original Table | Replaced By | Compatibility View Available? | Notes |
|---|---|---|---|
| `BSEG` | `ACDOCA` | ✓ Yes | Read-only; performance degraded for large datasets |
| `BKPF` | `ACDOCA` | ✓ Yes | Header data still accessible |
| `BSIS` / `BSAS` | `ACDOCA` | ✓ Yes | Open/cleared items |
| `MARD` | `MATDOC` + views | ✓ Partial | Storage location stock |
| `MSEG` | `MATDOC` | ✓ Yes | Goods movement items |
| `MKPF` | `MATDOC` | ✓ Yes | Goods movement headers |
| `COSP` / `COSS` | `ACDOCA` | ✓ Yes | CO actual line items |

---

## When to Use Compatibility Views

**Acceptable:**
- Brownfield go-live — use compatibility views to unblock conversion; plan remediation for post-go-live
- Non-critical, low-frequency reports where performance difference is negligible
- Read-only access patterns (SELECT only)

**Not acceptable:**
- High-volume reporting or batch jobs — compatibility view overhead on large ACDOCA tables is significant
- Any INSERT, UPDATE, or DELETE — these will fail or produce incorrect results
- Long-term architecture — SAP may deprecate compatibility views in future releases

---

## Performance Benchmark: BSEG vs ACDOCA Direct

Based on typical customer system data:

| Query Type | BSEG (Compat. View) | ACDOCA Direct | Delta |
|---|---|---|---|
| Single document lookup | ~50ms | ~20ms | 2.5x faster direct |
| Full year FI report (1M+ rows) | 45–90 sec | 8–15 sec | 5–6x faster direct |
| Aggregated totals | 30–60 sec | 2–5 sec | Up to 12x faster direct |

> Numbers vary significantly by hardware, data volume, and index configuration. Test on your system.

---

## Exit Strategy

Compatibility views are temporary. Plan your exit:

1. **Identify all Z-objects using compatibility views** (ATC finding `S_COMPATIBILITY_VIEW` or where-used on the view names)
2. **Prioritize by execution frequency and data volume** — high-frequency programs first
3. **Rewrite to native S/4HANA tables** using patterns in [open-sql-changes](../open-sql-changes/README.md)
4. **Track in remediation backlog** with a target release date

---

## Code Pattern: Migrating Off BSEG to ACDOCA

```abap
" Before: Using BSEG compatibility view
SELECT bukrs belnr gjahr koart dmbtr hkont kunnr lifnr
  FROM bseg
  INTO TABLE @DATA(lt_items)
  WHERE bukrs = @lv_bukrs
  AND   gjahr = @lv_gjahr
  AND   koart = 'D'.

" After: Direct ACDOCA query
" Note field name changes: bukrs → rbukrs
SELECT rbukrs  AS bukrs,
       belnr,
       gjahr,
       koart,
       dmbtr,
       racct   AS hkont,
       kunnr,
       lifnr
  FROM acdoca
  INTO TABLE @DATA(lt_items)
  WHERE rbukrs = @lv_bukrs
  AND   gjahr  = @lv_gjahr
  AND   koart  = 'D'.
```

**Key field mapping changes (BSEG → ACDOCA):**

| BSEG Field | ACDOCA Field | Notes |
|---|---|---|
| `BUKRS` | `RBUKRS` | Company code |
| `HKONT` | `RACCT` | G/L account |
| `KOSTL` | `RCNTR` | Cost center |
| `AUFNR` | `RAUFNR` | Order number |
| `PRCTR` | `RPRCTR` | Profit center |
