# Knowledge Base: Benchmarking Patterns

> **What this is**: Reference for benchmark runner patterns, CLI flags,
> execution order, result storage, report templates, and checkpointing.
>
> **Used by**: Phase 4 (Benchmark & Finalize Thresholds)

---

## Execution Order

Run evaluators in **cost-ascending order**. This allows early termination
if cheap metrics reveal critical failures:

```
1. Automated metrics (free, instant)     ← MRR, Hit Rate, Recall@K, F1
2. NLI-based metrics (free, fast)        ← BERTScore, groundedness, toxicity
3. LLM-as-Judge metrics (costly, slow)   ← Faithfulness, correctness
```

**Early termination**: If any Critical automated metric < 0.1,
pause and ask the user whether to continue with expensive LLM-judge evals.

---

## Benchmark Runner Pattern

```python
def run_benchmark(config_path, dataset_path, output_dir, run_name, **overrides):
    """
    Run a complete benchmark.

    Args:
        config_path: Path to evaluator configuration JSON.
        dataset_path: Path to golden dataset JSON.
        output_dir: Directory to write results.
        run_name: Tag for this run (for comparison/traceability).
        **overrides: CLI overrides (skip_automated, skip_llm_judge, etc.)
    """
    # 1. Load config and dataset
    # 2. Instantiate evaluators from config
    # 3. Run automated evaluators (fast, free)
    # 4. Run NLI-based evaluators (fast, free)
    # 5. Run LLM-judge evaluators (slow, costs $)
    #    - With checkpointing every 10 queries
    # 6. Aggregate results (overall + per-scenario)
    # 7. Finalize thresholds
    # 8. Make publish decision
    # 9. Generate report
    # 10. Save all outputs
    pass
```

---

## CLI Flags

| Flag | Description |
|------|-------------|
| `--config` | Path to evaluator config JSON |
| `--dataset` | Path to golden dataset JSON |
| `--output-dir` | Output directory |
| `--run-name` | Tag for this run (e.g., `baseline-v1`) |
| `--skip-automated` | Skip automated metrics |
| `--skip-llm-judge` | Skip LLM-based metrics (save cost) |
| `--model` | Override LLM judge model |

---

## Typical Invocations

```bash
# Initial benchmark
invoke phase3 --dataset golden_dataset.json --config eval_config.json --run-name "baseline-v1"

# Re-benchmark after pipeline change
invoke phase3 --dataset golden_dataset.json --config eval_config.json --run-name "after-fix-v2"

# Quick automated-only run (skip expensive evals)
invoke phase3 --dataset golden_dataset.json --config eval_config.json --run-name "quick-check" --skip-llm-judge
```

---

## Result Storage

### File Structure

```
results/<run_name>/
├── automated_metrics.json       # Per-query automated scores
├── nli_metrics.json             # Per-query NLI-based scores
├── llm_judge_metrics.json       # Per-query LLM-judge scores
├── aggregate_stats.json         # Aggregate statistics
├── all_metrics_per_query.csv    # Combined CSV for analysis
├── benchmark_report.md          # Human-readable report
├── thresholds.json              # Finalized thresholds
├── publish_decision.json        # Publish decision + reasoning
├── judge_validation.json        # Cohen's Kappa (first run only)
├── cost_summary.json            # Cost breakdown
└── checkpoint.json              # Resume checkpoint (deleted on success)
```

### JSON Output Format

```json
{
  "metadata": {
    "run_name": "baseline-v1",
    "dataset": "golden_dataset.json",
    "timestamp": "2026-03-10T10:30:00Z",
    "config": { "...evaluator config snapshot..." }
  },
  "per_query_scores": [
    {
      "query_index": 0,
      "query": "What data does Fiverr collect?",
      "scenario": "positive_single_doc",
      "scores": {
        "mrr": 0.5,
        "faithfulness": 0.9,
        "correctness": 0.7
      }
    }
  ],
  "aggregate": {
    "mrr": { "mean": 0.41, "median": 0.33, "std": 0.42 },
    "faithfulness": { "mean": 0.85, "median": 0.90, "std": 0.15 }
  },
  "threshold_checks": {
    "mrr": { "threshold": 0.5, "actual": 0.41, "tier": "dev_time", "status": "FAIL" },
    "faithfulness": { "threshold": 0.3, "actual": 0.85, "tier": "runtime", "status": "PASS" }
  },
  "publish_decision": {
    "decision": "publish",
    "reasoning": "All runtime-blocking evals pass. 1 dev-time metric below threshold.",
    "runtime_pass": true,
    "monitoring_warnings": 0,
    "dev_time_failures": 1
  }
}
```

---

## Report Template

```markdown
# Benchmark Report: {use_case} — {run_name}

**Date**: {timestamp}
**Dataset**: {dataset_name} ({total_queries} queries)
**Evaluators**: {count} ({automated} auto, {nli} NLI, {llm} LLM-judge)
**Cost**: ${total_cost}
**Publish Decision**: {✅ PUBLISH / ❌ HOLD / ⚠️ PUBLISH WITH MONITORING}

---

## Summary

| Metric | Category | Tier | Score | Threshold | Status |
|--------|----------|------|-------|-----------|--------|
| {metric} | {category} | {tier} | {score} | {threshold} | ✅ / ❌ |

---

## Threshold Summary

| Tier | Total | Pass | Fail |
|------|-------|------|------|
| Runtime (blocking) | {n} | {n} | {n} |
| Monitoring | {n} | {n} | {n} |
| Dev-time | {n} | {n} | {n} |

---

## Per-Scenario Breakdown
{breakdown_table}

## Cost Summary
{cost_table}

## Recommendations
{auto_generated_recommendations}
```

---

## Checkpointing & Resilience

### Rules for LLM-based Evaluations

1. **Save checkpoint every 10 queries**
2. Resume from checkpoint if restarted
3. Delete checkpoint on success
4. Retry failed API calls (3 retries, exponential backoff)
5. Never crash the full run for a single query failure

### Why Checkpointing Matters

LLM-judge evaluations can cost $5–50 per full benchmark run.
If the run crashes at query 180 of 200, you don't want to re-run
queries 1–180. Checkpoints save money and time.

---

## References

- Threshold guidance: `knowledge_base/threshold_and_publish_guide.md`
- Evaluator catalog: `knowledge_base/evaluator_catalog.md`
- Per-use-case results: `projects/<use_case_name>/evals/results/`
