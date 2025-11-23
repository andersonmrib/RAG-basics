
A Retrieval-Augmented Generation (RAG) agent designed to automate internal support queries. 


## 🚀 Key Features

* **Full OpenAI Integration:** Leverages **GPT-4o** for high-reasoning capabilities and **text-embedding-3-small** for precise semantic vectorization.
* **Context-Aware:** Implements a history-aware retriever.
* **Document Ingestion:** Automated pipeline to ingest, chunk, and index raw text (`.txt`) into a vector store.
* **Vector Search:** Utilizes **ChromaDB** for persistent local storage and cosine similarity search to retrieve the most relevant data.

## 🛠️ Tech Stack

* **Language:** Python 3.10+
* **Orchestration:** LangChain
* **Vector Database:** ChromaDB
* **Embeddings:** OpenAI `text-embedding-3-small`
* **LLM:** OpenAI `gpt-4o`

## 📂 Project Structure

| File | Description |
|------|-------------|
| `ingestion_pipeline.py` | **ETL & Indexing:** Loads text files from the `docs/` directory, splits them into semantic chunks, generates embeddings via OpenAI API, and saves them to ChromaDB. |
| `retrieval_pipeline.py` | **Semantic Search:** A standalone script to test retrieval. It converts a query into a vector and finds the top-k most relevant policy documents without chat history. |
| `history_aware_generation.py` | **Conversational Agent:** The main application. It manages chat history, reformulates ambiguous queries to be standalone, and generates final answers based on retrieved context. |
