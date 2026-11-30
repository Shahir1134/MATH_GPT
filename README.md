# MathGPT

### A 10.7M-parameter language model for arithmetic reasoning

**Can a 10.7M-parameter model outperform GPT-3 on arithmetic benchmarks?**

I built MathGPT from scratch using PyTorch and trained it on a free Google Colab NVIDIA T4 GPU.

I evaluated it against OpenAI's published GPT-3 arithmetic benchmark results. On a 300-question sample per task, MathGPT achieved higher exact-match accuracy on **6 out of 10 arithmetic tasks**.

GPT-3 has approximately 175 billion parameters. MathGPT has approximately 10.7 million — roughly **16,000 times fewer parameters**.

This is a task-specific arithmetic result, not a claim of overall superiority to GPT-3.

---
## Benchmark results

![MathGPT vs GPT-3 Arithmetic Benchmark](benchmark-results.png)
## Benchmark results

| Task | MathGPT | GPT-3 |
|---|---:|---:|
| 5-digit addition | **80%** | 9% |
| 4-digit addition | **95%** | 26% |
| 2-digit multiplication | **98%** | 29% |
| 4-digit subtraction | **74%** | 27% |

MathGPT scored higher on 6 of the 10 evaluated tasks, tied on one, and scored lower on three.

**Evaluation details:**
- 300 problems sampled per task.
- Exact-match accuracy used for scoring.
- GPT-3 scores are published few-shot results.
- MathGPT was trained specifically for arithmetic.

The training and evaluation conditions differ, so this is not a controlled comparison of model size alone.

---

## Why this approach?

### 1. Character-level numerical representation

Each digit is represented by its own token.

For example:

`145` → `1`, `4`, `5`

This gives the model a consistent representation of numerical digits.

### 2. Least-significant-digit-first generation

Arithmetic answers are generated in reverse digit order.

For example:

`145 + 278 = 324`

The generated answer is represented as:

`423`

This aligns the generation order with the direction in which elementary addition processes carries.

### 3. Structured arithmetic scratchpads

The model learns intermediate calculation formats rather than only producing final answers.

- Addition and subtraction use reversed answers.
- Multiplication uses partial products followed by the final result.
- Division uses a structured long-division format.

### 4. Randomized training examples

Training problems are generated dynamically instead of relying exclusively on a fixed dataset.

Approximately 14 million training examples were seen throughout the training process.

---

## Model architecture

| Property | Value |
|---|---|
| Model type | Decoder-only Transformer |
| Parameters | ~10.7 million |
| Framework | PyTorch |
| Training hardware | Google Colab NVIDIA T4 |
| Attention | Causal self-attention |
| Positional encoding | Rotary positional embeddings (RoPE) |
| Tokenization | Character-level |
| Training objective | Next-token prediction |

The model was trained from scratch rather than fine-tuned from GPT-2, GPT-3, or another pretrained language model.

---

## Limitations

MathGPT is an experimental arithmetic model, not a general-purpose mathematical assistant.

- Performance varies significantly across arithmetic tasks.
- Three-number bracket problems remain challenging.
- Free-written word problems with unfamiliar phrasing resulted in accuracy around 12–25%.
- The model learned structured arithmetic patterns more reliably than natural-language mathematical reasoning.
- The benchmark uses a 300-question sample per task, rather than the full original evaluation set.

These limitations are part of the research, not something to hide.

---

## Getting started

### Requirements

- Python 3.10+
- PyTorch
- NumPy
- Jupyter Notebook

## Future work

- Improving negative-number arithmetic.
- Increasing the diversity of mathematical problem phrasing.
- Evaluating on the DeepMind Mathematics Dataset.
- Improving generalization to unseen arithmetic problems.
- Investigating more capable mathematical reasoning strategies.

---

## Research motivation

This project explores a simple question:

**How much arithmetic ability can we teach a very small language model through carefully designed representations, training data, and output formats?**

The goal isn't to claim that small models can replace large language models. It's to understand where efficient, specialized models can perform surprisingly well — and where they still fail.

---

## Acknowledgements

- OpenAI for the GPT-3 paper and published arithmetic benchmark results.
- Google Colab for providing access to free T4 GPU compute.
- PyTorch for the deep learning framework.


---

**Built with PyTorch. Trained on a Colab T4. 10.7M parameters.**
