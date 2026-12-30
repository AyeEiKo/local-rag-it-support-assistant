# Local RAG IT Support Knowledge Base Assistant

A **local Retrieval-Augmented Generation (RAG) prototype** built with Python, Sentence Transformers, ChromaDB and Ollama (Llama 3.2). It answers IT support questions using a small, fictional knowledge base rather than relying only on the language model's general training.

> **Project status:** Working educational prototype, **not** a production IT support service. The included knowledge base is fictional and contains four example articles.

## What this project demonstrates

- Preparing a text knowledge base as discrete document chunks.
- Converting chunks and user questions into **384-dimensional embeddings** using `sentence-transformers/all-MiniLM-L6-v2`.
- Storing text and embeddings in a **persistent ChromaDB** vector collection.
- Using semantic similarity search to retrieve the **single most relevant article**.
- Sending the retrieved context and the user's question to **Ollama's local `llama3.2:3b` model**.
- Improving grounding instructions to discourage answers unsupported by the knowledge base.

## RAG architecture

```mermaid
flowchart TD
    A[Sample knowledge-base articles] --> B[Split into article chunks]
    B --> C[Sentence Transformers embeddings]
    C --> D[(ChromaDB persistent vector store)]
    E[User question] --> F[Question embedding]
    F --> G[Similarity search]
    D --> G
    G --> H[Retrieved article + question]
    H --> I[Ollama API / Llama 3.2]
    I --> J[Grounded answer]
```

**Important distinction:** Python handles retrieval from ChromaDB; the Ollama API receives the retrieved text as context. Ollama does not query ChromaDB directly.

## Technology stack

| Purpose | Technology |
| --- | --- |
| Programming | Python / Jupyter Notebook |
| Embedding model | Sentence Transformers (`all-MiniLM-L6-v2`) |
| Vector database | ChromaDB (`PersistentClient`) |
| LLM inference | Ollama with `llama3.2:3b` |
| Local LLM API | `http://localhost:11434/api/generate` |

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── RAG_Demo.ipynb
├── sample_data/
│   └── sample_it_support_knowledge_base.txt
└── evaluation/
    └── test_questions.csv
```

## Run locally

1. Install [Python](https://www.python.org/), [Ollama](https://ollama.com/) and Jupyter Notebook (or use an Anaconda environment).
2. Download the LLM model using a terminal:

   ```bash
   ollama pull llama3.2:3b
   ```

3. Confirm the Ollama application/server is running. The API normally listens on `localhost:11434`.
4. From the project directory, install the Python dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Start Jupyter and open `notebooks/RAG_Demo.ipynb`:

   ```bash
   jupyter notebook
   ```

6. Run the notebook cells in order. The code finds the sample knowledge-base file whether the notebook working directory is the repository root or `notebooks/`.

**Note:** The Python dependencies are intentionally listed without pinned versions because the original notebook did not record the installed package versions. For a fully reproducible release, test in a fresh environment and pin working versions.

## Sample knowledge base

The included data is **synthetic**, with these four articles:

- `KB-01`: Password Reset
- `KB-02`: Failed Online Payment
- `KB-03`: Office Wi-Fi Problem
- `KB-04`: Leave Approval Notification

Example question: **“My online payment failed. What should I check?”**

In the original prototype, the similarity search retrieved **`KB-02`**, and the refined prompt generated troubleshooting advice based on the article: check transaction status, logs and gateway response, and verify the customer was not already charged before retrying.

## Evaluation and limitations

The `evaluation/test_questions.csv` file contains **suggested test cases**, not measured evaluation scores. They can be used to verify retrieval and inspect whether the answers stay grounded in the correct article.

Known limitations:

- Only **four short, fictional** articles are indexed.
- Retrieval uses **top-1 similarity**, which can select an irrelevant article for out-of-scope questions.
- The system does **not** currently apply a similarity threshold or a dedicated out-of-scope classifier.
- LLMs can still produce unsupported information despite strict prompting; outputs must be checked.
- No automated answer-quality benchmark, user interface, authentication or production deployment is included.
- The local Ollama API requires the model and server to be running on the same computer (or a configured accessible host).

### Suggested next improvements

1. Test more questions and record retrieval correctness, groundedness and failure cases.
2. Add article IDs or sources to generated responses and consider top-k retrieval with a relevance threshold.
3. Refactor notebook code into a small reusable Python application.
4. Optionally add a Streamlit front end and a short demo video.

## Privacy and publishing

Only synthetic sample articles are included. Do **not** commit company documents, personal information, credentials, or the local `chroma_db/` data directory. Check notebook outputs before publishing.

## Origin of this repository

This portfolio-ready layout is a cleaned presentation of the existing `RAG_LEARNING.ipynb` prototype. The core methods (chunking by article, Sentence Transformers embeddings, ChromaDB upsert/query, and Ollama generation) come from that notebook. Formatting, explanations, path handling and additional checks have been added for presentation. **No unperformed evaluation or production deployment is claimed.**
