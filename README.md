````markdown
# AlloyDB AI RAG + NL2SQL Chatbot (GCP)

A web-based chatbot platform that intelligently routes user questions to either:
- **RAG (Document Q&A)** using **AlloyDB AI RAG Knowledge** + **Gemini Embeddings**
- **SQL (Database Q&A)** using **AlloyDB AI NL-to-SQL** + **Vertex AI** for query generation

Built fully on **Google Cloud Platform (GCP)** with:
- **AlloyDB cluster** running in GCP
- **Secure tunnel** connectivity to the AlloyDB cluster
- **FastAPI** backend to orchestrate routing + responses
- **React** frontend UI for user interaction

---

## Features

- **Hybrid Query Router**
  - If the question is about documents → uses **RAG**
  - If the question is about structured company data → uses **NL-to-SQL**
- **RAG Pipeline**
  - Document embeddings created using **Google Gemini Embedding model**
  - Retrieval via **AlloyDB AI (RAG Knowledge)**
- **SQL Pipeline**
  - Natural language → SQL generation using **AlloyDB AI NL-to-SQL**
  - Uses **Vertex AI** to support SQL generation based on user intent
- **Web UI**
  - Separate interfaces for **RAG Chatbot** and **SQL Chatbot**
  - Clear answer rendering + (optional) SQL visibility for debugging
- **Secure Connectivity**
  - Uses a **secure tunnel** to access AlloyDB cluster from the application

---

## Architecture (High Level)

**User → React UI → FastAPI → Router → (RAG or SQL) → AlloyDB AI / Vertex AI → Response → UI**

### Routing Logic
- **Document-related queries** → RAG:
  1. Generate embeddings (Gemini embedding model)
  2. Retrieve relevant chunks using AlloyDB AI RAG Knowledge
  3. Produce final answer (LLM response)
- **Database queries** → SQL:
  1. Convert user question to SQL (AlloyDB AI NL-to-SQL / Vertex AI)
  2. Execute SQL on AlloyDB
  3. Return formatted answer

---

## Tech Stack

### Cloud / Data
- **Google Cloud Platform (GCP)**
- **AlloyDB Cluster**
- **AlloyDB AI (RAG Knowledge + NL-to-SQL)**
- **Vertex AI** (SQL generation support)
- **Gemini Embedding model** (embeddings)

### App
- **Backend:** FastAPI (Python)
- **Frontend:** React
- **Connectivity:** Secure tunnel to AlloyDB cluster

---



## Screenshots

> Add your UI screenshots inside the `screenshots/` folder and update paths below.

* **AlloyDB Cluster**
<img width="1913" height="875" alt="Screenshot 2026-01-01 203908" src="https://github.com/user-attachments/assets/0ead5e9d-c754-4f6f-a6d0-daca73e335de" />

* **AlloyDB Studio**
<img width="1913" height="879" alt="Screenshot 2026-01-01 203748" src="https://github.com/user-attachments/assets/b3784f0b-01d3-4012-905e-b38c5e472590" />

* **RAG Chatbot UI**

* **SQL Chatbot UI**

---

## Prerequisites

1. **Google Cloud Project** with billing enabled
2. Enabled APIs (commonly required):

   * AlloyDB
   * Vertex AI
   * IAM / Service Usage
3. **AlloyDB Cluster** created and running
4. AlloyDB AI features configured:

   * RAG Knowledge setup (documents indexed)
   * NL-to-SQL enabled/configured
5. A **service account** with required permissions (example):

   * AlloyDB access
   * Vertex AI user permissions
   * Any Storage permissions if documents are stored in GCS
6. Local machine tools:

   * Python 3.10+ (recommended)
   * Node.js 18+ (recommended)
   * gcloud CLI (optional but useful)

---

