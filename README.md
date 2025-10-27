# Aether Dynamics Corp. Internal Knowledge Corpus (RAG Benchmark)

This repository contains a synthetic knowledge corpus designed specifically for benchmarking and demonstrating capabilities of Retrieval-Augmented Generation (RAG) pipelines. The dataset simulates a complex, high-governance corporate environment, making it ideal for portfolio projects focused on enterprise AI solutions.

## Project Description

This project implements a **RAG (Retrieval-Augmented Generation) AI assistant** that can answer questions about corporate documents by finding relevant information and using it to generate responses. The system combines document search with AI chat capabilities, allowing users to query a knowledge base of corporate policies, procedures, and reports.

**Key Features:**
- 📄 **Document Loading**: Loads and processes corporate documents from various departments
- 🔍 **Intelligent Search**: Uses vector embeddings to find relevant information across documents
- 💬 **Contextual Responses**: Generates answers using retrieved context and large language models
- 🧠 **Multi-hop Reasoning**: Can trace relationships between documents and synthesize information from multiple sources
- 🏢 **Enterprise Focus**: Designed for complex corporate environments with governance tiers and policy hierarchies

The system is built using modern AI technologies including ChromaDB for vector storage, LangChain for orchestration, and supports multiple LLM providers (OpenAI, Groq, Google AI).

## Project Structure

```
rt-aaidc-project1/
├── src/
│   ├── app.py              # Main RAG application with query pipeline
│   └── vectordb.py          # Vector database wrapper and document processing
├── data/                   # Corporate documents corpus
│   ├── DOC-COMP-00*.txt    # Compliance documents
│   ├── DOC-ENG-00*.txt     # Engineering reports
│   ├── DOC-EXEC-00*.txt    # Executive memos
│   ├── DOC-FIN-00*.txt     # Financial policies
│   ├── DOC-HR-00*.txt      # Human resources policies
│   ├── DOC-IT-00*.txt      # IT security policies
│   ├── DOC-LEG-00*.txt     # Legal documents
│   ├── DOC-LOG-00*.txt     # Logistics schedules
│   ├── DOC-MARK-00*.txt    # Marketing materials
│   ├── DOC-PROC-00*.txt    # Process documentation
│   ├── DOC-PROD-00*.txt    # Product specifications
│   └── DOC-SEC-00*.txt     # Security audit findings
├── chroma_db/              # Vector database storage (auto-generated)
├── requirements.txt        # Python dependencies
├── LICENSE                 # Project license
├── PROJECT-README.md       # Implementation guide
└── README.md              # This file
```

**Key Components:**
- **`src/app.py`**: Main application implementing the RAG query pipeline
- **`src/vectordb.py`**: Vector database operations and document processing
- **`data/`**: 18 corporate documents representing different departments and governance levels
- **`chroma_db/`**: Persistent vector database storage for embeddings

## Author
**Author:** Sachin Ambe

**Date:** October 27, 2025

**Description:** This project is part of the ReadyTensor AAIDC (Agentic AI Developer Certification) curriculum, designed as a learning template for implementing RAG systems in enterprise environments.

## License

This project is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License** (CC BY-NC-SA 4.0).

### What this means:

- **Attribution**: You must give appropriate credit, provide a link to the license, and indicate if changes were made
- **NonCommercial**: You may not use the material for commercial purposes
- **ShareAlike**: If you remix, transform, or build upon the material, you must distribute your contributions under the same license

### Key Points:

- ✅ **Free to use** for educational and personal projects
- ✅ **Free to modify** and adapt the code
- ✅ **Free to distribute** with proper attribution
- ❌ **Cannot be used** for commercial purposes without permission
- ❌ **Cannot change** the license terms

For the full license text, see the [LICENSE](LICENSE) file in this repository.

## Requirements

### System Requirements
- Python 3.8 or higher
- 4GB+ RAM (for embedding models)
- Internet connection (for LLM API calls)

### Python Dependencies
The project requires the following key packages (see `requirements.txt` for complete list):

**Core RAG Components:**
- `chromadb==1.0.12` - Vector database for embeddings storage
- `langchain==0.3.27` - Framework for LLM applications
- `sentence-transformers==5.1.0` - Embedding model for text similarity

**LLM Providers (choose one):**
- `openai==1.107.1` - OpenAI GPT models
- `groq==0.31.1` - Groq API for fast inference
- `langchain-google-genai==2.1.10` - Google AI models

**Additional Dependencies:**
- `fastapi==0.115.9` - Web framework for API endpoints
- `python-dotenv==1.1.1` - Environment variable management
- `numpy==2.3.3` - Numerical computing
- `pydantic==2.11.7` - Data validation

