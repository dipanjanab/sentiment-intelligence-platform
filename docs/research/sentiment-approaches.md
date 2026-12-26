# Sentiment Analysis Approaches: Research Notes

## Problem framing
Sentiment analysis assigns opinion or attitude labels to text. A common starting taxonomy is positive, negative, and neutral. Real feedback may contain mixed sentiment, sarcasm, multiple aspects, ambiguity, or no opinion. The basic product starts with overall three-class classification; the advanced product investigates aspect-level results.

## 1. Lexicon / rule-based
**Examples:** VADER, TextBlob polarity rules, domain dictionaries.

Uses predefined sentiment lexicons and rules for negation, punctuation, intensifiers, and sometimes capitalization.

**Strengths:** fast, cheap, no labelled training data, inspectable rules.  
**Limitations:** limited context, domain vocabulary mismatch, sarcasm and implicit sentiment are difficult. Scores are not automatically calibrated probabilities.  
**Fit:** lightweight baseline or first-pass analysis.

## 2. Traditional supervised ML
**Examples:** TF-IDF + Logistic Regression, Multinomial Naive Bayes, linear SVM.

Converts text into numeric features such as bag-of-words or TF-IDF, then learns a classifier from labelled examples.

**Strengths:** efficient, strong baseline, reproducible, feature weights can be inspected.  
**Limitations:** needs representative labelled data; bag-of-words often loses word order and deeper context.  
**Fit:** cost-efficient production candidate when evaluation shows sufficient quality.

## 3. Task-trained deep learning
**Examples:** LSTM, BiLSTM, CNN text classifiers.

Learns text representations and classification patterns from labelled data, often using embeddings and sequence/convolution operations.

**Strengths:** learns sequence and local patterns; useful to understand neural NLP.  
**Limitations:** often needs more tuning/data; training/deployment burden; transformers may provide a better pretrained starting point.  
**Fit:** educational comparison or justified specialised use case.

## 4. Pretrained transformer classifier
**Examples:** BERT, DistilBERT, RoBERTa checkpoints.

A transformer encoder generates contextual representations; a classification head maps these to defined sentiment classes. A checkpoint may already be fine-tuned for sentiment or may need task-specific fine-tuning.

**Strengths:** contextual representations, available checkpoints, local deployment possible, fixed output schema.  
**Limitations:** checkpoint/domain/language mismatch, compute requirement, limited explanation, calibration needs.  
**Fit:** dedicated classifier when representative evaluation supports it.

## 5. LLM prompting / structured generation
**Examples:** GPT, Gemini, other instruction-following LLMs.

Feedback and instructions are sent to a general-purpose LLM, which returns a requested structure such as sentiment, aspects, themes and evidence.

**Strengths:** flexible schema, can handle contextual interpretation and several related extraction tasks.  
**Limitations:** potentially higher latency/cost, variable output, provider/privacy constraints; valid JSON does not guarantee correct analysis.  
**Fit:** aspect extraction, theme analysis, nuanced interpretation and summaries when value justifies cost.

## 6. Adapted and hybrid systems
A family including fine-tuning, distillation, ensembles, cascades, classifier-plus-LLM routing, and human review.

**Strengths:** may balance quality, cost, latency and domain adaptation.  
**Limitations:** more moving parts; routing thresholds and ensemble behaviour need validation.  
**Fit:** mature systems where measured requirements justify added complexity.

## Additional variants architects should recognise
- **Zero-shot / NLI classification:** scores candidate labels without task-specific fine-tuning; label wording and domain fit matter.
- **Aspect-based sentiment analysis (ABSA):** assigns sentiment to specific aspects, not only the whole text.
- **Multilingual/cross-lingual models:** support multiple languages; evaluate every target language and code-switching.
- **Weak supervision:** derives noisy labels from heuristics/labelling functions.
- **Human-in-the-loop:** review uncertain or high-impact records.
- **Topic modelling/clustering:** discovers themes but does not itself establish sentiment.
- **Emotion detection:** predicts emotions; emotion is distinct from polarity.
- **RAG:** retrieves context to support interpretation; it is not itself a sentiment classifier.

## Comparison matrix
| Dimension | Rules | Classical ML | Deep learning | Transformer classifier | LLM prompting | Hybrid |
|---|---|---|---|---|---|---|
| Labels needed | No | Usually | Usually | Not for ready checkpoint; yes for fine-tuning | Not necessarily | Depends |
| Context | Limited | Feature-dependent | Learned | Contextual | Contextual/instruction-following | Depends |
| Local inference | Yes | Yes | Yes | Yes | Depends on model | Often |
| Output control | Rules | Fixed labels | Fixed labels | Fixed labels | Prompt/schema-defined | Designed |
| Complexity | Low | Low-medium | Medium-high | Medium-high | Provider/serving-dependent | High |

These are relative tendencies, not guarantees. Actual results depend on data, model, workload, and infrastructure.

## Provisional direction
For Basic Sentiment Analytics, benchmark VADER, TF-IDF + Logistic Regression, and a pretrained transformer classifier on the same representative test set. Pick based on quality and operational measurements.

For Advanced Sentiment Intelligence, evaluate an LLM for aspect extraction, theme synthesis, and evidence-grounded monthly summaries. Consider selective escalation only after measuring routing quality and cost.

## Questions to resolve
1. What is the target: overall polarity, aspect polarity, emotion, or all?
2. Which languages and domains?
3. How much labelled data exists?
4. Monthly volume and peak throughput?
5. Synchronous and batch latency targets?
6. Can data go to an external provider?
7. Cost ceiling?
8. Which error is most costly?
9. How are neutral and mixed sentiment defined?
10. What human-review path is required?

## References
- Hutto & Gilbert (2014), VADER. DOI: https://doi.org/10.1609/icwsm.v8i1.14550
- Devlin et al. (2019), BERT: https://arxiv.org/abs/1810.04805
- Sanh et al. (2019), DistilBERT: https://arxiv.org/abs/1910.01108
- Vaswani et al. (2017), Attention Is All You Need: https://arxiv.org/abs/1706.03762
- Hugging Face sequence classification: https://huggingface.co/docs/transformers/tasks/sequence_classification
- scikit-learn text feature extraction: https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction
