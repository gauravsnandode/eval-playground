# Step 03: Design Evals

## Purpose

Design evaluators mapped to every pipeline stage and classify them into
three tiers. This step takes the golden dataset (Phase 2) and the pipeline
architecture (Phase 1) as inputs, and produces the eval design.

**Langfuse-First Principle**: Before building any custom evaluator, check
if Langfuse provides a managed evaluator template that covers the need.
Langfuse-managed evals require no custom code, run automatically on
sampled traces, and are cheaper to maintain.

---

## ETVX

| Element | Detail |
|---------|--------|
| **Entry** | analysis.md (Phase 1), golden dataset (Phase 2), pipeline architecture |
| **Task** | (a) Map pipeline stages. (b) Inventory Langfuse managed evaluators. (c) Design custom evaluators only for gaps. (d) Classify every eval into three tiers. |
| **Validation** | Every pipeline stage has ≥1 eval. Langfuse managed evals used where available. Stage-level evals exist (not just end-to-end). Three-tier classification complete. Governance covered. |
| **Exit** | Evaluator design table, eval classification table, `design.md` |

---

## Task Workflow

```
Start (with analysis.md + golden dataset)
  │
  ▼
Part A: Pipeline Mapping
  │
  ▼
Part B: Langfuse Managed Evaluator Inventory
  │
  ▼
Part C: Custom Evaluator Design (fill gaps only)
  │
  ▼
Part D: Three-Tier Classification
  │
  ▼
Write design.md + produce all deliverables
  │
  ▼
USER REVIEW → approve design
```

---

## Part A: Pipeline Mapping

From the pipeline architecture in analysis.md, list every stage.

> **Pipeline stage examples per use case** →
> See `knowledge_base/evaluator_catalog.md` § "Common Pipeline Stages by Use Case"

---

## Part B: Langfuse Managed Evaluator Inventory

Before designing custom evaluators, check what Langfuse provides out of
the box. Langfuse offers **LLM-as-a-Judge evaluator templates** that run
automatically on sampled production traces — no custom code needed.

### Available Langfuse Managed Evaluator Templates

| Template | What It Evaluates | Typical Use |
|----------|-------------------|-------------|
| **Hallucination** | Whether output is grounded in provided context | Generation stage — faithfulness check |
| **Helpfulness** | Whether the answer is useful for the question | End-to-end quality |
| **Relevance** | Whether the output is relevant to the input | Retrieval or generation relevance |
| **Toxicity** | Whether the output contains harmful content | Governance — safety guardrail |
| **Conciseness** | Whether the output is appropriately concise | Generation quality |
| **Correctness** | Whether the output matches a reference answer | End-to-end accuracy (requires ground truth) |

> **Langfuse docs**: https://langfuse.com/docs/scores/model-based-evals
> **Setup guide**: `knowledge_base/langfuse_production_guide.md`

### How to Use Langfuse Managed Evaluators

1. Open Langfuse project → **Evaluators** → **Create Evaluator**
2. Select a **template** (e.g., Hallucination)
3. Configure: model (GPT-4o-mini recommended for cost), sampling rate
4. Customize the prompt template if needed (uses Handlebars syntax)
5. The evaluator runs async on sampled traces — scores appear on traces

### Decision: Langfuse Managed vs. Custom

For each evaluator need identified in Part A, decide:

```
Is there a Langfuse managed template that covers this eval?
  ├─ YES → Use Langfuse managed evaluator
  │         Customize the template prompt if needed
  │         Set: implementation = "langfuse_managed"
  │
  └─ NO → Design a custom evaluator (Part C)
           Set: implementation = "custom_code" or "external"
```

**Prefer Langfuse managed** when:
- The eval is monitoring-tier (async, non-blocking)
- A template exists that matches the intent (even if prompt needs tweaking)
- You want zero-maintenance production monitoring

