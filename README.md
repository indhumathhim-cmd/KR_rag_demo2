# 🧠 Knowledge Graph RAG (GraphRAG) Pipeline

An enterprise-grade Retrieval-Augmented Generation system that moves beyond standard vector search. This pipeline uses Large Language Models to read semi-structured data (`FAQ.txt`), extract entities and relationships, and build a highly connected Knowledge Graph in the cloud.



## 🚀 Key Features
* **Intelligent Extraction:** Utilizes LangChain's `LLMGraphTransformer` to automatically map nouns (Nodes) and verbs (Relationships) from raw text.
* **Cloud Database:** Integrated with **Neo4j AuraDB** for zero-maintenance, cloud-hosted graph storage.
* **Windows-Optimized:** Includes specific SSL certificate handling (`certifi`) to ensure secure and stable database connections on Windows environments.
* **Semantic Traversal:** Enables multi-hop reasoning by querying interconnected data points via Cypher.

## 🛠️ Tech Stack
* **Language:** Python 3.10+
* **Orchestration:** LangChain & LangChain-Experimental
* **LLM Engine:** OpenAI (`gpt-4o-mini`)
* **Graph Database:** Neo4j (AuraDB Cloud)

## 📦 Installation & Setup

<img width="1901" height="976" alt="Neo4J Aura DB" src="https://github.com/user-attachments/assets/6d7e549d-bfc1-44a4-b320-fa9d123b68f2" />
