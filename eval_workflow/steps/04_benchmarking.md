# Step 04: Benchmark & Finalize Thresholds

## Purpose

Run all evaluators on the dataset, compute scores, finalize thresholds,
and make a publish/no-publish decision. This step is reusable — invoke it
any time a pipeline change needs re-evaluation.

---

## ETVX

| Element | Detail |
|---------|--------|
| **Entry** | Golden dataset (Phase 2), evaluator suite (Phase 3), eval classification table |
| **Task** | (a) Run all evaluators. (b) Compute scores. (c) Finalize thresholds. (d) Classify threshold failures. (e) Make publish decision. |
| **Validation** | All metrics computed. Thresholds calibrated (pass rate 40–80%). Report generated. |
| **Exit** | Benchmark results, finalized thresholds, publish decision, `benchmarks.md` |

---

## Execution Flow

```
Golden Dataset (from Phase 2)
     +
Evaluator Suite (from Phase 3)
     │
     ▼
┌──────────────────────────────┐
│  1. Load dataset + config     │
│  2. Run automated evals       │ ← Free, instant
│  3. Run NLI-based evals       │ ← Free, fast
│  4. Run LLM-judge evals       │ ← Costs $, with checkpointing
│  5. Aggregate results          │
│  6. Finalize thresholds (NEW)  │
│  7. Make publish decision (NEW)│
│  8. Generate report            │
└──────────────────────────────┘
     │
     ▼
Results: JSON + CSV + Markdown Report + Thresholds Config
```

---

## Execution Order & Runner

> **Cost-ascending execution order, benchmark runner pattern, and CLI flags** →
> See `knowledge_base/benchmarking_patterns.md`

---

## Threshold Finalization

> **Threshold process, config JSON format, calibration rules (40–80% pass rate)** →
> See `knowledge_base/threshold_and_publish_guide.md`

---

## Publish Decision

> **Publish/Hold decision matrix and decision JSON format** →
> See `knowledge_base/threshold_and_publish_guide.md` § "Publish Decision"

---

## Result Storage & Reporting

> **Result file structure, JSON output format, report template, checkpointing rules** →
> See `knowledge_base/benchmarking_patterns.md`

---

## LLM-Judge Consistency Check

> **Cohen's Kappa validation for LLM-judge evaluators** →
> See `knowledge_base/evaluator_catalog.md` § "LLM-as-Judge Validation Rules"

---

## Typical Invocations

> **CLI examples for benchmarking** →
> See `knowledge_base/benchmarking_patterns.md` § "Typical Invocations"

---

## Validation Checklist

Before exiting Phase 4, verify:

- [ ] All evaluators ran successfully (check for errors in logs)
- [ ] Per-query scores JSON exists for each evaluator category
- [ ] Aggregate statistics computed (mean, median, std)
- [ ] Thresholds are finalized and documented
- [ ] Threshold calibration is reasonable (40–80% pass rate)
- [ ] Publish decision is documented with reasoning
- [ ] Benchmark report (Markdown) is complete
- [ ] Per-scenario breakdown is included
- [ ] Cost summary is included
- [ ] LLM-judge consistency validated (first run only)

---

## References

### Knowledge Base (reference material)
- Benchmarking patterns: `knowledge_base/benchmarking_patterns.md`
- Threshold & publish guide: `knowledge_base/threshold_and_publish_guide.md`
- Evaluator catalog: `knowledge_base/evaluator_catalog.md`

### Other
- LLM evaluation patterns: `.cursor/rules/llm-evaluation.mdc`
- Per-use-case results: `projects/<use_case_name>/evals/results/`
