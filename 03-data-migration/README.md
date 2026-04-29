# 03 — Data Migration

## Overview

Data migration in S/4HANA is distinct from custom code remediation — it is its own workstream with its own tooling, timeline, and risks. Conflating the two is a common project mistake.

This section covers the three primary tools used for S/4HANA data migration and the patterns for each.

---

## Tool Selection

| Scenario | Recommended Tool |
|---|---|
| Real-time ECC → S/4HANA replication (parallel run) | SLT (SAP Landscape Transformation) |
| Large-volume batch migration, complex transformations | BODS (SAP Business Objects Data Services) |
| Structured migration of business object data (master/transactional) | Migration Cockpit (LTMC/LTMOM) |
| Simple CSV-based data loads | Migration Cockpit |

---

## Subfolders

| Folder | Content |
|---|---|
| [slt-replication](./slt-replication/README.md) | SLT setup, filtering, monitoring |
| [bods-migration](./bods-migration/README.md) | BODS job patterns for S/4HANA targets |
| [migration-cockpit](./migration-cockpit/README.md) | LTMC migration object configuration |

---

## Data Migration Phases

```
1. Data Profiling
   └─ Source data quality assessment; identify gaps, duplicates, orphaned records

2. Mapping Design
   └─ Source field → Target field; transformation rules documented

3. Extraction
   └─ Pull data from source (ECC, legacy system, spreadsheets)

4. Transformation
   └─ Apply conversion rules, cleanse, enrich

5. Load (Pilot)
   └─ Load into development/QA S/4HANA system; validate results

6. Reconciliation
   └─ Count checks, value checks, spot checks vs source

7. Load (Production)
   └─ Cutover weekend execution; full or delta load depending on strategy
```

---

## Common Data Migration Failures

- **Skipping data profiling** — migration fails in UAT because source data quality was never assessed
- **No reconciliation strategy** — loads complete but no one validates what landed
- **Migration load sequencing errors** — master data must precede transactional data; customer/vendor before invoices
- **Open items not balanced at cutover** — open FI items must balance to GL; validate before and after
- **Ignoring number range migration** — custom number ranges in source must be replicated to target or posting will fail

---

## Load Sequence (General)

```
1. Organizational Structure (Company Codes, Plants, Sales Orgs)
2. G/L Accounts / Chart of Accounts
3. Customer / Vendor Master (Business Partners in S/4HANA)
4. Material Master
5. Pricing Conditions
6. Open Purchase Orders / Sales Orders
7. Open Financial Items (AP, AR, GL balances)
8. Inventory Balances (via MB1C or Migration Cockpit)
9. Fixed Assets (including depreciation carry-forward)
```

> Deviating from this sequence causes foreign key constraint failures and posting errors.
