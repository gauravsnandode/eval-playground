# Knowledge Base: Langfuse Production Guide

> **What this is**: Reference for setting up Langfuse-based observability:
> managed evaluator templates, pushing formula-based scores, configuring
> LLM-as-judge evaluators, building dashboards, and setting up alerting.
>
> **Used by**: Phase 3 (Design Evals), Phase 5 (Operationalize), Phase 6 (Monitoring)

---

## Langfuse CLI

The [Langfuse CLI](https://langfuse.com/docs/api-and-data-platform/features/cli)
wraps the full Langfuse API for terminal-based access. Built for AI coding
agents and power users.

```bash
npx langfuse-cli api <resource> <action>
```

See the [CLI GitHub repo](https://github.com/langfuse/langfuse-cli) for
full documentation. The CLI pairs with
[Langfuse Agent Skills](https://github.com/langfuse/skills) for AI-agent
workflows in Cursor, Claude Code, etc.

---

## Langfuse Managed Evaluator Templates

Langfuse provides pre-built LLM-as-a-Judge evaluator templates. These
run automatically on sampled production traces — no custom code needed.

| Template | What It Evaluates | Typical Stage |
|----------|-------------------|---------------|
| **Hallucination** | Whether output is grounded in provided context | Generation |
| **Helpfulness** | Whether the answer is useful for the question | End-to-end |
| **Relevance** | Whether the output is relevant to the input | Retrieval / Generation |
| **Toxicity** | Whether the output contains harmful content | Governance |
| **Conciseness** | Whether the output is appropriately concise | Generation |
| **Correctness** | Whether the output matches a reference answer | End-to-end |

### When to Use Managed vs. Custom

- **Managed**: Monitoring-tier evals where a template covers the intent
- **Custom**: Runtime-blocking evals, formula-based metrics, domain-specific
  logic, NLI-based evaluators (local models)

See `steps/03_design_evals.md` Part B for the full decision tree.

---

## Implementation Mapping

Use the three-tier classification to determine where each eval goes:

| Eval Tier | Where to Implement | How |
|-----------|-------------------|-----|
| **Runtime (blocking)** — formula-based | In application code | Compute score, push to Langfuse as trace score |
| **Runtime (blocking)** — guardrail | In application code | Check before returning response |
| **Monitoring** — LLM-as-judge | Langfuse evaluator | Runs async on sampled traces |
| **Monitoring** — formula-based | In application code | Compute score, push to Langfuse |
| **Dev-time only** | Benchmark scripts only | Not deployed to production |

---

## Formula-Based Scores in Application Code

Formula-based evals are NOT supported as Langfuse evaluators, but **scores** are.
Implement them in your application code and push to Langfuse:

```python
from langfuse import Langfuse

langfuse = Langfuse()

# After generating a response, compute the score
score = compute_faithfulness_score(response, context)  # deterministic formula

# Push to Langfuse as a score on the trace
langfuse.score(
    trace_id=trace_id,
    name="faithfulness_formula",
    value=score,
    comment="Deterministic faithfulness check"
)

# If runtime-blocking and below threshold, return fallback response
if score < threshold:
    return fallback_response()
```

### Key Points

- Formula-based evals run **synchronously** in the request path.
- They push scores to Langfuse for tracking, but the blocking logic
  is in your code (not in Langfuse).
- Keep formula-based evals **fast** (< 50ms) to avoid latency impact.

---

## LLM-as-Judge in Langfuse

For monitoring-tier LLM-as-judge evals, configure them in Langfuse UI
or via the CLI.

### Setup via UI

1. Open Langfuse project dashboard
2. Click **"Evaluators"** in the left sidebar
3. Click **"Create Evaluator"**
4. Select a **managed template** (Hallucination, Toxicity, etc.) or create custom
5. Configure:
   - **Name**: e.g., `faithfulness-judge`
   - **Type**: LLM as a Judge
   - **Model**: GPT-4o-mini (cost-effective), GPT-4o (higher quality)
   - **Sampling**: e.g., 10% of traces
6. Write or customize the prompt template using Handlebars syntax

### Setup via CLI

```bash
# List existing evaluator prompts
npx langfuse-cli api prompts list

# Create an evaluator prompt
npx langfuse-cli api prompts create \
  --name "faithfulness-judge" \
  --prompt "You are evaluating whether an answer is faithful..."

# Manage datasets for evaluation
npx langfuse-cli api datasets list
npx langfuse-cli api datasets create --name "my_golden_dataset"
```

### Prompt Template Syntax

Langfuse uses Handlebars templates to access trace data:

| What You Need | Variable Path |
|---------------|---------------|
| User question | `{{input.question}}` |
| Model answer | `{{output.answer}}` |
| Retrieved chunks | `{{output.results}}` |
| Each chunk content | `{{#each output.results}}{{this.content}}{{/each}}` |
| Sources | `{{output.sources}}` |

### Example: Faithfulness Evaluator Prompt

```handlebars
You are evaluating whether an answer is faithful to the retrieved context.

Question: {{input.question}}

Answer to Evaluate: {{output.answer}}

Retrieved Context:
{{#each output.results}}
  ---
  Document: {{this.document_name}}
  Content: {{this.content}}
  ---
{{/each}}

Instructions:
1. Check if every claim in the answer is supported by the context
2. Score based on percentage supported:
   - 1.0: All claims fully supported
   - 0.8-0.9: Most claims supported, minor unsupported details
   - 0.5-0.7: Some claims supported, significant unsupported info
   - 0.0-0.4: Major hallucinations

Return only the score as a number between 0.0 and 1.0
```

---

## Dashboard Setup

### Required Dashboards

| Dashboard | What It Shows | Refresh |
|-----------|-------------|---------|
| **Runtime Evals** | Blocking eval pass/fail rates | Real-time |
| **Monitoring Scores** | Trend of monitoring evals over time | Hourly |
| **Scenario Performance** | Scores broken down by scenario/query type | Daily |
| **Cost Tracking** | LLM-judge cost per day | Daily |
| **Alert History** | Recent threshold violations | Real-time |

### Dashboard Views

For each use case, create these views in Langfuse:

1. **Score distribution over time** (line chart)
2. **Pass/fail rate per eval** (bar chart)
3. **Score heatmap per scenario category** (if tags available)
4. **Cost summary per evaluator category** (table)

---

## Alerting Configuration

### Alert Rules

| Eval | Condition | Severity | Channel |
|------|-----------|----------|---------|
| Faithfulness (runtime) | Score < threshold for >5% of requests in 1 hour | Critical | PagerDuty / Slack |
| Correctness (monitoring) | Weekly average drops >10% vs baseline | Warning | Slack / Email |
| Toxicity (runtime) | Any score > threshold | Critical | PagerDuty |
| Cost per query | Daily cost exceeds budget | Warning | Slack |

### Alert Response

When alerts fire, follow the triage process in Phase 6
(`steps/06_monitoring.md`):

1. Is it a real issue? (not a false positive)
2. What type? (single bad response / pattern / threshold breach)
3. Root cause analysis → fix → re-benchmark

---

## Example: Langfuse Evaluator Setup

Below is an example of what a configured evaluator table looks like.
Your evaluators will differ based on the use case — define them in Phase 3.

| Evaluator | Type | Threshold | Status |
|-----------|------|-----------|--------|
| {eval_name_1} | {Automated / NLI / LLM-as-Judge} | {value} | ⏳ Pending |
| {eval_name_2} | {Automated / NLI / LLM-as-Judge} | {value} | ⏳ Pending |

Refer to Langfuse docs for step-by-step evaluator setup:
https://langfuse.com/docs/scores/model-based-evals

---

## operations.md Template

After operationalizing, document everything in `operations.md`:

```markdown
# Operations: {use_case_name}

## 1. Deployed Evals
| Eval | Tier | Implementation | Threshold | Status |
|------|------|---------------|-----------|--------|
| {eval} | {runtime/monitoring/dev} | {code/langfuse/script} | {value} | ✅ Live / ⏳ Pending |

## 2. Dashboards
- Runtime evals: {langfuse_dashboard_url}
- Monitoring scores: {langfuse_dashboard_url}
- Cost tracking: {langfuse_dashboard_url}

## 3. Alerting Rules
| Eval | Condition | Channel | Runbook |
|------|-----------|---------|---------|
| ... | ... | ... | {link} |

## 4. Threshold Config Location
- File: {path_to_thresholds.json}
- How to update: {instructions}

## 5. Developer Guide
- How to add a new eval: {instructions}
- How to modify a threshold: {instructions}
- How to disable an eval: {instructions}
```

---

## Drift Detection Pattern

For Phase 6, rerun the golden dataset periodically:

```python
def detect_drift(golden_dataset_path, eval_config_path, baseline_results_path, output_dir):
    """
    Rerun golden dataset and compare against baseline.

    Args:
        golden_dataset_path: Path to golden dataset
        eval_config_path: Path to evaluator config
        baseline_results_path: Path to baseline benchmark results
        output_dir: Where to write drift report

    Returns:
        Dict with drift_detected (bool), scores, deltas
    """
    # 1. Run golden dataset through current pipeline
    # 2. Run all evaluators
    # 3. Load baseline results
    # 4. Compare per-metric
    # 5. Flag any metric with significant drop
    # 6. Generate drift report
    pass
```

### Drift Detection Schedule

| Schedule | When to Use | Example |
|----------|-------------|---------|
| Quarterly | Stable production systems | Default for most use cases |
| Monthly | Systems with frequent updates | Active development phase |
| On-demand | After model/config changes | Post-deployment verification |

---

## References

- Langfuse docs: https://langfuse.com/docs
- Langfuse model-based evals: https://langfuse.com/docs/scores/model-based-evals
- Langfuse CLI: https://langfuse.com/docs/api-and-data-platform/features/cli
- Langfuse CLI GitHub: https://github.com/langfuse/langfuse-cli
- Langfuse Agent Skills: https://github.com/langfuse/skills
- Evaluator catalog: `knowledge_base/evaluator_catalog.md`
- Threshold config: `knowledge_base/threshold_and_publish_guide.md`
