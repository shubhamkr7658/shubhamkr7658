<!-- GitHub Profile README for Shubham Kumar (shubhamkr7658) -->
<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Shubham Kumar — AI Agents, RAG Pipelines, Full-Stack Systems & C++ DSA" />

<br/><br/>

# Hi, I'm Shubham Kumar
### **B.Tech CSE '28 @ NIT Jalandhar · AI Agents, RAG Pipelines, Full-Stack Systems & C++ DSA**

*Jalandhar, Punjab, India · Open to Software Engineering Internships (Hyderabad / Bangalore)*

<br/>

<a href="https://www.linkedin.com/in/shubham-kumar-a34582202/"><img src="https://img.shields.io/badge/LinkedIn-Shubham_Kumar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0D1117" alt="LinkedIn" /></a>
<a href="https://leetcode.com/u/Shubham76588/"><img src="https://img.shields.io/badge/LeetCode-Shubham76588-FFA116?style=for-the-badge&logo=leetcode&logoColor=black&labelColor=0D1117" alt="LeetCode" /></a>
<a href="mailto:Shubhamkr76588@gmail.com"><img src="https://img.shields.io/badge/Email-Shubhamkr76588%40gmail.com-10B981?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0D1117" alt="Email" /></a>
<a href="https://github.com/shubhamkr7658/dsa"><img src="https://img.shields.io/badge/DSA_Repo-484_Commits-00599C?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=0D1117" alt="DSA Repo" /></a>

</div>

---

<div align="center">

## Executive Summary

