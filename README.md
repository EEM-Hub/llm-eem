---
schema_version: "1.0"
type: eem
project_name: "reasons"
domain: []
license: mit
base_network: null
source_repos: []
beliefs_total: 693
beliefs_in: 575
beliefs_out: 118
premises: 329
derived: 364
nogoods: 0
generator: ftl-reasons/0.48.0
---

# Reasons

## Stats

| Metric | Value |
|--------|-------|
| Total beliefs | 693 |
| Status | 575 IN / 118 OUT |
| Premises (observations) | 329 |
| Derived (justified conclusions) | 364 |
| Nogoods (contradictions) | 0 |
| Retraction rate | 17% |
| Max derivation depth | 19 |

## Exam Matrix

50-question exam across 13 LLM topic areas, tested with and without EEM beliefs as context.

| Model | With Beliefs | Without Beliefs | Lift |
|-------|-------------|----------------|------|
| **Opus** | 50/50 (100%) | 48/50 (96%) | +4% |
| **Sonnet** | 47/50 (94%) | 48/50 (96%) | -2% |
| **Haiku** | 45/50 (90%) | 45/50 (90%) | 0% |

EEM beliefs bring Opus to a perfect score, closing the gap on specific factual details (e.g. the 62B+ CoT parameter threshold, GPT-4 fact-checking accuracy) that parametric memory gets slightly wrong. Sonnet and Haiku show comparable performance with and without beliefs, suggesting the belief network's primary value is in precision on edge-case facts rather than broad coverage — which smaller models already handle from training data.

Detailed per-question results are in `results/`.

## How to Use

### Import into a reasons database

```bash
reasons init
reasons import-json network.json
```

### Query beliefs

```bash
reasons search "your query"
reasons explain <node-id>
reasons show <node-id>
```

## Files

| File | Description |
|------|-------------|
| `network.json` | Full belief network (machine-readable, portable) |
| `reasons.db` | SQLite database (gitignored, regenerate with `reasons import-json network.json`) |
| `README.md` | This EEM card |

## Quality

- 575 beliefs IN, 118 OUT
- 329 premises grounded in direct observations
- 364 derived beliefs justified via SL justifications
- 0 nogoods detected

## Limitations

- Auto-generated card — review and customize for your use case

## License

mit
