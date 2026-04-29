# Go-Live Technical Checklist

---

## Pre-Cutover Technical Checks

### System Health
- [ ] S/4HANA system landscape fully provisioned (DEV / QA / PRD)
- [ ] All transport routes defined and tested (DEV → QA → PRD)
- [ ] Background job scheduling configured in PRD
- [ ] System monitoring active (SM37, CCMS, SAP Solution Manager)
- [ ] Backup schedule configured for PRD system
- [ ] Disaster recovery procedure documented and tested

### Custom Code
- [ ] All Red ATC findings resolved (zero open errors)
- [ ] All Amber ATC findings triaged — open items have approved exemptions
- [ ] ABAP unit tests pass in PRD system
- [ ] All Z/Y programs transport-imported and syntax-checked in PRD

### Data Migration
- [ ] All master data loads completed and reconciled
- [ ] Number ranges configured and validated
- [ ] Business Partner migration complete (customers + vendors)
- [ ] G/L account balances reconciled to ECC
- [ ] Open items (AR/AP) reconciled to ECC
- [ ] Inventory balances validated by warehouse team
- [ ] Fixed assets: net book values reconciled
- [ ] Open purchase orders migrated
- [ ] Open sales orders migrated

### Integrations
- [ ] All RFC connections tested and green
- [ ] IDoc partner profiles configured
- [ ] EDI partner connectivity confirmed
- [ ] API endpoints (OData) tested end-to-end
- [ ] Interface monitoring active (SXMB_MONI or AIF)
- [ ] External partner sign-off received

### Authorization
- [ ] All user roles transported to PRD
- [ ] Authorization stress test passed (representative user set)
- [ ] Emergency access (firefighter IDs) configured
- [ ] SOD (Segregation of Duties) conflicts reviewed and accepted

### Fiori
- [ ] All required ICF nodes active
- [ ] OData services activated in PRD
- [ ] Fiori Launchpad accessible and rendering correctly
- [ ] Tile catalogs and groups assigned to business roles
- [ ] SSO configuration tested

### Basis / Infrastructure
- [ ] Memory sizing confirmed for HANA (peak load scenario)
- [ ] HANA database alerts configured
- [ ] Log mode and archiving configured
- [ ] Transport Management System (TMS) locked post-cutover
- [ ] SUM tool execution log reviewed — no residual errors
- [ ] Post-SUM technical check (report `/SDF/RC_START_CHECK`) passed

---

## Go/No-Go Decision Gate

The following must ALL be true to proceed to go-live:

| Criterion | Verified By | Status |
|---|---|---|
| All P1/P2 defects closed or mitigated | Dev Lead | ☐ |
| Financial reconciliation passed | Finance Lead | ☐ |
| UAT sign-off obtained | Functional Lead | ☐ |
| Cutover dry run completed within time window | Basis | ☐ |
| Business leadership approval | Sponsor | ☐ |
| Rollback plan confirmed executable | Basis | ☐ |
| Hypercare team on standby | PM | ☐ |

If any row is unchecked: **do not go live**.

---

## Hypercare Period (D+1 to D+30)

- **D+1 to D+5:** Daily check-in call; all hands on deck
- **D+6 to D+14:** Daily defect triage; core team available
- **D+15 to D+30:** Weekly review; normal project wind-down
- **D+30:** Formal project close; handover to operations

Define the escalation path for each of these windows before go-live, not after.
