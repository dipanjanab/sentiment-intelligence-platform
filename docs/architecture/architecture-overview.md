# Architecture Overview

## Purpose
Ingest feedback, classify sentiment, persist predictions, and expose monthly analytics. The advanced capability adds aspect-level intelligence and evidence-grounded summaries.

## Functional requirements
### Basic
- Accept one record or a batch.
- Validate text and metadata.
- Predict positive, negative, neutral.
- Return supported class scores and model metadata.
- Persist prediction and timestamps.
- Aggregate by month and optional business dimensions.

### Advanced
- Identify aspects and aspect sentiments.
- Extract recurring themes.
- Generate monthly summaries from aggregated evidence.
- Keep references to source feedback IDs.
- Route uncertain/high-impact cases for review.

## Non-functional requirements to define
Monthly volume, peak RPS, P50/P95 latency, maximum request/batch size, availability, privacy/residency, retention/deletion, cost per 1,000 records, quality thresholds, observability and audit needs.

## Basic architecture
```mermaid
flowchart TD
 A[CSV / Application / Feedback] --> B[Ingestion and Validation]
 B --> C[FastAPI Sentiment Service]
 C --> D[Pretrained Transformer Classifier]
 D --> E[Prediction Response]
 E --> F[(PostgreSQL)]
 F --> G[SQL Monthly Aggregations]
 G --> H[Power BI Dashboard]
```

| Component | Responsibility |
|---|---|
| Ingestion | Accept records from files/upstream systems |
| Validation | Validate schema, lengths and metadata |
| FastAPI | Expose versioned inference endpoints |
| Model adapter | Load and invoke classifier |
| Database | Store feedback references and predictions |
| SQL | Calculate monthly counts/percentages |
| Dashboard | Present trends and breakdowns |

## Advanced architecture
```mermaid
flowchart TD
 A[Validated Feedback] --> B[Basic Sentiment Classifier]
 B --> C[(Prediction Store)]
 C --> D[Select Negative / Uncertain / Sampled Records]
 D --> E[LLM Analysis Service]
 E --> F[Schema and Evidence Validation]
 F --> G[Aspect and Theme Store]
 G --> H[Monthly Aggregation]
 H --> I[Dashboard and Summary]
 F --> J[Human Review Queue]
```

Route selectively based on a documented policy. Do not send every record to an LLM unless quality and economics support it.

## Initial data model
### feedback
feedback_id, source, external_record_id, feedback_text (access-controlled), event_timestamp, ingested_at, language, category.

### sentiment_prediction
prediction_id, feedback_id, model_name, model_version, predicted_label, class_scores, inference_timestamp, processing_status.

### advanced_analysis
analysis_id, feedback_id, analysis_model, prompt_version, aspects, themes, evidence references, analysis_timestamp, validation_status.

Define access control, retention, deletion and encryption before using real customer data.

## Monthly aggregation
Group by feedback event timestamp so late processing does not move feedback to another month. Define latest-prediction vs all-version semantics to avoid double counting.

PostgreSQL example:
```sql
SELECT
  DATE_TRUNC('month', f.event_timestamp) AS month,
  COUNT(*) AS total_feedback,
  COUNT(*) FILTER (WHERE p.predicted_label = 'positive') AS positive_count,
  COUNT(*) FILTER (WHERE p.predicted_label = 'negative') AS negative_count,
  COUNT(*) FILTER (WHERE p.predicted_label = 'neutral') AS neutral_count
FROM feedback f
JOIN sentiment_prediction p ON p.feedback_id = f.feedback_id
WHERE p.processing_status = 'succeeded'
GROUP BY 1
ORDER BY 1;
```

Percentages must use the same defined eligible denominator and handle zero totals.

## API proposal
`POST /v1/sentiment/analyze`
```json
{
  "feedback_id": "optional-client-id",
  "text": "The delivery was late, but the product is excellent."
}
```

The final label taxonomy must be decided before implementation. A mutually exclusive three-class model cannot represent mixed sentiment unless explicitly designed to do so.

## Reliability and operations
- Validate inputs and cap payload sizes.
- Use request IDs and structured logs.
- Record model version per prediction.
- Handle model loading failures and provider timeouts.
- Use bounded retries for transient failures; prevent duplicate writes.
- Monitor latency, errors, distribution drift and labelled-sample quality.
- Validate LLM schema, labels, evidence references and bounds.
- Keep secrets out of Git.
- Use public/synthetic data in this public repository.

## Open questions
Dataset/domain, languages, monthly volume, latency targets, raw text retention, provider privacy constraints, dashboard refresh cadence.
