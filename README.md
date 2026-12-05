<h1 align="center">📄 Connecting the Dots</h1>

<p align="center">
  <b>Offline PDF intelligence for the Adobe India Hackathon 2025</b><br/>
  Round 1A pulls a clean outline out of any PDF. Round 1B reads a whole stack of PDFs and surfaces the sections a specific person actually needs.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PyMuPDF-PDF_parsing-red?style=flat-square" alt="PyMuPDF" />
  <img src="https://img.shields.io/badge/Sentence--Transformers-MiniLM--L6--v2-orange?style=flat-square" alt="MiniLM" />
  <img src="https://img.shields.io/badge/scikit--learn-TF--IDF-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/Docker-offline_%7C_CPU--only-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

---

## ✨ Highlights

| | Round 1A: *Understand your document* | Round 1B: *Connect what matters* |
|---|---|---|
| **Input** | A folder of PDFs | A collection of PDFs + a **persona** + a **job to be done** |
| **Output** | One JSON per PDF: `title` + `outline[]` of H1/H2/H3 with page numbers | One JSON with ranked sections and the best paragraph from each |
| **Core idea** | Font-size distribution + layout + regex heuristics | YAKE keywords → hybrid **60% semantic / 40% TF-IDF** score → diversity filter |
| **Runs** | Fully offline, CPU only | Fully offline, CPU only, model baked into the image |

**Hackathon constraints met:** no network at runtime · CPU only · models under 1 GB · under 60 s per document.

---

## 🧠 How it works

### Round 1A: outline extraction

```mermaid
flowchart LR
    A[PDF] --> B[PyMuPDF: text spans<br/>+ font size, bbox, page]
    B --> C[Font-size frequency analysis]
    C --> D[Heading candidates]
    D --> E{Validate<br/>length · casing · numbering · position}
    E --> F[Title + H1/H2/H3 JSON]
```

1. Every text span from the first 50 pages is read with its font size, bounding box and page number.
2. The rarer, larger font sizes are mapped to **Title → H1 → H2 → H3**.
3. Because font size alone lies, each candidate is checked against regex patterns (`1.`, `2.1`, …), title-case / all-caps rules, length limits and position on the page.

<details>
<summary>Output format</summary>

```json
{
  "title": "Understanding AI",
  "outline": [
    { "level": "H1", "text": "Introduction", "page": 1 },
    { "level": "H2", "text": "What is AI?", "page": 2 },
    { "level": "H3", "text": "History of AI", "page": 3 }
  ]
}
```
</details>

### Round 1B: persona-driven ranking

```mermaid
flowchart LR
    P[Persona + Job] --> K[YAKE keywords<br/>→ interest profile]
    D[PDF collection] --> S[Section segmentation<br/>same heading engine as 1A]
    K --> R[Hybrid scorer<br/>0.6 × MiniLM cosine<br/>+ 0.4 × TF-IDF]
    S --> R
    R --> V[Diversity filter<br/>spread across documents]
    V --> O[Top-k sections<br/>+ best paragraph each]
```

- **Semantic:** `all-MiniLM-L6-v2` embeddings catch meaning even when the words differ.
- **Lexical:** TF-IDF keeps exact-keyword precision.
- **Diversity:** a two-pass pick stops one document from taking every top slot.
- **Refinement:** inside each winning section, the single most relevant paragraph becomes `refined_text`.

Full write-up: [`approach_explanation.md`](approach_explanation.md)

---

## 🗂️ Project structure

```
.
├── approach_explanation.md      # Methodology for both rounds
├── Challenge_1a/
│   ├── Dockerfile
│   ├── requirements.txt         # PyMuPDF
│   └── run_round1a.py           # OutlineExtractor
└── Challenge_1b/
    ├── Dockerfile               # Downloads NLTK data + caches MiniLM at build time
    ├── preload_models.py
    ├── main_1b.py               # Persona analyzer, section extractor, hybrid scorer
    ├── requirements.txt
    ├── input/my_collection/     # Sample: 9 recipe PDFs (menu-planning test case)
    └── output/results.json      # Sample output
```

---

## 🚀 Quick start

> Requires Docker. Run all commands from the repository root. Folder names are case-sensitive (`Challenge_1a`, `Challenge_1b`).

### Round 1A

```bash
docker build -t solution-1a ./Challenge_1a

# put PDFs in Challenge_1a/input/, results land in Challenge_1a/output/
docker run --rm \
  -v "$(pwd)/Challenge_1a/input:/app/input" \
  -v "$(pwd)/Challenge_1a/output:/app/output" \
  --network none \
  solution-1a
```

### Round 1B

```bash
docker build -t solution-1b ./Challenge_1b

docker run --rm \
  -v "$(pwd)/Challenge_1b/input:/app/input" \
  -v "$(pwd)/Challenge_1b/output:/app/output" \
  --network none \
  solution-1b \
  python main_1b.py \
    --input_dir "/app/input/my_collection/PDFs" \
    --output_path "/app/output/results.json" \
    --persona "Food contractor" \
    --job "Prepare a vegetarian buffet-style dinner menu for a corporate gathering"
```

<details>
<summary>All Round 1B options</summary>

| Flag | Default | What it does |
|---|---|---|
| `--persona` | *required* | Who the reader is |
| `--job` | *required* | What they need to get done |
| `--top_k` | `5` | Sections to return |
| `--semantic_weight` / `--tfidf_weight` | `0.6` / `0.4` | Blend of the two scores |
| `--keyword_limit` | `10` | Keywords kept from YAKE |
| `--yake_top` / `--yake_dedup` | `20` / `0.3` | YAKE candidates and dedup threshold |
| `--max_heading_length` / `--max_heading_words` | `200` / `10` | Heading detection limits |
| `--min_paragraph_length` | `30` | Ignore shorter paragraphs |
| `--custom_prefixes` | – | Extra section prefixes to treat as headings |
| `--model_name` | `/model_files` | Local sentence-transformer path |
| `--tfidf_max_features` | `2000` | TF-IDF vocabulary size |
| `--batch_size` | `16` | Embedding batch size |
</details>

### Without Docker

```bash
pip install -r Challenge_1b/requirements.txt
python Challenge_1a/run_round1a.py --input_dir ./pdfs --output_dir ./out
python Challenge_1b/main_1b.py --input_dir ./pdfs --persona "..." --job "..." --model_name all-MiniLM-L6-v2
```

---

## 🛠️ Tech stack

`PyMuPDF` · `sentence-transformers (all-MiniLM-L6-v2)` · `scikit-learn` · `YAKE` · `NLTK` · `NumPy` · `Docker`

---

<p align="center">Built by <a href="https://github.com/Dazai-Twelve">Rudra Verma</a> for the Adobe India Hackathon 2025</p>
