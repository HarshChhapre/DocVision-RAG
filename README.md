
# DocVision-RAG

### Visual Document Intelligence using Multimodal Retrieval-Augmented Generation

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![ColPali](https://img.shields.io/badge/ColPali-Visual_Retrieval-8B5CF6?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_Database-orange?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-Multimodal_AI-4285F4?style=flat-square)

## Overview

DocVision-RAG is a research-oriented multimodal Retrieval-Augmented Generation (RAG) system designed for intelligent question answering over visually rich PDF documents.

Unlike conventional text-based RAG pipelines, DocVision-RAG retrieves document pages using visual multi-vector embeddings, preserving information contained in tables, charts, diagrams, images and complex document layouts.

The system integrates ColPali visual embeddings, ChromaDB, MaxSim late-interaction retrieval and Gemini-based multimodal answer generation.

## Key Features

- Multi-PDF document processing
- Page-level visual document retrieval
- ColPali patch-level multi-vector embeddings
- Persistent vector storage using ChromaDB
- MaxSim late-interaction scoring
- Two-stage candidate retrieval and re-ranking
- Exhaustive MaxSim retrieval
- Multimodal answer generation using Gemini
- Interactive Streamlit interface
- Comparative evaluation against OCR-based retrieval methods
- Retrieval accuracy, latency and statistical analysis

## System Architecture

![System Architecture](screenshot/visualDoc_Architecture.png)

### Processing Pipeline

1. Upload PDF documents.
2. Convert PDF pages into images.
3. Generate visual embeddings using ColPali.
4. Store pooled embeddings in ChromaDB and retain full patch-level representations.
5. Encode the user's question.
6. Retrieve relevant pages using MaxSim late-interaction scoring.
7. Pass retrieved page images to Gemini.
8. Generate a context-aware answer.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Deep Learning | PyTorch |
| Visual Embeddings | ColPali v1.2 |
| Vector Database | ChromaDB |
| Retrieval | MaxSim, Cosine Similarity |
| Answer Generation | Google Gemini API |
| User Interface | Streamlit |
| Document Processing | PDF2Image, Poppler, PyMuPDF |
| OCR | Tesseract |
| Text Retrieval Baselines | BM25, Sentence Transformers, RRF |
| Data Analysis | NumPy, Pandas, SciPy |
| Development Environment | Google Colab, Jupyter |

## Experimental Evaluation

The system was evaluated on a benchmark consisting of:

- 3 PDF documents
- 521 document pages
- 30 evaluation questions
- Multiple content types, including charts, tables, diagrams, maps and text

### System Performance

| Metric | Recorded Result |
|---|---:|
| Recall@1 | 86.67% |
| Recall@3 | 96.67% |
| Recall@5 | 96.67% |
| Recall@10 | 100% |
| MRR@10 | 0.9103 |
| nDCG@5 | 0.9210 |
| Final Answer Accuracy | 90.00% |

### Comparative Retrieval Evaluation

| Retrieval Method | Recall@1 | Recall@5 | Recall@10 |
|---|---:|---:|---:|
| ColPali + MaxSim | **86.67%** | **96.67%** | **100%** |
| OCR + BM25 | 76.67% | 93.33% | 96.67% |
| OCR + Dense | 36.67% | 93.33% | 96.67% |
| OCR + Hybrid | 46.67% | 93.33% | 100% |

### Retrieval Strategy Ablation

| Retrieval Strategy | Recall@1 | Search Latency |
|---|---:|---:|
| Mean-Pooled Cosine | 36.67% | 6.2 ms |
| Two-Stage MaxSim (20 candidates) | 83.33% | 20.2 ms |
| Two-Stage MaxSim (50 candidates) | 83.33% | 53.1 ms |
| Exhaustive MaxSim | 86.67% | 319.8 ms |

The recorded results demonstrate the effectiveness of patch-level visual retrieval on the selected benchmark.

Search latency excludes query encoding and answer generation. The improvement over BM25 was not statistically significant at the 5% level.

Answer accuracy was determined using a combination of automated judging and manual corrections.

Detailed experimental records are available in the [results directory](results/).

## Application Screenshots

### User Interface

![Application Interface](screenshot/visual_doc_UI.png)

### Document Upload

![Document Upload](screenshot/visualDoc_upload.png)

### Question Answering

![Question Answering](screenshot/visualDoc_prompt_output.png)

## Repository Structure

```text
DocVision-RAG/
├── app/
├── data/
│   └── qa_set.json
├── docs/
├── evaluation/
│   ├── Evaluation1_System_Evaluation_final.ipynb
│   ├── Evaluation2_OCR_vs_ColPali.ipynb
│   └── eval_config.json
├── notebooks/
│   ├── 01_Runner.ipynb
│   ├── 02_Phase2_Embedding.ipynb
│   └── 03_Phase3_RAG_Assistant.ipynb
├── results/
├── screenshot/
├── .gitignore
└── README.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/HarshChhapre/DocVision-RAG.git
cd DocVision-RAG
```

The current implementation is notebook-based and was developed primarily for Google Colab.

### Prerequisites

- Google Colab or a compatible Jupyter environment
- GPU runtime recommended for visual embedding generation
- Gemini API key
- Access to the ColPali model
- PDF documents for indexing
- Poppler and Tesseract system dependencies

### Execution Order

1. Open `notebooks/01_Runner.ipynb`.
2. Review and configure the document and storage paths.
3. Execute `notebooks/02_Phase2_Embedding.ipynb`.
4. Execute `notebooks/03_Phase3_RAG_Assistant.ipynb`.
5. Run the system evaluation notebook.
6. Run the OCR comparison notebook after preparing the required evaluation artifacts.

Configure API credentials securely in your runtime environment. Never commit API keys to GitHub.

## Research Contributions

- Integration of visual multi-vector retrieval into a document question-answering pipeline.
- Comparative analysis of visual and OCR-based retrieval approaches.
- Evaluation of retrieval accuracy across different document content types.
- Analysis of retrieval efficiency and accuracy trade-offs.
- Experimental evaluation of pooled, two-stage and exhaustive retrieval strategies.

## Limitations

- The evaluation benchmark contains a limited number of questions and documents.
- Visual embedding generation is computationally expensive.
- Answer generation depends on an external Gemini API.
- Notebook execution requires environment-specific configuration.
- Some evaluation artifacts and source documents must be regenerated or supplied separately.
- The repository is not yet a fully reproducible standalone application.

## Future Improvements

- Modular standalone Python implementation
- Expanded evaluation benchmark
- Independent human evaluation
- Optimized visual embedding storage
- Improved retrieval scalability
- Automated testing and dependency management
- Deployment-ready application architecture

## Project Status

The research implementation and recorded experimental evaluation are available.

Repository restructuring, independent runtime verification and reproducibility improvements are ongoing.

## Acknowledgements

This project was developed as a collaborative academic research project.

The implementation builds upon existing research in Retrieval-Augmented Generation, ColPali visual document retrieval and ColBERT-style late-interaction scoring.

## References

- [ColPali: Efficient Document Retrieval with Vision Language Models](https://arxiv.org/abs/2407.01449)
- [ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction](https://arxiv.org/abs/2004.12832)
- [ColPali Engine](https://github.com/illuin-tech/colpali)
- [ChromaDB](https://github.com/chroma-core/chroma)
- [Google Gemini API](https://ai.google.dev/)
- [Streamlit](https://streamlit.io/)

---

**DocVision-RAG — Visual Document Intelligence and Multimodal Retrieval**
