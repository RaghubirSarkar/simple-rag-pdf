# Writeup: RAG Pipeline for PDF Financial Reports

## Problem Statement

You are working on an AI-powered document assistant tasked with retrieving meaningful insights from long documents. To build this assistant, you must:
- Load and chunk multiple PDF files
- Convert the chunks into embeddings using OpenAI models
- Store the embeddings in an FAISS vector database
- Query the vectorstore to retrieve the most relevant chunk for a given user question

## Approach / Architecture

The problem was split into two independent pipelines, each responsible for one half of the RAG workflow:

1. **Ingestion Pipeline** — Handles everything that needs to happen once (or whenever documents change): loading the PDF financial reports, splitting them into overlapping chunks, generating embeddings for each chunk using OpenAI's embedding model, and persisting those embeddings into a local FAISS vector store.
2. **Retrieval Pipeline** — Handles everything that happens per user query: embedding the incoming question, performing a similarity search against the FAISS store to fetch the most relevant chunks, and passing those chunks as context to an LLM (guided by a financial-analyst system prompt) to generate a grounded, source-cited answer.

Separating these two concerns means ingestion only needs to be re-run when new or updated documents are added, while retrieval can be run repeatedly and cheaply against the already-built vector store for any number of questions.

![Architecture Diagram](architecture.png)

## Challenges Faced

- The live class covered usage of the `AzureOpenAI` classes (`AzureOpenAIEmbeddings`, `AzureChatOpenAI`), but since I was using a plain OpenAI API key rather than an Azure OpenAI deployment, I had to identify and switch to the corresponding standard OpenAI classes (`OpenAIEmbeddings`, `ChatOpenAI`) from `langchain_openai`.
- I wanted the generated embeddings to be persisted to local storage rather than recomputed on every run, so the ingestion pipeline saves the FAISS index locally (`vectorstore/index.faiss`, `vectorstore/index.pkl`) and the retrieval pipeline simply loads it back with `FAISS.load_local(...)` instead of re-embedding the documents each time.

## Result

**Question asked:**
> How is HDFC's net margin expected to evolve from 2026 through the 2029 forecast?

**Answer received:**
> Based on the provided context, HDFC's net margin is expected to evolve as follows from 2026 through the 2029 forecast:
> - **2026**: Net Margin is projected to be 42.00%
> - **2027**: Net Margin is projected to be 44.00%
> - **2028**: Net Margin is projected to be 46.00%
> - **2029**: Net Margin is projected to be 48.00%
>
> These figures are projections and should be considered as estimates.

**--- Sources ---**

Source 1 (`../documents/HDFC-BANK-LIMITED.pdf`, page 0):
> Banks Other Banks Income Statement Evolution Million INR Sales Net income Net Margin 2022 2023 2024 2025 2026 2027 2028 2029 0 1,000,000 2,000,000 3,000,000 36.00% 38.00% 40.00% 42.00% 44.00% ©marketscreener.com - S&P Global Market Intelligence Managers Managers Title Srinivasan Vaidyanathan Director of Finance/CFO Ramesh Lakshminarayanan Chief Tech/Sci/R&D Officer Taposh Saha Chief Tech/Sci/R&D Officer Rakesh Kumar Rajput Compliance Officer Kaizad Maneck Bharucha Director/Board Member

## Learnings / Future Improvements

- Learn about cloud vector databases like Pinecone for production usage.
- Learn about different architectures of RAG systems.
- Learn about how to use RAG within agentic AI systems.
