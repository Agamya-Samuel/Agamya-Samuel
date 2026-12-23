
# Generative AI Engineering

## Overview

My Generative AI work focuses on building practical AI-powered applications and integrating language models into production-oriented systems.

My experience spans LLM inference, fine-tuning, model integration, document processing, and combining generative models with conventional software systems.

## Core Areas

### LLM Integration
- Integrating language models into backend applications.
- Building LLM-powered workflows and application features.
- Working with locally hosted models through Ollama and inference infrastructure such as vLLM.
- Integrating models through APIs and model-routing infrastructure.

### Fine-tuning
- QLoRA-based fine-tuning workflows.
- Experience with Unsloth and PEFT.
- Applying fine-tuning to domain-specific knowledge tasks.
- Understanding the role of fine-tuning alongside retrieval-based approaches.

### Model Inference
- Working with vLLM for model serving and inference.
- Exploring local inference using Ollama.
- Understanding inference constraints, including compute resources and deployment considerations.

### Document Intelligence
- OCR-based document processing.
- Extracting structured information from scanned PDFs.
- Combining OCR, rule-based extraction, NER, fuzzy matching, and LLM reasoning.
- Confidence scoring and evidence tracking for extracted fields.

## Relevant Projects

### Indic Book Metadata Extractor
Built an OCR-to-structured-metadata pipeline for scanned Indic-language books.

- Extracts 52 bibliographic metadata fields.
- Combines OCR, rule-based extraction, NER, dictionary matching, and LLM reasoning.
- Uses Tesseract, PaddleOCR, and Qwen-based inference.
- Supports confidence scoring and Wikibase-oriented metadata workflows.

### Intelligent Domain Knowledge Platform
Built a domain-specific question-answering platform combining QLoRA fine-tuning and retrieval-augmented generation.

- QLoRA fine-tuning using Unsloth and PEFT.
- Integrated retrieval methods including HyDE, BM25, cross-encoder reranking, and RRF.
- Designed for source-cited answers and reduced hallucination risk.

## Technologies

- Models and inference: Ollama, vLLM
- Fine-tuning: QLoRA, Unsloth, PEFT
- LLM frameworks: LangChain, LlamaIndex
- Supporting systems: FastAPI, PostgreSQL, Redis, Qdrant

## Engineering Approach

I approach Generative AI as an application-engineering discipline rather than treating model calls as standalone features.

Important considerations include:
- Reliability and observability.
- Retrieval quality and source attribution.
- Inference cost and resource constraints.
- Integration with existing backend systems.
- Structured outputs and confidence-aware processing.

## Learning and Development

I continue exploring model architectures, inference optimization, quantization, fine-tuning techniques, and open-weight models.
