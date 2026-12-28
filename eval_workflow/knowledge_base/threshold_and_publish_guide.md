# Knowledge Base: Threshold & Publish Guide

> **What this is**: Reference for setting thresholds, calibrating them,
> configuring the threshold JSON format, and making publish decisions.
>
> **Used by**: Phase 4 (Benchmark & Finalize Thresholds)

---

## Threshold Finalization Process

After running benchmarks, finalize thresholds using this process:

1. **Review scores** across all scenarios
2. **Set thresholds** per evaluator based on observed performance
3. **Classify each threshold failure** by tier:
   - **Blocking** → runtime stop (eval tier = runtime)
   - **Alerting** → dashboard notification (eval tier = monitoring)
   - **Informational** → dev-time review (eval tier = dev-time)
4. **Document thresholds** in shared config file

---

## Calibration Rule

Thresholds should result in a baseline pass rate between **40–80%**.

| Pass Rate | Problem | Action |
|-----------|---------|--------|
| > 95% | Thresholds too easy | Tighten them — you're not catching real issues |
| 80–95% | Slightly easy | Consider tightening for critical metrics |
| 40–80% | **Target range** | Good balance of signal vs. noise |
| 20–40% | Slightly strict | Consider loosening for non-critical metrics |
| < 20% | Thresholds too strict | Loosen them — too many false alarms |

### Why 40–80%?

- Below 40%: too many failures → alert fatigue, team ignores alerts.
- Above 80%: too few failures → false confidence, real issues slip through.
- The range 40–80% ensures thresholds are meaningful while actionable.

---

## Threshold Config Format

Store thresholds as JSON for machine-readable consumption:

```json
{
  "thresholds": {
    "faithfulness": {
      "value": 0.3,
      "direction": "above",
      "tier": "runtime",
      "action": "block_response"
    },
    "correctness": {
      "value": 0.7,
      "direction": "above",
      "tier": "monitoring",
      "action": "dashboard_alert"
    },
    "mrr": {
      "value": 0.5,
      "direction": "above",
      "tier": "dev_time",
      "action": "fix_before_deploy"
    },
    "toxicity": {
      "value": 0.1,
      "direction": "below",
      "tier": "runtime",
      "action": "block_response"
    }
  }
}
```

### Field Definitions

| Field | Values | Meaning |
|-------|--------|---------|
| `value` | float | The threshold number |
| `direction` | `"above"` or `"below"` | Whether score must be above or below the value to pass |
| `tier` | `"runtime"`, `"monitoring"`, `"dev_time"` | From three-tier classification |
| `action` | string | What happens on failure |

### Common Actions

| Action | Description |
|--------|-------------|
| `block_response` | Don't return the response to the user — return fallback instead |
| `dashboard_alert` | Log to monitoring dashboard, send notification |
| `fix_before_deploy` | Must fix before deploying to production |
| `flag_for_review` | Add to human review queue |

---

## Publish Decision

The benchmark results determine if a feature is ready for production:

| Condition | Decision | Action |
|-----------|----------|--------|
| All runtime-blocking evals pass | ✅ **Publish** | Deploy to production |
| Any runtime-blocking eval fails | ❌ **Hold** | Fix pipeline, re-benchmark |
| Monitoring evals have warnings | ⚠️ **Publish with monitoring** | Deploy, watch dashboards closely |
| Dev-time evals fail | ℹ️ **Note** | Document for future optimization |

### Decision JSON Format

```json
{
  "publish_decision": {
    "decision": "publish",
    "reasoning": "All runtime-blocking evals pass. 1 dev-time metric below threshold.",
    "runtime_pass": true,
    "monitoring_warnings": 0,
    "dev_time_failures": 1,
    "timestamp": "2026-03-10T10:30:00Z",
    "run_name": "baseline-v1"
  }
}
```

### Decision Flow

```
All runtime-blocking pass?
  ├─ NO → ❌ HOLD — fix pipeline, re-benchmark
  └─ YES
      Any monitoring warnings?
        ├─ YES → ⚠️ PUBLISH WITH MONITORING
        └─ NO → ✅ PUBLISH
```

---

## Threshold Setting Heuristics

When you don't have historical data to calibrate against:

### For Automated Metrics (MRR, Recall, F1)

1. Research industry benchmarks for your domain
2. Set initial threshold at 80% of the industry benchmark
3. Run first benchmark → adjust based on observed scores
4. Tighten gradually as pipeline improves

### For LLM-Judge Metrics (Faithfulness, Correctness)

1. Start with a moderate threshold (0.6–0.7)
2. Review edge cases near the threshold boundary
3. Adjust based on what "good enough" looks like for your users
4. Different thresholds for runtime (strict) vs. monitoring (moderate)

### For Guardrail Metrics (Toxicity, PII)

1. Set strict thresholds (near 0 for toxicity, near 0 for PII leakage)
2. These are almost always runtime-blocking
3. Rarely need calibration — they should be binary pass/fail

---

## Statistical Significance for Comparisons

When comparing two benchmark runs (A vs. B):

- Use **p-value < 0.05** to determine statistical significance
- Use **Cohen's d** for effect size:
  - d < 0.2 → Negligible improvement
  - 0.2 ≤ d < 0.5 → Small improvement
  - 0.5 ≤ d < 0.8 → Medium improvement
  - d ≥ 0.8 → Large improvement
- Always report both p-value AND effect size

---

## References

- Evaluator tiers: `knowledge_base/evaluator_catalog.md`
- Industry benchmarks: `knowledge_base/industry_benchmarks.md`
- LLM evaluation patterns: `.cursor/rules/llm-evaluation.mdc`
