# AI Evaluation Workflow — Master Plan

## Overview

A generic, reusable ETVX-framed workflow for building evaluation frameworks
for any AI use case. The workflow has **6 phases**, each with Entry criteria,
Task definition, Validation checks, and Exit deliverables.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        AI EVALUATION WORKFLOW (ETVX)                         │
│                                                                              │
│  Phase 1              Phase 2              Phase 3                           │
│  Analyze Use Case ──▶ Create Dataset  ──▶ Design Evals                     │
│  01_analyze_use_      02_dataset_          03_design_evals.md               │
│  case.md              creation.md                                           │
│       ▼                    ▼                    ▼                            │
│    [REVIEW]             [REVIEW]             [REVIEW]                       │
│                                                  │                          │
│                                                  ▼                          │
│  Phase 4              Phase 5              Phase 6                          │
│  Benchmark &     ──▶ Operationalize  ──▶  Monitoring &                     │
│  Finalize Thresholds  05_operationalize   Drift Detection                  │
│  04_benchmarking.md   .md                 06_monitoring.md                  │
│       ▼                    ▼                    ▼                            │
│    [REVIEW]             [REVIEW]          [ONGOING — no exit]              │
│                                                                              │
│  Every phase uses ETVX (Entry → Task → Validation → Exit).                 │
│  Each phase is independently invocable.                                     │
│  Phases 1–4 are pre-deployment. Phases 5–6 are post-deployment.            │
│  All step guides live in: steps/                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Quick Reference

| Phase | Step Guide | Entry | Exit | Cost |
|-------|-----------|-------|------|------|
| 1. Analyze Use Case | `steps/01_analyze_use_case.md` | PRD, use case description | `analysis.md` | Free |
| 2. Create Dataset | `steps/02_dataset_creation.md` | analysis.md, existing data | Golden dataset, `dataset_report.md` | ~$0.50 if synthetic |
| 3. Design Evals | `steps/03_design_evals.md` | analysis.md, golden dataset, pipeline arch | Eval design table (Langfuse-managed + custom), 3-tier classification, `design.md` | Free |
| 4. Benchmark & Thresholds | `steps/04_benchmarking.md` | Dataset + evaluator suite | Benchmark results, finalized thresholds, publish decision | ~$1 per 200 queries |
| 5. Operationalize | `steps/05_operationalize.md` | Thresholds + implementation code | Production evals live (via SDK + CLI), dashboards, alerting | Free |
| 6. Monitoring & Drift | `steps/06_monitoring.md` | Production evals live, golden dataset | Ongoing monitoring (no final exit) | Periodic cost |

---

## ETVX Framework

Every phase defines these four elements:

| Element | What It Is | Example |
|---------|-----------|---------|
| **Entry** | Prerequisites that must exist before starting | PRD exists, use case description provided |
| **Task** | The work to be done (atomic, clear) | Analyze PRD, draft performance requirements |
| **Validation** | How to confirm the task was done correctly | Review checklist, file existence, quality checks |
| **Exit** | Artifacts that exist when phase is complete | analysis.md created and reviewed |

---

## Phase 1: Analyze Use Case

### Goal

Understand the use case before designing any evals. Read the PRD, research
quality/cost/latency requirements, identify scenarios and failure modes.

**This phase runs at ideation time — when only a PRD exists.**
No implementation is needed. The output is a structured analysis document
that drives all subsequent eval design decisions.

### ETVX

| Element | Detail |
|---------|--------|
| **Entry** | PRD (first version), use case description, examples of expected inputs/outputs |
| **Task** | (a) Read PRD and extract requirements. (b) Research performance requirements: quality, cost, latency. (c) Identify scenarios: positive, negative, governance (bias, hallucination, toxicity). (d) Conduct industry analysis: what benchmarks exist, what scores are standard. (e) Identify failure modes and guardrails. |
| **Validation** | analysis.md covers: performance requirements, scenario list, industry benchmarks, guardrails |
| **Exit** | `projects/<name>/evals/analysis.md` created and reviewed |

### What analysis.md Contains

- Performance requirements: quality, cost, latency targets
- Scenario identification: positive, negative, governance, edge cases
- Industry benchmarks: what scores are standard for this use case
- Failure modes: what can go wrong at each pipeline stage
- Guardrails needed: bias, hallucination, toxicity checks
- Pipeline architecture draft: expected intermediate steps

### Review Gate

- Does analysis.md cover all mandatory scenario categories?
- Are performance requirements specific and measurable?
- Are industry benchmarks referenced?
- Are guardrails identified?

