---
title: Synthetic Data Flywheel
emoji: 🔄
colorFrom: green
colorTo: blue
sdk: gradio
sdk_version: 5.9.1
app_file: app.py
pinned: false
license: mit
short_description: Generate→Filter→FineTune loop with quality pipeline
python_version: "3.10"
---

# Synthetic Data Flywheel

Generates synthetic training data, filters it for quality, and fine tunes a small language model.

**Status:** Experiment | **Stack:** Python, Gradio, PyTorch | **Run:** `python app.py`

[Quickstart](#quickstart) · [Benchmarks](#benchmarks-and-evaluation)

## Benchmarks And Evaluation

The evaluation design compares a base model with no fine tuning, real seed data only, unfiltered synthetic data, filtered synthetic data, and a mix of real and filtered synthetic data. Earlier versions of this README reported perplexity and BLEU figures for that comparison. Those figures are hardcoded precomputed values in the demo code and no recorded run or results file is included, so they are not reported here as measured results.

## System Architecture

```
Seed data (5–50 real examples)
    ↓
GPT-4o generates N synthetic examples
    ↓
Quality Filters (3 stages):
  1. Rule-based: length, deduplication, boilerplate → free, O(n)
  2. Perplexity: DistilGPT-2 PPL < 150 → fast, local, no API cost
  3. LLM Judge: GPT-4o-mini score ≥ 3.5/5 → ~$0.001/sample
    ↓
Fine-tune DistilGPT-2 on filtered data
    ↓
Use fine-tuned model to generate better seeds → Repeat
```

## Filter Breakdown

* **Rule based stage**: Rejects duplicates, samples that are too short, and boilerplate text
* **Perplexity stage**: Rejects incoherent or off topic text using a small local model
* **Judge stage**: Scores factual quality and format with a language model judge

## Flywheel Iterations

Each iteration can use the fine tuned model to help generate better seed examples for the next round. Iteration counts and scores are not reported here because no recorded run is included in the repo.

## Key Engineering Decisions

**Three stage filter pipeline**: Each stage has different cost/precision trade offs. Rule based first (free) eliminates obvious garbage. Perplexity second (cheap local model) removes incoherent text. LLM judge last (API cost) provides highest signal rejection.

**LLM Judge rubric**: 4 criterion scoring (accuracy, clarity, helpfulness, format) averaged to overall 1 to 5 score. Threshold 3.5 rejects bottom ~10% while keeping diverse high quality samples.

**Perplexity sweet spot**: High perplexity (>150) = noisy/hallucinated. Very low perplexity (<2) = trivially repeated phrases. Target range: PPL 5 to 80 for informative, coherent text.

**Goodhart's Law mitigation**: Never use synthetic data for evaluation. Hold out real data exclusively for test sets. Cap synthetic to real ratio (~10:1 max).

## Quickstart

```bash
git clone https://github.com/stack-overflow-survivor/synthetic-data-flywheel
cd synthetic-data-flywheel
pip install -r requirements.txt
OPENAI_API_KEY=your_value_here
python app.py
```

## References

* [Self Instruct](https://arxiv.org/abs/2212.10560): Wang et al. 2022
* [Phi 1](https://arxiv.org/abs/2306.11644): Textbooks Are All You Need
* [Constitutional AI](https://arxiv.org/abs/2212.08073): Bai et al. 2022

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
