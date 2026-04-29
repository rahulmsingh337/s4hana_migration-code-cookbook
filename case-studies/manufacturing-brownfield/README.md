# Case Study: Manufacturing Company — Brownfield Conversion

> **Industry:** Discrete Manufacturing (Industrial Equipment)  
> **Migration Approach:** Brownfield (In-Place System Conversion)  
> **S/4HANA Target Version:** S/4HANA 2022  
> **Project Duration:** 18 months  
> **Custom Code Objects:** ~3,200 Z/Y objects  
> **Go-Live:** Q3 (on schedule, one dry run extended)

---

## 1. Context

A mid-size industrial equipment manufacturer running SAP ECC 6.0 EHP7 on Oracle 19c with approximately 1,800 active users across 4 company codes in 3 countries (Germany, Czech Republic, Mexico).

**Key constraints driving approach selection:**
- 14 years of custom development — heavy modifications to MM, PP, and FI modules
- Two legacy interfaces to shop floor systems (custom RFC-based)
- Finance leadership unwilling to re-implement processes; strong preference for continuity
- Existing SAP support contract tied to brownfield conversion roadmap

**Timeline driver:** ECC maintenance window ending; board-approved 18-month project.

---

## 2. Approach Decision: Why Brownfield

Greenfield was evaluated and rejected for two reasons:

1. **Custom code volume made a fresh start impractical within the timeline.** A greenfield would require re-implementing custom production planning logic that had been built over a decade — estimated 24+ months minimum.
2. **Finance process continuity was non-negotiable.** The company had complex intercompany elimination logic in custom FI reports. Re-implementing this in standard S/4HANA was deemed higher risk than migrating it.

Bluefield was considered for a partial re-implementation of the SD order-to-cash process, but rejected because the sales org structure was too entangled with existing customizing to selectively migrate.

**Decision: Full brownfield. Carry everything. Remediate custom code. Accept higher remediation cost in exchange for process continuity.**

---

## 3. Assessment Findings

### Custom Code Volume

| Object Type | Total Objects | Red | Amber | Green |
|---|---|---|---|---|
| ABAP Programs (Reports) | 840 | 47 | 312 | 481 |
| Function Groups / FMs | 420 | 18 | 156 | 246 |
| Classes | 210 | 8 | 64 | 138 |
| Enhancements / BAdIs | 180 | 22 | 89 | 69 |
| Data Dictionary Objects | 1,250 | 4 | 38 | 1,208 |
| Other (SAPscript, Smartforms) | 300 | 0 | 15 | 285 |
| **Total** | **3,200** | **99** | **674** | **2,427** |

**Remediation estimate:** 99 Red objects × avg 24 hrs + 674 Amber objects × avg 4 hrs = **~5,072 person-hours** (development only, excluding testing).

Actual effort landed at **5,800 hours** — 14% over estimate, driven by three large FI reports that were more architecturally coupled to BSEG than initially assessed.

### Top Simplification Item Hits

| Simplification Item | Objects Affected | Resolution |
|---|---|---|
| BSEG → ACDOCA | 94 | Migrated to ACDOCA direct queries (post-go-live for non-critical; critical rewritten before UAT) |
| MARD / MSEG → MATDOC | 31 | Used compatibility views for go-live; rewritten in hypercare |
| Business Partner Migration (KNA1/LFA1) | 18 programs | BPs created via migration; programs adapted to use BP partner number |
| BOPF objects (3 custom BOs) | 3 | Deferred to post-go-live; kept on compatibility mode |

### Interface Assessment

Two RFC-based shop floor interfaces (MES system) required:
- Updated function module signatures (removed obsolete parameter types)
- New authorization objects for S/4HANA function groups
- Testing with MES vendor — required 3 additional weeks for vendor-side certification

**Lesson:** Interface vendor timelines are outside your control. Engage them in month 2, not month 12.

---

## 4. Key Technical Challenges

### Challenge 1: Intercompany FI Reporting on BSEG

**Problem:** The company had 12 custom FI reports built directly on `BSEG`, `BKPF`, and cross-company code joins. These used complex outer joins and aggregations that worked on Oracle but caused performance issues even on the compatibility view layer in HANA.

**Initial response:** Applied BSEG compatibility view. Reports ran but were unacceptably slow — a 3-minute ECC report took 40+ minutes on HANA via compatibility view.

**Resolution:** Rewrote the 4 highest-frequency reports to use `ACDOCA` directly before UAT. The remaining 8 were scheduled for post-go-live remediation with documented performance SLAs.

