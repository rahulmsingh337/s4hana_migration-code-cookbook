# Cutover Plan

---

## Cutover Task Template

Each task in the cutover plan must have:

| Field | Description |
|---|---|
| **Task ID** | Unique identifier (e.g., C-001) |
| **Phase** | Pre-cutover / Execution / Post-cutover |
| **Task** | What needs to happen |
| **Owner** | Person responsible |
| **Dependency** | Task IDs that must complete first |
| **Duration** | Estimated time |
| **Start / End** | Scheduled time slot |
| **Status** | Not Started / In Progress / Done / Blocked |
| **Rollback Step** | What to undo if this step fails |

---

## Sample Cutover Task List

### Pre-Cutover (T-2 weeks before go-live)

| ID | Task | Owner | Duration |
|---|---|---|---|
| P-001 | Cutover dry run #2 completed and signed off | Project Manager | — |
| P-002 | All P1/P2 defects closed | Dev Lead | — |
| P-003 | Hypercare support team briefed | Change Manager | 2 hrs |
| P-004 | Help desk training complete | Training Lead | — |
| P-005 | External partner (EDI) cutover notification sent | Integration Lead | 1 hr |

### Execution Phase

| ID | Task | Owner | Dependency | Duration |
|---|---|---|---|---|
| C-001 | Lock ECC system (posting block) | Basis | — | 30 min |
| C-002 | Final G/L balance extract from ECC | Finance Lead | C-001 | 1 hr |
| C-003 | Final open item extract (AR/AP) | Finance Lead | C-001 | 1 hr |
| C-004 | ECC system backup | Basis | C-001 | 2 hrs |
| C-005 | SUM tool execution | Basis | C-004 | 6–14 hrs |
| C-006 | Post-SUM technical checks | Basis | C-005 | 2 hrs |
| C-007 | Data migration loads (master data) | Migration Lead | C-006 | 2 hrs |
| C-008 | Data migration loads (open items) | Migration Lead | C-007 | 3 hrs |
| C-009 | Financial reconciliation | Finance Lead | C-008 | 2 hrs |
| C-010 | Transport imports (config + code) | Basis | C-006 | 1 hr |
| C-011 | Number range configuration | Functional Lead | C-010 | 1 hr |
| C-012 | Smoke testing — FI posting | Finance Lead | C-011 | 1 hr |
| C-013 | Smoke testing — MM goods movement | MM Lead | C-011 | 1 hr |
| C-014 | Smoke testing — SD order to invoice | SD Lead | C-011 | 1 hr |
| C-015 | Go/No-Go decision | Steering Committee | C-012-014 | 30 min |
| C-016 | Open S/4HANA for business | Basis | C-015 | 15 min |

### Post-Go-Live (Hypercare)

| ID | Task | Owner | When |
|---|---|---|---|
| H-001 | Daily defect triage meeting | Project Manager | D+1 to D+14 |
| H-002 | ECC system decommission plan confirmed | Basis | D+30 |
| H-003 | Compatibility views remediation backlog prioritized | Dev Lead | D+14 |
| H-004 | Lessons learned session | All | D+30 |

---

## Dry Run Objectives

Each dry run should measure and improve:

1. **Total cutover duration** — are you within your agreed business downtime window?
2. **Data migration run time** — does load volume fit the window?
3. **Reconciliation accuracy** — can you close the books on the migrated data?
4. **Issue list** — every blocker found in dry run is a gift; find it here, not in production
5. **Team coordination** — does everyone know their task, their dependencies, and their escalation path?

Minimum two dry runs before production. Three if the first dry run reveals significant issues.
