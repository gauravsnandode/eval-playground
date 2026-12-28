# Step 05: Operationalize

## Purpose

Set up production-grade observability using the evals designed in Phase 3
and thresholds finalized in Phase 4. This phase bridges the gap between
"we have benchmarks" and "evals are running in production."

---

## ETVX

| Element | Detail |
|---------|--------|
| **Entry** | Finalized eval classification + thresholds (Phase 4), implementation code |
| **Task** | (a) Implement formula-based evals as scores in code. (b) Set up LLM-as-judge evals in Langfuse (via UI or CLI). (c) Upload golden dataset to Langfuse. (d) Create dashboards. (e) Configure alerting. (f) Update docs. |
| **Validation** | Runtime evals blocking bad responses. Monitoring evals in dashboards. Alerts firing. Docs current. |
| **Exit** | Production evals live, dashboards set up, alerting configured, `operations.md` |

---

## Langfuse CLI

The [Langfuse CLI](https://langfuse.com/docs/api-and-data-platform/features/cli)
wraps the full Langfuse API. Use it for any operationalization task directly
from the terminal. It is especially useful when working from Cursor or
other AI coding agents — the agent can manage Langfuse without leaving
the editor.

### Install & Run

```bash
# Run directly (no install needed)
npx langfuse-cli api <resource> <action>

# Or install globally
npm install -g langfuse-cli
```

### Common Operationalization Commands

```bash
# --- Datasets ---
# List existing datasets
npx langfuse-cli api datasets list

# Create a dataset for the use case
npx langfuse-cli api datasets create --name "{use_case_name}_golden_v1"

# Upload a dataset item
npx langfuse-cli api dataset-items create \
  --dataset-name "{use_case_name}_golden_v1" \
  --input '{"query": "..."}' \
  --expected-output '{"answer": "..."}'

# --- Prompts (evaluator templates) ---
# List evaluator prompts
npx langfuse-cli api prompts list

# Create or update an evaluator prompt
npx langfuse-cli api prompts create \
  --name "faithfulness-judge" \
  --prompt "You are evaluating whether..."

# --- Scores ---
# List scores for a trace
npx langfuse-cli api scores list --trace-id <trace_id>

# --- Traces ---
# Pull recent traces for inspection
npx langfuse-cli api traces list --limit 5

# --- Metrics ---
# Check daily metrics
npx langfuse-cli api metrics daily
```

### When to Use CLI vs. UI vs. SDK

| Task | CLI | UI | SDK |
|------|-----|-----|-----|
| Quick lookups (traces, scores) | ✅ Fastest | OK | Overkill |
| Create/manage datasets | ✅ Scriptable | ✅ Visual | ✅ Programmatic |
| Configure managed evaluators | ✅ Scriptable | ✅ Visual setup | ❌ |
| Push scores from app code | ❌ | ❌ | ✅ Only option |
| Batch operations / CI/CD | ✅ Best | ❌ | ✅ Also good |
| Sync prompts across envs | ✅ Best | ❌ Manual | ✅ Also good |

> **Tip**: Let your Cursor agent use the CLI to manage Langfuse for you.
> It can create datasets, pull traces, update prompts, and more without
> leaving the editor. See [Langfuse Agent Skills](https://github.com/langfuse/skills).

---

## Task Workflow

```
Start (with thresholds from Phase 4)
  │
  ▼
Step 1: Implement formula-based evals as scores in application code
  │
  ▼
Step 2: Set up LLM-as-judge evals in Langfuse (via UI or CLI)
  │
  ▼
Step 3: Upload golden dataset to Langfuse (via CLI or SDK)
  │
  ▼
Step 4: Create Langfuse dashboards
  │
  ▼
Step 5: Configure alerting rules
  │
  ▼
Step 6: Update documentation (Confluence, developer instructions)
  │
  ▼
Write operations.md
  │
  ▼
USER REVIEW → confirm everything is working
```

---

## Implementation Mapping

Use the three-tier classification from Phase 3 to determine where
each eval goes. The mapping, code examples, and Langfuse setup
are documented in the knowledge base:

> **Tier-to-implementation mapping, formula-based scores in code, LLM-as-judge in Langfuse** →
> See `knowledge_base/langfuse_production_guide.md`

---

## Dashboard & Alerting Setup

> **Required dashboards, dashboard views, alerting rules** →
> See `knowledge_base/langfuse_production_guide.md` § "Dashboard Setup" and "Alerting Configuration"

---

## Documentation Deliverables

Phase 5 requires these documents to be created/updated:

| Document | Content | Audience |
|----------|---------|----------|
| `operations.md` | What's deployed, where, how to check | Eval team |
| Confluence page | Use case eval overview, dashboard links | Stakeholders |
| Developer instructions | How to add new evals, modify thresholds, use CLI | Engineering |
| Runbook | What to do when alerts fire | On-call |

---

## operations.md Template

> **Full operations.md template** →
> See `knowledge_base/langfuse_production_guide.md` § "operations.md Template"

---

## Validation Checklist

Before exiting Phase 5, verify:

- [ ] All runtime-blocking evals are implemented and active
- [ ] Runtime evals actually block bad responses (test with known-bad input)
- [ ] Monitoring evals appear in Langfuse dashboards
- [ ] Langfuse managed evaluators configured (via UI or CLI)
- [ ] Golden dataset uploaded to Langfuse (via CLI or SDK)
- [ ] Langfuse dashboards are created and accessible
- [ ] Alerting rules are configured and tested
- [ ] Formula-based scores are being pushed to Langfuse
- [ ] operations.md is written and complete
- [ ] Confluence documentation is updated
- [ ] Developer instructions are current (including CLI usage)
- [ ] Runbook exists for critical alerts

---

## References

### Knowledge Base (reference material)
- Langfuse production guide: `knowledge_base/langfuse_production_guide.md`
- Evaluator catalog: `knowledge_base/evaluator_catalog.md`
- Threshold & publish guide: `knowledge_base/threshold_and_publish_guide.md`

### External
- Langfuse docs: https://langfuse.com/docs
- **Langfuse CLI**: https://langfuse.com/docs/api-and-data-platform/features/cli
- **Langfuse CLI GitHub**: https://github.com/langfuse/langfuse-cli
- **Langfuse Agent Skills**: https://github.com/langfuse/skills
- Threshold config: from Phase 4 results
