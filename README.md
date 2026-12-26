# Sentiment Intelligence Platform

An end-to-end learning and engineering project exploring sentiment analysis approaches, model selection, API design, data engineering, analytics, and production-oriented deployment.

**Status:** Research and architecture planning.  
**Primary build:** Basic sentiment analytics.  
**Extension:** Advanced sentiment intelligence.

## Goals
- Compare rule-based, classical ML, deep-learning, pretrained-transformer, and LLM approaches.
- Make architecture decisions using measurable criteria.
- Build a FastAPI sentiment service.
- Persist predictions and produce monthly analytics.
- Extend classification with aspect-level insights, themes, and evidence-grounded summaries.
- Evaluate quality, latency, throughput, cost, and failure modes.

## Product scope

### A. Basic sentiment analytics — primary
- Positive, negative, neutral classification.
- Prediction scores and model metadata.
- Single-record and batch APIs.
- Persistent prediction store.
- Monthly counts, percentages, trends, and filters.

### B. Advanced sentiment intelligence — second
- Aspect-based sentiment (delivery, product quality, price, support).
- Negative feedback theme extraction.
- Emotion signals where justified by evaluation.
- Recurring issue analysis.
- LLM-assisted monthly summaries with source evidence.
- Human review for uncertain or high-impact cases.

## Approaches under study
1. Lexicon/rule-based (e.g. VADER).
2. Traditional supervised ML (TF-IDF with Logistic Regression, Naive Bayes, SVM).
3. Task-trained deep learning (LSTM/CNN).
4. Pretrained/fine-tuned transformer classifier (BERT, DistilBERT, RoBERTa).
5. LLM prompting and structured output (GPT, Gemini).
6. Adapted and hybrid systems (fine-tuning, distillation, ensembles, cascades).

This is a practical taxonomy, not an exhaustive list. Zero-shot/NLI classification, multilingual models, weak supervision, aspect-based models, and human-in-the-loop workflows are also relevant variants.

## Initial architecture hypothesis
Start with a dedicated pretrained transformer classifier behind FastAPI for basic classification. Persist predictions in a relational database and calculate monthly aggregates with SQL.

Use an LLM selectively in the advanced path for contextual interpretation, aspect extraction, and evidence-grounded summaries. Do not route every record to an LLM by default.

This is provisional until evaluated on representative data.

## Candidate stack
| Layer | Technology |
|---|---|
| Language | Python |
| Data processing | Pandas, NumPy |
| Classical ML | scikit-learn |
| Deep learning | PyTorch |
| Transformers | Hugging Face |
| LLM integration | Provider API behind adapter |
| API | FastAPI, Pydantic |
| Database | PostgreSQL |
| Analytics | Power BI |
| Tests | pytest |
| Deployment | Docker |
| CI | GitHub Actions |

## Repository map
```text
.
├── README.md
├── PROJECT_TRACKER.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── docs/
│   ├── architecture/
│   │   ├── architecture-overview.md
│   │   └── adr/ADR-001-model-selection.md
│   ├── research/
│   │   ├── sentiment-approaches.md
│   │   └── evaluation-strategy.md
│   └── learning/learning-journal.md
├── experiments/experiment-log.md
├── basic-sentiment-analytics/
└── advanced-sentiment-intelligence/
```

## Project principles
1. Measure before claiming a model is better.
2. Separate model inference from analytics aggregation.
3. Store model name, version, timestamps, and prediction metadata.
4. Do not commit real customer data or secrets.
5. Treat confidence as a model output, not a guarantee of correctness.
6. Version models, prompts, and evaluation datasets.
7. Trace generated summaries to source records or aggregated evidence.
8. Avoid premature complexity.

## Getting started
1. Read [approach research](docs/research/sentiment-approaches.md).
2. Review [ADR-001](docs/architecture/adr/ADR-001-model-selection.md).
3. Track work in [PROJECT_TRACKER.md](PROJECT_TRACKER.md).
4. Record experiments in [experiment-log.md](experiments/experiment-log.md).
5. Write your own explanations in the [learning journal](docs/learning/learning-journal.md).

No model, API, database, or dashboard is implemented yet. Initial documentation records proposals and hypotheses only.
