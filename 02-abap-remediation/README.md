# 02 — ABAP Remediation

## What This Section Covers

This is the technical core of the cookbook. Every subfolder contains patterns, before/after code examples, and decision rules for a specific category of ABAP remediation work.

---

## Subfolders

| Folder | What It Covers |
|---|---|
| [deprecated-syntax](./deprecated-syntax/README.md) | ABAP language constructs removed or flagged in S/4HANA |
| [open-sql-changes](./open-sql-changes/README.md) | SELECT statement syntax, JOIN patterns, HANA-compatible SQL |
| [compatibility-views](./compatibility-views/README.md) | Using SAP's transitional views; limitations and exit strategy |
| [bopf-to-rap](./bopf-to-rap/README.md) | Migrating Business Object Processing Framework code to RAP |

---

## Remediation Sequence

Don't remediate randomly. Work in this order:

```
1. Fix compilation errors first (Red items)
   └─ Object won't load in S/4HANA at all
   
2. Fix deprecated table access (Simplification Item hits)
   └─ Object compiles but reads wrong/missing data
   
3. Fix OpenSQL and HANA performance issues
   └─ Object works but may be slow or incorrect under HANA
   
4. Fix deprecated syntax warnings (Amber items)
   └─ Object works today; may break in future releases
   
5. Architectural refactoring (BOPF → RAP, Dynpro → Fiori)
   └─ Strategic; not always in scope for initial go-live
```

---

## ABAP Language Version Consideration

S/4HANA 2022+ supports **ABAP language version** restrictions on classes and function groups. If you're building new objects post-migration, use ABAP for Cloud or ABAP language version 5 where possible — this future-proofs against cloud extension model restrictions.

For existing brownfield objects, standard ABAP language version is maintained.

---

## What Is Not In Scope Here

- Functional configuration changes (IMG settings)
- Basis-level tasks (system copy, SUM tool execution)
- Fiori app activation (covered in [04-fiori-ux](../04-fiori-ux/README.md))
- Data migration logic (covered in [03-data-migration](../03-data-migration/README.md))
