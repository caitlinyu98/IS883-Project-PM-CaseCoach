# Session 9 evaluation and cost report
Run: 20261115T225803Z_899d0e9c. Unit: single_answer_report. Final frozen run: False.
Taxonomy: ten_weaknesses_2026-11-14. Tags: ['empty_or_too_short', 'no_business_impact', 'no_clear_problem_framing', 'no_prioritization_rationale', 'no_success_metric', 'no_tradeoffs_or_risks', 'no_user_segmentation', 'off_topic', 'unstructured', 'vague_solution'].
Primary metric remains workshop weakness-tag recall. Human behavior checks remain separate.
## Testing evidence
| Prompt / mode | Recall mean (range) | Precision mean | F1 mean | Completion | Known warm cost / attempt (USD) | Unknown calls | Median / p95 seconds |
|---|---|---|---|---|---|---|---|
| v3 / embedding | 0.577 (0.538–0.615) | 0.461997 | 0.512443 | 0.967 | NOT MEASURED / UNVERIFIED | 99 | 2.77 / 13.40 |
| v3 / tool | 0.654 (0.615–0.692) | 0.573933 | 0.610929 | 0.967 | NOT MEASURED / UNVERIFIED | 17 | 3.26 / 13.79 |

v3 / embedding: 4 measured index-build calls. Warm known subtotal $0.122396; 99 calls remain unpriced. Latency includes cold starts and retries; sleep excluded.
v3 / embedding: warm cost per completed report (including spend on failures) = NOT MEASURED / UNVERIFIED USD. First-attempt completion = 108/120.

v3 / tool: 0 measured index-build calls. Warm known subtotal $0.137059; 17 calls remain unpriced. Latency includes cold starts and retries; sleep excluded.
v3 / tool: warm cost per completed report (including spend on failures) = NOT MEASURED / UNVERIFIED USD. First-attempt completion = 104/120.
Dataset: 30 unique cases. Required categories missing: []. Selected: 30.
Completed recorded attempts: 240/240. A partial run is not a complete comparison.

Human behavior assessments recorded: 0/240. See human_review.csv.
## 1 Measured cost per interaction
Per call: ((input − cached) × input rate + cached × cached rate + billable output × output rate) / 1,000,000. Embedding input uses the explicitly verified usage field. Sum distinct requests, including retries, then divide by attempts. See cost_ledger.csv and comparison.csv; token subtotals are observed values, not imputed usage. A missing price or usage value prevents a complete dollar claim.
## 2 Projected running cost
Annual sessions = users × sessions per user per year. Operating cost = sessions × measured warm session cost + annual hosting/storage/other + maintenance + index rebuilds. Development is added separately in year one.
## 3 Value and break-even
Benefit per session = net minutes saved / 60 × hourly time value. This is time value, not cash revenue. First-year break-even sessions = (upfront + annual fixed costs) / (benefit per session − variable session cost); no positive break-even exists when benefit does not exceed variable cost.
PENDING: reviewed full-interview traces, complete pricing, and populated assumptions are required.
## 4 Assumptions
```json
{
  "values": {
    "users": null,
    "sessions_per_user_year": null,
    "hosting_monthly": null,
    "storage_monthly": null,
    "other_monthly": null,
    "maintenance_hours_monthly": null,
    "maintenance_hourly_rate": null,
    "build_hours": null,
    "build_hourly_rate": null,
    "minutes_saved": null,
    "time_value_hourly": null,
    "index_builds_year": null,
    "index_build_cost": null
  },
  "sources": {
    "users": "PENDING: evidence or explicit planning assumption",
    "sessions_per_user_year": "PENDING: evidence or explicit planning assumption",
    "hosting_monthly": "PENDING: evidence or explicit planning assumption",
    "storage_monthly": "PENDING: evidence or explicit planning assumption",
    "other_monthly": "PENDING: evidence or explicit planning assumption",
    "maintenance_hours_monthly": "PENDING: evidence or explicit planning assumption",
    "maintenance_hourly_rate": "PENDING: evidence or explicit planning assumption",
    "build_hours": "PENDING: evidence or explicit planning assumption",
    "build_hourly_rate": "PENDING: evidence or explicit planning assumption",
    "minutes_saved": "PENDING: evidence or explicit planning assumption",
    "time_value_hourly": "PENDING: evidence or explicit planning assumption",
    "index_builds_year": "PENDING: evidence or explicit planning assumption",
    "index_build_cost": "PENDING: evidence or explicit planning assumption"
  }
}
```
## 5 Sensitivity
The projections above halve and double net minutes saved, retaining all other assumptions. Report explicitly if net first-year value changes sign. If adoption or another assumption dominates, also vary that input in assumptions.json and regenerate with the changed file.
## 6 Build versus buy
Hosted APIs charge for use and reduce model-serving work. Self-hosted open weights require compute capacity, deployment, monitoring, updates, and staff; low utilization can leave paid hardware idle. Latency depends on hardware and concurrency. Self-hosting gives more control over deployment and data handling, but privacy still depends on access and logging practices. Compare an open model on the same tests before assuming equal quality.
## Interpretation to complete
- Compare per-tag counts, model-only scores, and clean-answer false positives in metrics.json. Behavioral pass rates require human review.
- State whether any quality gain is worth its measured extra cost. Inspect selected rubrics on disagreements; do not infer training-data recall or reasoning from a score alone.
- Quote one observed failure that recall passes and identify the additional check needed.
- Explain input provenance, reviewer agreement, comparison selection, and remaining limitations. Repetitions are not independent new inputs. Archive flawed historical runs separately.
