# End-to-End Multi-Agent RAG with Dynamic Tool Routing

**An advanced Retrieval-Augmented Generation (RAG) system that dynamically routes user queries between vector databases and live knowledge tools using multiple AI agents.**

## Overview

This project implements a **hybrid knowledge retrieval and question-answering system** leveraging **multiple AI agents**. User queries are intelligently routed to either:

1. **Vector Store Retrieval** – fetches semantically relevant documents using AstraDB (Cassandra) and HuggingFace MiniLM embeddings.
2. **Live Knowledge Tools** – fetches information from Wikipedia or Arxiv when vector store data is insufficient.

The system uses **LangGraph** to orchestrate workflows and **LLM-based routing** to decide which agent handles each query. Documents are split, embedded, and retrieved in a **dynamic, end-to-end pipeline**.

---

## Features

- **Dynamic Query Routing:** Uses an LLM to decide between vector store and live tool retrieval.  
- **Graph-based Workflow:** Orchestrates multi-agent processes with LangGraph.  
- **RAG Pipeline:** Combines semantic vector retrieval with LLM generation.  
- **Multi-Agent Architecture:** Supports hybrid knowledge sources for robust answers.  
- **Scalable Document Ingestion:** Efficiently chunks and embeds documents for retrieval.

- ## Tech Stack

- **Python 3.12**  
- **LangChain / LangGraph** – for LLM orchestration and graph workflows  
- **HuggingFace Transformers** – embeddings (`all-MiniLM-L6-v2`)  
- **Groq LLM** – for query understanding and routing  
- **AstraDB (Cassandra)** – vector database storage  
- **Wikipedia / Arxiv APIs** – live knowledge tools  

---

## Setup & Installation

1. Clone the repo:

```bash
git clone https://github.com/<your-username>/End-to-End-Multi-Agent-RAG.git
cd End-to-End-Multi-Agent-RAG
