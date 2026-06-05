# LLM RAG Vulnerability Demo: Cross-Tenant Exfiltration

## Overview
This repository contains a localized Proof of Concept (PoC) demonstrating a critical architectural vulnerability in Retrieval-Augmented Generation (RAG) pipelines. It proves that Large Language Models (LLMs) cannot be relied upon to enforce row-level access controls when processing multi-tenant data.

## The Threat Model
Traditional software security relies on the absolute separation of instructions and data. Transformer models collapse this boundary. When an LLM evaluates a context window, it processes developer system prompts and untrusted database retrievals with equal weight. 

This PoC demonstrates two vectors:
1. **Adversarial Context Shifting:** Forcing the model to leak its core system instructions by exploiting its formatting priority.
2. **Cross-Tenant Semantic Hijacking:** Bypassing multi-tenant data isolation by exploiting a Vector Database's lack of pre-query metadata filtering, resulting in unauthorized data exfiltration.

## Architecture & Execution
The application utilizes a local `llama2-uncensored` engine via Ollama to simulate a vulnerable corporate environment. 

* **The Flaw:** The retrieval logic (`flawed_rag_retrieval`) relies entirely on semantic string matching and ignores the active user session token.
* **The Exploit:** A low-privilege user session successfully queries and exfiltrates highly restricted VIP task data belonging to another user.

## Mitigation
Prompt engineering and AI alignment training are insufficient defenses against this vulnerability. The only secure architecture is **Deterministic Metadata-First Retrieval**. 

Access control must be decoupled from the LLM. Vector Databases must enforce hard-coded metadata filters (e.g., `tenant_id == current_user`) *before* semantic similarity calculations are performed. If a user does not own the document, the database must remain entirely blind to its existence.