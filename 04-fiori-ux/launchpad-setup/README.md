# Fiori Launchpad Setup

---

## Core Concepts

| Concept | Description |
|---|---|
| **Tile** | A button on the launchpad that launches an app |
| **Catalog** | A collection of tiles grouped by function |
| **Group** | A visible section on the launchpad that shows tiles |
| **Role** | Assigns catalogs and groups to users via standard authorization |
| **Target Mapping** | Links a tile to the actual app/intent |

The relationship: **User → Role → Catalog → Tile → Target Mapping → App**

---

## Setup Sequence

```
1. Activate required Fiori apps (OData services, ICF nodes)
2. Create or use standard SAP Fiori catalogs per business area
3. Create groups (visible sections on launchpad)
4. Assign tiles to groups
5. Assign catalogs and groups to roles
6. Assign roles to users
7. Test: launch launchpad and verify tiles appear and open correctly
```

**Transaction:** `/n/ui2/flpcm` — Fiori Launchpad Content Manager  
Or: **Fiori Launchpad Designer** (browser-based)

---

## Standard SAP Fiori Business Roles

SAP ships pre-configured business roles in S/4HANA. Use these as your starting point:

| Role | Business Area |
|---|---|
| `SAP_BR_ACCOUNTANT` | Finance — journal entries, reconciliation |
| `SAP_BR_AP_ACCOUNTANT` | Accounts Payable |
| `SAP_BR_AR_ACCOUNTANT` | Accounts Receivable |
| `SAP_BR_PURCHASER` | Purchasing |
| `SAP_BR_SALES_REPRESENTATIVE` | Sales |
| `SAP_BR_INVENTORY_MANAGER` | Inventory / WM |

These roles contain pre-built catalogs and groups. Copy and customize rather than building from scratch.

---

## Custom Tile Configuration

For custom ABAP programs or non-standard apps:

```
1. Create App Descriptor (manifest.json) if SAPUI5 app
2. Define semantic object and action for intent-based navigation
3. Create target mapping pointing to app
4. Create tile (static or dynamic) referencing the target mapping
5. Add to catalog → assign to role
```

**Dynamic tiles** (showing live count/KPI) require an OData service that returns the tile data. Configure via Tile Configuration in the Launchpad Designer.

---

## Transport Considerations

Fiori launchpad content is transported via standard ABAP transport requests. Ensure:
- Launchpad content (catalogs, groups, target mappings) are in a transportable package
- OData service registrations are included in transport
- Test activation on target system after import — ICF nodes sometimes need manual activation
