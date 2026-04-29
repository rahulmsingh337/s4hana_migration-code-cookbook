# SLT — SAP Landscape Transformation Replication Server

---

## What It Is

SLT (SAP Landscape Transformation Replication Server) enables real-time or scheduled replication of data between SAP and non-SAP systems. In the context of S/4HANA migration, it is used to keep an S/4HANA target system in sync with a live ECC source during parallel operation.

**Use case:** You go live on S/4HANA but need to maintain ECC in read-only mode temporarily. SLT keeps financial data replicated until full cutover.

---

## Architecture

```
ECC Source System
      │
      │  RFC Connection
      ▼
SLT Replication Server (standalone or embedded)
      │
      │  DB Connection / RFC
      ▼
S/4HANA Target System
```

---

## Key Configuration Steps

1. **Define RFC connections** — bidirectional between SLT and source/target
2. **Create Mass Transfer ID** — `LTR` transaction in SLT
3. **Define replication scope** — select tables or use object-based filtering
4. **Set trigger type** — real-time (trigger-based) vs scheduled
5. **Initial load** — full table load before delta replication begins
6. **Monitor** — `LTRO` (Replication Monitor) for status and errors

---

## When SLT Fits

| Situation | SLT Appropriate? |
|---|---|
| Parallel run during cutover weekend | ✓ Yes |
| Continuous sync during phased rollout | ✓ Yes |
| One-time historical data load | ✗ Use Migration Cockpit or BODS |
| Complex transformation logic needed | ✗ Use BODS |
| Very large tables (>500M rows) initial load | ✓ With proper sizing |

---

## Common Issues

- **RFC timeout during initial load** — increase RFC timeout parameters; split large tables into partitioned loads
- **Trigger conflicts** — SLT creates DB triggers on source; conflicts with existing audit triggers
- **Clock skew between systems** — timestamp-based delta can miss records if systems are not time-synchronized
- **SLT not licensed separately** — verify your SAP licensing includes SLT for the intended use
