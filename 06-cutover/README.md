# 06 — Cutover

## What Cutover Actually Is

Cutover is the execution window during which you stop using ECC and start using S/4HANA. Everything in the project — code remediation, data migration, testing, training — exists to make this window as short, controlled, and reversible as possible.

The most dangerous project failure mode: treating cutover as "the last step" instead of planning it from day one.

---

## Subfolders

| Folder | Content |
|---|---|
| [cutover-plan](./cutover-plan/README.md) | Cutover task sequencing, timing, team roles |
| [go-live-checklist](./go-live-checklist/README.md) | Technical go-live readiness checklist |

---

## Cutover Types

| Type | Description | When Used |
|---|---|---|
| Big Bang | Full cutover in a single weekend | Most brownfield migrations |
| Phased | Company codes or plants cut over sequentially | Large, multi-entity landscapes |
| Parallel Run | Both systems run simultaneously; compare outputs | Risk-averse; requires SLT replication |

---

## Cutover Window Planning

Typical brownfield cutover timeline (72-hour window):

```
Friday 18:00  — ECC system locked (no new postings)
Friday 19:00  — Final data extracts from ECC
Friday 20:00  — SUM tool execution begins (system conversion)
Saturday 08:00 — SUM complete; S/4HANA system available in QA mode
Saturday 09:00 — Delta data loads begin
Saturday 14:00 — Data reconciliation
Saturday 18:00 — Final configuration and transport imports
Sunday 08:00   — Smoke testing by key users
Sunday 14:00   — Go / No-Go decision point
Sunday 16:00   — S/4HANA open for business (if Go)
Monday 07:00   — Business operations begin on S/4HANA
```

> These times vary significantly based on system size, data volume, and SUM runtime. Your dry run calibrates actual timings.

---

## Rollback Criteria

Define rollback triggers before cutover — not during. Common rollback triggers:

- SUM tool failure with no recovery path
- Data reconciliation variance > agreed threshold (e.g., > 0.01% financial value)
- P1 defect discovered with no workaround
- Go/No-Go decision missed (past point of no return for your go-live date)

**Rollback means:** restore ECC from backup and reopen ECC for business. This is only possible if ECC was cleanly locked and backed up before cutover started.

---

## Communication Plan

Stakeholders who must be informed before, during, and after cutover:

- Business leadership (go/no-go decision)
- Key users (system availability schedule)
- IT operations (monitoring, helpdesk readiness)
- External partners (EDI, APIs — they need to know when to reconnect)
- Auditors (if cutover spans a fiscal period or year-end)
