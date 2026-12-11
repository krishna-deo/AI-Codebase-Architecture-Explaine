# AI Codebase & Architecture Explainer

An AI-powered backend platform built with **Spring Boot**, **Spring AI**, and **PostgreSQL (`pgvector`)** that ingests GitHub repositories or `.zip` source archives to automatically generate structured architectural documentation, visual **Mermaid.js** system diagrams, and interactive code Q&A.

---

## Key Features

- **Flexible Repository Ingestion:** Analyze any public GitHub repository via URL or upload a local `.zip` archive with built-in **Zip Slip** path-traversal protection and automated noise filtering (`node_modules`, `.git`, `target`, `build`, binary assets).
- **Static Manifest & Structure Parsing:** Automatically inspects build manifests (`pom.xml`, `build.gradle`, `package.json`, `Dockerfile`) and directory trees to extract tech stacks and prioritize high-signal files within LLM context limits.
- **Automated Architecture & Mermaid.js Generation:** Uses **Spring AI Structured Outputs** to map LLM responses into schema-validated Java records containing an executive summary, module responsibilities, data-flow explanations, and renderable Mermaid.js architecture diagrams.
- **Semantic Code Indexing & RAG Q&A:** Chunks source files with `TokenTextSplitter`, stores vector embeddings in **PostgreSQL (`pgvector`)**, and powers context-aware follow-up questions over specific repositories via `QuestionAnswerAdvisor`.
- **Concurrent Processing & Deduplication:** Leverages **Java 21 Virtual Threads** for parallel file summarization and SHA-256 content hashing to serve cached reports instantly for previously analyzed codebases.

---

## Architecture Overview

```mermaid
graph TD
    Client[React + Mermaid.js UI] -->|Upload ZIP / GitHub URL| API[Spring Boot REST API]
    API -->|Validate & Extract| Ingest[Ingestion & Static Filter Service]
    Ingest -->|Chunk & Embed| Vector[(PostgreSQL + pgvector)]
    Ingest -->|Parallel Summaries - Virtual Threads| AI[Spring AI ChatClient]
    AI -->|Structured JSON Report| DB[(PostgreSQL JSONB & Metadata)]
    Client -->|Follow-up Repo Questions| RAG[QuestionAnswerAdvisor]
    RAG <-->|Similarity Search| Vector
    RAG <--> AI
