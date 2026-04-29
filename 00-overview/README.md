# 00 — Migration Overview

## What You Need to Decide First

Before writing a single line of code or signing off on a project plan, one decision shapes everything else:

**Greenfield, Brownfield, or Bluefield?**

Getting this wrong costs months. The sections below give you the decision criteria, not just the definitions.

---

## The Three Approaches

### Greenfield (New Implementation)
- Start fresh on S/4HANA
- Re-implement business processes using standard S/4HANA best practices
- **When it works:** Low custom code volume, outdated processes worth redesigning, management appetite for change
- **When it fails:** Underestimating how much institutional logic lives in Z-code; budget shock from re-implementation cost

### Brownfield (System Conversion / In-Place)
- Convert existing ECC system to S/4HANA
- Custom code is carried over and remediated
- **When it works:** Complex, deeply customized systems; tight timelines; risk-averse organizations
- **When it fails:** Using it as an excuse to avoid cleanup — migrating technical debt instead of fixing it

### Bluefield / Selective Data Transition (SDT)
- Hybrid: selectively move business objects and processes
- Enables partial process redesign without full greenfield effort
- **When it works:** Mergers, carve-outs, or systems with mixed legacy/modern requirements
- **When it fails:** Underestimating data mapping complexity across selective objects

---

## Decision Checklist

Run through these before committing to an approach:

| Question | Greenfield | Brownfield | Bluefield |
|---|---|---|---|
| Custom code objects > 5,000? | ✗ Avoid | ✓ Suits | ✓ Possible |
| Business processes need redesign? | ✓ Ideal | ✗ Expensive retrofit | ✓ Selective |
| Go-live timeline < 18 months? | ✗ Risky | ✓ Faster | ✗ Complex |
| Data volume manageable for full load? | ✓ | ✓ | ✗ Selective only |
| Multiple source systems to merge? | ✗ | ✗ | ✓ Best fit |

---

## S/4HANA Architecture Shifts That Impact Code

These are the structural changes in S/4HANA that cause the most custom code failures:

| ECC Concept | S/4HANA Equivalent | Impact |
|---|---|---|
| BKPF/BSEG (FI line items) | ACDOCA (Universal Journal) | All custom FI reports break |
| MARC/MARD (material tables) | MATDOC + view-based access | Stock queries change |
| SD pricing conditions | New condition framework | Custom pricing exits affected |
| BOPF business objects | RAP (ABAP RESTful Model) | Full rewrite needed |
| Classic Dynpro (SAP GUI) | Fiori / UI5 (not always mandatory) | UX strategy decision |

---

## Further Reading in This Repo

- [01-assessment](../01-assessment/README.md) — Quantify your custom code exposure
- [02-abap-remediation](../02-abap-remediation/README.md) — Fix what's broken
- [case-studies](../case-studies/README.md) — See how real projects navigated the approach decision
