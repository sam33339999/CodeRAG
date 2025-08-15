# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Setup

**Environment Setup:**
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

**Environment Configuration:**
Copy `example.env` to `.env` and configure:
- `OPENAI_API_KEY`: Your OpenAI API key
- `OPENAI_EMBEDDING_MODEL`: Default is `text-embedding-ada-002`
- `OPENAI_CHAT_MODEL`: Default is `gpt-4`
- `WATCHED_DIR`: Path to codebase you want to index
- `FAISS_INDEX_FILE`: Path where FAISS index will be stored
- `EMBEDDING_DIM`: Embedding dimension (1536 for ada-002)

## Running the Application

**Backend (Indexing & Monitoring):**
```bash
python main.py
```
This will clear any existing index, perform a full reindex of Python files in `WATCHED_DIR`, and start monitoring for file changes.

**Frontend (Streamlit UI):**
```bash
streamlit run app.py
```

**Testing:**
```bash
python -m pytest tests/
```

## Architecture Overview

**Core Components:**
- `main.py`: Entry point that handles full codebase indexing and starts file monitoring
- `app.py`: Streamlit web interface for chat-based code assistance
- `prompt_flow.py`: RAG orchestration that combines search results with OpenAI chat completion

**CodeRAG Package (`coderag/`):**
- `config.py`: Environment variables and configuration management
- `embeddings.py`: OpenAI embedding generation for code content
- `index.py`: FAISS vector database operations (add, search, save, load)
- `search.py`: Code search functionality using FAISS similarity search
- `monitor.py`: File system monitoring for real-time index updates

**Data Flow:**
1. Code files are embedded using OpenAI's embedding model
2. Embeddings stored in FAISS vector database with metadata
3. User queries are embedded and searched against the index
4. Top search results provide context to OpenAI chat model
5. Chat model generates responses based on retrieved code context

**Key Features:**
- Real-time file monitoring and index updates
- Vector similarity search for relevant code retrieval
- Conversational interface with code context awareness
- Automatic ignoring of common directories (.git, __pycache__, node_modules, etc.)

**Ignored Paths:** The system automatically ignores `.venv`, `node_modules`, `__pycache__`, `.git`, and `tests` directories during indexing.