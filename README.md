# 🚀 IngestIQ - Intelligent Web Content Research Tool

**IngestIQ** is a powerful and user-friendly research tool designed for extracting, processing, and querying information from web content. It allows users to input URLs from any domain and interact with the extracted knowledge using natural language queries.

---

## ✨ Features

- 🌐 **Multi-URL Ingestion**  
  Load multiple URLs or upload text files containing links from any domain (news, blogs, research, etc.)

- 🧹 **Automated Content Processing**  
  Uses LangChain’s `UnstructuredURLLoader` to extract and clean textual data from web pages

- 🧠 **Semantic Search with Embeddings**  
  Generates embedding vectors using OpenAI models for deep contextual understanding

- ⚡ **Fast Retrieval with FAISS**  
  Stores embeddings using FAISS for efficient similarity-based search

- 💬 **Interactive Q&A System**  
  Ask questions in natural language and get accurate answers with source references

- 💾 **Persistent Storage**  
  Saves embeddings locally in a pickle file to avoid reprocessing

---

## 🛠️ Tech Stack

- Python
- LangChain
- OpenAI API
- FAISS
- Streamlit

---

## ⚙️ Installation

1. **Clone the repository**
```bash
git clone https://github.com/codebasics/langchain.git