# Experiment Log

Keep failed experiments; they are evidence.

## Experiment template
### EXP-XXX — Title
- Date:
- Status: Planned / Running / Completed / Abandoned
- Question:
- Hypothesis:
- Dataset/version:
- Split:
- Model/checkpoint:
- Configuration:
- Environment:
- Metrics:
- Latency/throughput:
- Estimated cost:
- Observations/error analysis:
- Conclusion:
- Follow-up:
- Artifact/commit:

## Planned experiments
### EXP-001 — Lexicon baseline
Status: Planned. Evaluate VADER or suitable domain lexicon; report per-class metrics and error examples.

### EXP-002 — TF-IDF + Logistic Regression
Status: Planned. Evaluate classical supervised baseline on same split.

### EXP-003 — Pretrained transformer
Status: Planned. Evaluate suitable checkpoint on same test set and latency protocol.

### EXP-004 — LLM structured analysis
Status: Planned. Evaluate label/aspect quality, schema validity, evidence faithfulness, latency and cost.

### EXP-005 — Selective cascade
Status: Planned. Compare classifier plus selective LLM escalation against all-LLM and classifier-only approaches.

## Results
| Experiment | Macro-F1 | Negative recall | P95 latency | Cost/1k | Status |
|---|---:|---:|---:|---:|---|
| EXP-001 | — | — | — | — | Planned |
| EXP-002 | — | — | — | — | Planned |
| EXP-003 | — | — | — | — | Planned |
| EXP-004 | — | — | — | — | Planned |
| EXP-005 | — | — | — | — | Planned |

Do not fill metrics until measured.
