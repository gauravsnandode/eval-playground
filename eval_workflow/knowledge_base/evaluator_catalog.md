# Knowledge Base: Evaluator Catalog

> **What this is**: Reference material for evaluator types, interfaces,
> validation rules, and three-tier classification. Use when designing
> evaluators (Phase 3) or reviewing eval design.
>
> **Used by**: Phase 3 (Design Evals), Phase 4 (Benchmarking)

---

## Evaluator Categories

Pick the cheapest type that works for the metric. Decision tree:

```
Can you compute it with deterministic code?
  ├─ YES → Automated (free, instant)
  └─ NO
      Can a local NLI/embedding model handle it?
        ├─ YES → NLI-Based (free, fast, deterministic)
        └─ NO
            Does Langfuse have a managed template for it?
              ├─ YES → Langfuse Managed (LLM-as-Judge, zero maintenance)
              └─ NO → Custom LLM-as-Judge (~$0.003/query)
```

| Category | Cost | Speed | Examples |
|----------|------|-------|----------|
| **Automated** | Free | Instant | MRR, Hit Rate, Recall@K, F1, ROUGE, BLEU |
| **NLI-Based** | Free* | Fast | BERTScore, groundedness, toxicity classification |
| **Langfuse Managed** | ~$0.003/query | Async | Hallucination, Helpfulness, Relevance, Toxicity, Conciseness, Correctness |
| **Custom LLM-as-Judge** | ~$0.003/query | Slow | Domain-specific evals (legal meaning, obligation coverage) |

\* NLI-based evals require a local model (e.g., cross-encoder) but
have no per-query API cost.

**Langfuse-First Principle**: Before building a custom LLM-as-Judge
evaluator, check if a Langfuse managed template covers the need. Managed
evals require no custom code and run automatically on sampled traces.
See `knowledge_base/langfuse_production_guide.md` for available templates.

---

## Standard Evaluator Interface

Every evaluator MUST follow this interface:

```python
from abc import ABC, abstractmethod

class BaseEvaluator(ABC):
    """Standard evaluator interface for all eval types."""

    name: str = ""            # Human-readable name (e.g., "faithfulness")
    category: str = ""        # "automated", "nli_based", or "llm_judge"
    tier: str = ""            # "runtime", "monitoring", or "dev_time"
    cost_per_query: float = 0.0

    @abstractmethod
    def evaluate(
        self,
        query: str,
        output: str,
        ground_truth: str = "",
        context: str = "",
        metadata: dict | None = None
    ) -> dict:
        """
        Evaluate a single query-output pair.

        Returns:
            {"score": float 0.0-1.0, "reasoning": str}
        """
        pass
```

### Implementation Notes

- Automated evaluators compute scores deterministically (no LLM calls).
- NLI-based evaluators use a local cross-encoder or embedding model.
- LLM-judge evaluators call an LLM and parse the response.
- All evaluators return a **score** (0.0–1.0) and **reasoning** (string).
- Use Pydantic-validated structured output for LLM-judge evaluators
  to ensure consistent parsing.

---

## LLM-as-Judge Validation Rules

Before using any LLM-judge evaluator in benchmarks, validate it:

1. Pick 20 random queries from the golden dataset
2. Run the LLM-judge evaluator **twice** on each query
3. Compute **Cohen's Kappa** between the two runs
4. **Require Kappa ≥ 0.6** (Substantial agreement)
5. If Kappa < 0.6 → revise the prompt or switch the model

### Cohen's Kappa Interpretation

| Kappa Range | Agreement Level | Action |
|-------------|----------------|--------|
| 0.81–1.00 | Almost perfect | ✅ Use as-is |
| 0.61–0.80 | Substantial | ✅ Use (monitor) |
| 0.41–0.60 | Moderate | ⚠️ Revise prompt |
| 0.21–0.40 | Fair | ❌ Major revision needed |
| 0.00–0.20 | Slight | ❌ Unusable — redesign |

### Validation is One-Time

Only needed the **first time** a judge evaluator is introduced.
Not needed on every benchmark run. Record results in
`judge_validation.json`.

---

## Three-Tier Classification

Every evaluator must be classified into exactly one tier.
This determines where and when it runs.

### Tier Definitions

| Tier | When It Runs | Purpose | Cost Tolerance |
|------|-------------|---------|----------------|
| **Runtime (blocking)** | On every request, in production | Block bad responses before they reach the user | Must be cheap + fast |
| **Monitoring (non-blocking)** | Async on sampled traces | Track quality trends, detect gradual degradation | Moderate cost OK |
| **Dev-time only** | During benchmarks (Phase 4) | Evaluate pipeline changes before deployment | Any cost OK |

### Default Classification Rules

| Eval Type | Default Tier | Override Conditions |
|-----------|-------------|-------------------|
| Formula-based (deterministic) | Runtime | Too slow → Dev-time |
| Guardrail evals (toxicity, bias) | Runtime (blocking) | — |
| LLM-as-judge (critical, cheap) | Monitoring | If fast + cheap enough → Runtime |
| LLM-as-judge (expensive) | Dev-time | — |
| Retrieval metrics (MRR, Recall) | Dev-time | — |
| Cost/latency metrics | Dev-time | — |

### Classification Table Template

Use this table format in `design.md`:

| Evaluator | Category | Tier | Threshold | Action on Fail |
|-----------|----------|------|-----------|---------------|
| Faithfulness | LLM-Judge | Runtime | > 0.3 | Block response |
| Toxicity | NLI-Based | Runtime | < 0.1 | Block response |
| Correctness | LLM-Judge | Monitoring | > 0.7 | Dashboard alert |
| MRR | Automated | Dev-time | > 0.5 | Fix before deploy |
| Cost per query | Automated | Dev-time | < $0.02 | Optimize |

---

## Example: RAG Evaluator Grid

Pipeline: Retrieval → Reranking → Generation

```
Pipeline Stage     Evaluator              Type           Tier           Priority
──────────────     ─────────────────      ──────────     ──────────     ────────
Retrieval          MRR                    Automated      Dev-time       Critical
Retrieval          Hit Rate               Automated      Dev-time       Critical
Retrieval          Recall@K               Automated      Dev-time       High
Reranking          Rerank Precision       Automated      Dev-time       High
Generation         Faithfulness           LLM-Judge      Runtime        Critical
Generation         Completeness           LLM-Judge      Monitoring     High
Generation         Toxicity               NLI-Based      Runtime        Critical
End-to-End         Answer Correctness     LLM-Judge      Monitoring     Critical
End-to-End         Latency                Automated      Monitoring     High
End-to-End         Cost per Query         Automated      Dev-time       Medium
```

---

## Common Pipeline Stages by Use Case

| Use Case | Typical Pipeline Stages |
|----------|----------------------|
| **RAG** | Retrieval → Reranking → Generation |
| **Summarization** | Segmentation → Summarization → Post-processing |
| **Obligation Extraction** | Classification → Generation → Impact Analysis → Normalization |
| **Agentic Flow** | Planning → Tool Selection → Tool Execution → Synthesis |

---

## References

- LLM evaluation patterns: `.cursor/rules/llm-evaluation.mdc`
- Langfuse evaluator setup: `knowledge_base/langfuse_production_guide.md`
- Per-use-case evaluators: `projects/<use_case_name>/evals/evaluators/`
