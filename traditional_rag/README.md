# NASA Mission Intelligence RAG System

A Retrieval-Augmented Generation (RAG) system for querying NASA space mission documents. Built with ChromaDB for vector storage, OpenAI for embeddings and chat, Streamlit for the UI, and RAGAS for automated evaluation.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-Chat_UI-red)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_Store-green)
![RAGAS](https://img.shields.io/badge/RAGAS-Evaluation-orange)

## What It Does

- Ingests NASA mission transcripts and documents (Apollo 11, Apollo 13, Challenger STS-51L)
- Chunks text with configurable size and overlap, then embeds with OpenAI `text-embedding-3-small`
- Stores vectors in ChromaDB for semantic retrieval
- Provides a Streamlit chat interface that retrieves relevant context and generates answers
- Evaluates every response in real time using RAGAS metrics (faithfulness, relevancy, BLEU, ROUGE, context precision)
- Includes a batch evaluation script that runs a full test set end-to-end

## Architecture

```
User Question
     |
     v
 [ChromaDB]  -->  Retrieve top-k relevant chunks
     |
     v
 [OpenAI LLM]  -->  Generate answer with retrieved context
     |
     v
 [RAGAS Evaluator]  -->  Score response quality
     |
     v
 Streamlit UI  -->  Display answer + metrics
```

## Project Structure

```
.
├── embedding_pipeline.py      # Document ingestion: chunking, embedding, ChromaDB storage
├── rag_client.py              # ChromaDB discovery, retrieval, context formatting
├── llm_client.py              # OpenAI chat completion wrapper
├── ragas_evaluator.py         # RAGAS evaluation (question, context, answer) triples
├── chat.py                    # Streamlit chat UI with real-time evaluation
├── batch_evaluate.py          # Batch evaluation across test set
├── evaluation_dataset.json    # 8 test questions with expected responses
├── evaluation_dataset.txt     # Human-readable version of the test set
├── data_text/                 # NASA mission documents (text files)
│   ├── apollo11/              # Apollo 11 transcripts, flight plans, reports
│   ├── apollo13/              # Apollo 13 air-to-ground transcripts
│   └── challenger/            # Challenger STS-51L audio transcripts
├── requirements.txt           # Python dependencies
└── README.md
```

## Quick Start

### 1. Clone and set up environment

```bash
git clone https://github.com/riteshakumar/rags.git
cd rags/traditional_rag

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### 2. Set environment variables

```bash
export OPENAI_API_KEY="your-openai-api-key"

# Optional: use a custom OpenAI-compatible endpoint
# export OPENAI_API_BASE="https://your-proxy.com/v1"
```

### 3. Run the embedding pipeline

This reads all `.txt` files from `data_text/`, chunks them, generates embeddings, and stores them in ChromaDB.

```bash
python embedding_pipeline.py
```

**Options:**

| Flag | Default | Description |
|------|---------|-------------|
| `--data-path` | `./data_text` | Directory containing mission folders |
| `--chroma-dir` | `./chroma_db_openai` | ChromaDB persistence directory |
| `--collection-name` | `nasa_space_missions_text` | Collection name |
| `--chunk-size` | `500` | Max characters per chunk |
| `--chunk-overlap` | `100` | Overlap between consecutive chunks |
| `--update-mode` | `skip` | `skip`, `update`, or `replace` existing docs |
| `--stats-only` | - | Print collection stats without processing |
| `--test-query` | - | Run a test query after processing |

**Example with custom chunking:**

```bash
python embedding_pipeline.py \
  --chunk-size 1000 \
  --chunk-overlap 200 \
  --update-mode replace
```

### 4. Launch the chat UI

```bash
streamlit run chat.py --server.headless true
```

Open http://localhost:8501 in your browser. Enter your OpenAI API key in the sidebar, select a ChromaDB collection, and start chatting.

### 5. Run batch evaluation

Runs all questions from `evaluation_dataset.json` through the full pipeline (retrieve, generate, evaluate) and outputs per-question scores and aggregate metrics.

```bash
python batch_evaluate.py
```

**Options:**

| Flag | Default | Description |
|------|---------|-------------|
| `--dataset` | `evaluation_dataset.json` | Path to test set |
| `--n-docs` | `3` | Number of documents to retrieve per query |
| `--model` | `gpt-3.5-turbo` | OpenAI model for answer generation |
| `--output` | `batch_evaluation_results.json` | Output file for results |

## Chunking Strategy

The embedding pipeline uses a sentence-aware chunking strategy:

- **Configurable at runtime** via `--chunk-size` and `--chunk-overlap`
- **No chunk exceeds** the configured `chunk_size`
- **Consistent overlap**: every consecutive chunk pair shares exactly `chunk_overlap` characters
- **Sentence boundary aware**: chunk boundaries prefer sentence endings (`. `, `.\n`, `? `, `! `, `\n\n`) to avoid splitting mid-sentence, while still maintaining exact overlap

## Evaluation Metrics

The system evaluates each `(question, context, answer)` triple using:

| Metric | Type | What It Measures |
|--------|------|------------------|
| **ResponseRelevancy** | LLM-based | How relevant the answer is to the question |
| **Faithfulness** | LLM-based | Whether the answer is grounded in the retrieved context |
| **NonLLMContextPrecisionWithReference** | Non-LLM | Precision of retrieved contexts against reference |
| **BleuScore** | Non-LLM | N-gram overlap with reference |
| **RougeScore** | Non-LLM | Recall-oriented text similarity with reference |

Input validation ensures all three inputs (question, answer, contexts) are non-empty before evaluation.

## Data Sources

| Mission | Files | Description |
|---------|-------|-------------|
| Apollo 11 | 6 | PAO transcripts, technical transcripts, command module logs, flight plan, NASA archive reports |
| Apollo 13 | 3 | PAO, technical, and command module air-to-ground voice transcripts |
| Challenger STS-51L | 3 | Mission audio transcripts from launch day |

## Configuration

All OpenAI clients respect these environment variables:

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENAI_API_KEY` | Yes | OpenAI API key |
| `OPENAI_API_BASE` | No | Custom base URL for OpenAI-compatible endpoints |

## Tech Stack

- **[ChromaDB](https://docs.trychroma.com/)** - Vector database for document storage and retrieval
- **[OpenAI API](https://platform.openai.com/docs)** - Embeddings (`text-embedding-3-small`) and chat completions (`gpt-3.5-turbo` / `gpt-4`)
- **[Streamlit](https://docs.streamlit.io/)** - Interactive chat interface
- **[RAGAS](https://docs.ragas.io/)** - RAG evaluation framework
- **[LangChain](https://python.langchain.com/)** - LLM/embedding wrappers for RAGAS integration

## License

MIT
