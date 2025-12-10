# 📘 Custom RAG System (LangChain-Based)

A custom Retrieval-Augmented Generation (RAG) pipeline built for internal company use.  
This system generates vector embeddings using **LangChain**, stores them in a vector database, and retrieves the most relevant chunks to provide accurate, context-aware answers.

---

## 🚀 Features

- LangChain-powered embeddings + retrieval  
- Semantic search using vector vectors  
- PDF, TXT, and document ingestion  
- Automatic chunking + cleaning  
- Fast and scalable retrieval  
- LLM responses grounded in company knowledge  
- Modular architecture for easy upgrades  

---

## 🧠 How It Works

1. **Document Loading**  
   Source files are loaded from the `/data` directory.

2. **Chunking**  
   Documents are split into meaningful chunks using LangChain text splitters.

3. **Embeddings**  
   Each chunk is converted into a vector using an embedding model through LangChain.

4. **Vector Storage**  
   Embeddings are stored in a vector database (FAISS / Chroma / Pinecone).

5. **Retrieval**  
   User queries are embedded and matched with the most relevant chunks.

6. **LLM Generation**  
   Retrieved context is passed to an LLM to generate an accurate final answer.

---
