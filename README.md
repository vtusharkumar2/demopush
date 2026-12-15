# SpendOptix PM Assignment

This repository contains my take-home assignment for SpendOptix. I reviewed the sample inventory data, identified data-quality issues, checked public supply evidence for selected properties, analysed the audience splits and suggested a planner experience.

## Files

- `data/` — raw inventory, cleaned inventory and audit findings
- `research/` — verification sources, evidence register, audience analysis and product recommendation
- `code/` — Python inventory audit script
- `submission/` — final two-page assignment PDF

## Run the audit

From the repository root:

```bash
python code/inventory_audit.py data/cleaned_inventory.csv
```

The script reports records that need review; it does not modify the source CSV.

## Note

AI tools assisted with research support, drafting and code development. Public evidence of advertising or platform capability is not treated as proof of a specific authorized seller or deal.