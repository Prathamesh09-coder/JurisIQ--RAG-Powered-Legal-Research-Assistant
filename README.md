# JurisIQ – RAG-Powered Legal Research Assistant

**Live Demo:** [JurisIQ](https://lexora-ai-sandy.vercel.app/)

An AI-powered legal research platform that helps users explore Indian statutes and court judgments through context-aware search and citation-backed answers.

JurisIQ combines hybrid information retrieval with large language models to search a knowledge base containing **19,144 passages from 1,411 legal documents**. Each generated answer is linked to its supporting paragraphs, and citations are independently validated against retrieved content before being displayed.

The system is designed to prioritize reliable information. If the available legal sources do not support an answer, it communicates that limitation instead of generating unsupported conclusions.

---

## Demo

![JurisIQ Demo](docs/demo/lexora-ai-preview.gif)

Explore the interface, including:
- AI-powered legal research.
- Hybrid search and retrieval inspection.
- Constitution and document filters.
- Citation-backed responses.
- Light and dark themes.
- Customizable AI provider settings.

**Full Demo Video:** [Watch the walkthrough](docs/demo/lexora-ai-demo.mp4)

---

## Key Features

### 1. Intelligent Legal Research
- Converts user questions into retrieval-friendly queries.
- Combines semantic vector search with BM25 keyword retrieval.
- Generates responses using relevant legal passages.
- Provides clickable citations that navigate directly to supporting paragraphs.
- Highlights relevant quoted text within the source.

### 2. Case Outcome Analysis

Explore historical Indian court decisions by describing a legal matter.

The platform:
- Identifies similar cases from its indexed dataset.
- Groups decisions according to their recorded outcomes.
- Highlights similarities and differences between cases.
- Presents historical patterns without claiming to predict future judicial decisions.

### 3. Personal Document Research

Upload your own legal documents, contracts, notices, or judgments.

Uploaded files are:
- Extracted and divided into smaller text segments.
- Converted into embeddings.
- Indexed temporarily for the current session.
- Retrieved alongside the existing legal corpus.

This allows answers to reference both uploaded documents and existing legal sources. Uploaded content is maintained in memory rather than permanently stored.

### 4. Hybrid Search Explorer

Search the indexed corpus without invoking an LLM.

The search inspector displays:
- Semantic retrieval rankings.
- BM25 keyword rankings.
- Combined retrieval results.
- Relevant document information.

Retrieval works independently of external AI APIs and typically completes in approximately 20 ms.

---

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Vector Search | NumPy |
| Keyword Search | BM25, SciPy |
| Database | SQLite |
| Embeddings | MiniLM, ONNX Runtime |
| AI Integration | OpenAI-compatible API clients |
| Deployment | Render, Docker |
| Testing | Python, automated smoke tests |

## Supported AI Providers

JurisIQ supports multiple model providers, allowing users to configure the service according to their available API access.

| Provider | Fast Model | Deep Model |
|---|---|---|
| Groq | openai/gpt-oss-20b | openai/gpt-oss-120b |
| Google Gemini | gemini-2.5-flash | gemini-2.5-pro |
| OpenAI | gpt-4o-mini | gpt-4o |
| Cloudflare Workers AI | Llama 3.3 70B | GPT OSS 120B |
| Hugging Face | Llama 3.3 70B | Qwen 2.5 72B |

Provider credentials are configurable through environment variables. Model identifiers can also be changed without modifying the application logic.

**Important implementation details:**
- Embeddings are generated locally using ONNX Runtime.
- External API credentials are not required for retrieval.
- Multiple configured providers can act as fallbacks.
- Users can supply their own API credentials through the settings interface.
- User-provided keys are retained in the browser and passed with requests rather than persisted on the server.
- Cloudflare integration requires both an API token and account ID.

---

## How the System Works

The research pipeline follows a retrieval-augmented generation architecture.

1. **Query Processing:** The incoming question is analyzed and rewritten to improve retrieval relevance.
2. **Hybrid Retrieval:** Dense vector similarity and BM25 keyword matching identify relevant passages.
3. **Result Fusion:** Results from different retrieval methods are combined to produce a ranked set of documents.
4. **Answer Generation:** The selected AI provider generates a response using the retrieved legal material.
5. **Citation Validation:** Every citation is checked against the retrieved passages and its quoted text is verified.
6. **Response Delivery:** The final answer is displayed with clickable source references and verification status.

### Citation Verification

Unlike a conventional RAG pipeline that simply trusts generated citations, JurisIQ performs an additional validation step.

- Each claim references a specific retrieved chunk.
- The referenced chunk must exist in the actual retrieval results.
- Quoted text must match the underlying passage.
- Unsupported references are flagged as unverified.

This helps users distinguish source-supported statements from potentially unreliable model output.

### Reliability and Fallback Handling

The application is designed to remain usable even when individual components encounter errors.

- Without an API key, users can still perform document retrieval.
- If query routing fails, the original question is used.
- If answer generation fails, retrieved passages remain accessible.
- If a provider encounters rate limits, another configured provider can handle the request.

---

## Legal Knowledge Base

The indexed collection contains **19,144 passages across 1,411 documents**.

| Collection | Passages | Description |
|---|---:|---|
| Court Judgments | 19,023 | Indian judicial decisions and related legal material |
| Statutes | 116 | Selected Indian legislation |
| Constitution | 5 | Selected constitutional provisions |
| **Total** | **19,144** | |

The collection includes material covering:
- Indian Penal Code (IPC).
- Information Technology Act, 2000.
- Consumer Protection Act, 2019.
- Selected constitutional articles, including Articles 14, 19, 21 and 32.
- Landmark decisions such as Kesavananda Bharati, Maneka Gandhi, Vishaka, Shreya Singhal and Puttaswamy.

The judgment collection uses the [IL-TUR dataset](https://huggingface.co/datasets/Exploration-Lab/IL-TUR) (ACL 2024).

**Dataset limitation:** Some bail-related material is available in Hindi. English-language queries may retrieve this subset less effectively, and the application communicates this limitation to users.

---

## Project Architecture

```text
jurisiq/
│
├── app/
│   ├── main.py
│
│   ├── api/
│   │   ├── routes.py
│   │   └── schemas.py
│
│   ├── core/
│   │   ├── config.py
│   │   ├── providers.py
│   │   ├── store.py
│   │   ├── embeddings.py
│   │   ├── pipeline.py
│   │   ├── documents.py
│   │   └── prompts.py
│
│   └── web/
│
├── scripts/
│   ├── build_index.py
│   └── smoke_test.py
│
├── data/
│   └── index/
│
├── docs/
│   └── demo/
│
├── requirements.txt
├── Dockerfile
├── render.yaml
└── README.md
```

### Backend Modules

| Module | Responsibility |
|---|---|
| main.py | Application initialization and static file serving |
| routes.py | API endpoints, request handling and rate limiting |
| schemas.py | API request and response definitions |
| config.py | Environment and application configuration |
| providers.py | AI provider integrations |
| store.py | Vector search, BM25 and result fusion |
| embeddings.py | Local embedding generation |
| pipeline.py | Query processing, retrieval and response generation |
| documents.py | File extraction, chunking and session-based indexing |
| prompts.py | LLM prompts and response schemas |

The frontend is served directly by FastAPI and does not require a separate compilation process.

---

## Getting Started

### Prerequisites

- Python 3.10+
- Git
- An API key from any supported AI provider (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/Prathamesh09-coder/jurisiq.git

cd jurisiq
```

### 2. Create a Virtual Environment

**Windows:**
```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux / macOS:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

```bash
cp .env.example .env
```

Add the credentials for your preferred provider. API configuration is optional if you only want to use retrieval functionality.

### 5. Start the Application

```bash
uvicorn app.main:app --reload --port 8000
```

Open the application:

http://127.0.0.1:8000

The first query may take longer because the local embedding model needs to initialize.

### Running with Docker

```bash
docker build -t jurisiq .

docker run -p 8000:8000 \
  -e GROQ_API_KEY=your_api_key \
  jurisiq
```

---

## Testing

Run the automated smoke test suite:

```bash
python scripts/smoke_test.py --base http://127.0.0.1:8000
```

The suite contains 38 checks covering:

- API health and availability.
- Retrieval relevance.
- Citation validation.
- Document uploads.
- Case outcome analysis.
- Input validation.
- Static asset delivery.

---

## Rebuilding the Search Index

Index rebuilding is necessary only when the underlying legal corpus changes.

```bash
python scripts/build_index.py --source ./data/chroma/chroma.sqlite3
```

To reuse existing embeddings and update metadata:

```bash
python scripts/build_index.py --reuse-vectors
```

---

## Deployment

The application can be deployed using Render and the included `render.yaml` configuration.

Basic deployment workflow:

1. Push the repository to GitHub.
2. Create a new Blueprint in Render.
3. Connect the GitHub repository.
4. Configure the desired AI provider credentials.
5. Deploy the application.

The precomputed search index is included in the repository to avoid rebuilding the entire corpus during deployment.

### Memory Optimization

The application uses a lightweight retrieval architecture designed for resource-constrained hosting environments.

| Artifact | Approximate Size | Purpose |
|---|---:|---|
| vectors.npy | 29 MB | Memory-mapped vector storage |
| chunks.sqlite | 40 MB | Retrieved document metadata and text |
| bm25.npz | 10 MB | Precomputed sparse keyword weights |

Additional optimizations include:
- ONNX-based embedding inference instead of a full PyTorch runtime.
- Memory-mapped vector access.
- Sparse matrix operations for keyword retrieval.
- Precomputed search artifacts.

These changes help reduce memory consumption while maintaining responsive search performance.

---

## Known Limitations

- **Not legal advice:** The platform is intended for research and educational purposes. Always verify legal references against authoritative sources.
- **Limited coverage:** The knowledge base represents a selected portion of Indian legal material, not the complete Indian legal system.
- **Historical outcome analysis:** Similarity-based case analysis does not predict judicial decisions.
- **Temporary uploads:** Uploaded documents are maintained in memory for approximately one hour and are lost when the application restarts.
- **Scanned PDFs:** Documents containing only scanned images require OCR before processing.
- **Dataset language:** English retrieval may be less effective for portions of the Hindi bail dataset.

---

## Acknowledgements

This project is an adapted and rebranded implementation based on the open-source [Legal-RAG repository](https://github.com/spearb0lt/Legal-RAG), originally developed by Shubhro Dev for the ILTN Vibeathon.

The current version extends the project with its own JurisIQ branding and deployment configuration. Refer to the upstream repository for original project history and licensing information.

---

**JurisIQ – Making Indian legal research more accessible, traceable, and efficient.**
