# Knowledge Base: Industry Benchmarks

> **What this is**: Reference for standard benchmarks, typical scores,
> and research sources for different AI use cases. Use when setting
> initial performance targets (Phase 1) or calibrating thresholds (Phase 4).
>
> **Used by**: Phase 1 (Analyze Use Case), Phase 4 (Benchmarking)
>
> ⚠️ **The examples below are illustrative, not exhaustive.** For each new
> use case, you MUST research the latest domain-specific benchmarks using
> the search platforms listed in "Where to Find Latest Benchmarks" below.
> Benchmarks evolve rapidly — always verify current SOTA scores.

---

## RAG (Retrieval-Augmented Generation)

### Standard Benchmarks

| Benchmark | What It Measures | Typical Scores | Source |
|-----------|-----------------|---------------|--------|
| BEIR | Retrieval across 18 datasets | NDCG@10: 0.35–0.55 (varies by dataset) | beir.ai |
| MTEB | Embedding quality (retrieval + others) | Varies by task | HuggingFace MTEB leaderboard |
| RAGAS | End-to-end RAG quality | Faithfulness: 0.7–0.9, Relevance: 0.6–0.85 | RAGAS framework |
| RGB | RAG robustness (noise, conflicts) | Varies | RGB benchmark paper |

### RAG Metric Baselines

| Metric | Good | Excellent | Notes |
|--------|------|-----------|-------|
| MRR@10 | > 0.40 | > 0.60 | Higher is better; measures first relevant result position |
| Hit Rate@10 | > 0.70 | > 0.90 | At least one relevant doc in top-10 |
| Recall@10 | > 0.60 | > 0.80 | Fraction of relevant docs retrieved |
| Faithfulness | > 0.80 | > 0.90 | Answer grounded in retrieved context |
| Answer Correctness | > 0.70 | > 0.85 | Overall answer quality |
| Latency (p95) | < 5s | < 2s | End-to-end response time |
| Cost per query | < $0.05 | < $0.01 | Including embedding + LLM costs |

---

## Summarization

### Standard Benchmarks

| Benchmark | What It Measures | Typical Scores | Source |
|-----------|-----------------|---------------|--------|
| CNN/DailyMail | News summarization | ROUGE-L: 0.35–0.45 | Papers With Code |
| XSum | Extreme summarization | ROUGE-L: 0.30–0.40 | Papers With Code |
| SummEval | Summary quality (multiple dimensions) | Varies | Yale NLP |

### Summarization Metric Baselines

| Metric | Good | Excellent | Notes |
|--------|------|-----------|-------|
| ROUGE-L | > 0.35 | > 0.45 | Lexical overlap; limited for abstractive |
| BERTScore | > 0.85 | > 0.90 | Semantic similarity; better for abstractive |
| Faithfulness | > 0.85 | > 0.95 | No hallucinated facts |
| Completeness | > 0.70 | > 0.85 | Key information retained |

---

## Legal / Regulatory NLP

### Standard Benchmarks

| Benchmark | What It Measures | Typical Scores | Source |
|-----------|-----------------|---------------|--------|
| LegalBench | Legal reasoning (162 tasks) | Varies by task | HazyResearch |
| Contract NLI | Contract clause entailment | Accuracy: 0.70–0.85 | — |
| CUAD | Contract understanding | F1: 0.40–0.70 (entity extraction) | Atticus Project |

### Legal/Regulatory Metric Baselines

| Metric | Good | Excellent | Notes |
|--------|------|-----------|-------|
| Classification F1 | > 0.85 | > 0.95 | Section classification |
| Obligation Recall | > 0.90 | > 0.97 | Must not miss obligations |
| Hallucination Rate | < 0.05 | < 0.02 | Critical for legal domain |
| Entity Extraction Accuracy | > 0.85 | > 0.95 | Who is obligated |

---

## Medical NLP

### Standard Benchmarks

| Benchmark | What It Measures | Typical Scores | Source |
|-----------|-----------------|---------------|--------|
| MedQA | Medical question answering | Accuracy: 0.60–0.85 | — |
| PubMedQA | Biomedical QA | Accuracy: 0.70–0.80 | — |
| MMLU (medical subset) | Medical reasoning | Accuracy: 0.70–0.90 | — |

---

## Finance NLP

### Standard Benchmarks

| Benchmark | What It Measures | Typical Scores | Source |
|-----------|-----------------|---------------|--------|
| FinQA | Financial QA with numerical reasoning | Accuracy: 0.50–0.70 | — |
| TAT-QA | Tabular + text QA in finance | F1: 0.60–0.80 | — |
| ConvFinQA | Conversational financial QA | Accuracy: 0.60–0.80 | — |

---

## Where to Find Latest Benchmarks

| Resource | URL | What It Provides |
|----------|-----|------------------|
| Papers With Code | paperswithcode.com | SOTA leaderboards for 100+ tasks |
| HuggingFace MTEB | huggingface.co/spaces/mteb/leaderboard | Embedding model rankings |
| LMSYS Chatbot Arena | chat.lmsys.org | LLM comparison (human-rated) |
| Langfuse Blog | langfuse.com/blog | Practical evaluation patterns |
| RAGAS Docs | docs.ragas.io | RAG evaluation methodology |
| Holistic Eval (HELM) | crfm.stanford.edu/helm | Comprehensive LLM benchmarks |

---

## How to Use Industry Benchmarks

### During Phase 1 (Analyze Use Case)

1. Identify which benchmarks are relevant for your use case
2. Note the typical scores as **initial performance targets**
3. Adjust targets based on your domain requirements
   (e.g., legal domain needs higher faithfulness than general QA)

### During Phase 4 (Benchmarking)

1. Compare your pipeline scores against industry baselines
2. If your scores are significantly below industry baselines,
   investigate pipeline issues before finalizing thresholds
3. Use industry scores to calibrate "good" vs. "excellent" thresholds

### Important Caveats

- Industry benchmarks are on **general datasets** — your domain-specific
  performance may differ significantly.
- Always prioritize your own golden dataset scores over industry
  benchmarks for threshold decisions.
- Industry benchmarks are useful for **initial calibration**, not
  as absolute targets.

---

## References

- Phase 1 step guide: `steps/01_analyze_use_case.md`
- Threshold guidance: `knowledge_base/threshold_and_publish_guide.md`
