# Migration Cockpit (LTMC / LTMOM)

`[S/4 2020+]`

---

## What It Is

The SAP S/4HANA Migration Cockpit is a guided, template-based data migration tool built into S/4HANA. It supports migration of standard business objects (master data, transactional data) via Excel/CSV templates or direct transfer from SAP systems.

**Transaction:** `LTMC` (Migration Cockpit)  
**Object configuration:** `LTMOM` (Migration Object Modeler — for custom objects)

---

## Supported Migration Objects (Common)

| Object | Migration Object Name |
|---|---|
| Customer Master (BP) | `Business Partner` |
| Vendor Master (BP) | `Business Partner` |
| G/L Account | `General Ledger Account` |
| Material Master | `Material` |
| Purchase Order | `Purchase Order` |
| Sales Order | `Sales Order` |
| Open AR Items | `Customer Open Items` |
| Open AP Items | `Vendor Open Items` |
| Asset Master + Values | `Fixed Asset` |
| Inventory Balances | `Physical Inventory` |

> In S/4HANA, Customers and Vendors are merged into the **Business Partner (BP)** model. This is one of the most impactful structural changes for data migration.

---

## Migration Process in LTMC

```
1. Create Migration Project
   └─ LTMC → New Project → Select S/4HANA version

2. Select Migration Objects
   └─ Add standard objects from library

3. Download Template
   └─ Excel template generated per object; each tab = entity

4. Populate Template
   └─ Map source data into template; apply transformation rules

5. Upload Template
   └─ Upload populated Excel back to LTMC

6. Simulate
   └─ Dry run — validation errors reported without posting

7. Migrate
   └─ Actual posting to target system

8. Review Log
   └─ Success / error records with message details
```

---

## Customer / Vendor → Business Partner Migration

This is consistently the most painful migration object. Key points:

- ECC Customers (KNA1/KNA2) and Vendors (LFA1/LFA2) map to a single BP record in S/4HANA
- Same entity (e.g., a company that is both a customer and a vendor) gets one BP number
- BP roles must be assigned: `FLCU00` (Customer), `FLVN00` (Vendor), `FLCU01` (Company Code Customer), `FLVN01` (Company Code Vendor)
- Custom fields on KNA1/LFA1 may not have a direct BP equivalent — requires `LTMOM` custom mapping

**Template tabs for Business Partner (simplified):**

| Tab | Content |
|---|---|
| `BusinessPartner` | General data — name, search term, type |
| `BPAddress` | Address details |
| `BPBankAccount` | Bank information |
| `BPRole_FLCU00` | Customer role |
| `BPRole_FLVN00` | Vendor role |
| `CustomerCompanyCode` | Company code-level customer data |
| `VendorCompanyCode` | Company code-level vendor data |

---

## Custom Migration Objects with LTMOM

For custom Z-tables or non-standard objects:

1. Open `LTMOM`
2. Create new migration object → define source structure
3. Map source fields to target BAPI/function module parameters
4. Assign to LTMC project

**Note:** LTMOM is significantly more effort than using standard objects. Evaluate whether BODS or a direct ABAP load program would be faster for complex custom data.

---

## Error Handling in Migration Runs

After each simulate/migrate run, download the error log from LTMC. Common errors:

| Error | Cause | Fix |
|---|---|---|
| BP with same ID already exists | Duplicate key in template | Remove duplicates; check number range |
| Required field missing | Template column left blank | Check mandatory field list for object |
| Company code not assigned | BP created but CoCode data missing | Check tab sequence; CoCode tab must reference BP |
| Posting period not open | Target period closed | Open period via OB52 in target |
| Account determination failed | G/L account mapping missing | Configure FS00 / OBYC / VKOA before load |

---

## Reconciliation After Migration

For every migration object, produce a reconciliation report:

```
Source system count vs Target system count (record counts)
Source total value vs Target total value (for financial objects)
Spot check: 10-20 records manually verified end-to-end
```

Do not sign off on a migration wave without reconciliation sign-off from the functional lead.
