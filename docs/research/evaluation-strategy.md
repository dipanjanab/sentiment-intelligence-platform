# Evaluation Strategy

## Objective
Compare approaches on the same representative dataset and documented conditions. Do not select a model based only on headline accuracy.

## Dataset record
Capture source URL/access date, license, domain/language, record count, label definitions/mapping, class distribution, annotation limitations, and privacy restrictions. Do not commit restricted datasets or raw private feedback.

## Split strategy
- Use train/validation/test for supervised models.
- Keep test data untouched until model selection.
- Deduplicate before splitting.
- Consider chronological splits for time-dependent data.
- Consider group splits where records share customer/entity identity.
- Record random seed and split identifiers.

## Classification metrics
| Metric | Meaning |
|---|---|
| Accuracy | Overall fraction correct; may hide minority-class errors |
| Precision | Reliability of predictions for a class |
| Recall | Coverage of actual examples for a class |
| F1 | Harmonic mean of precision and recall |
| Macro-F1 | Equal weight to each class |
| Weighted-F1 | Class F1 weighted by support |
| Confusion matrix | Error pattern by actual/predicted class |

Report per-class precision, recall, F1 and support. Macro-F1 and negative-class recall are important initial metrics, subject to business impact.

## Operational metrics
- P50/P95 latency.
- Throughput (records/second).
- CPU/GPU and memory use.
- Model load time.
- Failure/timeout rate.
- Cost per 1,000 records.
- Batch-size sensitivity.
- Provider rate-limit behaviour.

Record hardware, runtime, batch size, concurrency, model version, and measurement procedure.

## Error analysis
Inspect sarcasm, negation, mixed sentiment, neutral factual text, vague comments, domain terms, spelling, emojis, and multilingual/code-switched input when in scope. Create an error taxonomy with anonymised examples.

## LLM evaluation
Evaluate label correctness, aspect extraction quality, theme coherence, evidence faithfulness, schema validity, repeatability where relevant, latency, cost, and prompt-injection resilience. Structured output still requires semantic validation.

## Experiment template
- ID/date and hypothesis.
- Dataset and split.
- Model/checkpoint/provider and version.
- Prompt/configuration/preprocessing.
- Environment.
- Metrics and runtime measurements.
- Error observations.
- Conclusion and next action.
