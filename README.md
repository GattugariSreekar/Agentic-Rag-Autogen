# Agentic RAG with AutoGen

An agentic Retrieval-Augmented Generation (RAG) system that answers questions about an uploaded PDF using a multi-agent AutoGen pipeline, served through a Gradio chat interface.

Instead of letting the LLM answer from memory, the AutoGen assistant agent is instructed to always call a registered retrieval tool — making every answer grounded in the actual document content.

## How It Works

```
PDF Upload → Text Extraction → Chunking → Embedding → FAISS Vector Store
                                                              │
User Question → AutoGen Assistant Agent → ask_pdf_tool() → History-Aware Retriever → Answer
```

1. **PDF Ingestion** — `pypdf` extracts raw text from the uploaded file.
2. **Chunking** — `RecursiveCharacterTextSplitter` splits text into overlapping chunks (1000 chars, 100 overlap) for better retrieval granularity.
3. **Embedding & Indexing** — Chunks are embedded with `OpenAIEmbeddings` and stored in a FAISS vector index for similarity search.
4. **History-Aware Retrieval** — Before retrieving, follow-up questions are rewritten into standalone queries using chat history, so context isn't lost across turns.
5. **Grounded Answer Generation** — `create_stuff_documents_chain` generates a concise answer strictly from retrieved chunks, not the model's general knowledge.
6. **Agentic Layer** — An AutoGen `AssistantAgent` is instructed to always call the `ask_pdf_tool` function rather than answer freely; a `UserProxyAgent` executes that tool call automatically.
7. **Interface** — Gradio's `Blocks` + `ChatInterface` provide PDF upload and a chat window in one app.

## Tech Stack

| Category | Tools |
|---|---|
| LLM | OpenAI `gpt-4o-mini` |
| Agent Framework | AutoGen (`autogen`, `pyautogen`) |
| RAG Framework | LangChain (LCEL) |
| Vector Store | FAISS |
| PDF Parsing | pypdf |
| Frontend | Gradio |

## Why Agentic RAG?

A standard RAG pipeline retrieves and answers in one fixed path. Wrapping it in an AutoGen agent adds a decision layer: the assistant agent is explicitly told to *use the tool* rather than answer from its own knowledge, which keeps responses grounded in the source document and makes the retrieval step inspectable as a discrete tool call rather than a hidden step inside a chain.

## Setup

### 1. Clone the repo
```bash
git clone https://github.com/GattugariSreekar/Agentic-Rag-Autogen.git
cd Agentic-Rag-Autogen
```

### 2. Install dependencies
```bash
pip install openai langchain langchain-core langchain-community langchain-openai langchain-text-splitters faiss-cpu pypdf gradio python-dotenv autogen pyautogen tiktoken rich
```

### 3. Set your API key

**Google Colab:** Add `OPENAI_API_KEY` under the key icon (Secrets) in the left sidebar.

**Local:** Create a `.env` file in the project root (git-ignored, never committed):
```
OPENAI_API_KEY=sk-your-key-here
```

### 4. Run

Open the notebook in Jupyter or Colab and run all cells. Gradio will launch with a local and a shareable link.

## Usage

1. Upload a PDF using the file input.
2. Wait for the status box to confirm processing.
3. Ask questions in the chat — the agent retrieves relevant chunks before answering.

## Security Note

API keys are never hardcoded. They're loaded via Colab Secrets or a local `.env` file excluded by `.gitignore` — never commit a real key to version control.

## Possible Extensions

- Swap FAISS for a persistent vector DB (Pinecone, ChromaDB) for multi-session use
- Add multi-document support instead of single-PDF sessions
- Add a second AutoGen agent for fact-checking or citation verification before the final answer
