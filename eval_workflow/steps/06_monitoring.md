# Step 06: Monitoring & Drift Detection

## Purpose

Monitor production performance and detect model drift. This phase has
no final exit — it repeats continuously after deployment.

---

## ETVX

| Element | Detail |
|---------|--------|
| **Entry** | Production evals live (Phase 5), golden dataset, finalized thresholds |
| **Task** | (a) Monitor live traces. (b) Periodically rerun golden dataset for drift. (c) Review alerts. (d) Triage issues. |
| **Validation** | Dashboards show expected patterns. Rerun scores within thresholds. No unexplained drift. |
| **Exit** | Ongoing — no final exit. This phase repeats. |

---

## Task Workflow

```
Phase 6 is a continuous loop:

┌─────────────────────────────────────────────┐
│                                             │
│  Monitor Dashboards                         │
│       │                                     │
│       ▼                                     │
│  Any alerts firing?                         │
│    ├─ YES → Triage → Fix → Re-benchmark     │
│    └─ NO → Continue monitoring              │
│       │                                     │
│       ▼                                     │
│  Drift detection schedule triggered?        │
│    ├─ YES → Rerun golden dataset            │
│    │         → Compare against thresholds   │
│    │         → Drift? → Triage → Fix        │
│    └─ NO → Continue monitoring              │
│       │                                     │
│       └─────────── Loop ────────────────────┘
```

---

## Drift Detection

### What Is Model Drift?

Model drift occurs when pipeline performance degrades over time. In AI systems,
this is typically **model drift** (LLM behavior changes) rather than data drift.

Common causes:
- LLM provider updates model weights
- Prompt effectiveness degrades with model updates
- New document types that don't match training patterns
- Configuration changes (chunking, embedding, retrieval params)

### Detection Process & Script

> **Drift detection process, schedule, script pattern, and report format** →
> See `knowledge_base/langfuse_production_guide.md` § "Drift Detection Pattern"

---

## Customer Deployment Eval SOP

When deploying to a new customer environment:

### Step 1: Initial Benchmark

Benchmark using one of:
- **Standard golden dataset** — shared benchmark across all deployments
- **Customer data + ecosystem** — customer-specific benchmark

### Step 2: Resolve the Delta

If scores differ from baseline:

| Cause | Symptoms | Fix |
|-------|----------|-----|
| **Data variance** | Different document types, formats | Create custom dataset, fix config |
| **Config errors** | Wrong model, parameters | Fix configuration |
| **LLM/Infra issues** | Different LLM version, latency | Prompt changes, model swaps |

### Step 3: Update Customer Benchmarks

After resolving delta:
1. Create customer-specific golden dataset
2. Run full benchmark → establish customer baseline
3. Set customer-specific thresholds (may differ from default)
4. Document in customer's `benchmarks.md`

### Step 4: Ongoing Monitoring

Apply the same drift detection process for each customer:
- Periodic golden dataset reruns
- Customer-specific dashboards
- Customer-specific alerting

---

## Alert Triage Process

When monitoring alerts fire:

```
Alert Received
  │
  ▼
Is it a real issue? (not a false positive)
  ├─ NO → Update alert rules to reduce noise
  └─ YES
      │
      ▼
  What type of issue?
    ├─ Single bad response → Log, investigate query
    ├─ Pattern of failures → Root cause analysis
    └─ Threshold breach (monitoring) → Investigate trend
        │
        ▼
  Root cause analysis:
    ├─ Data issue → Fix data, re-ingest
    ├─ Model issue → Adjust prompts, swap model
    ├─ Config issue → Fix config, redeploy
    └─ Unknown → Escalate, deeper investigation
        │
        ▼
  Fix applied → Re-benchmark (Phase 4 reuse) → Verify fix
```

---

## Validation Checklist (Periodic)

During each monitoring cycle, verify:

- [ ] Dashboards are showing data (not stale)
- [ ] No unacknowledged alerts
- [ ] Drift detection ran on schedule
- [ ] Golden dataset rerun scores are within thresholds
- [ ] Any drift is triaged and action plan exists
- [ ] Customer-specific benchmarks are current (if applicable)
- [ ] Documentation is up to date

---

## References

### Knowledge Base (reference material)
- Langfuse production guide: `knowledge_base/langfuse_production_guide.md`
- Benchmarking patterns: `knowledge_base/benchmarking_patterns.md`

### Steps
- Phase 4 (Benchmarking): `steps/04_benchmarking.md` — reuse for drift reruns
- Phase 5 (Operationalize): `steps/05_operationalize.md` — dashboard setup

### Other
- Langfuse docs: https://langfuse.com/docs