```abap
" Before: BSEG-based intercompany report (simplified)
SELECT a~bukrs, a~belnr, a~gjahr, b~koart, b~dmbtr, b~hkont
  FROM bkpf AS a
  INNER JOIN bseg AS b ON  a~bukrs = b~bukrs
                       AND a~belnr = b~belnr
                       AND a~gjahr = b~gjahr
  INTO TABLE @DATA(lt_fi)
  WHERE a~bukrs IN @lr_bukrs
  AND   a~gjahr = @lv_gjahr.

" After: ACDOCA direct query
SELECT rbukrs AS bukrs,
       belnr,
       gjahr,
       koart,
       dmbtr,
       racct AS hkont
  FROM acdoca
  INTO TABLE @DATA(lt_fi)
  WHERE rbukrs IN @lr_bukrs
  AND   gjahr  = @lv_gjahr.
```

**Result:** Report runtime went from 40+ minutes (compat view) to 8 seconds (ACDOCA direct).

---

### Challenge 2: Custom Goods Movement Program — MARD/MSEG

**Problem:** A custom inventory aging report read directly from `MARD` (storage location stock) and `MSEG` (goods movement items) with complex aging bucket calculations performed in ABAP.

**Initial response:** Compatibility view over MARD — worked functionally but stock figures were slightly inconsistent with the standard Fiori stock overview app, causing user confusion.

**Root cause:** The compatibility view aggregates from `MATDOC` differently for split-valuation scenarios. The custom report's ABAP aggregation logic assumed ECC's MARD structure.

**Resolution:**
1. Redirected the SELECT to `MATDOC` directly for go-live
2. Moved aging calculation from ABAP loop to a CDS view with aggregation pushed to HANA
3. Result was functionally equivalent to ECC report AND consistent with standard Fiori stock apps

```abap
" After: MATDOC-based stock query (simplified)
SELECT werks,
       lgort,
       matnr,
       SUM( menge ) AS current_stock,
       waers
  FROM matdoc
  INTO TABLE @DATA(lt_stock)
  WHERE werks = @lv_werks
  AND   bwart IN ('101', '102', '201', '202', '261', '262')
  GROUP BY werks, lgort, matnr, waers.
```

---

### Challenge 3: Business Partner Migration — Customer/Vendor Overlap

**Problem:** 340 master records existed as BOTH customers (KNA1) and vendors (LFA1) — suppliers who also purchase from the company. The Business Partner model requires these to be one BP record with both the FLCU (customer) and FLVN (vendor) roles.

**Issue:** The automated BP migration (via LTMC) created duplicate BP records for these 340 entities because the matching logic failed to recognize the same legal entity appearing in both KNA1 and LFA1.

**Resolution:**
1. Built a pre-migration matching report to identify overlapping customer/vendor records by tax number (STCD1/STCD2) and bank account
2. Manually curated the 340 merged records in the LTMC staging table
3. Ran the BP migration with the corrected source data
4. Post-migration: validated that all open AR and AP items for the merged entities pointed to the correct BP number

```abap
" Matching report: find KNA1/LFA1 overlap by tax number
SELECT k~kunnr, k~name1 AS cust_name, k~stcd1,
       l~lifnr, l~name1 AS vend_name, l~stcd1 AS vend_stcd1
  FROM kna1 AS k
  INNER JOIN lfa1 AS l ON k~stcd1 = l~stcd1
                      AND k~stcd1 IS NOT INITIAL
  INTO TABLE @DATA(lt_overlap)
  WHERE k~loevm = '' AND l~loevm = ''.

" Result: 340 records requiring manual merge mapping
```

---

## 5. Data Migration

### Tools Used

| Object | Tool | Records | Issues |
|---|---|---|---|
| Business Partners | Migration Cockpit (LTMC) | 42,000 | Overlap issue (see above) |
| Material Master | Migration Cockpit (LTMC) | 18,500 | None significant |
| Open AR Items | Migration Cockpit (LTMC) | 125,000 | Posting period had to be extended |
| Open AP Items | Migration Cockpit (LTMC) | 89,000 | None significant |
| Inventory Balances | ABAP load program (custom MB1C wrapper) | 8,200 lines | Split-valuation materials required separate load |
| Fixed Assets | Migration Cockpit (LTMC) | 6,400 | Depreciation key mapping required config fix |
| G/L Balances | Custom ABAP (direct FI posting) | 280 accounts | Reconciled to cent-level accuracy |

### Reconciliation Results

