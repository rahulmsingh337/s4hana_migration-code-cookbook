# Custom Code Analysis

## Goal

Determine which of your Z/Y objects will break in S/4HANA and why — before you start the conversion.

---

## Step 1: Scope Your Custom Code

Run this in SE16 or via ABAP to get a raw count:

```abap
SELECT COUNT(*) FROM tadir
  WHERE devclass NOT IN ('$TMP')
  AND object IN ('PROG', 'FUGR', 'CLAS', 'INTF', 'DTEL', 'DOMA', 'TABL', 'VIEW')
  AND author NOT LIKE 'SAP%'.
```

> This gives you the universe. Expect to spend the rest of assessment reducing this to what actually matters.

---

## Step 2: Run ATC with the Right Check Variant

Default ATC checks are **not enough** for migration. You need the S/4HANA-specific variant.

**Transaction:** `SATC`

**Check variant to use:** `SAP_READINESS_S4H` (or your basis team's configured equivalent)

Key check categories in scope:
- `S4H_COMPATIBILITY` — Objects incompatible with S/4HANA
- `DB6_HANA_COMPATIBILITY` — SQL not optimized for HANA
- `OBJECT_DELETION` — References to removed SAP objects

---

## Step 3: Classify Results

Use this classification model for all ATC findings:

| Category | Definition | Action |
|---|---|---|
| **Red** | Compilation error in S/4HANA; object non-functional | Mandatory fix before go-live |
| **Amber** | Runtime risk; may work but behavior differs | Fix or document risk acceptance |
| **Green** | Compatible; no changes needed | Document and close |
| **Deferred** | Out of scope for this migration wave | Track in backlog |

---

## Step 4: Indirect Dependency Analysis

ATC only finds direct references. Run a where-used analysis (`Where-Used List` in SE80 or `SUSG` transaction) on:

- Deleted database tables (from Simplification Item Catalog)
- Deprecated function modules
- Changed BAPIs and BAdI definitions

**Pattern to watch for:**

```
Z_CUSTOM_REPORT → calls FM BAPI_LEGACY_XYZ → reads from MARD directly
```

If `MARD` is deprecated (it is — stock data moved), every object in this chain needs assessment.

---

## Step 5: Build the Remediation Backlog

Output from this step feeds directly into project planning. Each item in the backlog should have:

- Object name and type
- Finding category (Red/Amber/Green)
- Root cause (which simplification item or deprecated dependency)
- Estimated fix effort (hours)
- Owner

Use the [Custom Code Remediation Template](../../templates/README.md) to structure this.

---

## Sizing Reference (Rough Benchmarks)

| Object Type | Avg Remediation Time (Amber) | Avg Remediation Time (Red) |
|---|---|---|
| Report (simple) | 2–4 hrs | 8–16 hrs |
| Function Module | 1–3 hrs | 4–8 hrs |
| Enhancement / BAdI | 4–8 hrs | 16–40 hrs |
| Full program rewrite | — | 40–120 hrs |

> These are starting points, not guarantees. A single Red finding in a core financial posting program can balloon to weeks.
