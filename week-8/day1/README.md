# rag-mongo-demo-v9

A full-stack demo application for semantic search over test cases and user stories using MongoDB Atlas Vector Search, BM25 text search, hybrid ranking, and Groq-powered reranking.

## Overview

This project demonstrates retrieval-augmented search over QA artifacts (test cases and user stories) stored in MongoDB Atlas. It combines:

- A React + Material UI frontend for uploading data, configuring search, and reviewing results.
- An Express backend for Excel-to-JSON ingestion, embedding generation, and multiple search APIs.
- MongoDB Atlas for document storage and Atlas Search (BM25 + Vector).
- Mistral AI embeddings (`mistral-embed`) for semantic encoding.
- Groq LLMs for reranking, summarization, and prompt testing.

## Features

- Upload Excel files and convert them to structured JSON for test cases or user stories.
- Generate vector embeddings and ingest documents into MongoDB Atlas.
- Query preprocessing with abbreviation expansion and synonym augmentation.
- Multiple search modes:
  - **Vector Search** — semantic similarity via `mistral-embed` + `$vectorSearch`.
  - **BM25 Search** — full-text keyword search via Atlas Search BM25 index.
  - **Hybrid Search** — weighted fusion of BM25 and vector scores.
  - **Groq Rerank** — LLM-based semantic reranking of candidate results.
- Metadata filtering by module, priority, risk, type, status, and more.
- Result deduplication, summarization, and impact reasoning for user stories.
- In-memory job tracking with progress feedback for long-running ingestion tasks.
- Environment management UI for updating `.env` without redeploying.

## Project Structure

```
rag-mongo-demo-v9/
├── client/                 # React frontend (Material UI)
├── server/
│   └── index.js            # Express API server
├── src/
│   ├── config/             # Index and pipeline configuration
│   ├── data/               # Sample inputs and generated JSON
│   └── scripts/
│       ├── data-conversion/
│       ├── embeddings/     # Batch embedding generation scripts
│       ├── query-preprocessing/
│       ├── search/         # Search and reranking utilities
│       └── utilities/      # Mistral and Groq helper clients
├── uploads/                # Uploaded Excel files
├── .env                    # Local environment configuration
├── .env.example            # Environment template
└── package.json            # Root package with concurrent dev scripts
```

## Prerequisites

- Node.js 18+ and npm
- A MongoDB Atlas cluster with Atlas Search enabled
- API keys:
  - **Mistral AI** — for generating embeddings (`MISTRAL_API_KEY`)
  - **Groq** — for reranking, summarization, and prompt testing (`GROQ_API_KEY`)

## Environment Setup

1. Copy the example environment file:
   ```bash
   copy .env.example .env
   ```
2. Update `.env` with your configuration. Key variables:

   | Variable | Description |
   |---|---|
   | `MONGODB_URI` | MongoDB Atlas connection string |
   | `DB_NAME` | Database name |
   | `COLLECTION_NAME` | Test cases collection |
   | `USER_STORIES_COLLECTION_NAME` | User stories collection |
   | `VECTOR_INDEX_NAME` | Atlas vector search index for test cases |
   | `USER_STORIES_VECTOR_INDEX_NAME` | Atlas vector search index for user stories |
   | `BM25_INDEX_NAME` | Atlas BM25 search index for test cases |
   | `USER_STORIES_BM25_INDEX_NAME` | Atlas BM25 search index for user stories |
   | `MISTRAL_API_KEY` | Mistral AI API key |
   | `GROQ_API_KEY` | Groq API key |
   | `GROQ_RERANK_MODEL` | Groq model for reranking |
   | `GROQ_SUMMARIZATION_MODEL` | Groq model for summarization |

## Installation

```bash
npm install
```

This installs root dependencies and triggers the `postinstall` script to install client dependencies.

## Running the Application

Start both backend and frontend concurrently:

```bash
npm run dev
```

Or run them separately:

```bash
npm run server   # Express API on http://localhost:3001
npm run client   # React UI on http://localhost:3000
```

## Building for Production

```bash
npm run build
```

## API Reference

The Express server exposes the following key endpoints:

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `GET` | `/api/files` | List JSON data files in `src/data/` |
| `POST` | `/api/upload-excel` | Upload and convert Excel to JSON |
| `POST` | `/api/create-embeddings` | Generate embeddings and ingest a file |
| `POST` | `/api/create-embeddings-batch` | Batch embedding ingestion via external script |
| `POST` | `/api/search` | Vector search with metadata filters |
| `POST` | `/api/search/bm25` | BM25 full-text search |
| `POST` | `/api/search/hybrid` | Hybrid BM25 + vector search |
| `POST` | `/api/search/rerank` | Groq-based reranking of candidates |
| `POST` | `/api/search/user-stories` | Hybrid search for user stories with impact reasoning |
| `POST` | `/api/search/preprocess` | Query preprocessing (abbreviations, synonyms) |
| `POST` | `/api/search/analyze` | Analyze query preprocessing without applying |
| `POST` | `/api/search/deduplicate` | Deduplicate search results by similarity |
| `POST` | `/api/search/summarize` | AI-generated summary of results |
| `POST` | `/api/test-prompt` | Test a prompt against Groq chat completion |
| `GET` | `/api/jobs/active` | List active background jobs |
| `GET` | `/api/jobs/:jobId` | Get job status |
| `GET/POST` | `/api/env` | Read or update environment variables |

## Search Modes Explained

### Vector Search
Embeds the query with Mistral AI and retrieves nearest neighbors from the `embedding` field using `$vectorSearch`. Best for semantic similarity.

### BM25 Search
Uses MongoDB Atlas Search BM25 index for keyword relevance with fuzzy matching. Best for exact term lookups.

### Hybrid Search
Runs both BM25 and vector searches, normalizes scores to a common range, then fuses them using configurable weights (default: 0.5 BM25 + 0.5 vector).

### Groq Rerank
Retrieves top candidates from hybrid search, then sends them to Groq for LLM-based reranking. Produces the highest quality ranking at the cost of an extra LLM call.

## Useful Scripts

- `npm run dev` — start both frontend and server
- `npm run server` — start the backend only
- `npm run client` — start the frontend only
- `npm run build` — build the client for production

## Notes

- Job tracking is in-memory. Jobs older than 1 hour are automatically cleaned up. Use Redis for production durability.
- Atlas Search indexes must be created manually in MongoDB Atlas before running search or ingestion.
- Batch embedding scripts in `src/scripts/embeddings/` are faster for large files because they reuse a single MongoDB connection and process documents in bulk.
- Query preprocessing supports custom abbreviations and synonyms injected via the `/api/search/preprocess` endpoint.

## License

This project is provided as a demo and may be adapted for your own use.
