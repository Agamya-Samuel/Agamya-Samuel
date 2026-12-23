
# Retrieval-Augmented Generation and Knowledge Systems

## Overview

I have hands-on experience designing retrieval-augmented generation systems and knowledge-oriented applications.

My work combines document ingestion, information extraction, indexing, retrieval, reranking, and LLM-based answer generation.

## Core Areas

### Retrieval-Augmented Generation
- Building retrieval pipelines for domain-specific knowledge.
- Combining lexical and semantic retrieval approaches.
- Improving retrieval relevance through reranking.
- Integrating retrieved context into LLM inference.
- Producing answers with source attribution.

### Retrieval Techniques

Experience with:

- BM25 retrieval.
- HyDE (Hypothetical Document Embeddings).
- Cross-encoder reranking.
- Reciprocal Rank Fusion (RRF).
- Embedding-based retrieval.

### Knowledge Ingestion
- Processing PDFs and scanned documents.
- OCR-based text extraction.
- Converting unstructured content into structured metadata.
- Field-level confidence scoring and evidence tracking.
- Mapping extracted metadata to Wikidata/Wikibase-oriented structures.

### Vector and Data Infrastructure
- PostgreSQL and pgvector.
- Qdrant.
- Redis.
- Relational data modelling and indexing.

## Relevant Projects

### Intelligent Domain Knowledge Platform (IDKP)

Built a domain-specific AI question-answering platform combining fine-tuned models with a multi-stage RAG pipeline.

Key components:
- QLoRA fine-tuning using Unsloth and PEFT.
- HyDE-based retrieval.
- BM25 retrieval.
- Cross-encoder reranking.
- RRF fusion.
- Source-cited answer generation.

Technology stack:
FastAPI, PostgreSQL, Redis, Qdrant, LlamaIndex, LangChain, vLLM, and OpenTelemetry.

### Indic Book Metadata Extractor

Developed an OCR-to-structured-metadata pipeline for scanned Indic-language books.

Key capabilities:
- Extraction of 52 bibliographic fields.
- OCR using Tesseract and PaddleOCR.
- Rule-based extraction, NER, fuzzy dictionary matching, and LLM reasoning.
- Per-field confidence scoring.
- Wikidata-mapped metadata extraction.
- Search across more than 10,000 records.

## Engineering Considerations

When designing knowledge systems, I pay attention to:

- Document parsing and chunking quality.
- Metadata design and filtering.
- Retrieval precision and recall.
- Hybrid retrieval and reranking.
- Source attribution and traceability.
- Confidence-aware extraction.
- Indexing and query performance.
- Asynchronous ingestion and processing.

## Technologies

- Retrieval: BM25, HyDE, Cross-Encoder, RRF
- Vector databases: Qdrant, PostgreSQL/pgvector
- Frameworks: LangChain, LlamaIndex
- Backend: Python, FastAPI
- Infrastructure: Redis, Celery, PostgreSQL
- Observability: OpenTelemetry
