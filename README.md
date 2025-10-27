# Aether Dynamics Corp. Internal Knowledge Corpus (RAG Benchmark)

This repository contains a synthetic knowledge corpus designed specifically for benchmarking and demonstrating capabilities of Retrieval-Augmented Generation (RAG) pipelines. The dataset simulates a complex, high-governance corporate environment, making it ideal for portfolio projects focused on enterprise AI solutions.

## 1. Dataset Overview: Aether Dynamics Corp.

The Aether Dynamics Corp. corpus is a collection of 18 small, interrelated text documents across three essential organizational categories: Operational, Governance, and Strategic.

| Characteristic | Detail | RAG Challenge Focus |
| :--- | :--- | :--- |
| **Size** | 18 individual text files (approx. 200–350 words each). | Low latency retrieval on a small, dense corpus. |
| **Structure** | Documents use explicit internal citations (e.g., `<Referenced-Document: DOC-XXX>`) to link policies, incidents, and procedures. | Multi-hop reasoning and relational query pathing.[1] |
| **Governance** | Files are intentionally tagged in the content with specific governance tiers: **LT Tier** (Long-Term/Approved) and **HOT Tier** (Draft/Unstable). | Testing governance filters and conflict resolution (e.g., prioritizing verified knowledge over preliminary findings).[2] |
| **Content** | Includes procedural guides, audit findings, financial memos, and post-mortem reports, ensuring a high density of actionable entities (Rules, Claims, Temporal Markers).[3] | Factual accuracy and synthesis of information from multiple sources. |

The core value of this dataset for a portfolio project is its ability to test the RAG implementation's ability to not just *find* keywords, but to *reason* over linked pieces of information, a key requirement for enterprise AI deployment.[1]

## 2. RAG Test Cases and Expected Results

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

