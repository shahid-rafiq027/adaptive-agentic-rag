# Adaptive and Agentic Retrieval-Augmented Generation

**An Information-, Decision- and Optimization-Theoretic Survey**

**Authors:** Shahid Rafique and Hamas Ali

## About

This repository contains research code and experimental notebooks associated with an ongoing research manuscript on adaptive and agentic Retrieval-Augmented Generation (RAG).

The project investigates information-theoretic retrieval criteria, uncertainty estimation, budget-aware retrieval decisions, and adaptive retrieval strategies.

## Research Status

The manuscript is currently under development and has not yet been published.

## Repository Contents

- `RAG_Survey.ipynb` — Main experimental notebook containing the implementation, experimental procedures, and evaluation.

## Experimental Setup

The preliminary experiments investigate retrieval performance and uncertainty-based routing using three language-model configurations and three question-answering datasets.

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
- Top-3 retrieved contexts for retrieval-augmented evaluation.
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

Semantic entropy achieved a higher AUC than token-level entropy for identifying incorrect answers. Token-level entropy achieved a higher AUC for predicting retrieval benefits.

### 3. Information-Theoretic Analysis

| Metric | Mean |
|---|---:|
| Median MI/EIG ratio | 0.153 |
| Observations with EIG > 2 × MI | 88.4% |
| Negative entropy change | 22.7% |

These results indicate a difference between the estimated Expected Information Gain (EIG) and Mutual Information (MI) under the current experimental configuration.

### 4. Adaptive Retrieval Routing

| Routing Strategy | Mean Routing Gain |
|---|---:|
| Semantic Entropy Routing | 0.037 |
| Token Entropy Routing | 0.039 |

Both uncertainty-based routing strategies showed positive gains relative to the random-routing baseline at matched retrieval rates. These are preliminary results from the current evaluation procedure; the routing metric and baseline calculation should be checked in the notebook before interpreting these values as generalizable performance improvements.

### 5. Model-Level Results

| Model / Run | F1 without Retrieval | F1 with Retrieval |
|---|---:|---:|
| Qwen 2.5 3B (Seed 0) | 0.260 | 0.542 |
| Qwen 2.5 3B (Seed 2) | 0.250 | 0.556 |
| Phi-3.5 Mini (Seed 0) | 0.262 | 0.558 |

## Installation and Execution

**Requirements:**
- Python
- PyTorch
- Hugging Face Transformers
- Sentence Transformers
- Hugging Face Datasets
- scikit-learn
- NumPy
- Pandas

Install the required libraries:

```bash
pip install torch transformers sentence-transformers datasets scikit-learn numpy pandas
```

**Running the notebook:**

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open `RAG_Survey.ipynb` in Google Colab or Jupyter Notebook.
4. Enable a CUDA-compatible GPU.
5. Run the notebook cells in sequence.

The notebook saves experimental outputs and replication summaries to Google Drive, with a local storage fallback when Google Drive is unavailable.

## Reproducibility

The notebook includes the experimental configuration, model settings, dataset processing, and evaluation procedures. A CUDA-compatible GPU is required for the current experimental configuration.

## Limitations

These results represent preliminary findings based on three experimental runs. Further experiments, independent evaluation, statistical validation, and broader model testing are necessary to establish the generalizability of the findings.

## Authors

**Shahid Rafique**  
Superior University, Lahore, Pakistan.

**Hamas Ali**  
Riphah International University, Islamabad, Pakistan.