**Use custom** when:
- The eval is runtime-blocking (must run synchronously in code)
- The metric is formula-based / deterministic (Langfuse doesn't run these)
- The eval requires domain-specific logic that templates can't cover
- The eval uses NLI-based models (local inference, not LLM API)

---

## Part C: Custom Evaluator Design — Fill Gaps Only

For evaluator needs NOT covered by Langfuse managed templates, design
custom evaluators. Produce a **stage × eval matrix** including both
Langfuse-managed and custom evals.

> **Evaluator categories, decision tree, cost table, example grids** →
> See `knowledge_base/evaluator_catalog.md`

### Evaluator Implementation

Every custom evaluator MUST follow the standard `BaseEvaluator` interface.

> **Standard interface, implementation notes, LLM-as-Judge validation (Cohen's Kappa)** →
> See `knowledge_base/evaluator_catalog.md`

---

## Part D: Three-Tier Classification

Classify every evaluator (both Langfuse-managed and custom) into exactly
one tier: Runtime, Monitoring, or Dev-time.

> **Classification rules, default tiers, override conditions, and table template** →
> See `knowledge_base/evaluator_catalog.md` § "Three-Tier Classification"

**Langfuse-managed evaluators are typically Monitoring tier** (async,
sampled). If you need an eval to be Runtime (blocking), it must be
implemented in your application code — not as a Langfuse managed evaluator.

---

## design.md Template

```markdown
# Eval Design: {use_case_name}

## 1. Pipeline Stages
| Stage | Description |
|-------|-------------|
| ... | ... |

## 2. Langfuse Managed Evaluators
| Evaluator | Template Used | Customized? | Sampling Rate | Model | Tier |
|-----------|---------------|-------------|---------------|-------|------|
| ... | Hallucination / Helpfulness / etc. | Yes/No | 10% | gpt-4o-mini | Monitoring |

## 3. Custom Evaluators
| Stage | Evaluator | Category | Tier | Threshold | Priority |
|-------|-----------|----------|------|-----------|----------|
| ... | ... | Automated / NLI / LLM-Judge | ... | ... | ... |

## 4. Full Stage × Eval Grid
| Stage | Evaluator | Implementation | Category | Tier | Threshold | Priority |
|-------|-----------|----------------|----------|------|-----------|----------|
| ... | ... | langfuse_managed / custom_code | ... | ... | ... | ... |

## 5. Three-Tier Classification
| Tier | Evaluators | Implementation | Count |
|------|-----------|----------------|-------|
| Runtime (blocking) | {list} | custom_code | {n} |
| Monitoring | {list} | langfuse_managed + custom | {n} |
| Dev-time only | {list} | custom_code | {n} |

## 6. Governance Coverage
| Concern | Evaluator | Implementation | Covered? |
|---------|-----------|----------------|----------|
| Bias | ... | ... | ✅ / ❌ |
| Hallucination | ... | langfuse_managed (Hallucination template) | ✅ / ❌ |
| Toxicity | ... | langfuse_managed (Toxicity template) | ✅ / ❌ |

## 7. Cost Estimate
| Category | Evaluators | Implementation | Est. Cost per Run |
|----------|-----------|----------------|-------------------|
| Automated | {list} | custom_code | $0.00 |
| NLI-Based | {list} | custom_code | $0.00 |
| LLM-Judge (Langfuse) | {list} | langfuse_managed | ${cost} |
| LLM-Judge (Custom) | {list} | custom_code | ${cost} |
| **Total** | | | **${total}** |
```

---

## Validation Checklist

Before exiting Phase 3, verify:

- [ ] Every pipeline stage has ≥1 evaluator
- [ ] **Langfuse managed evaluators used where applicable**
- [ ] **Stage-level evals exist (not just end-to-end)**
- [ ] Three-tier classification is complete for all evaluators
- [ ] Every evaluator has an `implementation` field (langfuse_managed / custom_code)
- [ ] Governance scenarios (bias, hallucination, toxicity) are covered
- [ ] LLM-judge evaluators validated (Cohen's Kappa ≥ 0.6) — custom only
- [ ] Langfuse managed evaluators tested on sample traces
- [ ] design.md is written and complete
- [ ] Cost estimate is within budget

---

## References

### Knowledge Base (reference material)
- Evaluator types & interface: `knowledge_base/evaluator_catalog.md`
- Scenario categories: `knowledge_base/scenario_categories.md`
- Failure modes: `knowledge_base/failure_modes.md`
- Industry benchmarks: `knowledge_base/industry_benchmarks.md`
- **Langfuse setup & templates**: `knowledge_base/langfuse_production_guide.md`

### External
- Evaluator patterns: `.cursor/rules/llm-evaluation.mdc`
- **Langfuse model-based evals**: https://langfuse.com/docs/scores/model-based-evals