I am **Shubham Kumar**, a **B.Tech Computer Science and Engineering ('28)** undergraduate at **Dr. B. R. Ambedkar National Institute of Technology Jalandhar (NIT Jalandhar)**.  
My engineering focus sits at the intersection of **governed AI agents, hybrid RAG pipelines, full-stack web systems, and algorithmic problem solving in C++**.

| Area | Verified Focus & Highlights |
| :--- | :--- |
| **Agentic AI & RAG** | Built `governed-triage-agent` with **PostgreSQL 17 + pgvector**, `BAAI/bge-reranker-base`, read-only **MCP v2**, ML pre-router, and **LangGraph + PostgresSaver HITL** gates |
| **Full-Stack Systems** | Shipped MERN and Python/FastAPI applications featuring **SSE streaming**, **Socket.io**, **JWT + bcrypt** auth, **RBAC**, and atomic SQL transactions |
| **Competitive Programming** | **484 commits** of C++ LeetCode solutions in [`dsa`](https://github.com/shubhamkr7658/dsa) · **LeetCode Weekly Contest 532** Rank **5,988 / 35,691** (Top 16.8%) |
| **Data Science & Security** | **NPTEL Python for Data Science** Elite (83%, Top 5% of 16,840) · **RootBreach CTF 2026** 10th Rank at NIT Jalandhar |

🎯 **Goal:** Seeking **Software Engineering Internships** in **Hyderabad / Bangalore** to build reliable AI infrastructure and production backend systems.

</div>

---

<div align="center">

## Flagship Spotlight · `governed-triage-agent`

*Status: Private / Local Demo — Repo link pending*

</div>

A governed multi-stage AI triage architecture combining hybrid retrieval, ML pre-routing, human-in-the-loop (HITL) checkpoints, and streaming observability:

- **Retrieval & Reranking:** PostgreSQL 17 + `pgvector` hybrid search paired with `BAAI/bge-reranker-base`
- **Orchestration & Safety:** ML pre-router, read-only **MCP v2** server, and **LangGraph** state graph backed by `PostgresSaver` & `interrupt()` HITL gates
- **Application & Infra:** **FastAPI (SSE)** backend, **React / TypeScript / Vite** reviewer dashboard, **Docker**, and **GitHub Actions CI**

<div align="center">

| Benchmark Metric | Verified Score *(50-case suite, `LLM_PROVIDER=mock`)* |
| :--- | :--- |
| `hybrid_rerank` Recall@5 | **1.0000** |
| Pre-router Macro-F1 | **0.9186** (hard cases) · **1.0000** (synthetic) |
| HITL Escalation Recall | **100.0%** |
| Adversarial Refusal | **100.0%** |
| Unanswerable Abstention | **100.0%** |

</div>

---

<div align="center">

## Featured Projects

| Project | Summary | Core Stack | Link |
| :--- | :--- | :--- | :--- |
| **PDF RAG Assistant UI** | Document Q&A and semantic search interface *(backend repo link omitted while API keys are cleaned)* | `Node.js` `LangChain` `Qdrant` `Gemini Embeddings` `OpenRouter` `React` `Vite` | [**GitHub UI**](https://github.com/shubhamkr7658/pdf-rag-system-frontend) · [**Live UI**](https://shubhamkr7658.github.io/pdf-rag-system-frontend/) |
| **InterviewPrep** | Structured AI mock interview simulator using Groq OpenAI-compatible API *(configurable `GROQ_MODEL`; fallbacks: `openai/gpt-oss-120b`, `qwen/qwen3.8-27b`, `openai/gpt-oss-20b`)* | `MongoDB` `Express` `React` `Node.js` `Groq API` `JWT` | [**GitHub**](https://github.com/shubhamkr7658/InterviewPrep) |
| **chat-app** | Real-time messaging application with typing indicators, read receipts, and cloud image uploads | `MongoDB` `Express` `React` `Node.js` `Socket.io` `Cloudinary` | [**GitHub**](https://github.com/shubhamkr7658/chat-app) |
| **Smart-Health-Predictor** | Health risk prediction API and web interface backed by a trained ML model | `Python` `Flask` `scikit-learn` `pandas` `NumPy` | [**GitHub**](https://github.com/shubhamkr7658/Smart-Health-Predictor) |
| **Script-writer** | 3-node LangGraph workflow pipeline (`editor` → `scriptwriter` → `translator`) | `Python` `LangGraph` `LangChain` `Groq` | [**GitHub**](https://github.com/shubhamkr7658/Script-writer) |
| **feedback** | Persistent feedback collection and storage platform | `Node.js` `Express` `EJS` `MongoDB` `Mongoose` | [**GitHub**](https://github.com/shubhamkr7658/feedback) |
| **dsa** | C++ DSA & LeetCode solutions synced via LeetHub v2 (484 commits) | `C++` `Algorithms` `Data Structures` | [**GitHub**](https://github.com/shubhamkr7658/dsa) |
| **Banking Management System** | Multi-portal (Customer, Employee, Admin) banking system with RBAC and atomic transactions | `React` `Node.js` `Express` `MySQL` `JWT` `bcrypt` | *Private / Local* |

</div>

---

<div align="center">

## Technical Stack & CS Foundations

### Languages
![C++](https://img.shields.io/badge/C%2B%2B_%28DSA%29-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)

### AI, RAG & Data Science
![LangGraph](https://img.shields.io/badge/LangGraph-0F172A?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![pgvector](https://img.shields.io/badge/PostgreSQL_17_%2B_pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![BGE Reranker](https://img.shields.io/badge/BAAI%2Fbge--reranker--base-0F172A?style=for-the-badge)
![MCP v2](https://img.shields.io/badge/MCP_v2_%28Read--Only%29-0F172A?style=for-the-badge)
![Gemini API](https://img.shields.io/badge/Gemini_API-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![tidyverse](https://img.shields.io/badge/dplyr_%C2%B7_ggplot2_%C2%B7_tidyverse-1A162D?style=for-the-badge&logo=r&logoColor=white)

### Full-Stack, Databases & Infra
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI_%28SSE%29-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![JWT & bcrypt](https://img.shields.io/badge/JWT_%2B_bcrypt-0F172A?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions_CI-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

### Core Computer Science
`Algorithms (DP · Segment Trees · Fenwick Trees · Graphs · Sliding Window)` · `Operating Systems` · `DBMS` · `Computer Networks` · `Compiler Design` · `NLP`

</div>

---

<div align="center">

## Achievements & Credentials

| Achievement / Credential | Result | Verification / Link |
| :--- | :--- | :--- |
| **NPTEL Python for Data Science** *(Jul–Aug 2026)* | **Elite · 83%** (Top 5% of 16,840 candidates) | [**Verify Certificate**](https://beta.nptel.ac.in/verify/NOC-NHNM-XPE9-RX6T0) |
| **LeetCode Weekly Contest 532** | **Rank 5,988 / 35,691** (Top 16.8%) | [**Shubham76588**](https://leetcode.com/u/Shubham76588/) |
| **RootBreach CTF 2026** | **10th Rank** at NIT Jalandhar (Team SSRHON) | *NIT Jalandhar* |
| **Adobe University Hackathon 2026** | **Competed** (August 2026) | *Participant* |

</div>

---

<div align="center">

## Connect

| Channel | Handle / Address | Link |
| :--- | :--- | :--- |
| **Email** | `Shubhamkr76588@gmail.com` | [![Email](https://img.shields.io/badge/Send_Email-10B981?style=flat-square&logo=gmail&logoColor=white)](mailto:Shubhamkr76588@gmail.com) |
| **LinkedIn** | `shubham-kumar-a34582202` | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shubham-kumar-a34582202/) |
| **LeetCode** | `Shubham76588` | [![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/u/Shubham76588/) |
| **GitHub** | `shubhamkr7658` | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shubhamkr7658) |

</div>
