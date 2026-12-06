# 📄 Adobe Hackathon — Connecting the Dots (PDF Intelligence)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyMuPDF](https://img.shields.io/badge/PyMuPDF-00599C?style=for-the-badge)
![HuggingFace](https://img.shields.io/badge/all--MiniLM--L6--v2-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

Offline, CPU-only (`<1GB` footprint, `<60s` per document) PDF intelligence pipeline built for **Round 1A (Structural Outline Extraction)** and **Round 1B (Persona-Driven Content Relevance)**.

---

## 🧠 Two-Stage Intelligence Architecture

```mermaid
flowchart TD
    PDF["Input PDF (capped at 50 pages)"] --> R1A["Challenge 1A: OutlineExtractor (run_round1a.py)"]
    R1A -->|"Span font size frequency + bbox + regex heuristics"| JSON1A["JSON Outline: title + H1 / H2 / H3 + page"]

    PDF --> R1B["Challenge 1B: AdaptiveSectionExtractor (main_1b.py)"]
    PERS["Persona + Job Description"] --> YAKE["ConfigurablePersonaAnalyzer (YAKE + NLTK Lemmatizer)"]

    R1B -->|"Section Text Blocks"| SCORE["Hybrid Relevance Scorer"]
    YAKE -->|"Weighted Interest Profile"| SCORE

    SCORE -->|"60% Weight"| SEM["Semantic Similarity (all-MiniLM-L6-v2)"]
    SCORE -->|"40% Weight"| LEX["Lexical Similarity (TF-IDF Cosine)"]
    SEM & LEX --> OUT1B["Ranked Top Sections + Keyphrases (results.json)"]
```

---

## 📊 Key Design Details

- **Challenge 1A (`Challenge_1a/run_round1a.py`):** Extracts span-level font sizes and bounding boxes via `fitz` (PyMuPDF), clusters descending font frequencies into `TITLE`, `H1`, `H2`, and `H3`, and validates headings via numbered regex (`^\d+(\.\d+)*`), uppercase, and title-case heuristics.
- **Challenge 1B (`Challenge_1b/main_1b.py`):** Extracts persona/job keywords with **YAKE** + **NLTK** (`punkt`, `stopwords`, `wordnet`), segments sections by vertical block order, and scores each section with a **60% SentenceTransformer (`all-MiniLM-L6-v2`) / 40% TF-IDF** hybrid blend.
- **Dockerized Execution:** Separate `Dockerfile` and `preload_models.py` for offline model caching.

```bash
# Build & run Round 1A
cd Challenge_1a && docker build -t adobe-1a .

# Build & run Round 1B
cd Challenge_1b && docker build -t adobe-1b .
```