| Object | ECC Count | S/4 Count | Variance |
|---|---|---|---|
| Customer BP records | 38,400 | 38,400 | 0 |
| Vendor BP records | 12,800 | 12,800 | 0 |
| AR Open Items — Count | 125,340 | 125,340 | 0 |
| AR Open Items — Value (EUR) | 48,234,567.89 | 48,234,567.89 | 0.00 |
| AP Open Items — Value (EUR) | 31,102,445.20 | 31,102,445.20 | 0.00 |
| Inventory Value | 22,445,890.00 | 22,445,890.00 | 0.00 |

**All reconciliation items closed before go-live sign-off.**

---

## 6. Cutover Execution

### Timeline (Actual)

| Time | Event | Status |
|---|---|---|
| Friday 17:00 | ECC system locked | ✓ On time |
| Friday 18:00 | Final extracts complete | ✓ On time |
| Friday 19:00 | ECC backup complete | ✓ On time |
| Friday 19:30 | SUM tool started | ✓ On time |
| Saturday 09:45 | SUM complete | ✓ 45 min ahead of plan |
| Saturday 10:30 | Technical checks complete | ✓ On time |
| Saturday 11:00 | Data migration loads started | ✓ On time |
| Saturday 16:30 | Data loads complete | ⚠ 90 min late (open AR volume higher than dry run) |
| Saturday 18:30 | Reconciliation complete | ✓ Recovered — parallel work |
| Saturday 20:00 | Transport imports | ✓ On time |
| Sunday 07:00 | Smoke testing begins | ✓ On time |
| Sunday 11:00 | Smoke testing complete | ✓ All scenarios passed |
| Sunday 12:00 | **Go/No-Go: GO** | ✓ |
| Sunday 14:00 | S/4HANA open for business | ✓ On time |

**Total downtime: ~45 hours** (planned 48 hours — came in 3 hours early).

### Issue During Cutover

At Saturday 14:00, the open AR data migration failed on 2,340 items with error: "Posting period 006/2023 not open."

**Cause:** The migration was running into period 6, but the finance team had closed period 6 in the target system during a configuration transport earlier that day.

**Resolution:** Re-opened period 6 via OB52 in S/4HANA PRD system (5-minute fix). Restarted the failed items. Completed by 15:30.

**Lesson:** Do not close periods in the target system during cutover until after all financial data loads are confirmed complete.

---

## 7. Post-Go-Live

### Hypercare Issues (D+1 to D+30)

| Issue | Priority | Resolution | Days to Close |
|---|---|---|---|
| Intercompany elimination report slow | P2 | Rewrote remaining 8 BSEG reports to ACDOCA | 12 |
| Custom goods receipt form wrong page breaks | P3 | Smartforms layout fix | 3 |
| MES interface: missing material description in RFC response | P2 | FM signature change missed a field; hotfix | 2 |
| Production order settlement posting — wrong cost element mapping | P1 | CO configuration error; corrected in 4 hours | 1 |
| BP display in Fiori app missing fax number | P4 | Field not mapped in BP migration template | 6 |

**No P1 issues after D+2.** System declared stable at D+14.

---

## 8. Lessons Learned

### What Worked

- **Starting ATC analysis in month 1** gave enough time to remediate all Red items before UAT
- **Two cutover dry runs** — the second dry run revealed the period-close issue (in dry run context) and a different data timing issue; both were preventable
- **Dedicated migration team** (2 ABAP developers + 1 functional consultant on data migration only) prevented migration work from blocking code remediation
- **ACDOCA rewrite for top 4 FI reports before UAT** — this was the right call; discovering the performance gap in UAT would have been a blocker

### What Would Be Done Differently

- **Engage MES vendor in month 2, not month 8.** Three weeks of delay waiting for vendor-side certification compressed the testing phase unnecessarily.
- **Build the BP overlap matching report as part of assessment, not data migration phase.** The 340 overlapping records were discovered late and added unplanned effort to the migration team.
- **Run a performance test on compatibility views before committing to them as a go-live strategy.** The assumption that compatibility views would be "acceptable" for the BSEG reports was not validated until UAT — too late for comfortable remediation.
- **Include open period configuration in the cutover checklist explicitly.** The period-close error was avoidable with a checklist item.

---

## Summary

| Metric | Planned | Actual |
|---|---|---|
| Project Duration | 18 months | 18 months |
| Go-Live Date | Q3 target | Q3 — on target |
| Custom Code Remediation Effort | 5,072 hrs | 5,800 hrs (+14%) |
| Cutover Window | 48 hrs | 45 hrs |
| Hypercare P1 Issues | — | 1 (resolved D+1) |
| Post-Go-Live Stability | — | Stable at D+14 |

**Verdict:** Successful go-live. The BSEG → ACDOCA underestimation was the single largest controllable cost overrun. Performance-validate any compatibility view dependency before including it in your go-live plan.
