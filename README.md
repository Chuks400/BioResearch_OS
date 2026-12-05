# BioResearch OS — Self-Reflective Retrieval-Augmented Generation for Biomedical Research

BioResearch OS is an AI-powered research platform designed to explore how large language models can improve biomedical question answering through evidence retrieval, self-reflection and response evaluation.

Traditional Retrieval-Augmented Generation (RAG) systems retrieve external information to support generated responses. However, retrieved information may not always be relevant or sufficient to answer a question accurately.

BioResearch OS explores an alternative approach based on the Self-RAG framework, allowing the system to determine when retrieval is necessary, evaluate retrieved evidence and select responses based on their supporting information.

The project combines a hybrid retrieval engine, large language model integration and an interactive research interface to provide a more transparent biomedical question-answering experience.

**Academic Project:** Software Engineering | 2025–2026

**Authors:** Bala Muhammad Abubakar and Chukwu John Okike

**Supervisor:** Yuchen Zhang

## Project Objectives

- Explore the application of Self-RAG in biomedical research.
- Improve evidence retrieval through hybrid search techniques.
- Evaluate the relevance and factual support of retrieved information.
- Investigate the effectiveness of self-reflective language models.
- Compare heuristic and large language model approaches.
- Develop an interactive platform for evidence-based biomedical question answering.
- Evaluate system performance using an established biomedical dataset.

## Key Features

- Self-reflective retrieval and response generation.
- Adaptive evidence retrieval.
- Hybrid BM25 and vector-based retrieval.
- Evidence relevance and factual support assessment.
- Weighted critique scoring.
- Interactive research workspace.
- CPU-based heuristic inference.
- GPU-accelerated Self-RAG inference.
- Biomedical question-answering evaluation.
- REST API integration.
- Visualization of retrieved evidence and critique results.

## System Architecture

BioResearch OS consists of several interconnected components that support information retrieval, response generation and evaluation.

### 1. Hybrid Retrieval Engine

The retrieval engine combines two complementary approaches:

- **BM25:** Retrieves passages based on lexical relevance and keyword matching.
- **Blake2b Hash Projection:** Represents text using lightweight numerical vectors for similarity comparison.

The retrieval scores are combined using the following weights:

| Retrieval Method | Weight |
|---|---:|
| BM25 | 35% |
| Vector similarity | 65% |

This approach provides a lightweight alternative to retrieval systems that require trained embedding models or dedicated GPU resources.

### 2. Self-Reflective Generation

The system implements the Self-RAG framework introduced by Asai et al. (2024).

Unlike conventional retrieval-based systems, Self-RAG uses reflection tokens to determine whether external evidence should be retrieved and to assess the quality of generated responses.

The pipeline supports:

- Retrieval decisions.
- Evidence relevance assessment.
- Factual support evaluation.
- Response quality assessment.
- Selection of the best-supported candidate response.

### 3. Inference Backends

BioResearch OS supports two interchangeable inference backends.

| Backend | Description |
|---|---|
| Heuristic Backend | Lightweight CPU-based implementation for development, testing and baseline evaluation |
| Hugging Face Backend | Self-RAG LLaMA-2 7B model for GPU-based inference |

The heuristic backend provides an accessible environment for testing the research pipeline without requiring specialized hardware.

The Hugging Face backend supports inference using the pretrained Self-RAG model.

### 4. Research Platform

The frontend is built using Next.js 15 and React, providing an interactive environment for biomedical research.

Users can submit questions, inspect retrieved evidence, examine critique scores and review generated responses.

A Python REST bridge connects the frontend to the underlying research pipeline.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python, JavaScript, TypeScript |
| Artificial Intelligence | Self-RAG, LLaMA-2 7B, Hugging Face |
| Information Retrieval | BM25, Blake2b, Cosine Similarity |
| Frontend | Next.js 15, React |
| State Management | Zustand |
| Backend | Python, REST API |
| Demonstration | Gradio |
| Model Optimization | 4-bit NF4 Quantization |
| Domain Adaptation | LoRA |
| Dataset | PubMedQA |

## Dataset

The project uses **PubMedQA**, a biomedical question-answering dataset introduced by Jin et al. (2019).

The experimental corpus is based on the PQA-L subset, containing 1,000 expert-labelled biomedical question-answering examples.