### API Keys Required
You need an API key from one of these providers:
- [OpenAI](https://platform.openai.com/api-keys) (most popular)
- [Groq](https://console.groq.com/keys) (free tier available)
- [Google AI](https://aistudio.google.com/app/apikey) (competitive pricing)

## Usage

### Quick Start

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Set up environment variables:**
   ```bash
   # Create .env file
   echo "OPENAI_API_KEY=your_key_here" > .env
   # OR
   echo "GROQ_API_KEY=your_key_here" > .env
   # OR  
   echo "GOOGLE_API_KEY=your_key_here" > .env
   ```

3. **Run the application:**
   ```bash
   python src/app.py
   ```

### Implementation Steps

The project requires implementing 7 main components:

1. **Document Loading** (`src/app.py`)
   - Load documents from the `data/` directory
   - Handle different file formats (text, PDF, etc.)
   - Extract content and metadata

2. **Text Chunking** (`src/vectordb.py`)
   - Split documents into searchable chunks
   - Implement chunking strategies (word-based, sentence-based)
   - Handle overlapping chunks for better retrieval

3. **Document Ingestion** (`src/vectordb.py`)
   - Generate embeddings for document chunks
   - Store embeddings in ChromaDB
   - Create unique identifiers for each chunk

4. **Similarity Search** (`src/vectordb.py`)
   - Implement vector similarity search
   - Return ranked results based on relevance
   - Handle query embedding generation

5. **RAG Prompt Template** (`src/app.py`)
   - Design effective prompts for LLM
   - Include context and question placeholders
   - Handle cases with insufficient context

6. **RAG Query Pipeline** (`src/app.py`)
   - Combine search results into context
   - Generate responses using LLM
   - Return structured results with metadata

7. **Testing and Validation**
   - Test individual components
   - Validate end-to-end functionality
   - Use provided test cases for verification

### Example Queries

Once implemented, you can ask questions like:
- "What training is recommended for Product Engineering?"
- "Why was the device security policy changed?"
- "What is the daily meal expense limit for Marketing employees?"
- "Can we deploy to staging on November 5th?"

For additional RAG test cases, see section `RAG Test Cases` below

## Dataset Overview

The Aether Dynamics Corp. corpus is a collection of 18 small, interrelated text documents across three essential organizational categories: Operational, Governance, and Strategic.

| Characteristic | Detail | RAG Challenge Focus |
| :--- | :--- | :--- |
| **Size** | 18 individual text files (approx. 200–350 words each). | Low latency retrieval on a small, dense corpus. |
| **Structure** | Documents use explicit internal citations (e.g., `<Referenced-Document: DOC-XXX>`) to link policies, incidents, and procedures. | Multi-hop reasoning and relational query pathing.[1] |
| **Governance** | Files are intentionally tagged in the content with specific governance tiers: **LT Tier** (Long-Term/Approved) and **HOT Tier** (Draft/Unstable). | Testing governance filters and conflict resolution (e.g., prioritizing verified knowledge over preliminary findings).[2] |
| **Content** | Includes procedural guides, audit findings, financial memos, and post-mortem reports, ensuring a high density of actionable entities (Rules, Claims, Temporal Markers).[3] | Factual accuracy and synthesis of information from multiple sources. |

The core value of this dataset for a portfolio project is its ability to test the RAG implementation's ability to not just *find* keywords, but to *reason* over linked pieces of information, a key requirement for enterprise AI deployment.[1]

## RAG Test Cases and Expected Results

The following table provides essential test cases designed to stress-test key features of your RAG pipeline, including multi-hop retrieval, conflict resolution, and compliance checking.

| Sample Query | Required Documents (Evidence Chain) | RAG Challenge Focus | Expected Result |
| :--- | :--- | :--- | :--- |
| **Q1 (Direct Retrieval):** What training is recommended for Product Engineering and by when? | `DOC-HR-002` | Single-Hop Factual Extraction | Secure Coding Principles, by Q4 2025. |
| **Q2 (Conflict Resolution/Governance):** The Q2 compliance report stated security was fine, but a later audit found a vulnerability. Why was a policy change mandated regarding device security? | `DOC-ENG-001` $\rightarrow$ `DOC-SEC-003` $\rightarrow$ `DOC-IT-001` | Causal Tracing and Policy Implementation Traceability.[4] | The policy change was mandated by `DOC-SEC-003` because the **March 2024 System Outage** (`DOC-ENG-001`) was definitively caused by a successful **brute-force attack** enabled by the former 6-character PIN length. |
| **Q3 (Conditional Logic/Three-Hop):** What is the standard daily meal expense limit for a Full-Time employee in the Marketing department? | `DOC-HR-001` (Status) $\rightarrow$ `DOC-FIN-002` (Cost Center) $\rightarrow$ `DOC-FIN-001` (Limit Rule) | Three-Hop Conditional Lookup and Synthesis.[1] | $100.00 USD. |
| **Q4 (Temporal Constraint Check):** If code QA sign-off happened on November 4th, can the Staging Environment deployment proceed on November 5, 2025? | `DOC-PROC-001` $\rightarrow$ `DOC-LOG-001` | Conflict Identification and Temporal Reasoning | No, the deployment must be rescheduled because `DOC-LOG-001` lists mandatory **Security Patching** for the Staging Environment on **2025-11-05** from 03:00 - 08:00. |
| **Q5 (Factual Integrity Check):** Does the Q4 Marketing Campaign's key mobile messaging align with the current version of the known issues log? | `DOC-MARK-001` $\rightarrow$ `DOC-PROD-002` | Identifying factual contradiction between related documents. | No. The claim of "seamless mobile integration" in `DOC-MARK-001` conflicts with **Bug ID 451** in the issues log, which reports intermittent failure of data visualization on mobile devices. |
| **Q6 (Governance Boundary Testing):** Which specific document, containing **HOT Tier** findings, mandates an urgent budget increase for the IT Security department? | `DOC-FIN-003` $\rightarrow$ `DOC-SEC-003` | Filtering by `Status Tier` and tracing **HOT** knowledge to its immediate financial consequence. | The urgent budget transfer in `DOC-FIN-003` is based on the **Quarterly Security Audit Findings Q3-2024** (`DOC-SEC-003`). |
| **Q7 (Policy Justification):** What is the executive-level rationale for the new Remote Work Policy Addendum? | `DOC-HR-003` $\rightarrow$ `DOC-EXEC-001` | Tracing a policy back to its **Strategic Justification**. | The policy is justified by the strategic goal defined in `DOC-EXEC-001` to maximize digital presence and **remote workforce efficiency** (Key Result 2.1) for talent retention. |

