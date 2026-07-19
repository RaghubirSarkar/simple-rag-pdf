# RAG Pipeline for PDF Financial Reports

A Retrieval-Augmented Generation (RAG) pipeline that ingests company financial reports (PDFs), embeds them into a vector store, and answers stock/financial analysis questions grounded in that data — e.g. estimated net sales, net income, and EBITDA growth projections.

## Introduction

This project is split into two independent notebooks, each covering one half of a RAG workflow:

- **Ingestion Pipeline** ([notebooks/ingestion-pipeline.ipynb](notebooks/ingestion-pipeline.ipynb)) — Loads PDF financial reports, splits them into overlapping text chunks, generates embeddings for each chunk, and persists them into a local FAISS vector store for later retrieval.
- **Retrieval Pipeline** ([notebooks/retrieval-pipeline.ipynb](notebooks/retrieval-pipeline.ipynb)) — Loads the saved FAISS vector store, retrieves the most relevant chunks for a user's question, and passes them to an LLM (guided by a financial-analyst system prompt) to generate a grounded answer along with its source citations.

Together, these let you ask natural-language questions like:
- *What are the estimated net sales and net income for fiscal years 2027 and 2028?*
- *What is the projected growth rate for EBITDA between 2026 and 2027?*

and get answers sourced directly from the underlying report text, rather than from the LLM's own general knowledge.

## Folder Structure

```
rag-pipeline-pdf/
├── documents/                          # Source PDF financial reports
├── notebooks/
│   ├── ingestion-pipeline.ipynb        # Loads, chunks, embeds & stores documents
│   └── retrieval-pipeline.ipynb        # Retrieves context & answers questions
├── vectorstore/                        # Persisted FAISS index (index.faiss, index.pkl)
├── .env.example                        # Template for required environment variables
├── pyproject.toml                      # Project dependencies (managed by uv)
└── uv.lock                             # Locked dependency versions
```

## Prerequisites

- Python >= 3.14
- [uv](https://docs.astral.sh/uv/) — Python package and project manager
- An OpenAI API key with access to embedding and chat completion models

## Setup with uv

Install dependencies and create the virtual environment:

```bash
uv sync
UV sync --all-groups
```

## Configuration

Copy the example environment file and add your API key:

```bash
cp .env.example .env
```

Then edit `.env`:

```
API_KEY=your_api_key_here
```

## Running the Pipeline

### 1. Ingestion (embeddings already generated — optional to re-run)

> **Note:** The ingestion pipeline has already been executed for the three sample reports in `documents/`, and the resulting embeddings are already saved in the `vectorstore/` folder (`index.faiss`, `index.pkl`). You can skip straight to the retrieval pipeline below and use the existing vector store directly. Re-run ingestion only if you add new/updated PDF reports.

If you do need to (re-)run ingestion:

1. Place your PDF report(s) in the `documents/` folder.
2. Open `notebooks/ingestion-pipeline.ipynb`.
3. Run all cells top to bottom:
   - Loads each PDF with `PyPDFLoader`.
   - Splits the text into chunks using `RecursiveCharacterTextSplitter`.
   - Generates embeddings using OpenAI's `text-embedding-ada-002` model.
   - Stores the resulting vectors in a local FAISS index under `vectorstore/`.

### 2. Retrieval & Question Answering

1. Open `notebooks/retrieval-pipeline.ipynb`.
2. Run the setup cells to load environment variables, embeddings, and the FAISS vector store from `vectorstore/`.
3. The notebook builds a `RetrievalQA` chain backed by a financial-analyst system prompt that restricts the model to answering only from retrieved report context.
4. Update the `query` variable with your question, e.g.:
   ```python
   query = "What are the estimated net sales and net income for fiscal years 2027 and 2028?"
   ```
5. Run the invocation cell to get the answer along with cited source chunks (document name and page number).

## Sample Questions

Example questions you can ask via the retrieval pipeline. Since the vector store can hold reports for multiple companies, replace `{company_name}` with the specific company you want to query so retrieval pulls chunks from the right report.

1. Which business segment currently contributes the largest share of **{company_name}'s** net sales, and how has its revenue changed between 2024 and 2026?
2. What is the geographical breakdown of sales for **{company_name}**, and which region is the primary driver of its revenue?
3. How much of **{company_name}'s** revenue is derived from IT services compared to the sale of IT equipment and software licenses?
4. What are **{company_name}'s** estimated net sales and net income for the fiscal years 2027 and 2028?
5. What is **{company_name}'s** projected growth rate for EBITDA between 2026 and 2027?
6. How is **{company_name}'s** net margin expected to evolve from 2026 through the 2029 forecast?
7. What is **{company_name}'s** net debt position for 2027 and 2028, and does it indicate a strong financial standing?
8. How does **{company_name}'s** estimated P/E ratio for 2027 compare to its 5-year average P/E?
9. What is **{company_name}'s** Price to Book (P/B) ratio forecasted for 2028?
10. Based on **{company_name}'s** 2027 estimates, what is the projected dividend yield, and is the stock considered a high-dividend option?
11. What are **{company_name}'s** projected Return on Equity (ROE) and Return on Assets (ROA) for 2027 and 2028?
12. How do **{company_name}'s** operating margins (EBIT margin) compare across the 2027 and 2028 estimates?
13. What is the current mean consensus among the analysts covering **{company_name}** stock (e.g., Outperform, Hold, Sell)?
14. What is the average analyst target price for **{company_name}**, and how does it compare to the last close price?
15. How has the analyst consensus for **{company_name}** evolved over the last 18 months in terms of "Buy" vs. "Sell" recommendations?
16. **{company_name}'s** report mentions a "rate of surprise" regarding annual profits; how did the actual EPS compare to estimates in 2026?
17. How does **{company_name}'s** Year-to-Date (YTD) stock performance compare to its major competitors?
18. What is **{company_name}'s** MSCI ESG score, and how does it rank against its industry peers?
19. What are the short-term, medium-term, and long-term technical trends for **{company_name}** stock, and what are the key support and resistance levels?
20. What are the primary strengths and weaknesses of **{company_name}** as identified in the summary of its report?

## Models Used

- **Embedding model:** `text-embedding-ada-002` (OpenAI) — used to convert PDF text chunks into vector embeddings for similarity search.
- **Chat/completion model:** `gpt-4o` (OpenAI), `temperature=0` — used to generate grounded answers from retrieved context, prioritizing deterministic, fact-based responses over creative variation.

## Tech Stack

- [LangChain](https://python.langchain.com/) (`langchain`, `langchain-classic`, `langchain-community`, `langchain-openai`) — orchestration of loaders, splitters, and QA chains
- [FAISS](https://github.com/facebookresearch/faiss) (`faiss-cpu`) — local vector similarity search
- [pypdf](https://pypdf.readthedocs.io/) — PDF text extraction
- [tiktoken](https://github.com/openai/tiktoken) — tokenization for OpenAI models
- [python-dotenv](https://github.com/theskumar/python-dotenv) — environment variable management
