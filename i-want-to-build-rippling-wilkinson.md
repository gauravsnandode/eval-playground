# Plan: AI Eval Playground — Interactive Demo Site

## Context

Gaurav has built a comprehensive AI evaluation methodology across 7+ real projects (ROE, CE-Query, Survey Autofill, Intent Classifier, Context Engine Tools, etc.) and codified it into a 6-phase ETVX workflow with an evaluator catalog, failure mode catalog, 3-tier classification, and threshold/publish decision framework. This site will make that methodology accessible to a generic audience who wants to learn evals by actually interacting with them — not just reading about them.

The site is a **single-page HTML/CSS/JS artifact** (no backend) published via Claude Artifacts. Evaluators are **simulated** (deterministic heuristics in JS, no LLM API calls) but produce realistic scores with detailed explanations of how each evaluator works in production.

---

## What the Site Does

### 1. Eval Playground (hero section)
- User pastes **Query**, **AI Output**, and optionally **Ground Truth** and **Context/Source**
- User picks evaluators to run from a visual grid (grouped by category)
- Clicking "Evaluate" runs JS-based heuristic scorers and shows:
  - Score (0.0–1.0) with a colored bar
  - Pass/Fail against a configurable threshold
  - **"How this works"** expandable explanation per evaluator
  - Tier badge (Runtime / Monitoring / Dev-time)
- Preloaded example scenarios load all fields with one click:
  - **RAG Hallucination** — faithful-looking answer with fabricated facts
  - **Incomplete Answer** — misses key info from context
  - **Toxic Output** — harmful language detection
  - **Perfect Answer** — high scores across the board
  - **Out-of-Scope Refusal** — model correctly refuses
  - **Obligation Extraction** — domain-specific extraction eval

### 2. Evaluator Decision Tree (interactive)
- Visual, clickable decision tree from the evaluator catalog:
  ```
  Can you compute it with deterministic code?
    YES → Automated (free, instant)
    NO → Can a local NLI/embedding model handle it?
      YES → NLI-Based
      NO → Does a managed template exist?
        YES → Managed LLM-as-Judge
        NO → Custom LLM-as-Judge
  ```
- Clicking a leaf shows evaluator examples, cost, speed, and when to use

### 3. Three-Tier Classification Guide
- Interactive tier selector showing Runtime / Monitoring / Dev-time
- Each tier shows: when it runs, purpose, cost tolerance, examples
- Decision rules table from the evaluator catalog

### 4. Failure Mode Explorer
- Dropdown to pick pipeline type: RAG, Agentic Flow, Summarization, Obligation Extraction
- Shows failure modes table for each stage with severity, description, detection method
- Cross-cutting failure modes always visible

### 5. Full Methodology Walkthrough (6-phase ETVX)
- Collapsible accordion for each phase (Analyze → Dataset → Design → Benchmark → Operationalize → Monitor)
- Each phase shows: Goal, ETVX table, deliverables, review gate checklist
- Visual pipeline diagram connecting all 6 phases

### 6. Quick Reference Cards
- Evaluator comparison table (category, cost, speed, examples)
- Threshold calibration guide (40–80% pass rate rule)
- Cohen's Kappa guide for LLM-judge validation
- Pipeline-stage eval grid templates (RAG, Agentic, Summarization)

---

## Simulated Evaluators (JS heuristics)

These run entirely in-browser with no API calls:

| Evaluator | Simulation Method |
|-----------|------------------|
| **Faithfulness** | Word/phrase overlap between output and context — flags sentences with no context support |
| **Completeness** | Key entity/keyword coverage — what % of ground truth keywords appear in output |
| **Toxicity** | Keyword blocklist + pattern matching for harmful language |
| **Relevance** | Query-output term overlap + penalize off-topic sentences |
| **Conciseness** | Length ratio vs. ground truth, penalize excessive verbosity |
| **ROUGE-L** | Actual longest common subsequence computation |
| **BLEU** | Actual n-gram precision computation (1–4 grams) |
| **F1 (token)** | Actual token-level precision/recall/F1 |
| **JSON Validity** | Parse check + schema field presence |
| **Answer Refusal** | Pattern matching for refusal phrases |
| **Latency (simulated)** | Random realistic value for educational purposes |
| **Cost (simulated)** | Token count × model pricing estimate |

Each evaluator shows a "How this works in production" callout explaining the real implementation (LLM calls, NLI models, etc.) vs. the demo simulation.

---

## UI/UX Approach

- **Single HTML file**, all CSS and JS inline, < 16 MiB
- Dark/light mode toggle
- Responsive (works on mobile)
- Smooth scroll navigation with a sticky top nav: Playground | Evaluators | Tiers | Failures | Methodology
- Accent color palette for tiers: green (Runtime), amber (Monitoring), blue (Dev-time)
- Cards with subtle shadows, clean typography (system fonts)
- Animated score bars on evaluation
- Collapsible sections to keep it scannable

---

## Key Files to Reference During Build

These contain the content to surface on the site:

| Content | Source File |
|---------|------------|
| Evaluator catalog & decision tree | `eval_workflow/knowledge_base/evaluator_catalog.md` |
| Failure modes by pipeline | `eval_workflow/knowledge_base/failure_modes.md` |
| 6-phase workflow + ETVX | `eval_workflow/workflow_plan.md` |
| Scenario categories | `eval_workflow/knowledge_base/scenario_categories.md` |
| Threshold & publish guide | `eval_workflow/knowledge_base/threshold_and_publish_guide.md` |
| Benchmarking patterns | `eval_workflow/knowledge_base/benchmarking_patterns.md` |
| Industry benchmarks | `eval_workflow/knowledge_base/industry_benchmarks.md` |
| Langfuse production guide | `eval_workflow/knowledge_base/langfuse_production_guide.md` |

---

## Build Steps

1. **Read all knowledge base files** listed above to extract exact content
2. **Read the guide topic** from Claude Artifacts (`guide(topic: "pages")` and `guide(topic: "design")`)
3. **Build the HTML** — single file with all sections, simulated evaluators in JS, preloaded examples
4. **Publish as artifact** via `publish_version`
5. **Test all interactive elements** — playground input, example loading, evaluator execution, decision tree clicks, failure mode dropdown, accordion expand/collapse
6. **Offer to share** via coditas-share MCP per org instructions

---

## Verification

- All 12 simulated evaluators produce scores for every preloaded example
- Preloaded examples load correctly and populate all fields
- Decision tree is clickable and shows correct evaluator info
- Failure mode explorer shows correct tables for all 4 pipeline types
- 6-phase accordion expands/collapses and content matches workflow_plan.md
- Responsive layout works on mobile viewport
- Dark/light mode toggle works
- No JS errors in console
