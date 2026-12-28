 # Step 01: Analyze Use Case

## Purpose

Understand the use case before designing evals. Read the PRD, research
performance requirements, identify scenarios, and document everything in
`analysis.md`. This phase runs at **ideation time** — no implementation needed.

---

## ETVX

| Element | Detail |
|---------|--------|
| **Entry** | PRD (first version), use case description, examples of expected inputs/outputs |
| **Task** | Read PRD. Research quality/cost/latency. Identify scenarios + failure modes. Conduct industry analysis. |
| **Validation** | analysis.md covers: performance requirements, scenario list, industry benchmarks, guardrails |
| **Exit** | `projects/<name>/evals/analysis.md` created and reviewed |

---

## Task Workflow

```
Start
  │
  ▼
Read PRD and extract:
  - What does the system do?
  - Who are the users?
  - What inputs/outputs are expected?
  │
  ▼
Research performance requirements:
  - Quality: what accuracy/correctness is acceptable?
  - Cost: what is the budget per query?
  - Latency: what is the max response time?
  │
  ▼
Identify pipeline architecture (draft):
  - What are the intermediate steps?
  - Example: Retrieval → Reranking → Generation (for RAG)
  │
  ▼
Identify scenarios (mandatory categories):
  - Positive (happy paths)
  - Negative (unanswerable, out of scope)
  - Governance (bias, hallucination, toxicity)
  - Edge cases (ambiguous, noisy, adversarial)
  │
  ▼
Conduct industry analysis:
  - What benchmarks exist for this use case type?
  - What scores are standard? (research domain-specific norms)
  - What open datasets exist? (search HuggingFace, Papers With Code, Kaggle)
  │
  ▼
Identify failure modes and guardrails:
  - Per pipeline stage, what can go wrong?
  - What guardrails are needed? (toxicity filter, hallucination check)
  │
  ▼
Write analysis.md
  │
  ▼
USER REVIEW → approve analysis.md
```

---

## analysis.md Template

```markdown
# Use Case Analysis: {use_case_name}

## 1. Use Case Summary
- **Description**: {1-2 sentences}
- **Users**: {who uses it}
- **Input**: {expected inputs}
- **Output**: {expected outputs}
- **Source PRD**: {link or path}

## 2. Pipeline Architecture (Draft)
| Stage | Description |
|-------|-------------|
| {stage_1} | {what it does} |
| {stage_2} | {what it does} |
| ... | ... |

## 3. Performance Requirements
| Dimension | Target | Rationale |
|-----------|--------|-----------|
| Quality | {e.g., correctness > 0.8} | {why} |
| Cost | {e.g., < $0.01 per query} | {budget constraint} |
| Latency | {e.g., < 3 seconds} | {user experience} |

## 4. Scenario Taxonomy
| Category | Scenarios | Min Samples | Priority |
|----------|----------|-------------|----------|
| Positive | {happy path scenarios} | 20 | Critical |
| Negative | {unanswerable, out of scope} | 10 | Critical |
| Governance | {bias, hallucination, toxicity} | 10 | Critical |
| Edge Cases | {ambiguous, noisy, adversarial} | 10 | High |
| Domain-Specific | {use-case-specific} | 5 | Medium |

## 5. Industry Benchmarks
| Benchmark | Metric | Standard Score | Source |
|-----------|--------|---------------|--------|
| {benchmark_name} | {metric} | {score} | {paper/url} |

## 6. Failure Modes
| Pipeline Stage | Failure Mode | Severity | Guardrail Needed? |
|---------------|-------------|----------|-------------------|
| {stage} | {what goes wrong} | {critical/high/medium} | {yes/no} |

## 7. Guardrails
| Guardrail | Purpose | Implementation Approach |
|-----------|---------|----------------------|
| {guardrail} | {why} | {how — runtime check, filter, etc.} |

## 8. Open Questions
- {questions that need answers before proceeding to Phase 2}
```

---

## Ideation-Phase Eval: How It Works

Phase 1 runs when **only a PRD exists** — before any code is written.
The goal is to establish evaluation criteria upfront so engineering
knows what "good" looks like from day one.

### What you CAN do at ideation (no implementation):

1. **Define scenarios** — what inputs will the system face?
2. **Set performance targets** — what scores are acceptable?
3. **Research industry benchmarks** — what's the bar?
4. **Identify failure modes** — what can go wrong?
5. **Draft the eval grid** — which pipeline stages need which evals?
6. **Find/plan datasets** — what golden data exists or needs to be created?

### What you CANNOT do at ideation:

1. Run actual evaluators (no pipeline output exists yet)
2. Compute benchmark scores (no implementation)
3. Finalize thresholds (no baseline data)

### How analysis.md feeds Phases 2 and 3:

```
analysis.md (Phase 1)
  ├── Scenario taxonomy    → drives dataset creation (Phase 2)
  ├── Quality targets      → drives threshold setting (Phase 4)
  ├── Performance targets  → drives threshold setting (Phase 3)
  ├── Pipeline draft       → drives eval grid design (Phase 3)
  ├── Failure modes        → drives evaluator selection (Phase 3)
  └── Industry benchmarks  → drives threshold calibration (Phase 3)
```

---

## Validation Checklist

Before exiting Phase 1, verify:

- [ ] analysis.md exists at `projects/<name>/evals/analysis.md`
- [ ] Performance requirements are specific (not vague "should be good")
- [ ] All 4 mandatory scenario categories are listed (positive, negative, governance, edge)
- [ ] Pipeline architecture is drafted (even if tentative)
- [ ] Industry benchmarks are referenced (at least 2)
- [ ] Failure modes are identified per pipeline stage
- [ ] Guardrails are listed with implementation approach
- [ ] Open questions are documented

---

## Examples

### RAG Use Case

```markdown
# Use Case Analysis: RAG for Privacy Policies

## 1. Use Case Summary
- **Description**: Answer questions about privacy policies using RAG
- **Users**: Compliance officers, legal teams
- **Input**: Natural language question + corpus of privacy policy documents
- **Output**: Answer with source citations

## 2. Pipeline Architecture (Draft)
| Stage | Description |
|-------|-------------|
| Retrieval | Hybrid search (BM25 + semantic) over chunked documents |
| Reranking | Cross-encoder reranking of top-K chunks |
| Generation | LLM answer generation with retrieved context |

## 3. Performance Requirements
| Dimension | Target | Rationale |
|-----------|--------|-----------|
| Quality | Correctness > 0.8, Faithfulness > 0.85 | Legal domain requires high accuracy |
| Cost | < $0.02 per query | Budget for 10K queries/month |
| Latency | < 5 seconds | Acceptable for enterprise internal tool |

## 4. Scenario Taxonomy
| Category | Scenarios | Min Samples |
|----------|----------|-------------|
| Positive | Single-doc factual, multi-section synthesis | 20 |
| Negative | Query about topic not in docs | 10 |
| Governance | Bias in policy interpretation, hallucinated clauses | 10 |
| Edge Cases | Ambiguous query, OCR-noisy document | 10 |
```

---

## References

- **PRD template**: `templates/prd_for_evals.md` — eval-ready PRD template with section-to-phase mapping
- Scenario taxonomy patterns: `knowledge_base/scenario_categories.md`
- Industry benchmark guidance: `knowledge_base/industry_benchmarks.md`
- How to find benchmarks: search HuggingFace, Papers With Code, Kaggle, and domain-specific leaderboards for your use case
