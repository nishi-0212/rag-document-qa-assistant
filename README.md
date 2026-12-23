# 📄 RAG Document Q&A Assistant

![Python](https://img.shields.io/badge/Python-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-orange)
![Groq](https://img.shields.io/badge/Groq-f55036)
![Streamlit](https://img.shields.io/badge/Streamlit-red?logo=streamlit&logoColor=white)

Upload PDFs, ask questions in plain English, and get answers grounded **only in your documents**, with the source files listed under each answer.

---

## ✨ Features

- **Multi-PDF upload** that builds a searchable knowledge base
- **Grounded answers**: the model is told to use only the retrieved context, and to say so when the evidence isn't there
- **Source attribution** for every answer
- **Diverse retrieval** with MMR (maximal marginal relevance), so results aren't near-duplicates
- **Noise filtering**: skips near-empty pages and pages with reference or copyright text
- **Chat history** in a clean Streamlit interface

---

## 🧠 How It Works

```
Indexing:   PDFs → Load pages → Filter noise → Chunk (500 / 80 overlap) → MiniLM embeddings → ChromaDB

Answering:  Question → MMR retrieval (top 5 of 15) → Prompt + context → Llama 3.1 8B on Groq → Answer + sources
```

---

## 📁 Project Structure

```
rag-document-qa-assistant/
├── app/
│   ├── config.py          # paths, API key and model
│   ├── main.py            # FastAPI routes
│   ├── rag_pipeline.py    # load, clean, chunk, embed, retrieve, answer
│   └── schemas.py
├── frontend/
│   └── streamlit_app.py   # Streamlit UI
└── requirements.txt
```

---

## 🚀 Run Locally

Requires Python 3.11 and a free [Groq API key](https://console.groq.com/keys).

```bash
git clone https://github.com/nishi-0212/rag-document-qa-assistant.git
cd rag-document-qa-assistant
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```
GROQ_API_KEY=your_groq_api_key
```

Start the backend:

```bash
uvicorn app.main:app --reload
```

Start the frontend in a second terminal, pointing it at your local backend:

```bash
API_BASE_URL=http://localhost:8000 streamlit run frontend/streamlit_app.py
```

> On Windows PowerShell, run `$env:API_BASE_URL="http://localhost:8000"` first, then `streamlit run frontend/streamlit_app.py`.

---

## 🔌 API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Health message |
| `POST` | `/upload` | Upload PDFs (`files`) and rebuild the knowledge base |
| `POST` | `/query` | `{"question": "..."}` → `{"answer": "...", "sources": [...]}` |

---

## 🔧 Tech Stack

### 🧩 Languages
![Python](https://img.shields.io/badge/Python-blue?logo=python&logoColor=white)

### ⚙️ Backend
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Uvicorn](https://img.shields.io/badge/Uvicorn-499848)

### 🧠 AI & LLMs
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-f55036)
![FastEmbed](https://img.shields.io/badge/FastEmbed-blueviolet)

### 📊 Data & Storage
![ChromaDB](https://img.shields.io/badge/ChromaDB-orange)

### 🧰 Tools & Deployment
![Streamlit](https://img.shields.io/badge/Streamlit-red?logo=streamlit&logoColor=white)

---

## ⚠️ Limitations

- Every upload re-indexes all stored PDFs
- One shared knowledge base, with no user accounts
- Scanned PDFs without a text layer are not supported
