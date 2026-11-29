# 📚 RAG & Vector Infrastructure

> Tools for building Retrieval-Augmented Generation (RAG) pipelines, managing embeddings, and querying vector databases.

---

## Vector Databases

| Tool | Description | Hosting | Open Source |
|---|---|---|---|
| [Qdrant](https://qdrant.tech/) | High-performance vector search engine with extended filtering and Rust backend | Self-host / Cloud | ✅ Yes |
| [ChromaDB](https://www.trychroma.com/) | Simple open-source embedding database for AI-native apps | Self-host / Cloud | ✅ Yes |
| [Weaviate](https://weaviate.io/) | Vector database with built-in ML models, BM25, and hybrid search | Self-host / Cloud | ✅ Yes |
| [Milvus](https://milvus.io/) | Cloud-native vector database built for billion-scale similarity search | Self-host / Cloud | ✅ Yes |
| [pgvector](https://github.com/pgvector/pgvector) | Vector similarity search extension for PostgreSQL | Self-host | ✅ Yes |
| [Pinecone](https://www.pinecone.io/) | Managed vector database optimized for high-scale real-time similarity search | Cloud only | No |
| [LanceDB](https://lancedb.github.io/lancedb/) | Serverless vector database for AI apps — works with S3 and local storage | Self-host / Cloud | ✅ Yes |

## RAG Frameworks & Orchestration

| Tool | Description | Open Source |
|---|---|---|
| [LlamaIndex](https://www.llamaindex.ai/) | Data framework for ingesting, indexing, and querying custom data sources with LLMs | ✅ Yes |
| [LangChain](https://www.langchain.com/) | Framework for building context-aware, reasoning LLM apps and RAG pipelines | ✅ Yes |
| [Haystack](https://haystack.deepset.ai/) | End-to-end NLP framework for building production-ready RAG and search pipelines | ✅ Yes |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Deep document understanding RAG engine with visual layout parsing | ✅ Yes |
| [Verba](https://github.com/weaviate/Verba) | Open-source RAG chatbot powered by Weaviate — ready to deploy | ✅ Yes |
| [Cognita](https://github.com/truefoundry/cognita) | Modular, production-ready RAG framework with async support and REST API | ✅ Yes |

## Embedding Models

| Model | Creator | Dimension | Best For |
|---|---|---|---|
| [text-embedding-3-large](https://platform.openai.com/docs/guides/embeddings) | OpenAI | 3072 | Best quality general-purpose embeddings |
| [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) | SBERT | 384 | Fast and lightweight local embeddings |
| [nomic-embed-text](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5) | Nomic AI | 768 | Open, long-context local embeddings |
| [mxbai-embed-large](https://huggingface.co/mixedbread-ai/mxbai-embed-large-v1) | Mixedbread | 1024 | State-of-the-art open embedding model |
| [Cohere Embed v3](https://cohere.com/blog/introducing-embed-v3) | Cohere | 1024 | Multilingual, high-quality cloud embeddings |

## Document Loaders & Parsers

| Tool | Description |
|---|---|
| [Unstructured](https://unstructured.io/) | Parse PDFs, Word docs, HTML, images, and 20+ file types into clean text for RAG |
| [LlamaParse](https://docs.llamaindex.ai/en/stable/llama_cloud/llama_parse/) | LlamaIndex's document parser optimized for complex PDFs with tables and figures |
| [Docling](https://github.com/DS4SD/docling) | IBM's open-source document parsing toolkit with layout understanding |
| [PyMuPDF](https://pymupdf.readthedocs.io/) | Fast Python PDF and text extraction library |

---

## Resources

- [RAG vs Fine-tuning Guide](https://www.pinecone.io/learn/retrieval-augmented-generation/) – When to use RAG vs fine-tuning your model
- [Awesome RAG](https://github.com/codrex/Awesome-RAG) – Curated list of RAG papers, tutorials, and tools
- [ANN Benchmarks](https://ann-benchmarks.com/) – Benchmarks for approximate nearest neighbor algorithms
