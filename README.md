# RAG Implementations

This folder is the parent workspace for different Retrieval-Augmented Generation (RAG) implementations.

## Current (`rn`) Implementation

### `traditional_rag/`

The current implementation is a traditional semantic-search RAG pipeline:

- Text chunking with configurable chunk size and overlap
- Embedding generation with OpenAI embeddings
- Vector retrieval with ChromaDB (top-k context fetch)
- Answer generation with an OpenAI chat model
- Real-time and batch quality evaluation with RAGAS

See the detailed setup and usage guide here: [traditional_rag/README.md](traditional_rag/README.md).

## Future RAG Variants (Planned)

This repo is intended to grow into multiple RAG patterns under the same parent:

- `graph_rag/` for graph-based retrieval over entities and relationships
- `hybrid_rag/` for lexical + vector retrieval (BM25 + embeddings)
- `agentic_rag/` for tool-using/query-planning retrieval flows
- `multi_hop_rag/` for reasoning across multiple connected documents
- `multimodal_rag/` for text + image/table/document-grounded retrieval

## Suggested Structure

```text
rags/
├── README.md
├── traditional_rag/   # current production baseline
├── graph_rag/         # planned
├── hybrid_rag/        # planned
├── agentic_rag/       # planned
└── multimodal_rag/    # planned
```

## Why This Layout

- Keeps one stable baseline (`traditional_rag`) while adding new experiments safely
- Makes side-by-side evaluation easier across different RAG styles
- Provides a clean path for iterative upgrades without breaking existing workflows
