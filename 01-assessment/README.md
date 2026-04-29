# 01 — Assessment

## Purpose

Assessment is the phase where most projects either earn credibility or destroy it. Underestimate custom code impact here, and you'll spend the rest of the project firefighting.

This section covers the three assessment workstreams that matter most technically.

---

## Subfolders

| Folder | What It Covers |
|---|---|
| [sap-readiness-check](./sap-readiness-check/README.md) | Running and interpreting SAP's pre-migration analysis tool |
| [custom-code-analysis](./custom-code-analysis/README.md) | ABAP call graph analysis, ATC scans, impact sizing |
| [simplification-items](./simplification-items/README.md) | SAP's official list of removed/changed objects and how to triage them |

---

## Assessment Output: What You Need Before Phase 1 Ends

A complete assessment delivers:

1. **Custom code object count** — total Z/Y objects in scope
2. **Impact classification** — Red (rewrite) / Amber (adapt) / Green (compatible)
3. **Simplification item hit list** — which SAP-delivered objects your code touches that no longer exist in S/4HANA
4. **Estimated remediation effort** — in person-days, by object type
5. **Data volume sizing** — for migration tool selection

Without all five, your project estimate is a guess.

---

## Common Assessment Mistakes

- **Running ATC without custom check variants** — default ATC misses S/4HANA-specific issues; you need the S/4HANA-relevant check variant
- **Ignoring indirect dependencies** — a Z-program that calls a function module that wraps a deprecated table is still broken
- **Treating all Amber items the same** — some Amber items are 1-hour fixes; some require architectural decisions
- **Skipping interface analysis** — IDocs, RFCs, and BAPIs connecting to third-party systems are often the hardest migration work

---

## Tools Used in This Section

| Tool | Purpose | Access |
|---|---|---|
| SAP Readiness Check | High-level compatibility report | SAP for Me portal |
| ABAP Test Cockpit (ATC) | Static code analysis | SE80 / SATC transaction |
| Custom Code Migration Worklist | Tracks remediation progress | SCMW transaction |
| Simplification Item Catalog | Reference list of changes | SAP Help Portal |
