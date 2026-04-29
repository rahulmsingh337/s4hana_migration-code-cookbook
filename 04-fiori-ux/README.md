# 04 — Fiori & UX

## Overview

Fiori is not optional in S/4HANA — it is the primary user interface. Classic SAP GUI transactions still exist (and are still used heavily), but the strategic direction is Fiori, and many new S/4HANA capabilities are only exposed through Fiori apps.

This section covers the technical setup and customization aspects of Fiori relevant to migration projects.

---

## Subfolders

| Folder | Content |
|---|---|
| [launchpad-setup](./launchpad-setup/README.md) | Fiori Launchpad configuration, roles, tile catalogs |
| [odata-services](./odata-services/README.md) | OData V2/V4 activation, CDS-based services, custom OData |

---

## Common Fiori Migration Decisions

### 1. Which SAP GUI Transactions Need Fiori Equivalents?

Not every transaction has a Fiori app. Run the **Fiori Apps Reference Library** analysis against your active transactions:

- [apps.sap.com/fiori](https://fioriappslibrary.hana.ondemand.com/) — search by transaction or business role
- SAP Readiness Check Fiori section shows which apps are relevant for your activated business processes

### 2. Frontend Server — Central Hub or Embedded?

| Option | Description | When to Use |
|---|---|---|
| Embedded Fiori | Fiori runs on the S/4HANA backend system directly | Smaller systems; simpler setup |
| Central Fiori Hub | Dedicated frontend server (ABAP) routes to multiple backends | Multi-system landscape; recommended for enterprise |

### 3. Custom Fiori Apps

If standard Fiori apps don't cover custom business processes:
- **SAP Build Apps / App Gyver** — low-code for simple extensions
- **SAPUI5 custom development** — full control; requires frontend skills
- **SAP Screen Personas** — quick GUI → simplified UI conversion (lower investment)

---

## Technical Prerequisites for Fiori

Before any Fiori app works in production:

1. **ICF services activated** — `/sap/bc/ui5_ui5`, `/sap/opu/odata` and related nodes
2. **OData service activated** — via `/n/iwfnd/maint_service` (V2) or CDS annotation-based activation (V4)
3. **Fiori Launchpad configured** — catalogs, groups, roles assigned to users
4. **SAP Gateway** installed and configured (if not embedded)
5. **Correct authorizations** — Fiori apps use their own authorization objects; don't assume SAP GUI authorizations transfer

---

## The Most Common Fiori Activation Failures

- OData service exists but not activated in IWFND → 404 errors
- ICF node deactivated by Basis → app loads but data calls fail
- Role assigned but catalog not assigned to role → tile not visible
- CORS settings not configured when frontend and backend are on different domains
- Missing Fiori reference apps in transport system (BASIS task)