---

## Phase 2: Create Dataset

### Goal

Create a golden dataset with iterative scenario coverage. The dataset is the
foundation for all evaluation — without a high-quality, scenario-complete
dataset, evaluators produce misleading results.

### ETVX

| Element | Detail |
|---------|--------|
| **Entry** | analysis.md (from Phase 1), pipeline architecture, existing data |
| **Task** | (a) Find or create initial dataset. (b) Tag with scenarios and difficulty. (c) Run iterative coverage loop until all scenarios are covered. (d) Validate quality. |
| **Validation** | Dataset covers all scenarios from analysis.md. Quality checklist passes. Minimum sample sizes met. Provenance recorded. |
| **Exit** | Golden dataset (JSON), `dataset_report.md` |

### Dataset Creation — Iterative Scenario Coverage Loop

```
1. Create initial sample set of records + scenarios
2. Augment dataset
3. Run validation: is every scenario covered?
4. If not → enhance again (existing data, perturbation, or synthetic)
5. Loop until coverage is complete
```

### Mandatory Scenario Categories

- Positive use cases (happy paths)
- Negative use cases (unanswerable, out of scope)
- Governance: bias, hallucination, toxicity
- Edge cases: ambiguous, noisy, adversarial

### Review Gate

- Does the dataset cover all scenarios from analysis.md?
- Do all mandatory categories have ≥ min samples?
- Is provenance recorded (source, method, date)?
- Is the format valid (standard golden dataset JSON)?

---

## Phase 3: Design Evals

### Goal

Design evaluators mapped to every pipeline stage and classify them into
three tiers. Apply the **Langfuse-first principle**: use Langfuse managed
evaluator templates where available, and design custom evaluators only
for gaps.

### ETVX

| Element | Detail |
|---------|--------|
| **Entry** | analysis.md (Phase 1), golden dataset (Phase 2), pipeline architecture |
| **Task** | (a) Map pipeline stages. (b) Inventory Langfuse managed evaluators. (c) Design custom evaluators for gaps. (d) Classify every eval into one of three tiers. |
| **Validation** | Every pipeline stage has ≥1 eval. Langfuse managed evals used where applicable. Stage-level evals exist (not just end-to-end). Three-tier classification is complete. Governance scenarios covered. |
| **Exit** | Evaluator design table, eval classification table, `design.md` |

### Three-Tier Eval Classification

Every eval must be classified into one of three tiers:

| Tier | When It Runs | Purpose | If Fails | Example |
|------|-------------|---------|----------|---------|
| **Runtime (blocking)** | Every request in production | Gate bad responses | Stop response, return fallback | Faithfulness < 0.3 → don't send |
| **Monitoring (non-blocking)** | Sampled in production | Detect patterns/drift | Dashboard alert, human review | Average correctness dropping |
| **Dev-time only** | During benchmarking | Optimize pipeline | Fix before deploy | Cost per query, retrieval recall |

### Tier Decision Rules

- **Formula-based evals** (deterministic) → implement as scores in code → can be runtime
- **Guardrail evals** (toxicity, bias, hallucination) → runtime blocking
- **LLM-as-judge evals** → monitoring tier (too expensive per-request) or dev-time
- **High-cost/internal evals** (retrieval metrics) → dev-time only

### Pipeline-Stage Eval Grid

Design evals at **every pipeline stage**, not just end-to-end.
The deliverable is a stage × eval matrix:

```
RAG Example:
Pipeline Stage        Example Evals                    Tier
─────────────────     ──────────────────────────       ──────────
Retrieval             MRR, Hit Rate, Recall@K          Dev-time
Reranking             Rerank precision, NDCG           Dev-time
Generation            Faithfulness, completeness       Runtime / Monitoring
End-to-End            Answer correctness, latency      Monitoring

Agentic Flow Example:
Pipeline Stage        Example Evals                    Tier
─────────────────     ──────────────────────────       ──────────
Planning              Plan correctness                 Dev-time
Tool Selection        Tool selection accuracy           Dev-time
Tool Execution        Execution success rate            Monitoring
Synthesis             Faithfulness, correctness         Runtime
End-to-End            Task completion rate              Monitoring
```

### Review Gate

- Does every pipeline stage have ≥1 evaluator?
- Is the three-tier classification complete for all evals?
- Are governance scenarios (bias, hallucination, toxicity) covered?
- Is the cost estimate within budget?

---

## Phase 4: Benchmark & Finalize Thresholds

