<div align="center">

# 🧠 SmartRAG

**100% Offline-First Multimodal Document Question Answering System**

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.35%2B-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_Store-7C3AED?style=for-the-badge)](https://www.trychroma.com/)
[![PyMuPDF](https://img.shields.io/badge/PyMuPDF-PDF_%26_Figures-0284C7?style=for-the-badge)](https://pymupdf.readthedocs.io/)
[![RapidOCR](https://img.shields.io/badge/RapidOCR-Offline_ONNX-059669?style=for-the-badge)](https://github.com/RapidAI/RapidOCR)

[Overview](#project-overview) • [Features](#key-features) • [Screenshots](#screenshots-and-demo) • [Architecture](#system-architecture) • [Installation](#installation-and-setup) • [Usage](#usage-guide)

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Screenshots and Demo](#screenshots-and-demo)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [How It Works](#how-it-works)
- [Installation and Setup](#installation-and-setup)
- [Usage Guide](#usage-guide)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Project Overview

**SmartRAG** is a local-first Retrieval-Augmented Generation (RAG) application built in Python that answers questions over both **unstructured text documents** and **embedded visual diagrams/charts**.

### Why It Was Built
- **Limitations of Keyword Search (`Ctrl+F`)**: Exact-match searches miss conceptual synonyms and multi-page context.
- **Privacy & Cost of Cloud LLMs**: Sending sensitive study notes, research documents, or internal records to external APIs introduces data leakage risks and recurring token costs.
- **Blind Spots in Text-Only RAG**: Standard RAG pipelines discard embedded charts, plots, and architecture diagrams.

SmartRAG solves these problems by running **100% locally and offline by default**—using local embeddings, local BM25 lexical indexing, local RapidOCR diagram parsing, and a deterministic grounded answer synthesizer—while offering optional connectors for **Google Gemini**, **OpenAI**, and **local Ollama** models. It is designed for students, researchers, and developers who want verifiable, citation-backed answers from their own files.

---

## Key Features

### 🔒 Offline-First & Multi-Provider Synthesis
- **100% Offline Local Mode (Default)**: Runs completely on local CPU with zero internet calls and zero API keys required.
- **Optional LLM Backends**: Hot-swap from the sidebar to **Google Gemini** (`gemini-2.5-flash`, `gemini-1.5-flash`, `gemini-2.0-flash`), **OpenAI** (`gpt-4o-mini`, `gpt-4o`), or **Local Ollama** (`llama3.2` or custom model).

### 🖼️ Multimodal Diagram & Chart Awareness
- **Automatic Figure Extraction**: Extracts embedded images, charts, plots, and diagrams from PDFs (`fitz`/PyMuPDF) and Word documents (`.docx`).
- **Local OCR & Vision Indexing**: Uses **RapidOCR (ONNX)** locally on CPU (or Gemini Vision when configured) to extract labels, axes, and text from diagrams into searchable visual chunks.
- **Inline Visual Citations**: Displays referenced figures and charts directly inside the chat response.

### ⚡ Hybrid Search & Reciprocal Rank Fusion (RRF)
- **Dense Semantic Search**: Persistent **ChromaDB** collection using `all-MiniLM-L6-v2` embeddings with cosine similarity (`hnsw:space: cosine`).
- **Sparse Keyword Search**: In-memory **BM25Okapi** inverted index (`rank-bm25`) for exact terms, acronyms, and identifiers.
- **RRF Re-Ranking**: Merges dense and sparse candidate lists using Reciprocal Rank Fusion (`k = 60`).

### 📚 Multi-Format Ingestion & Interactive Dashboard
- **Supported Formats**: `.pdf`, `.docx`, `.txt`, `.md`, `.log`, `.csv`, `.tsv`, `.xlsx`, `.xls`, and standalone images (`.png`, `.jpg`, `.jpeg`, `.webp`, `.bmp`).
- **Interactive Tabs**:
  - **Chat & Q&A**: Conversational history, quick-prompt buttons, inline figures, and expandable source citation cards with page numbers and match scores.
  - **Extracted Visuals Gallery**: Grid view of all extracted figures with source document, page number, and OCR captions.
  - **Chunk Inspector**: Inspect up to 50 indexed chunks with full JSON metadata and raw text content.

---

## Screenshots and Demo

| Chat & Grounded Q&A with Page Citations | Extracted Visuals Gallery (RapidOCR) |
| :---: | :---: |
| ![Chat & Q&A](report_assets/fig4_3_chat_qa.png) | ![Visuals Gallery](report_assets/fig4_2_visuals_gallery.png) |

| Knowledge Base & Chunk Inspector |
| :---: |
| ![Chunk Inspector](report_assets/fig4_1_chunk_inspector.png) |

---

## Technology Stack

| Category | Technologies & Libraries |
| :--- | :--- |
| **Language** | Python 3.11+ |
| **Frontend / UI** | Streamlit (`>=1.35.0`), Custom HTML/CSS |
| **Document Parsing** | PyMuPDF (`>=1.24.0`), `pypdf` (`>=4.0.0`), `python-docx` (`>=1.1.0`), `pandas` (`>=2.0.0`) |
| **Visual / OCR Processing** | RapidOCR (`rapidocr_onnxruntime`, optional/local ONNX), Pillow (`>=10.0.0`) |
| **Vector Store & Embeddings** | ChromaDB (`>=0.5.0`), Sentence-Transformers (`all-MiniLM-L6-v2`, `>=3.0.0`) |
| **Lexical Search & Fusion** | `rank-bm25` (`BM25Okapi`, `>=0.2.2`), Reciprocal Rank Fusion (`k=60`) |
| **Optional LLM Connectors** | `google-genai` (`>=0.1.0`), OpenAI API, Local Ollama (`http://localhost:11434`) |
| **Configuration & Testing** | `python-dotenv` (`>=1.0.0`), `test_smartrag.py` |

---

## System Architecture

```mermaid
flowchart LR
    U[Uploaded Files<br/>PDF, DOCX, TXT, CSV, XLSX, Images] --> DL[DocumentLoader<br/>PyMuPDF, pypdf, docx, pandas]
    U --> VE[VisualExtractor<br/>PyMuPDF + RapidOCR / Vision]
    DL --> RC[RecursiveChunker<br/>Overlap & Metadata]
    RC --> VS[(ChromaDB<br/>all-MiniLM-L6-v2)]
    VE --> VS
    VS --> HR[HybridRetriever<br/>Dense + BM25Okapi + RRF]
    Q[User Query] --> HR
    HR --> GEN[LLMGenerator<br/>Offline Grounded / Gemini / OpenAI / Ollama]
    GEN --> UI[Streamlit UI<br/>Answer + Inline Figures + Citations]
```

### Component Communication Summary
1. **`app.py`** manages the Streamlit UI, session state, sidebar settings, and file uploads, delegating all pipeline calls to **`SmartRAGEngine`** (`core/rag_engine.py`).
2. **`SmartRAGEngine.ingest_file`** runs `DocumentLoader` for text and `VisualExtractor` for embedded images, splits text with `RecursiveChunker`, stores all chunks in **`VectorStore`** (`ChromaDB`), and refreshes **`HybridRetriever`**'s `BM25Okapi` index.
3. **`SmartRAGEngine.ask`** retrieves top-$K$ chunks via `HybridRetriever` (dense cosine search + sparse BM25 merged with RRF) and passes them to **`LLMGenerator`** (`core/generator.py`) to produce the final answer, source citations, and visual figure paths.

---

## How It Works

1. **Ingestion**: Uploaded documents are parsed page-by-page (`DocumentLoader`) while embedded images are extracted to `data/extracted_images/` (`VisualExtractor`).
2. **OCR & Visual Captioning**: Each extracted image is scanned locally with RapidOCR (or Gemini Vision if an API key is active) to index diagram labels and text.
3. **Recursive Chunking**: Text pages are segmented into overlapping chunks (`RecursiveChunker`) preserving `source`, `page`, and `chunk_id` metadata.
4. **Dual Indexing**: Chunks are embedded into `data/chroma_db/` using `all-MiniLM-L6-v2` and indexed in memory with `BM25Okapi`.
5. **Hybrid Retrieval & Grounded Answer**: Queries run both dense vector search and sparse BM25 search, merge rankings via RRF, and synthesize a cited response with matching diagrams rendered inline.

---

## Installation and Setup

### Prerequisites
- Python **3.11+** installed and added to `PATH`
- `pip` package manager

### 1. Clone the Repository
```bash
git clone https://github.com/prasannapbhurke/SmartRAG.git
cd SmartRAG
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```
> *Note: For 100% offline diagram OCR, ensure `rapidocr-onnxruntime` is installed in your Python environment if not already present.*

### 3. Configure Environment Variables (Optional)
Copy `.env.example` to `.env` if you plan to use optional cloud or Ollama backends:
```bash
cp .env.example .env
```

### 4. Run the Application
Using Streamlit directly:
```bash
streamlit run app.py
```
Or on Windows using the included launch scripts:
```bat
run.bat
```
or in PowerShell:
```powershell
.\run.ps1
```
The dashboard opens at `http://localhost:8501`.

### 5. Run Verification Test
```bash
python test_smartrag.py
```

---

## Usage Guide

1. **Select Operating Mode**: In the left sidebar, keep **Offline Local Mode (No API Required)** for local execution, or switch to Gemini, OpenAI, or Ollama.
2. **Upload Documents**: Drag and drop PDF, DOCX, TXT, MD, CSV, XLSX, or image files under **Document Ingestion**.
3. **Tune Parameters (Optional)**: Expand **Advanced RAG Parameters** to adjust chunk size, chunk overlap, Top-$K$ chunks, hybrid search toggle, and diagram extraction toggle.
4. **Index**: Click **Process & Index Documents** and wait for the progress bar to complete.
5. **Query & Inspect**:
   - Ask questions in the **Chat & Q&A** tab (or click a starter prompt) to view grounded answers, inline figures, and expandable citations.
   - Browse all extracted figures in the **Extracted Visuals Gallery** tab.
   - Inspect raw indexed chunks and metadata in the **Chunk Inspector** tab.

---

## Project Structure

```text
SmartRAG/
├── app.py                               # Streamlit web UI & session orchestration
├── config.py                            # Directory paths, defaults, and env loading
├── requirements.txt                     # Python package dependencies
├── .env.example                         # Optional API key environment template
├── .gitignore                           # Git ignore rules
├── run.bat                              # Windows batch launcher
├── run.ps1                              # Windows PowerShell launcher
├── test_smartrag.py                     # End-to-end pipeline verification script
├── generate_smartrag_report.py          # Academic project report PDF generator
├── SmartRAG_Intelligent_Document_Question_Answering_System_Project_Report.pdf
├── README.md                            # Project documentation
├── core/
│   ├── __init__.py
│   ├── chunker.py                       # Recursive text splitter with overlap
│   ├── document_loader.py               # PDF, DOCX, TXT/MD, CSV, XLSX, image loader
│   ├── generator.py                     # Offline synthesizer & Gemini/OpenAI/Ollama connectors
│   ├── hybrid_retriever.py              # ChromaDB dense + BM25 sparse + RRF fusion
│   ├── rag_engine.py                    # Central SmartRAGEngine coordinator
│   ├── vector_store.py                  # Persistent ChromaDB wrapper
│   └── visual_extractor.py              # Embedded diagram extraction & RapidOCR/Vision
├── data/                                # Runtime ChromaDB store & extracted images (gitignored)
└── report_assets/                       # Architecture diagram & UI screenshots
```

---

## Configuration

### Environment Variables (`.env`)

| Variable | Purpose | Default |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | Optional API key for Google Gemini LLM & Vision | `""` |
| `OPENAI_API_KEY` | Optional API key for OpenAI GPT models | `""` |
| `OLLAMA_BASE_URL` | Base URL for a local Ollama server | `http://localhost:11434` |

### Default RAG Settings (`config.py`)

| Constant | Value | Description |
| :--- | :--- | :--- |
| `DEFAULT_EMBEDDING_MODEL` | `all-MiniLM-L6-v2` | SentenceTransformer embedding model |
| `DEFAULT_CHUNK_SIZE` | `2000` | Default character chunk size |
| `DEFAULT_CHUNK_OVERLAP` | `300` | Default overlap between consecutive chunks |
| `DEFAULT_TOP_K` | `5` | Default number of retrieved chunks per query |

---

## Future Improvements

- Add a `pytest` suite covering edge cases across all file formats and retrieval modes.
- Support quantized local GGUF models (`llama.cpp`) for richer offline conversational synthesis.
- Add incremental document deletion without clearing the entire knowledge base.
- Improve table structure preservation for multi-page spreadsheets and complex PDFs.

---

## Contributing

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes (`git commit -m "Add your feature"`).
4. Push to the branch (`git push origin feature/your-feature`).
5. Open a Pull Request.

---

## License

No `LICENSE` file is currently included in this repository. All rights reserved by the author unless a license is added.

---

## Author

**Prasanna Bhurke**  
GitHub: [@prasannapbhurke](https://github.com/prasannapbhurke)  
Email: prasannapbhurke@gmail.com
