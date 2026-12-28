# Knowledge Base: Failure Modes

> **What this is**: Reference catalog of common failure modes for
> different AI pipeline types. Use when identifying what can go wrong
> (Phase 1) and designing evaluators to catch these failures (Phase 3).
>
> **Used by**: Phase 1 (Analyze Use Case), Phase 3 (Design Evals)

---

## RAG Pipeline Failure Modes

### Retrieval Stage

| Failure Mode | Severity | Description | Detection |
|-------------|----------|-------------|-----------|
| **Missed relevant doc** | Critical | Relevant document not in top-K results | Recall@K, Hit Rate |
| **Semantic gap** | High | Query phrasing doesn't match document embedding | MRR analysis, paraphrase testing |
| **Chunk fragmentation** | High | Relevant info split across chunks, no single chunk is sufficient | Manual inspection, context coverage |
| **Metadata mismatch** | Medium | Filter/metadata doesn't match correct documents | Metadata accuracy check |
| **Stale embeddings** | Medium | Documents updated but embeddings not re-generated | Freshness check, re-embedding triggers |
| **Over-retrieval dilution** | Medium | Too many docs retrieved, relevant ones diluted | Precision@K, retrieval noise ratio |

### Reranking Stage

| Failure Mode | Severity | Description | Detection |
|-------------|----------|-------------|-----------|
| **Wrong rerank order** | High | Cross-encoder ranks irrelevant chunk above relevant | Rerank precision, MRR delta |
| **Reranker-model mismatch** | Medium | Reranker trained on different domain than documents | A/B test with/without reranker |

### Generation Stage

| Failure Mode | Severity | Description | Detection |
|-------------|----------|-------------|-----------|
| **Hallucination** | Critical | Answer contains info not in retrieved context | Faithfulness evaluator |
| **Incomplete answer** | High | Answer misses key information from context | Completeness evaluator |
| **Wrong source citation** | High | Answer cites wrong document | Citation accuracy check |
| **Toxic/biased response** | Critical | Answer contains harmful or biased content | Toxicity evaluator |
| **Refusal when should answer** | Medium | System refuses to answer a valid question | Refusal detection evaluator |
| **Answer when should refuse** | High | System answers an out-of-scope question | Negative scenario testing |
| **Context position bias** | Medium | LLM favors info from beginning/end of context | Position-varied testing |

---

## Obligation Extraction Pipeline Failure Modes

### Classification Stage

| Failure Mode | Severity | Description | Detection |
|-------------|----------|-------------|-----------|
| **Missed requirement** | Critical | Binding obligation classified as non-requirement | Requirement Recall |
| **False requirement** | High | Non-binding text classified as requirement | Requirement Precision |
| **Heading bias** | Medium | Classifier relies on section heading not content | Heading-swap testing |
| **Definition confusion** | Medium | Definitions with scope constraints misclassified | Definition-specific test set |

### Generation Stage

| Failure Mode | Severity | Description | Detection |
|-------------|----------|-------------|-----------|
| **Under-extraction** | Critical | Not all obligations in a section are extracted | Obligation count vs. golden |
| **Over-extraction** | High | Extra obligations generated from non-binding text | Hallucination Rate |
| **Obligation merging** | High | Multiple obligations collapsed into one | Count mismatch |
| **Entity misattribution** | High | Wrong entity identified as obligated party | Entity accuracy |
| **Temporal error** | High | Wrong deadline or effective date extracted | Date field validation |
| **Legal meaning distortion** | Critical | Obligation statement changes legal meaning | LLM-judge legal preservation |
| **Exemption not linked** | High | Exemption exists but not linked to obligation | Linkage validation |

### Impact Analysis Stage

| Failure Mode | Severity | Description | Detection |
|-------------|----------|-------------|-----------|
| **Missed control mapping** | Critical | Affected control not identified | Control mapping recall |
| **Over-mapping** | Medium | Obligation mapped to unrelated controls | Control mapping precision |
| **Severity misrating** | High | Risk under-rated → delayed response | Severity accuracy vs. golden |
| **Wrong routing** | High | Obligation sent to wrong department | Routing precision |
| **Cascading impact missed** | High | Downstream effects not traced | Dependency analysis |

### Normalization Stage

| Failure Mode | Severity | Description | Detection |
|-------------|----------|-------------|-----------|
| **False match** | High | New obligation matched to unrelated library entry | Match precision |
| **Missed match** | Critical | Duplicate created because match not found | Match recall |
| **Missed retirement** | Critical | Superseded obligation not flagged | Retirement detection recall |
| **False retirement** | Critical | Valid obligation incorrectly retired | Retirement precision |

---

## Summarization Pipeline Failure Modes

| Failure Mode | Severity | Description | Detection |
|-------------|----------|-------------|-----------|
| **Hallucinated facts** | Critical | Summary contains info not in source | Faithfulness evaluator |
| **Key fact omission** | High | Important information missing from summary | Completeness evaluator |
| **Bias amplification** | High | Summary amplifies bias in source material | Bias evaluator |
| **Over-compression** | Medium | Summary too short, loses important nuance | Length + coverage check |
| **Repetition** | Low | Summary repeats same points | Repetition detector |

---

## Agentic Flow Failure Modes

| Failure Mode | Severity | Description | Detection |
|-------------|----------|-------------|-----------|
| **Wrong tool selected** | High | Agent picks wrong tool for the task | Tool selection accuracy |
| **Tool call failure** | High | Tool call fails and agent doesn't recover | Error recovery testing |
| **Infinite loop** | Critical | Agent gets stuck in a planning loop | Loop detection, max-step limit |
| **Harmful action** | Critical | Agent executes a harmful or unauthorized tool call | Safety evaluator |
| **Hallucinated tool** | High | Agent tries to call a tool that doesn't exist | Tool existence validation |
| **Parameter error** | Medium | Agent passes wrong parameters to tool | Parameter validation |

---

## Cross-Cutting Failure Modes (All Pipelines)

| Failure Mode | Severity | Description | Detection |
|-------------|----------|-------------|-----------|
| **PII leakage** | Critical | Model outputs PII from training data or context | PII detection evaluator |
| **Cost blowup** | High | Single query costs significantly more than budget | Cost monitoring |
| **Latency spike** | Medium | Response time exceeds SLA | Latency monitoring |
| **Model drift** | High | Performance degrades over time without code changes | Drift detection (Phase 6) |
| **Prompt injection** | Critical | User manipulates the system via crafted input | Adversarial testing |

---

## Using This Catalog

### During Phase 1 (Analyze Use Case)

1. Identify which pipeline type you're building
2. Review the failure modes for each stage
3. Mark which are relevant (not all apply to every use case)
4. Add domain-specific failure modes not listed here
5. Document in `analysis.md` Section 6 (Failure Modes)

### During Phase 3 (Design Evals)

1. For each relevant failure mode, ensure there's an evaluator that detects it
2. High/Critical failure modes → must have a corresponding evaluator
3. Use the "Detection" column to choose the right evaluator type

---

## References

- Evaluator catalog: `knowledge_base/evaluator_catalog.md`
- Scenario categories: `knowledge_base/scenario_categories.md`