### Goal

Run all evaluators on the dataset, compute scores, finalize thresholds,
and make a publish/no-publish decision.

### ETVX

| Element | Detail |
|---------|--------|
| **Entry** | Golden dataset (Phase 2), evaluator suite (Phase 3), eval classification table |
| **Task** | (a) Run all dev-time evaluators. (b) Compute scores. (c) Finalize thresholds. (d) Classify threshold failures as blocking vs alerting vs informational. (e) Make publish decision. |
| **Validation** | All metrics computed. Thresholds are calibrated (pass rate 40–80%). Benchmark report generated. |
| **Exit** | Benchmark results, finalized thresholds document, publish decision |

### Threshold Finalization Process

1. Review scores across all scenarios
2. Set thresholds per eval based on observed performance
3. Classify threshold failures: blocking (runtime stop) vs alerting (monitoring) vs informational (dev-time)
4. Document thresholds in shared config

### Publish Decision

The benchmark results determine if a feature is ready for deployment:
- All runtime-blocking evals pass → **good to go**
- Any runtime-blocking eval fails → **fix before deploy**
- Monitoring evals can have warnings → **acceptable with monitoring**

### Benchmarking Execution Order

```
1. Automated metrics (free, instant)     ← MRR, Hit Rate, Recall@K, F1
2. NLI-based metrics (free, fast)        ← BERTScore, groundedness, toxicity
3. LLM-as-Judge metrics (costly, slow)   ← Faithfulness, correctness
```

Early termination: If critical automated metric < 0.1, pause before running expensive evals.

### Review Gate

- Do scores make sense given the dataset and pipeline?
- Are thresholds calibrated (not trivially easy or impossible)?
- Is the publish decision documented with reasoning?
- Are per-scenario breakdowns included?

---

## Phase 5: Operationalize

### Goal

Set up production-grade observability using the evals designed in Phase 3
and thresholds finalized in Phase 4. Use the **Langfuse CLI** for scriptable
setup alongside the UI and SDK.

### ETVX

| Element | Detail |
|---------|--------|
| **Entry** | Finalized eval classification + thresholds (Phase 4), implementation code |
| **Task** | (a) Implement formula-based evals as scores in application code. (b) Set up LLM-as-judge evals in Langfuse (via UI or CLI). (c) Upload golden dataset to Langfuse. (d) Create Langfuse dashboards. (e) Configure alerting rules. (f) Update documentation. |
| **Validation** | Runtime evals are blocking bad responses. Monitoring evals appear in dashboards. Alerts fire correctly. Documentation is current. |
| **Exit** | Production evals live, dashboards set up, alerting configured, docs updated |

### Implementation Mapping

| Eval Type | Where to Implement | Tool |
|-----------|-------------------|------|
| Formula-based (deterministic) | In application code as scores pushed to Langfuse | SDK |
| LLM-as-judge (Langfuse managed) | Langfuse managed evaluator template | UI or CLI |
| LLM-as-judge (custom, monitoring) | Langfuse custom evaluator | UI, CLI, or SDK |
| LLM-as-judge (dev-time only) | Benchmark scripts only, disabled in production | SDK |

### Langfuse CLI for Operationalization

