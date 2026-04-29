# SAP Readiness Check

## What It Is

SAP Readiness Check is a cloud-based analysis tool that evaluates your ECC system's readiness for S/4HANA conversion. It produces a structured report covering custom code, add-ons, business functions, and system configuration.

**Access:** SAP for Me → Systems → Run Readiness Check

---

## What It Checks

| Area | What Gets Analyzed |
|---|---|
| Custom Code | Objects referencing deprecated APIs, tables, and function modules |
| Add-Ons / ISVs | Third-party components with known S/4HANA conflicts |
| Business Functions | Activated functions incompatible with conversion |
| System Configuration | Deprecated settings, client-dependent parameters |
| Fiori Apps | Which standard Fiori apps are relevant for your active processes |

---

## Running the Check

1. Install the SAP Readiness Check data extractor in your ECC system (SAP Note: **2462576**)
2. Execute `ZCUSTOM_CHECK_SETUP` to configure extraction scope
3. Upload results to the SAP Readiness Check cloud application
4. Review the generated report — sections are color-coded Red / Amber / Green

**Runtime:** Expect 4–12 hours for large systems. Run during off-peak hours.

---

## Interpreting the Results

### Custom Code Section
The most technically dense section. Key metrics to extract:
- **Total objects analyzed**
- **Objects with critical findings** (these are your Red items)
- **Objects with warnings** (Amber)
- **Top simplification items by impact** — sort by object count, not just severity

### Add-On Compatibility
If any add-ons show Red, get the vendor's S/4HANA roadmap **before** committing to a timeline. Some ISV products have multi-year certification gaps.

### Business Functions
Certain business functions (activated via SFW5) are not supported in S/4HANA. Deactivation may require functional testing of affected processes.

---

## Common Misuses

- **Treating Readiness Check as the complete assessment** — it is a starting point, not a replacement for ATC custom check variants and manual analysis
- **Running it once and filing it** — run it again after major custom code cleanup to track progress
- **Ignoring the Fiori section** — organizations often treat Fiori as "optional later" and then scramble during UAT

---

## Output to Retain

From the Readiness Check, export and store:
- PDF summary report (for stakeholder communication)
- CSV of custom code findings (feeds into your remediation backlog)
- Add-on compatibility table (feeds into vendor management workstream)
