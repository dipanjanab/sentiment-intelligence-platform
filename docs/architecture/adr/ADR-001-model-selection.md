# ADR-001: Initial Model Strategy

- **Status:** Proposed — pending dataset evaluation
- **Date:** 2026-12-26
- **Scope:** Basic sentiment analytics and advanced intelligence

## Context
The platform needs sentiment classification and monthly analytics, followed by aspect/theme extraction. No representative benchmark, traffic profile, privacy constraints, or cost target has been confirmed.

## Decision drivers
Quality on representative data; per-class precision/recall; latency/throughput; cost per 1,000; operational complexity; privacy; maintainability; future aspect-level support.

## Options
### A. Lexicon/rule-based
Low cost and fast; limited context and domain adaptation. Use as baseline/fallback candidate.

### B. Traditional supervised ML
Efficient, reproducible baseline; needs representative labelled examples and often has limited contextual representation. Required comparison candidate.

### C. Task-trained deep learning
Useful sequence-model learning exercise; training/tuning burden and not automatically better than pretrained encoders. Optional educational experiment.

### D. Pretrained transformer classifier
Contextual representation, fixed classification output, local deployment possible; compute, checkpoint mismatch and calibration need attention. Provisional basic inference candidate.

### E. LLM prompting
Flexible aspect/theme extraction and nuanced interpretation; potentially higher cost/latency and output variability. Candidate for advanced intelligence, not automatically default classifier.

### F. Hybrid/cascade
Classifier plus selective LLM/human escalation may balance economics and quality; routing adds complexity and requires validation. Future candidate.

## Provisional decision
Build the basic path around a pretrained transformer classifier behind FastAPI, with relational prediction storage and SQL monthly aggregation. Benchmark a lexicon and classical ML baseline. Evaluate an LLM for aspect extraction, theme synthesis, and evidence-grounded summaries.

This is not final until representative data and workload, latency, privacy, and cost requirements are evaluated.

## Consequences
**Benefits:** separation of inference, persistence and analytics; comparable experiments; independent basic path; extensible advanced path.

**Trade-offs:** transformer compute burden; classifier does not inherently explain predictions or provide aspects; two model paths increase testing/operations.

## Validation plan
- Establish representative labelled test set.
- Compare macro-F1 and per-class precision/recall.
- Review confusion matrix and errors.
- Measure P50/P95 latency, throughput and cost.
- Assess calibration if scores drive routing.
- Test relevant languages and domain cases.
- Review privacy/provider constraints.
- Update ADR with evidence and final decision.

## Revisit triggers
Quality/latency target failure; classical model achieves comparable quality at lower cost; LLM adds measurable basic-task value; data policy prevents selected deployment; workload/language needs change.
