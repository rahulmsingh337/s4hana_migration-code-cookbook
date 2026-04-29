# Simplification Items

## What They Are

Simplification Items are the official SAP catalog of features, objects, tables, and APIs that have been **removed, replaced, or changed** in S/4HANA. Every custom code object that references a simplification item is at risk.

**Source:** [SAP Simplification Item Catalog](https://help.sap.com/viewer/product/SAP_S4HANA_ON-PREMISE) — update your local reference with each new S/4HANA release.

---

## Most Impactful Simplification Items (Common Hits)

### Finance (FI/CO)

| Removed / Changed | Replacement | Custom Code Impact |
|---|---|---|
| `BKPF`, `BSEG`, `BSIS`, `BSAS` | `ACDOCA` (Universal Journal) | All custom FI reports, posting programs |
| `COSP`, `COSS` (CO line items) | `ACDOCA` | CO actual/plan reporting |
| Classic G/L (parallel ledgers) | New G/L is mandatory | Any classic G/L enhancement |

### Materials Management (MM)

| Removed / Changed | Replacement | Custom Code Impact |
|---|---|---|
| `MARD` (storage location stock) | `MATDOC` + stock views | Stock queries, inventory reports |
| `MKPF`/`MSEG` | `MATDOC` | Goods movement programs |
| Old purchasing info records | Restructured tables | Purchasing analytics |

### Sales & Distribution (SD)

| Removed / Changed | Replacement | Custom Code Impact |
|---|---|---|
| Classic condition technique (some exits) | BRF+/new framework | Pricing custom logic |
| `VBFA` structure changes | Extended VBFA | Document flow programs |

---

## Triage Process

For each simplification item flagged in your assessment:

1. **Confirm the hit** — does your custom code actually read/write this object, or is it an indirect reference via a standard FM?
2. **Check the replacement** — does SAP provide a direct replacement, a compatibility view, or a full rewrite requirement?
3. **Use compatibility views first** — for brownfield, SAP provides compatibility views (e.g., `BSEG` → compatibility view over `ACDOCA`). Understand their limitations before relying on them long-term.
4. **Classify and estimate** — add to remediation backlog with effort

---

## Compatibility Views: What They Are and When to Use Them

SAP provides compatibility views for many deleted tables to reduce migration effort. For example, `BSEG` still appears to exist but is now a view over `ACDOCA`.

**Use them when:**
- Short-term fix needed to meet go-live
- Read-only access (SELECTs only)
- Performance is acceptable for the use case

**Avoid them when:**
- Writing to the table (inserts/updates won't work via views)
- High-volume reporting — compatibility views can be significantly slower
- Planning a long-term architecture — they may be dropped in future releases

See [compatibility-views](../../02-abap-remediation/compatibility-views/README.md) for implementation patterns.

---

## Tracking Progress

Use transaction `SCMW` (Custom Code Migration Worklist) to:
- Import the simplification item catalog
- Assign objects to remediation owners
- Track status (Open / In Progress / Tested / Closed)
