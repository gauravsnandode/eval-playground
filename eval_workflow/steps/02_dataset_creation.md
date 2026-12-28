# Step 02: Create Dataset

## Purpose

Create a golden dataset with iterative scenario coverage. The dataset is the
foundation for all evaluation — without a high-quality, scenario-complete
dataset, evaluators produce misleading results.

---

## ETVX

| Element | Detail |
|---------|--------|
| **Entry** | analysis.md (Phase 1), pipeline architecture, existing data |
| **Task** | (a) Find or create initial dataset. (b) Tag with scenarios and difficulty. (c) Run iterative coverage loop until all scenarios are covered. (d) Validate quality. |
| **Validation** | Dataset covers all scenarios from analysis.md. Quality checklist passes. Minimum sample sizes met. Provenance recorded. |
| **Exit** | Golden dataset (JSON), dataset report, `dataset_report.md` |

---

## Task Workflow

```
Start (with analysis.md from Phase 1)
  │
  ▼
Step 1: Find or Create Initial Dataset
  │
  ▼
Step 2: Iterative Scenario Coverage Loop
  │
  ▼
Step 3: Validate Quality
  │
  ▼
Write dataset_report.md + produce golden_dataset.json
  │
  ▼
USER REVIEW → approve dataset
```

---

## Step 1 — Find or Create Initial Dataset

```
Is there a publicly available labelled dataset?
  ├─ YES → Evaluate quality (see Quality Checklist)
  │         ├─ Quality OK → Format conversion → continue
  │         └─ Quality NOT OK → Augment or create synthetic
  └─ NO → Create synthetic dataset
```

> **Dataset sources, quality checklist, and size guidelines** →
> See `knowledge_base/dataset_sources_and_formats.md`

---

## Step 2 — Iterative Scenario Coverage Loop

This is the key process. Run it until all scenarios from analysis.md are covered:

```
1. Create initial sample set of records + scenarios
2. Tag every entry with scenario and difficulty
3. Check: does every scenario category have ≥ min samples?
   ├─ YES → Coverage complete → exit loop
   └─ NO → Identify gaps → augment using:
           - Existing data (reclassify, extract)
           - Perturbation (modify existing queries)
           - Synthetic generation (LLM-generated entries)
           → Return to step 3
```

> **Mandatory scenario categories & min samples** →
> See `knowledge_base/scenario_categories.md`
>
> **Golden dataset JSON format, synthetic generation, human annotation** →
> See `knowledge_base/dataset_sources_and_formats.md`

---

## Step 3 — Validate Quality

Before exiting, validate the dataset meets quality standards:

- [ ] All mandatory scenario categories have ≥ min samples
- [ ] Every entry has: query, scenario tag, difficulty, expected output
- [ ] Format matches the standard golden dataset JSON schema
- [ ] Provenance recorded (source, creation method, date)
- [ ] No duplicate queries
- [ ] Difficulty distribution is reasonable (not all easy or all hard)

---

## dataset_report.md Template

```markdown
# Dataset Report: {use_case_name}

## 1. Summary
- **Total queries**: {n}
- **Source**: {public / synthetic / mixed}
- **Creation date**: {date}
- **Creation method**: {description}

## 2. Scenario Coverage
| Category | Scenario | Count | Min Required | Status |
|----------|----------|-------|--------------|--------|
| Positive | {scenario_name} | {n} | {min} | ✅ / ❌ |
| Negative | ... | ... | ... | ... |
| Governance | ... | ... | ... | ... |
| Edge case | ... | ... | ... | ... |

## 3. Difficulty Distribution
| Difficulty | Count | Percentage |
|------------|-------|------------|
| Easy | {n} | {%} |
| Medium | {n} | {%} |
| Hard | {n} | {%} |

## 4. Provenance
- **Source datasets**: {list of sources used}
- **Synthetic entries**: {count} ({%} of total)
- **Human annotated**: {count} ({%} of total)

## 5. Quality Checks
- [ ] All scenario categories covered
- [ ] No duplicates
- [ ] Format validated
- [ ] Difficulty distribution is balanced
```

---

## Validation Checklist

Before exiting Phase 2, verify:

- [ ] Golden dataset file exists (JSON, standard format)
- [ ] All mandatory scenario categories have ≥ min samples
- [ ] Every entry has query, scenario, difficulty, expected_output
- [ ] Provenance is recorded (source, method, date)
- [ ] No duplicate queries
- [ ] dataset_report.md is written and complete

---

## References

### Knowledge Base (reference material)
- Dataset sources & formats: `knowledge_base/dataset_sources_and_formats.md`
- Scenario categories: `knowledge_base/scenario_categories.md`
- Failure modes (for scenario ideas): `knowledge_base/failure_modes.md`
- Industry benchmarks: `knowledge_base/industry_benchmarks.md`

### Other
- Analysis from Phase 1: `projects/<use_case_name>/evals/analysis.md`
