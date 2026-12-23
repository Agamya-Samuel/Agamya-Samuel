
# Agentic AI Engineering

## Overview

My interest in Agentic AI is centered on building systems that can use tools, interact with external services, coordinate workflows, and perform useful tasks beyond a single LLM response.

My broader engineering background in APIs, backend systems, databases, and distributed services provides the foundation for building agent-enabled applications.

## Core Areas

### Tool Integration
- Connecting LLM-powered applications with external APIs and services.
- Designing reusable interfaces for tools and integrations.
- Exposing application capabilities through structured interfaces.
- Handling tool inputs, outputs, and execution errors.

### Agent Workflows
- Designing multi-step LLM-powered workflows.
- Integrating retrieval and external information into application workflows.
- Exploring orchestration patterns for coordinating tools and model calls.
- Separating deterministic application logic from model-driven decisions.

### Model and Provider Integration
- Integrating models through APIs and inference services.
- Exploring model routing and provider abstraction.
- Working with LangChain and LangGraph ecosystems.

### Reliability Considerations

Agentic systems require more than a capable model. Important engineering concerns include:

- Input validation and structured outputs.
- Tool execution boundaries and error handling.
- Observability and execution tracing.
- Retry behavior and workflow state.
- Latency, cost, and resource management.
- Human oversight for sensitive or consequential operations.

## Relevant Work

### BigShip AI Agent

Developed an AI agent integration as part of the BigShip SDK ecosystem, alongside reusable TypeScript and Python SDKs.

The SDK work provides reusable interfaces for shipping operations, order management, rate calculation, and tracking.

### Intelligent Domain Knowledge Platform

Developed a knowledge-oriented AI application combining LLM fine-tuning and retrieval workflows.

This work demonstrates the integration of model reasoning with external knowledge retrieval and source-cited responses.

## Technologies and Ecosystem

- LangChain
- LangGraph
- OpenRouter
- Python
- TypeScript
- FastAPI
- Node.js
- REST APIs
- PostgreSQL
- Redis
- Qdrant
- vLLM

## Engineering Principles

- Prefer deterministic code for operations that do not require model reasoning.
- Keep tool interfaces explicit and reusable.
- Validate model-generated inputs before execution.
- Make workflows observable and debuggable.
- Treat permissions and execution boundaries as first-class design concerns.
- Evaluate agents by task completion and reliability, not merely response quality.

## Ongoing Exploration

I am interested in agent orchestration, persistent agent state, tool-use reliability, multi-agent coordination, and self-hosted agent infrastructure.

These are ongoing areas of exploration and should not automatically be interpreted as production experience.
