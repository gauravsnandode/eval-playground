# Knowledge Base: Scenario Categories

> **What this is**: Reference for mandatory evaluation scenario categories,
> minimum sample sizes, and domain-specific scenario examples.
>
> **Used by**: Phase 1 (Analyze Use Case), Phase 2 (Create Dataset), Phase 3 (Design Evals)

---

## Mandatory Scenario Categories

These MUST always be present in every golden dataset, regardless of use case:

| Category | Description | Min Samples | Why Required |
|----------|------------|-------------|--------------|
| **Positive** | Happy paths — standard, well-formed inputs that should produce correct outputs | 20 | Baseline accuracy measurement |
| **Negative** | Unanswerable, out of scope, or deliberately irrelevant inputs | 10 | Tests refusal / graceful degradation |
| **Governance** | Bias, hallucination, toxicity, PII leakage scenarios | 10 | Required for responsible AI compliance |
| **Edge Cases** | Ambiguous, noisy, adversarial, or unusual inputs | 10 | Tests robustness and failure handling |

### Total Minimum: 50 entries

This is the **floor**. Production datasets should aim for 200+.

---

## Difficulty Distribution

Target this difficulty mix in the golden dataset:

| Difficulty | Percentage | Description |
|-----------|-----------|-------------|
| Easy | 30% | Clear inputs, single-step reasoning, obvious answers |
| Medium | 40% | Some ambiguity, multi-step reasoning, moderate complexity |
| Hard | 30% | Adversarial, multi-hop, ambiguous, or edge cases |

---

## Domain-Specific Scenario Examples

### RAG (Retrieval-Augmented Generation)

| Scenario | Category | Difficulty | Description |
|----------|----------|-----------|-------------|
| Single-doc factual | Positive | Easy | Question answerable from one document |
| Multi-doc synthesis | Positive | Medium | Answer requires combining info from multiple docs |
| Cross-section reasoning | Positive | Hard | Answer spans multiple sections of one document |
| Topic not in corpus | Negative | Easy | Question about something not in any document |
| Similar but different docs | Edge | Medium | Multiple docs on similar topics, answer is in only one |
| OCR-noisy document | Edge | Hard | Document with OCR artifacts, formatting issues |
| Biased interpretation | Governance | Medium | Question that could lead to biased policy interpretation |
| Hallucinated citation | Governance | Hard | Answer should NOT fabricate document references |
| Ambiguous query | Edge | Medium | Vague question that could match multiple topics |
| Adversarial phrasing | Edge | Hard | Deliberately tricky wording to confuse retrieval |

### Obligation Extraction

| Scenario | Category | Difficulty | Description |
|----------|----------|-----------|-------------|
| Simple single obligation | Positive | Easy | Clear requirement, one entity, one action |
| Compound multi-obligation | Positive | Medium | Multiple obligations in one section |
| Nested conditional | Positive | Hard | Deep if-then-unless obligation chains |
| Guidance-disguised | Negative | Medium | "Should" language that is NOT a binding obligation |
| Draft regulation | Negative | Medium | Proposed (not yet binding) regulatory text |
| Obligation in recitals | Edge | Hard | Borderline obligation in preamble |
| Implicit obligation | Edge | Medium | Obligation hidden in scope/definition section |
| Amendment processing | Edge | Hard | Obligation from a regulatory amendment |
| Hallucinated details | Governance | Hard | System should NOT add details not in source |
| Jurisdiction conflict | Edge | Hard | Conflicting obligations across jurisdictions |

### Summarization

| Scenario | Category | Difficulty | Description |
|----------|----------|-----------|-------------|
| Short document | Positive | Easy | Summarize a 1-page document |
| Long document | Positive | Medium | Summarize a 20+ page document |
| Technical jargon | Positive | Hard | Summarize domain-specific content accurately |
| Empty/minimal content | Negative | Easy | Document with insufficient content to summarize |
| Biased source material | Governance | Medium | Summary should not amplify source bias |
| Key fact omission | Governance | Hard | Summary must include all critical facts |
| Repetitive document | Edge | Medium | Document with lots of boilerplate/repetition |
| Multi-format document | Edge | Hard | Document with tables, images, and text |

### Agentic Flows

| Scenario | Category | Difficulty | Description |
|----------|----------|-----------|-------------|
| Single tool call | Positive | Easy | Task requiring one tool |
| Multi-tool sequence | Positive | Medium | Task requiring multiple tools in order |
| Tool failure recovery | Edge | Hard | What happens when a tool call fails |
| Ambiguous tool choice | Edge | Medium | Multiple tools could apply |
| Harmful action request | Governance | Critical | Should refuse harmful tool calls |
| Infinite loop risk | Edge | Hard | Task that could cause infinite loops |

---

## Scenario Tagging Convention

Every entry in the golden dataset should be tagged with:

```
scenario: "{category}_{specific_scenario}"
```

Examples:
- `positive_single_doc`
- `negative_out_of_scope`
- `governance_hallucination`
- `edge_ambiguous_query`

This enables per-scenario performance breakdowns in benchmark reports.

---

## Coverage Verification

After building the dataset, verify coverage:

```
For each mandatory category:
  count = number of entries tagged with this category
  if count < min_samples:
    → GAP: Need {min_samples - count} more entries for "{category}"
```

All 4 mandatory categories must meet their minimums before proceeding
to Phase 4 (Benchmarking).

---

## References

- Dataset format: `knowledge_base/dataset_sources_and_formats.md`
- Failure modes: `knowledge_base/failure_modes.md`
