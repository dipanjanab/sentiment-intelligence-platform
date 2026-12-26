# Project Tracker

Update this file in the same commit or PR that completes a deliverable or changes scope.

## Status definitions
- Not started
- In progress
- Blocked
- In review
- Done
- Deferred

## Snapshot
| Field | Value |
|---|---|
| Project | Sentiment Intelligence Platform |
| Current phase | M1 — research and architecture |
| Primary product | Basic sentiment analytics |
| Secondary product | Advanced sentiment intelligence |
| Status | In progress: documentation baseline |
| Last updated | 2026-12-26 |

## Milestones
| ID | Milestone | Status | Exit criteria |
|---|---|---|---|
| M0 | Repository and documentation baseline | In progress | Docs committed; issues/labels/milestones configured |
| M1 | Research and architecture decision | Not started | Comparison complete; ADR justified |
| M2 | Dataset and evaluation setup | Not started | Dataset documented; leakage-safe split; metrics reproducible |
| M3 | Basic model experiments | Not started | Rule-based, classical ML, transformer baselines evaluated |
| M4 | Basic sentiment API | Not started | Single/batch endpoints and tests |
| M5 | Persistence and monthly analytics | Not started | Predictions stored; SQL aggregates verified |
| M6 | Basic dashboard | Not started | Counts, percentages, trends, filters |
| M7 | Advanced intelligence | Not started | Aspect/theme analysis and summaries evaluated |
| M8 | Production readiness | Not started | Container, CI, logging, monitoring, security and deployment docs |

## Work breakdown

### M0 — Repository baseline
- [ ] Commit initial documentation.
- [ ] Configure issue labels and milestones.
- [ ] Create project board: Backlog, Ready, In Progress, Review, Done.
- [ ] Create first project issue.

### M1 — Research and architecture
- [ ] Explain six approach families in your own words.
- [ ] Compare strengths, limitations, risks and operational trade-offs.
- [ ] Define functional and non-functional requirements.
- [ ] Define volume, latency and privacy assumptions.
- [ ] Select a representative dataset and label taxonomy.
- [ ] Complete ADR-001 and component diagram.

### M2 — Dataset and evaluation
- [ ] Select a public, appropriately licensed dataset.
- [ ] Record source, license, label mapping, language and limitations.
- [ ] Inspect class balance, duplicates, missing data and text length.
- [ ] Create train/validation/test split without leakage.
- [ ] Define preprocessing and evaluation protocol.

### M3 — Model experiments
- [ ] Implement VADER or another lexicon baseline.
- [ ] Implement TF-IDF + Logistic Regression.
- [ ] Optionally compare Naive Bayes and linear SVM.
- [ ] Evaluate a pretrained transformer.
- [ ] Compare macro-F1, per-class precision/recall, confusion matrix, latency, throughput and cost.
- [ ] Perform error analysis and update ADR.

### M4 — Basic API
- [ ] Define Pydantic request/response schemas.
- [ ] Implement POST /v1/sentiment/analyze.
- [ ] Implement POST /v1/sentiment/analyze-batch.
- [ ] Add size limits, health/readiness, error handling and tests.
- [ ] Record model name and version.

### M5 — Persistence and analytics
- [ ] Define feedback and prediction tables.
- [ ] Define duplicate/idempotency policy.
- [ ] Store event and processing timestamps in UTC.
- [ ] Implement monthly aggregation SQL.
- [ ] Define timezone/month boundary and reprocessing policy.
- [ ] Test aggregation using known fixtures.

### M6 — Dashboard
- [ ] Display total feedback and sentiment counts.
- [ ] Display percentages with denominator definition.
- [ ] Display monthly trends and filters.
- [ ] Document refresh cadence and data latency.

### M7 — Advanced intelligence
- [ ] Define aspect taxonomy and schema.
- [ ] Evaluate aspect-based sentiment.
- [ ] Define theme extraction/clustering approach.
- [ ] Design LLM prompt and structured output.
- [ ] Validate schema, labels, and source evidence.
- [ ] Evaluate theme quality and aspect-level performance.
- [ ] Add human review for uncertain/high-impact cases.

### M8 — Production readiness
- [ ] Add Docker and local compose setup.
- [ ] Add GitHub Actions lint/test workflow.
- [ ] Add structured logs, request IDs and metrics.
- [ ] Add model/prompt version tracking.
- [ ] Add secrets management, authentication and rate limiting.
- [ ] Document privacy, retention, deletion and deployment.
- [ ] Run load and failure tests.

## Weekly review
1. What did I complete?
2. What evidence proves it works?
3. What did I learn?
4. What decision changed and why?
5. What is blocked?
6. What is the next smallest actionable task?

## Decision log
| Date | Decision | Reason | Evidence |
|---|---|---|---|
| 2026-12-26 | Build basic analytics before advanced intelligence | Establish measurable inference and analytics foundation | Initial project scope; revisit after requirements and experiments |

## Definition of done
A task is done only when acceptance criteria, tests/validation, documentation, data safety, and reproducibility requirements are met. Link the relevant issue, commit, PR, experiment, or screenshot.

## GitHub issue links
- [#1 — Sentiment approach research and architecture decision](https://github.com/dipanjanab/sentiment-intelligence-platform/issues/1)
- [#2 — Product requirements and operating constraints](https://github.com/dipanjanab/sentiment-intelligence-platform/issues/2)
- [#3 — Dataset selection and reproducible evaluation protocol](https://github.com/dipanjanab/sentiment-intelligence-platform/issues/3)

## Repository setup note
The initial documentation package and GitHub issue templates have been committed. Issue labels, GitHub milestones, and a project board remain to be configured; M0 is therefore not yet complete.
