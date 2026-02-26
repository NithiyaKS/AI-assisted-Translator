# Domain-Aware AI Translation Enhancement System

## High-Level Architecture (Simplified)

------------------------------------------------------------------------

# 1. Design Principles

-   API-First Architecture
-   Single Deployable Application (No Microservices)
-   No Versioning
-   No Approval Workflow
-   No Embedding Updates
-   Simple Hybrid Retrieval
-   Azure OpenAI for Embeddings
-   Claude for LLM Translation

------------------------------------------------------------------------

# 2. System Overview

This system performs domain-aware translation for UI strings using:

-   Azure OpenAI → Generate embeddings
-   Elasticsearch → Hybrid search (BM25 + Vector)
-   Claude (LLM) → Translation generation
-   Single backend service → Handles API, retrieval, and translation
    logic
-   Optional lightweight web interface (future)

------------------------------------------------------------------------

# 3. Architecture Order (As Requested)

## Step 1 --- API Layer (Primary Entry Point)

Single REST API service.

Main Endpoint:

POST /translate

Request: { "key": "BTN_SAVE", "source_text": "Save Changes",
"languages": \["de", "es", "fr"\] }

Process: 1. Generate embedding using Azure OpenAI 2. Perform hybrid
search in Elasticsearch 3. Build context (Top 5 results) 4. Send
structured prompt to Claude 5. Return structured JSON response

Response: { "key": "BTN_SAVE", "translations": { "de": "...", "es":
"...", "fr": "..." } }

------------------------------------------------------------------------

## Step 2 --- Database Layer

### Elasticsearch (Single Index)

Purpose: - Store existing bilingual reference translations - Enable
hybrid search

Index: ui_translation_reference

Fields: - key (keyword) - source_text (text) - target_text (text) -
target_language (keyword) - domain (keyword) - embedding_vector
(dense_vector)

Hybrid Search Formula:

Final Score = 0.5 \* Vector Similarity + 0.5 \* BM25 Score

Top 5 results used as retrieval context.

Note: - No embedding updates - No versioning - Static reference dataset

------------------------------------------------------------------------

## Step 3 --- Web Layer (Optional)

Lightweight web interface (future phase):

-   Upload CSV
-   Call /translate API
-   Download translated CSV

Web layer does NOT contain business logic. It simply consumes the REST
API.

------------------------------------------------------------------------

# 4. Execution Flow

1.  Client sends translation request
2.  API generates embedding (Azure OpenAI)
3.  Hybrid search in Elasticsearch
4.  Context built from Top 5 matches
5.  Claude generates multilingual translations
6.  API returns structured JSON

------------------------------------------------------------------------

# 5. Deployment Model

Single Deployable Service:

-   Backend API (Containerized)
-   Elasticsearch (On-prem or managed)
-   Azure OpenAI (Embeddings)
-   Claude API (Translation)

No microservices. No approval workflow. No embedding refresh logic.

------------------------------------------------------------------------

# 6. Characteristics

Domain: UI Throughput: \<1000 strings/day Architecture: Simple
Monolithic Service Retrieval: Hybrid (50/50) Embeddings: Azure OpenAI
Translation LLM: Claude Human-in-loop: Not required Memory Growth: Not
required Versioning: Not required

------------------------------------------------------------------------

# End of High-Level Architecture
