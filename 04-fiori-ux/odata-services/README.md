# OData Services

---

## OData V2 vs V4 in S/4HANA

| | OData V2 | OData V4 |
|---|---|---|
| Framework | SAP Gateway (SEGW) | CDS + RAP annotation-based |
| Current Status | Supported; legacy path | Strategic direction |
| Custom development | SEGW project + DPC/MPC classes | RAP behavior definition |
| Fiori Elements support | V2 Fiori Elements templates | V4 Fiori Elements (newer patterns) |
| When to use | Existing V2 services; quick adaptation | New development post-S/4 2021 |

---

## Activating a Standard OData V2 Service

1. Open `/n/iwfnd/maint_service`
2. Click **Add Service**
3. Search by service name or technical name
4. Select and activate
5. Verify: click the service → **SAP Gateway Client** → test an entity set call

Common service names follow pattern: `Z<NAME>_SRV` (custom) or `<NAMESPACE>_SRV` (standard)

---

## Creating a Custom OData V2 Service (SEGW)

```
1. Transaction SEGW → New Project
2. Define Entity Types (data structures)
3. Define Entity Sets (collections)
4. Generate runtime objects (MPC + DPC base classes)
5. Implement DPC extension class methods:
   - GET_ENTITY     → single record
   - GET_ENTITYSET  → collection
   - CREATE_ENTITY  → POST
   - UPDATE_ENTITY  → PUT/PATCH
   - DELETE_ENTITY  → DELETE
6. Register service in /IWFND/MAINT_SERVICE
7. Test via Gateway Client
```

---

## CDS-Based OData V4 (RAP Path)

With RAP, OData exposure is driven by CDS annotations — no SEGW project needed.

```cds
@OData.publish: true
define view entity ZI_SalesOrder
  as select from vbak
{
  key vbeln as SalesOrder,
      kunnr  as SoldToParty,
      netwr  as NetValue,
      waerk  as Currency
}
```

The annotation `@OData.publish: true` (V2) or defining a service definition + binding (V4) exposes the view as an OData service automatically.

**For V4 service binding:**
1. Create CDS view entity
2. Create **Service Definition** (groups entities)
3. Create **Service Binding** (OData V4 UI / API)
4. Publish binding → service is activated

---

## Debugging OData Issues

| Symptom | Check |
|---|---|
| 404 on service URL | Service not activated in IWFND; ICF node off |
| 403 Forbidden | Authorization object missing (check SU53 after failed call) |
| Data returns but fields missing | Entity type definition incomplete; regenerate MPC |
| CSRF token error on POST/PUT | Include `x-csrf-token: fetch` in GET, then pass token in write call |
| Performance — slow entity set | Add `$select` and `$filter` to URL; avoid reading all fields/records |

---

## Testing OData Services

**SAP Gateway Client (browser):** `/n/iwfnd/GW_CLIENT`

**Test URL pattern:**
```
GET /sap/opu/odata/sap/ZSERVICE_SRV/EntitySet?$top=10&$format=json
```

**Postman/external testing:**
1. Get CSRF token: `GET` with header `x-csrf-token: fetch`
2. Copy token from response header
3. Use in `POST`/`PUT` requests as `x-csrf-token: <token>`
