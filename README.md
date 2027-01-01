# Adaptive and Agentic Retrieval-Augmented Generation

**An Information-, Decision- and Optimization-Theoretic Survey**

**Author:** Shahid Rafique

## About

This repository contains research code, experimental notebooks, and supporting results for an ongoing research manuscript on adaptive and agentic Retrieval-Augmented Generation (RAG).

The project explores information-theoretic retrieval criteria, uncertainty estimation, budget-aware retrieval decisions, and adaptive retrieval strategies.

## Research Status

The manuscript is currently under development and has not yet been published.

## Repository Contents

- `RAG_Survey.ipynb` — Main experimental notebook containing the implementation and evaluation procedures.
- `results/` — Experimental outputs, individual model results, and replication summaries.

## Experimental Setup

The preliminary experiments investigate retrieval performance and uncertainty-based routing using three language models and three question-answering datasets.

**Language Models:**

- Qwen 2.5 3B Instruct (seeds: 0 and 2).
- Microsoft Phi-3.5 Mini Instruct (seed: 0).

**Datasets:**

- SQuAD
- HotpotQA
- TriviaQA

**Experimental Configuration:**

- 150 questions per dataset in each experimental run.
- 450 questions evaluated per run.
- Three experimental runs.
- 1,350 total question-run evaluations.
- Sentence Transformers (`all-MiniLM-L6-v2`) for dense retrieval.
- Top-3 retrieved contexts for the retrieval-augmented evaluation.
- 10 sampled answers per configuration for uncertainty estimation.
- Three smoothing parameters: α = 0.1, 0.5, and 1.0.

## Preliminary Experimental Results

The preliminary experiments show an improvement in average answer quality when retrieval is incorporated into the generation process.

### 1. Retrieval Performance

| Metric | Mean |
|---|---:|
| F1 without retrieval | 0.257 |
| F1 with retrieval | 0.552 |
| Absolute F1 improvement | +0.295 |
| Questions improved | 45.2% |
| Questions negatively affected | 10.2% |

### 2. Uncertainty Estimation

| Metric | Mean |
|---|---:|
| Semantic Entropy AUC (wrong-answer prediction) | 0.816 |
| Token Entropy AUC (wrong-answer prediction) | 0.787 |
| Semantic Entropy AUC (retrieval-benefit prediction) | 0.607 |
| Token Entropy AUC (retrieval-benefit prediction) | 0.638 |

Semantic entropy achieved higher AUC than token-level entropy for identifying incorrect answers across the three experimental runs.

### 3. Information-Theoretic Analysis

| Metric | Mean |
|---|---:|
| Median MI/EIG ratio | 0.153 |
| Observations with EIG > 2 × MI | 88.4% |
| Negative entropy change | 22.7% |

These findings indicate a substantial difference between the estimated Expected Information Gain (EIG) and Mutual Information (MI) under the current experimental configuration.

### 4. Adaptive Retrieval Routing

| Routing Strategy | Mean Routing Gain |
|---|---:|
| Semantic Entropy Routing | 0.037 |
| Token Entropy Routing | 0.039 |

Both uncertainty-based routing strategies achieved positive gains relative to the random-routing baseline at matched retrieval rates.

### 5. Model-Level Results

| Model / Run | F1 without Retrieval | F1 with Retrieval |
|---|---:|---:|
| Qwen 2.5 3B (Seed 0) | 0.260 | 0.542 |
| Qwen 2.5 3B (Seed 2) | 0.250 | 0.556 |
| Phi-3.5 Mini (Seed 0) | 0.262 | 0.558 |

## Reproducibility

The experiments are implemented using the following technologies:

- Python
- PyTorch
- Hugging Face Transformers
- Sentence Transformers
- Hugging Face Datasets
- scikit-learn
- NumPy
- Pandas

A CUDA-compatible GPU is required to run the current experimental configuration.

The notebook saves experimental outputs and replication summaries to Google Drive, with a local storage fallback when Google Drive is unavailable.

## Limitations

These results represent preliminary findings based on three experimental runs. Further experiments, independent evaluation, statistical validation, and broader model testing are necessary to establish the generalizability of the findings.

## Author

**Shahid Rafique**

Superior University, Lahore, Pakistan.
