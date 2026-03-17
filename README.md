## 📖 Overview

The GenAI RAG Agent is a powerful backend that enables users to upload custom documents (PDF, DOCX) and URLs to construct a specialized, private knowledge base. The AI retrieves relevant context from these sources and uses it to answer domain-specific questions securely and effectively.

The project currently serves multiple dynamic specialized UIs out of the box:
- 🚗 **Car Assistant (`/car`)**
- 🎓 **University Assistant (`/university`)**
- 💻 **Tech Assistant (`/tech`)**

---

## 🧠 Models & Stack

- **Large Language Model (LLM)**: By default, it uses `phi3` or `mistral` via a locally running Ollama instance, ensuring high privacy & 0 API cost. CPU execution is fully supported out of the box (`run_ollama_cpu.bat`).
- **Embedding Model**: `all-MiniLM-L6-v2` (for converting text chunks into mathematical vector representations).
- **Web Framework**: FastAPI handles high-performance async REST endpoints and static file serving.
- **RAG Orchestration**: Langchain & Langchain-Community.

---

## 🏗️ Architecture

The backend pipeline leverages a modular Retriever-Augmented Generation approach:

1. **Ingestion Layer**: Supports diverse document loaders (`PyPDFLoader`, `Docx2txtLoader`, `WebBaseLoader`), enabling learning from files and websites alike.
2. **Processing Layer**: Employs `RecursiveCharacterTextSplitter` to break documents into standard chunks (1000 characters with 100-character overlaps) to maintain context bounds.
3. **Storage Layer**: Vectors are stored efficiently in **ChromaDB**. It supports dynamic configurations via `.env` (API Keys, Tenants, Local Path).
4. **Retrieval Layer**: For every user chat query, the system fetches the `k=5` most relevant context chunks using cosine similarity search.
5. **Generative Layer**: The retrieved context + the original prompt are sent to the LLM (Ollama) to compose an accurate, sourced answer.

---

## ✨ Key Features

- **Multi-Format Uploads**: Effortlessly upload PDFs, Docx, or paste URLs.
- **Local AI Privacy**: Entirely local LLM execution means no sensitive data is transmitted to third-party APIs like OpenAI.
- **Source Tracking & Citations**: Chat endpoints append metadata about exactly *which* document chunks were used to generate an answer.
- **Interactive UI Hub (`/hub`)**: Clean static HTML client interfaces provided out of the box.
- **Configurable Vector Store**: Easily switch ChromaDB to cloud or local persistence modes.

---

## 🛠️ Installation & Setup

1. **Clone the repository and install requirements**:
   Ensure you have Python 3.10+ installed.
   ```bash
   pip install -r requirements.txt
   ```

2. **Set up Environment variables**:
   Create a `.env` file (if it doesn't exist) or map to the existing `config.py` overrides. You can configure:
   - `OLLAMA_BASE_URL` (default: `http://localhost:11434`)
   - `OLLAMA_MODEL` (default: `mistral`)
   - `CHROMA_DB_PATH` (default: `./chroma_db`)
   - `EMBEDDING_MODEL_NAME` (default: `all-MiniLM-L6-v2`)

3. **Start Local LLM Server**:
   Download and install [Ollama](https://ollama.com/), then start the model specified.
   *(Windows Users can simply double-click `run_ollama_cpu.bat` for CPU execution)*

4. **Run the Backend API**:
   ```bash
   uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
   ```

5. **Access the App**:
   Visit `http://localhost:8000/` to test the login interface or `http://localhost:8000/docs` to view the interactive API playground.

---

## 📜 Core Endpoints

- **`POST /api/upload`**: Ingest new files or scrape URLs.
- **`POST /api/chat`**: Converse with the RAG assistant (provides source contexts in response).
- **`GET /api/sources`**: Retrieve available active sources in the vector database.
- **`POST /api/login`**: Authenticate administrators.
- **`GET /health`**: Healthcheck endpoint.