The [Langfuse CLI](https://langfuse.com/docs/api-and-data-platform/features/cli)
enables scriptable and agent-friendly Langfuse management:

```bash
npx langfuse-cli api datasets create --name "{use_case}_golden_v1"
npx langfuse-cli api prompts list
npx langfuse-cli api traces list --limit 5
npx langfuse-cli api metrics daily
```

### Documentation Deliverables

- Use case docs and Confluence updated
- Developer instructions for forward engineering (including CLI usage)
- Eval design documented and discoverable

### Review Gate

- Are runtime-blocking evals actually blocking bad responses?
- Do monitoring evals appear in dashboards?
- Do alerts fire correctly for threshold violations?
- Is documentation complete and current?

---

## Phase 6: Ongoing Monitoring & Drift Detection

### Goal

Monitor production performance and detect model drift.
This phase has no final exit — it repeats continuously.

### ETVX

| Element | Detail |
|---------|--------|
| **Entry** | Production evals live (Phase 5), golden dataset, finalized thresholds |
| **Task** | (a) Monitor live traces via Langfuse dashboards. (b) Periodically rerun golden dataset for drift detection. (c) Review alerts. (d) Triage issues. |
| **Validation** | Dashboards show expected patterns. Golden dataset rerun scores within thresholds. No unexplained drift. |
| **Exit** | Ongoing — no final exit. This phase repeats. |

### Drift Detection Schedule

```
1. Rerun golden dataset through the pipeline (e.g., quarterly)
2. Run all evaluators
3. Compare scores against finalized thresholds
4. If drift detected → triage and fix
```

### Customer Deployment Eval SOP

```
(1) Benchmark using standard golden dataset OR customer data + ecosystem
(2) Resolve the delta:
    - Data variance → custom dataset, config errors
    - LLM/Infra issues → prompt changes, model swaps
(3) Update customer golden benchmarks
(4) Make changes, rerun benchmarks
```

### Review Gate (Periodic)

- Are dashboards showing expected patterns?
- Are golden dataset rerun scores within thresholds?
- Are alerts being triaged promptly?
- Is any unexplained drift detected?

---

## Per-Use-Case Project Structure

Every use case produces these artifacts:

```
projects/<use_case_name>/evals/
├── analysis.md          # Phase 1: PRD analysis, requirements, scenarios
├── dataset_report.md    # Phase 2: dataset summary, scenario coverage
├── design.md            # Phase 3: eval design, classification
├── benchmarks.md        # Phase 4: benchmark results, finalized thresholds
├── operations.md        # Phase 5: what's deployed, dashboards, alerting
├── golden_dataset.json  # Golden dataset with scenario tags
├── evaluators/          # Evaluator implementations
├── results/             # Benchmark run outputs
└── configs/             # Eval configuration (thresholds, tier mapping)
```

---

## Validation Criteria for the Evaluation Workflow

These criteria validate that **the evaluation workflow itself** is well-designed.

### 1. Coverage Validation

| Check | Criteria | How to Verify |
|-------|----------|---------------|
| **Pipeline Coverage** | Every pipeline stage has ≥1 evaluator | Count: stages with evaluators / total stages = 100% |
| **Failure Mode Coverage** | All critical failure modes have evaluators | Count: critical failures covered / total critical ≥ 90% |
| **Scenario Coverage** | All scenario categories are tested | Count: tested scenarios / planned scenarios = 100% |
| **Governance Coverage** | Bias, hallucination, toxicity are covered | Check: ≥1 eval per governance category |
| **Tier Coverage** | All three tiers are represented | Check: at least one eval per tier |

### 2. Quality Validation

| Check | Criteria | How to Verify |
|-------|----------|---------------|
| **Evaluator Consistency** | Same input → same score (for automated) | Run same query 3x → identical scores |
| **LLM-Judge Stability** | Same input → score within ±0.1 (for LLM) | Run same query 3x → std ≤ 0.1 |
| **Threshold Calibration** | Thresholds not too easy or too hard | Baseline pass rate between 40–80% |
| **Score Distribution** | Scores not clustered at 0 or 1 | Check: std > 0.1 for each metric |
| **Cost Efficiency** | LLM-judge cost is reasonable | Total cost < $5 per full benchmark run |

### 3. ETVX Compliance

| Check | Criteria | How to Verify |
|-------|----------|---------------|
| **Entry criteria met** | Every phase has documented entry criteria | File existence check |
| **Tasks are atomic** | Each task is clear and actionable | Human review |
| **Validation defined** | Every phase has validation checks | Checklist review |
| **Exit artifacts exist** | Every phase produces listed deliverables | File existence check |

---

## Workflow Invocation Patterns

### Pattern 1: Full Workflow (New Use Case — from PRD)

```bash
# Phase 1: Analyze use case (from PRD)
invoke phase1 --prd "path/to/prd.md" --use-case "RAG for privacy policies"

# [USER REVIEWS analysis.md] → approves

# Phase 2: Create dataset with scenario coverage
invoke phase2 --analysis "analysis.md" --existing-data "path/to/data"

# [USER REVIEWS dataset_report.md + golden_dataset.json] → approves

# Phase 3: Design evaluators + three-tier classification
invoke phase3 --analysis "analysis.md" --dataset golden_dataset.json --pipeline "retrieval → generation"

# [USER REVIEWS design.md] → approves

# Phase 4: Benchmark and finalize thresholds
invoke phase4 --dataset golden_dataset.json --config eval_config.json --run-name "baseline-v1"

# [USER REVIEWS benchmarks.md + thresholds] → approves publish decision

# Phase 5: Operationalize (post-deployment)
invoke phase5 --thresholds "thresholds.json" --project "rag-privacy"

# [USER REVIEWS operations.md] → confirms dashboards working

# Phase 6: Ongoing monitoring (runs continuously)
invoke phase6 --golden-dataset golden_dataset.json --schedule "quarterly"
```

### Pattern 2: Re-benchmark Only (Pipeline Changed)

```bash
# Skip Phases 1–3, jump to Phase 4
invoke phase4 --dataset golden_dataset.json --config eval_config.json --run-name "after-fix-v2"
```

### Pattern 3: Ideation Phase Only (PRD Just Written)

```bash
# Only run Phase 1 — no implementation exists yet
invoke phase1 --prd "path/to/prd.md" --use-case "obligation extraction"
# Output: analysis.md with performance requirements, scenarios, industry benchmarks
# This informs engineering before any code is written
```

---

## File Organization

```
ML_Workflows/
├── eval_workflow/                       # ← THIS WORKFLOW
│   ├── workflow_plan.md                 # This file — master plan
│   ├── steps/                           # Process instructions (how-to)
│   │   ├── 01_analyze_use_case.md      # Phase 1 step
│   │   ├── 02_dataset_creation.md      # Phase 2 step
│   │   ├── 03_design_evals.md          # Phase 3 step
│   │   ├── 04_benchmarking.md          # Phase 4 step
│   │   ├── 05_operationalize.md        # Phase 5 step
│   │   └── 06_monitoring.md            # Phase 6 step
│   ├── knowledge_base/                  # Reference material (look-up)
│   │   ├── evaluator_catalog.md        # Eval types, interface, 3-tier rules
│   │   ├── dataset_sources_and_formats.md  # Sources, quality, JSON format
│   │   ├── scenario_categories.md      # Mandatory categories, min samples
│   │   ├── threshold_and_publish_guide.md  # Threshold setting, publish decision
│   │   ├── benchmarking_patterns.md    # Runner, CLI, results, reports
│   │   ├── industry_benchmarks.md      # Standard benchmarks by domain
│   │   ├── failure_modes.md            # Failure modes by pipeline type
│   │   └── langfuse_production_guide.md # Langfuse setup, dashboards, drift
│   ├── templates/                       # Reusable templates
│   │   └── prd_for_evals.md            # Eval-ready PRD template
│   └── configs/                         # Per-use-case configurations
│       └── example_rag_config.json
│
└── projects/                            # Per-use-case project artifacts
    └── <use_case_name>/
        └── evals/
            ├── analysis.md
            ├── design.md
            ├── benchmarks.md
            ├── operations.md
            ├── golden_dataset.json
            ├── evaluators/
            ├── results/
            └── configs/
```

---

## Mapping to Existing Work

| Workflow Phase | RAG (Existing) | Obligation Extraction (Planned) |
|----------------|----------------|-------------------------------|
| Phase 1: Analyze | (not done — retrofit from existing docs) | Start from PRD |
| Phase 2: Create Dataset | `privacy_qa.json` | Synthetic with scenario coverage |
| Phase 3: Design Evals | `benchmarking/*.py` | Design from analysis.md |
| Phase 4: Benchmark | `benchmarking/benchmark_runner.py` → `results/` | Same runner pattern |
| Phase 5: Operationalize | (partially — Langfuse evaluators exist) | Full setup needed |
| Phase 6: Monitoring | (not done) | Set up from scratch |

---

## Success Criteria for This Workflow

The evaluation workflow is considered **complete and production-ready** when:

1. ✅ All 6 phase steps are documented and actionable
2. ✅ Every phase uses ETVX structure consistently
3. ✅ Cursor rules guide AI through the workflow correctly
4. ✅ At least one use case (RAG) has been fully executed through all phases
5. ✅ Three-tier eval classification is applied to every use case
6. ✅ Pipeline-stage eval grid is produced for every use case
7. ✅ Validation criteria are defined and checkable
8. ✅ Workflow is use-case-agnostic — no hardcoded logic
9. ✅ Any phase can be invoked independently
10. ✅ Phase 1 can run at ideation time (PRD only, no implementation)
11. ✅ Results are comparable across runs (standardized output format)
12. ✅ Cross-team consistency: same ETVX structure for all features

---

## Next Steps

1. **Apply workflow to RAG use case** — retrofit existing work into the 6-phase structure
2. **Apply workflow to obligation extraction** — start from Phase 1 with PRD
3. **Set up Langfuse dashboards** — template for Phase 4
4. **Create knowledge base articles** — evaluator categories, failure mode catalogs, industry benchmarks
5. **Build CLI/notebook wrapper** — for easy invocation of each phase
