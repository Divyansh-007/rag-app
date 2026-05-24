# RAG App -- Growing Vegetables in Florida

A Retrieval-Augmented Generation (RAG) application that answers questions about growing vegetables in Florida. It uses ChromaDB as a vector store and OpenAI's GPT-4o for generating answers grounded in your PDF documents.

## How It Works

1. **`fill_db.py`** -- Loads PDFs from the `data/` directory, splits them into chunks, and stores the embeddings in a local ChromaDB database (`chroma_db/`).
2. **`ask.py`** -- Takes a user question, retrieves the most relevant chunk from ChromaDB, and sends it to GPT-4o as context to generate a grounded answer.

## Setup

### 1. Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure your OpenAI API key

Add your key to the `.env` file:

```
OPENAI_API_KEY=sk-your-key-here
```

### 4. Add your PDF documents

Place PDF files into the `data/` directory.

### 5. Populate the vector database

```bash
python fill_db.py
```

### 6. Ask questions

```bash
python ask.py
```

You'll be prompted to type a question about growing vegetables. The app retrieves relevant context from the PDFs and responds using GPT-4o.

## Project Structure

```
rag-app/
├── ask.py              # Query the RAG pipeline
├── fill_db.py          # Ingest PDFs into ChromaDB
├── data/               # Place your PDF files here
├── chroma_db/          # ChromaDB persistent storage (auto-generated)
├── requirements.txt    # Python dependencies
├── .env                # OpenAI API key (not committed)
└── .gitignore
```

## Dependencies

- **chromadb** -- Vector database for storing and querying document embeddings
- **openai** -- OpenAI API client for GPT-4o
- **python-dotenv** -- Loads environment variables from `.env`
- **langchain-community** -- PDF document loader
- **langchain-text-splitters** -- Recursive text chunking
- **pypdf** -- PDF parsing backend
