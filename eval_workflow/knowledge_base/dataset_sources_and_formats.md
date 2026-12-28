# Knowledge Base: Dataset Sources & Formats

> **What this is**: Reference for finding evaluation datasets, quality
> checks, the golden dataset JSON format, and synthetic data generation.
>
> **Used by**: Phase 2 (Create Dataset)

---

## Dataset Sources

### Universal Search Platforms

| Source | URL | Best For |
|--------|-----|----------|
| HuggingFace | huggingface.co/datasets | All tasks — largest collection |
| Papers With Code | paperswithcode.com/datasets | Academic benchmarks with SOTA leaderboards |
| Kaggle | kaggle.com/datasets | Diverse domains, community contributions |

### How to Find Domain-Specific Datasets

Every use case has domain-specific datasets and benchmarks. During Phase 1,
research the specific datasets relevant to your domain:

1. **Search HuggingFace** with your domain keyword (e.g., "legal", "medical", "finance")
2. **Search Papers With Code** for your specific task type (e.g., "question answering", "summarization")
3. **Search Google Scholar** for `"{your domain} benchmark dataset"` to find academic papers
4. **Check domain leaderboards** — most active research areas have public leaderboards
5. If nothing found → generate synthetic data (see below)
6. Even with a public dataset, you'll likely need to augment with
   domain-specific or scenario-specific entries

---

## Dataset Quality Checklist

Before using any dataset, verify:

- [ ] **Semantic alignment**: Ground truth actually answers the question (sample 10)
- [ ] **Annotation type**: Natural language, extractive span, or label?
- [ ] **Coverage**: Covers the document types / scenarios the pipeline handles
- [ ] **Negative cases**: Includes unanswerable / out-of-scope queries
- [ ] **Edge cases**: Covers ambiguous, noisy, or adversarial inputs
- [ ] **Format**: Structured JSON/CSV with clear fields
- [ ] **Size**: ≥50 queries for initial benchmarks, ≥200 for production

### Size Guidelines

| Stage | Min Size | Use |
|-------|----------|-----|
| Initial exploration | 20–50 queries | Quick signal on pipeline quality |
| Dev-time benchmarks | 50–100 queries | Reliable per-metric scores |
| Production baseline | 200+ queries | Statistical significance, per-scenario coverage |

---

## Golden Dataset JSON Format

All golden datasets should follow this standard format:

```json
{
  "metadata": {
    "use_case": "{use_case_name}",
    "source": "{public_dataset_name / synthetic / custom}",
    "creation_date": "{YYYY-MM-DD}",
    "creation_method": "public_dataset | synthetic_llm | human_annotated",
    "total_queries": 200,
    "scenario_coverage": {
      "positive": 80,
      "negative": 40,
      "governance": 40,
      "edge": 40
    },
    "version": "1.0"
  },
  "tests": [
    {
      "id": "test_001",
      "query": "{example input for your use case}",
      "scenario": "positive_single_doc",
      "difficulty": "easy",
      "expected_output": {
        "answer": "{expected output / ground truth}",
        "source_documents": ["{source_file_or_reference}"],
        "source_spans": [
          {
            "file_path": "{source_file_or_reference}",
            "span": [0, 100],
            "text": "{extracted source text}"
          }
        ]
      },
      "tags": ["{tag1}", "{tag2}"]
    }
  ]
}
```

### Required Fields Per Entry

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | string | ✅ | Unique, stable across versions |
| `query` | string | ✅ | The input question/text |
| `scenario` | string | ✅ | From scenario taxonomy |
| `difficulty` | string | ✅ | easy / medium / hard |
| `expected_output` | object | ✅ | Ground truth |
| `tags` | array | Optional | For filtering and analysis |

---

## Synthetic Data Generation

When public datasets don't exist or need augmentation, generate
synthetic data using an LLM.

### Synthetic Generation Prompt

```
You are creating evaluation data for a {use_case} system.

Given this document:
---
{document_text}
---

Generate {n} question-answer pairs for the "{scenario}" scenario.
Scenario description: {scenario_description}

For each pair, provide:
- query, answer, difficulty, scenario, source_span

Output as JSON array.
```

### Quality Control for Synthetic Data

1. Generate with a strong model (GPT-4, Claude 3.5)
2. **Human review at least 20%** of generated pairs
3. Flag entries needing correction
4. Re-generate low-quality entries with revised prompts
5. Track which entries are synthetic vs. human-verified in metadata

---

## Human Annotation

For quality assurance, support human review of eval datasets:

1. Export dataset to JSON
2. Generate an HTML viewer for review (or use a tool like Label Studio)
3. Human reviews at least 20% of generated pairs
4. Flag entries needing correction
5. Track annotation provenance (who reviewed, when)

---

## Iterative Scenario Coverage Loop

The key process for building a complete dataset:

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

See `knowledge_base/scenario_categories.md` for mandatory categories
and minimum sample sizes.

---

## References

- Scenario taxonomy: `knowledge_base/scenario_categories.md`
- Per-use-case datasets: `projects/<use_case_name>/evals/golden_dataset.json`
