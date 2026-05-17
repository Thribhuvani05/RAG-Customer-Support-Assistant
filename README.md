# RAG-Based Customer Support Assistant (LangGraph + HITL)

## Overview

This project is a Retrieval-Augmented Generation (RAG) based Customer Support Assistant developed as part of the Innomatics Research Labs Internship Project.

The system processes PDF-based customer support documents, retrieves relevant information using vector embeddings, and generates context-aware responses using a Large Language Model (LLM). The workflow is orchestrated using LangGraph and includes a Human-in-the-Loop (HITL) escalation mechanism for low-confidence or sensitive queries.

---

# Features

* PDF Knowledge Base Processing
* Text Chunking using RecursiveCharacterTextSplitter
* Embedding Generation using all-MiniLM-L6-v2
* Vector Storage using ChromaDB
* Semantic Retrieval
* Context-Aware Answer Generation
* LangGraph Workflow Orchestration
* Conditional Routing Logic
* Human-in-the-Loop (HITL) Escalation
* Processing Logs and Auditability

---

# Tech Stack

| Component            | Technology       |
| -------------------- | ---------------- |
| Programming Language | Python           |
| Framework            | LangChain        |
| Workflow Engine      | LangGraph        |
| Vector Database      | ChromaDB         |
| Embedding Model      | all-MiniLM-L6-v2 |
| LLM                  | GPT-3.5-turbo    |
| PDF Processing       | PyPDF            |
| Notebook Environment | Google Colab     |

---

# System Architecture

The system consists of two major pipelines:

## Offline Ingestion Pipeline

1. Load PDF documents
2. Split documents into chunks
3. Generate embeddings
4. Store embeddings in ChromaDB

## Online Query Workflow

1. User submits query
2. Retrieve relevant chunks
3. Generate answer using LLM
4. Evaluate confidence and intent
5. Route to output or HITL escalation

---

# Project Structure

```text
RAG-Customer-Support-Assistant/
│
├── RAG_Customer_Support_Assistant.ipynb
├── HLD_RAG.pdf
├── LLD_RAG.pdf
├── Technical_Documentation.pdf
├── sample_customer_support.pdf
├── README.md
└── chroma_db/
```

# Installation

## Clone Repository

```bash
git clone https://github.com/your-username/RAG-Customer-Support-Assistant.git
cd RAG-Customer-Support-Assistant
```

## Install Dependencies

```bash
pip install langchain
pip install langgraph
pip install chromadb
pip install sentence-transformers
pip install pypdf
pip install langchain-community
pip install langchain-openai
pip install openai
```

---

# Running the Project

## Step 1

Open the notebook:

```text
RAG_Customer_Support_Assistant.ipynb
```

## Step 2

Upload the customer support PDF.

## Step 3

Enter your OpenAI API key.

## Step 4

Run all notebook cells.

---

# Sample Queries

```text
What is the refund policy?
```

```text
How long does shipping take?
```

```text
Can I cancel my order?
```

```text
I want to speak to a human representative.
```

---

# Human-in-the-Loop (HITL)

The system escalates queries to a human agent when:

* Confidence score is below threshold
* Complaint intent is detected
* Explicit escalation request is detected

This improves reliability and customer safety.

---

# Documentation

The repository includes:

* High-Level Design (HLD)
* Low-Level Design (LLD)
* Technical Documentation

---

# Future Enhancements

* Multi-document support
* FastAPI deployment
* Redis-based HITL queue
* Streaming responses
* LLM-based intent classification
* Conversation memory

---

# Author

Developed as part of the Innomatics Research Labs Internship Project.

---