Each example includes:

- A biomedical research question.
- Context extracted from a PubMed article abstract.
- An expert-assigned answer label: yes, no or maybe.

Dataset source: [PubMedQA](https://pubmedqa.github.io/)

The project also provides a small technical sample corpus for testing the retrieval and inference pipeline.

### Pretrained Model

The GPU inference backend uses the following model:

[Self-RAG LLaMA-2 7B](https://huggingface.co/selfrag/selfrag_llama2_7b)

The model checkpoint is downloaded separately at runtime and is not distributed with the source archive.

## Project Structure

| Directory or File | Description |
|---|---|
| `configs/` | System configuration |
| `data/` | Corpus files, retrieval indexes and dataset attribution |
| `retrieval/` | Indexing, vector representation and hybrid retrieval |
| `model/` | Inference backends, reflection tokens and critique scoring |
| `evaluation/` | Performance evaluation and comparison |
| `demo/` | Gradio demonstration and REST API bridge |
| `domain_adaptation/` | Biomedical corpus preparation and optional LoRA fine-tuning |
| `scripts/` | Environment verification |
| `platform/` | Next.js research platform |
| `results/` | Experimental evaluation outputs |
| `report_assets/` | Research diagrams and screenshots |
| `deliverables/` | Academic project documentation |
| `requirements.txt` | Python dependencies |
| `gpu-deps.txt` | Additional GPU dependencies |
| `CITATION.cff` | Academic citation metadata |
| `.zenodo.json` | Research archive metadata |

Some directories and research materials are available only in the original project repository and are excluded from the scholarly source archive.

## Installation and Usage

### 1. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 2. Verify the Environment

```bash
python scripts/check_environment.py
```

### 3. Run a CPU-Based Demonstration

The included technical sample index allows users to test the system without downloading the full biomedical dataset.

```bash
python -m model.inference --backend heuristic --index data/sample_index.json --query "What does Self-RAG decide before retrieval?"
```

### 4. Prepare the Biomedical Dataset

Obtain PubMedQA under its applicable terms and generate the biomedical corpus and retrieval index.

```bash
python -m domain_adaptation.build_domain_index --output-corpus data/pubmedqa_corpus.jsonl --output-index data/pubmedqa_index.json --max-examples 1000
```

### 5. Run Biomedical Question Answering

```bash
python -m model.inference --backend heuristic --index data/pubmedqa_index.json --query "Do mitochondria play a role in programmed cell death?"
```

## GPU-Based Inference

The Self-RAG 7B backend requires a compatible NVIDIA GPU. The original experiment was conducted using an NVIDIA A40 through RunPod.

Install the additional dependencies:

```bash
python -m pip install -r gpu-deps.txt
```

Run the Self-RAG model:

```bash
python -m model.inference --backend hf --index data/pubmedqa_index.json --query "Do mitochondria play a role in programmed cell death?"
```

The backend downloads the pretrained model and applies 4-bit NF4 quantization by default to reduce GPU memory requirements.

## Launch the Research Platform

Start the Python REST bridge from the project root:

```bash
python demo/server.py
```

The backend runs at:

http://127.0.0.1:7862

In a separate terminal, start the Next.js frontend:

```bash
cd platform
npm install
npm run dev
```

Access the research platform at:

http://localhost:3000

### Gradio Demonstration

A lightweight alternative interface is also available:

```bash
python -m demo.app
```

Open:

http://localhost:7861

## Experimental Evaluation

The project compares the heuristic backend with the pretrained Self-RAG 7B model using biomedical question-answering examples.

The evaluation framework supports:

- Label accuracy.
- Exact match.
- Token-level F1-score.
- Inference latency.
- Backend performance comparison.

### Run the Heuristic Evaluation

```bash
python -m evaluation.evaluate --backend heuristic --index data/pubmedqa_index.json --dataset pubmedqa --limit 10 --label-mode --output results/my_heuristic_run.json
```

### Run the Self-RAG Evaluation

```bash
python -m evaluation.evaluate --backend hf --index data/pubmedqa_index.json --dataset pubmedqa --limit 10 --label-mode --output results/hf_label_10.json
```

## Experimental Results

The following results were recorded during the original experimental evaluation.

| Backend | Evaluation Metric | Result |
|---|---|---:|
| Heuristic Backend | Label accuracy | 0% |
| Self-RAG 7B | Label accuracy | 20% |
| Heuristic Backend | Pipeline latency | Less than 1 second |
| Self-RAG 7B | Per-query latency | Approximately 53 seconds |

The accuracy evaluation was conducted on a limited subset of 10 PubMedQA examples.

Although the Self-RAG backend achieved higher label accuracy than the heuristic baseline in this experiment, the small evaluation sample and low absolute accuracy highlight the need for further research and model improvement.

Label accuracy was selected as the primary metric because differences in response length and formatting can make token-level F1 comparisons difficult to interpret.

## Key Engineering Decisions

### Lightweight Vector Representation

Blake2b hash projection provides a computationally inexpensive method for representing text without requiring a trained embedding encoder.

This enables retrieval experiments on standard computers. However, hash-based representations do not provide the same contextual semantic understanding as trained language-model embeddings.

### Hybrid Retrieval

Combining lexical retrieval and vector similarity allows the project to investigate different approaches to identifying relevant biomedical evidence.

### Modular Inference Architecture

The separation of heuristic and Hugging Face backends allows researchers to compare different inference approaches without redesigning the entire application.

### REST API Integration

A dedicated Python REST bridge provides structured JSON responses to the Next.js frontend, separating the research pipeline from the user interface.

## Potential Applications

- Biomedical literature exploration.
- AI-assisted academic research.
- Evidence retrieval and analysis.
- Retrieval-Augmented Generation research.
- Biomedical natural language processing.
- Large language model evaluation.
- Explainable AI research.
- Domain-specific question-answering experiments.

## Research Limitations

BioResearch OS is an academic research prototype and is not intended for clinical diagnosis, treatment recommendations or medical decision-making.

The system's performance depends on the quality of retrieved evidence, the capabilities of the language model and the characteristics of the evaluation dataset.

The original evaluation was conducted on a limited number of examples. Further experiments using larger and independent datasets are necessary to establish generalizability.

Self-reflection and evidence retrieval can support response evaluation but do not guarantee factual correctness or eliminate hallucinations.

The platform's outputs should always be independently verified before being used in biomedical research or professional settings.

## Future Development

Potential directions for further research include:

- Domain-specific biomedical embedding models.
- Expanded PubMedQA evaluation.
- Integration with additional biomedical literature sources.
- Improved evidence ranking.
- Biomedical model fine-tuning.
- Multilingual biomedical question answering.
- Reduced inference latency.
- Enhanced citation verification.
- Improved hallucination detection.
- More comprehensive factual accuracy evaluation.

## Source Availability and Reproducibility

The scholarly source archive contains the original project software and technical sample data.

Third-party biomedical datasets, pretrained model weights, coursework deliverables, screenshots and derived evaluation outputs are excluded from the archive where separate redistribution rights may apply.

Researchers can obtain the original dataset and model independently and reproduce the experimental pipeline using the provided scripts.

Additional dataset attribution and licensing information is available in `data/DATA_SOURCES.md`.

## Academic References

1. Asai, A., Wu, Z., Wang, Y., Sil, A., & Hajishirzi, H. (2024). **Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection.** International Conference on Learning Representations (ICLR).

   https://openreview.net/forum?id=hSyW5go0v8

2. Jin, Q., Dhingra, B., Liu, Z., Cohen, W. W., & Lu, X. (2019). **PubMedQA: A Dataset for Biomedical Research Question Answering.** Proceedings of EMNLP-IJCNLP 2019.

   https://aclanthology.org/D19-1259

## Authors

**Bala Muhammad Abubakar**

**Chukwu John Okike**

Developed as an academic Software Engineering project exploring self-reflective artificial intelligence, biomedical information retrieval and evidence-supported question answering.

**Supervisor:** Yuchen Zhang

## Citation

Researchers referencing BioResearch OS are encouraged to use the citation metadata provided in `CITATION.cff` or cite the archived software publication through its registered DOI.

## Copyright and License

Copyright © Bala Muhammad Abubakar and Chukwu John Okike.

**All Rights Reserved.**

The original BioResearch OS software is publicly accessible for scholarly reference and academic citation. No open-source license is granted.

Third-party models, datasets, frameworks and dependencies remain subject to their respective licensing terms.

See the `LICENSE` file for further information.
