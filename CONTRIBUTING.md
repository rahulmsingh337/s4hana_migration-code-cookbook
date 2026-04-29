# Contributing to the S/4HANA Migration Code Cookbook

## Standards Before Submitting

**Every code contribution must include:**
- The S/4HANA release it was validated on (e.g., `[S/4 2022]`)
- Before/after comparison if it's a remediation pattern
- A brief note on why the old approach breaks in S/4HANA

**Don't contribute:**
- Copied SAP documentation — link to it instead
- Untested code
- Theory-only content without an implementation reference

## Folder Placement Rules

| Content Type | Folder |
|---|---|
| ABAP syntax fix | `02-abap-remediation/` |
| Data loading pattern | `03-data-migration/` |
| Full project walkthrough | `case-studies/` |
| Reusable template or script | `templates/` |

## PR Checklist

- [ ] Code tested on a real system (note the release)
- [ ] README in the relevant subfolder updated
- [ ] No SAP license-restricted content included
- [ ] Follows existing naming conventions
