<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="Pradyumna Seethamraju, AI/ML Engineer" src="./assets/hero-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/pradyumna-seethamraju/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-1B4F72?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/PradyMan4869?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-Public_Work-161B22?style=flat-square&logo=github&logoColor=white" alt="GitHub repositories" />
  </a>
  <img src="https://img.shields.io/badge/Location-Hyderabad%2C_India-161B22?style=flat-square" alt="Hyderabad, India" />
</p>

I build multi-agent LLM systems, retrieval pipelines, and predictive ML models that run in production. I work as a Software Engineer (AI R&D) at Bridgera Pvt. Ltd., where I ship serverless FastAPI and AWS Lambda agents, Text-to-SQL guardrails, and time-series ML over 122M+ ClickHouse transactions.

I also build local-first side projects across fraud detection, privacy-preserving healthcare ML, legal GraphRAG, and desktop/mobile utilities.

---

## Selected projects

<table>
  <tr>
    <td width="50%" valign="top">
      <p>
        <a href="https://github.com/PradyMan4869/InsurGuard"><strong>InsurGuard</strong></a>
        &nbsp;
        <img src="https://img.shields.io/badge/Python-3572A5?style=flat-square&logo=python&logoColor=white" alt="Python" align="absmiddle" />
      </p>
      <p>Explainable auto-insurance fraud detection with an Optuna-tuned, isotonic-calibrated XGBoost model (0.8314 untouched test ROC-AUC on 15,419 claims). Parent-aggregated SHAP explains 109 model features across 33 logical groups, and a local LLM writes audit notes checked by a deterministic verifier and stored in a SHA-256 hash-chained spool.</p>
      <p><code>XGBoost</code> <code>SHAP</code> <code>LM Studio</code> <code>MCP</code> <code>MongoDB</code> <code>Gradio</code></p>
    </td>
    <td width="50%" valign="top">
      <p>
        <a href="https://github.com/PradyMan4869/SitUpright"><strong>SitUpright</strong></a>
        &nbsp;
        <img src="https://img.shields.io/badge/Rust-DEA584?style=flat-square&logo=rust&logoColor=161B22" alt="Rust" align="absmiddle" />
      </p>
      <p>Local-only webcam utility that tracks sitting posture and ambient room lighting without saving images or video to disk. Frames stay in a reused in-memory buffer and yield automatically to video-call apps. Pairs bundled audio cues and a click-through overlay pill with a 20 to 30 minute stand-up timer (46/46 tests passing on Windows).</p>
      <p><code>Rust</code> <code>ONNX Runtime</code> <code>WinRT</code> <code>PipeWire</code> <code>tiny-skia</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p>
        <a href="https://github.com/PradyMan4869/Habital"><strong>Habital</strong></a>
        &nbsp;
        <img src="https://img.shields.io/badge/Kotlin-A97BFF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" align="absmiddle" />
      </p>
      <p>Private, offline, single-player Android habit tracker with no internet permission and no accounts. Supports flexible schedules, SRBAI/SRHI habit-science scoring, a 53-week heatmap, dense QR sync with Smart Merge between devices, and annual RPG campaigns.</p>
      <p><code>Kotlin</code> <code>Jetpack Compose</code> <code>Room</code> <code>Material 3</code> <code>Offline-first</code></p>
    </td>
    <td width="50%" valign="top">
      <p>
        <a href="https://github.com/PradyMan4869/SC-GraphRAG-Engine"><strong>SC-GraphRAG-Engine</strong></a>
        &nbsp;
        <img src="https://img.shields.io/badge/Python-3572A5?style=flat-square&logo=python&logoColor=white" alt="Python" align="absmiddle" />
      </p>
      <p>Fully local GraphRAG pipeline over 630 indexed Indian Supreme Court judgments with five query modes and a Streamlit UI. Graph+vector <code>mix</code> lifted recall@20 from 53.3% to 58.9% over vector-only (n=106, p=0.007). Moving entity extraction from Qwen3-8B to Qwen2.5-1.5B cut indexing time 12.9x, though graph sparsity remains a documented limit.</p>
      <p><code>LightRAG</code> <code>NetworkX</code> <code>PyTorch</code> <code>BGE Reranker</code> <code>Streamlit</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p>
        <a href="https://github.com/PradyMan4869/ReadmitRadar"><strong>ReadmitRadar</strong></a>
        &nbsp;
        <img src="https://img.shields.io/badge/Python-3572A5?style=flat-square&logo=python&logoColor=white" alt="Python" align="absmiddle" />
      </p>
      <p>On-prem 30-day hospital readmission risk predictor over 58,357 synthetic inpatient admissions (Synthea FHIR R4). Federated XGBoost via histogram aggregation reached 0.895 to 0.908 ROC-AUC vs 0.903 centralized across five patient-level splits. Local Mistral-7B and two AutoGen agents turn SHAP values into rationales scored in self-hosted Langfuse.</p>
      <p><code>FHIR R4</code> <code>Federated XGBoost</code> <code>SHAP</code> <code>AutoGen</code> <code>Langfuse</code> <code>Panel</code></p>
    </td>
    <td width="50%" valign="top">
      <p>
        <a href="https://github.com/PradyMan4869/ClaimsPilot"><strong>ClaimsPilot</strong></a>
        &nbsp;
        <img src="https://img.shields.io/badge/Python-3572A5?style=flat-square&logo=python&logoColor=white" alt="Python" align="absmiddle" />
      </p>
      <p>Multi-agent insurance claims pipeline where Extractor, Validator, and Responder run as separate HTTP services over Google's A2A Protocol v1.0. Pairs local LLM extraction with deterministic rules and a MongoDB MCP server. Reached 57/60 (95%) decision agreement across 240 LangSmith spans and 18/18 passing pytest checks.</p>
      <p><code>A2A Protocol</code> <code>CrewAI</code> <code>MCP</code> <code>MongoDB</code> <code>LangSmith</code> <code>Gradio</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p>
        <a href="https://github.com/PradyMan4869/A2A_Portfolio-Construction"><strong>A2A_Portfolio-Construction</strong></a>
        &nbsp;
        <img src="https://img.shields.io/badge/Python-3572A5?style=flat-square&logo=python&logoColor=white" alt="Python" align="absmiddle" />
      </p>
      <p>Six FastAPI A2A agents for Indian equity portfolio construction across 6,999 NSE and BSE stocks. Combines an XGBoost signal classifier (78.0% 5-fold walk-forward accuracy), a PyTorch LSTM forecaster, FAISS semantic stock search, and vectorbt backtesting against 12 benchmark indices.</p>
      <p><code>A2A Protocol</code> <code>XGBoost</code> <code>LSTM</code> <code>FAISS</code> <code>vectorbt</code> <code>Streamlit</code></p>
    </td>
    <td width="50%" valign="top">
      <p>
        <a href="https://github.com/PradyMan4869/Chaturanga_Bot"><strong>Chaturanga_Bot</strong></a>
        &nbsp;
        <img src="https://img.shields.io/badge/Python-3572A5?style=flat-square&logo=python&logoColor=white" alt="Python" align="absmiddle" />
      </p>
      <p>AI engine and API for Chaturanga, the 600 CE ancestor of chess. Implements authentic piece rules, stalemate and bare-king win conditions, 50 hand-curated puzzles, and 15 difficulty levels ranging from random play to a PyTorch NNUE network with depth-12+ alpha-beta search.</p>
      <p><code>Python</code> <code>PyTorch</code> <code>NNUE</code> <code>Alpha-Beta</code> <code>FastAPI</code> <code>SQLite</code></p>
    </td>
  </tr>
</table>

---

## Experience

| Role | Organization | Period | Key work |
| --- | --- | --- | --- |
| Software Engineer (AI R&D) | Bridgera Pvt. Ltd. | Jul 2025 to Present | Built multi-tenant Text-to-SQL agents with read-only SQL guards on AWS Lambda and PostgreSQL. Shipped a LlamaIndex/LangGraph IT support agent (235 Pytest cases) and Gemini + MCP alerts that cut ETA support calls by 40%. Rebuilt LightGBM/XGBoost anomaly models over 122M ClickHouse transactions (0.85 to 0.90 unseen-site ROC-AUC). Built no-fuel outage detection across 463 sites (24h to 2.4h median detection time, 78% fewer false alarms). Replaced daily Airflow batch sync with Debezium CDC. |
| Software Engineering Intern, Agentic AI | Prodigal AI | Feb 2025 to Jun 2025 | Built a LangChain RAG pipeline for internal document Q&A and designed core workflows for Dhanur AI, an AI video editor. |
| Data Science Intern | Canara Bank | Jun 2024 to Aug 2024 | Built OCR and BERT document verification models for loan fraud detection and a collateral-viability stock prototype. Drafted regulatory AI governance policies for internal model deployment. |

---

## Technical stack

| Area | Tools |
| --- | --- |
| Languages and backend | ![Python](https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=58A6FF) ![Rust](https://img.shields.io/badge/Rust-161B22?style=flat-square&logo=rust&logoColor=DEA584) ![Kotlin](https://img.shields.io/badge/Kotlin-161B22?style=flat-square&logo=kotlin&logoColor=A97BFF) ![SQL](https://img.shields.io/badge/SQL-161B22?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-161B22?style=flat-square&logo=fastapi&logoColor=009688) ![Docker](https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=2496ED) |
| LLM and agents | ![RAG](https://img.shields.io/badge/RAG_&_GraphRAG-1B4F72?style=flat-square) ![LangGraph](https://img.shields.io/badge/LangGraph-161B22?style=flat-square) ![LlamaIndex](https://img.shields.io/badge/LlamaIndex-161B22?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-161B22?style=flat-square&logo=langchain&logoColor=white) ![A2A](https://img.shields.io/badge/A2A_Protocol-161B22?style=flat-square) ![MCP](https://img.shields.io/badge/MCP-161B22?style=flat-square) ![AutoGen](https://img.shields.io/badge/AutoGen-161B22?style=flat-square) ![CrewAI](https://img.shields.io/badge/CrewAI-161B22?style=flat-square) |
| ML and evaluation | ![PyTorch](https://img.shields.io/badge/PyTorch-161B22?style=flat-square&logo=pytorch&logoColor=EE4C2C) ![XGBoost](https://img.shields.io/badge/XGBoost-161B22?style=flat-square) ![LightGBM](https://img.shields.io/badge/LightGBM-161B22?style=flat-square) ![SHAP](https://img.shields.io/badge/SHAP-161B22?style=flat-square) ![Pytest](https://img.shields.io/badge/Pytest-161B22?style=flat-square&logo=pytest&logoColor=0A9EDC) ![LangSmith](https://img.shields.io/badge/LangSmith-161B22?style=flat-square) ![Langfuse](https://img.shields.io/badge/Langfuse-161B22?style=flat-square) ![MLflow](https://img.shields.io/badge/MLflow-161B22?style=flat-square&logo=mlflow&logoColor=0194E2) |
| Data and infrastructure | ![ClickHouse](https://img.shields.io/badge/ClickHouse-161B22?style=flat-square&logo=clickhouse&logoColor=FFCC01) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-161B22?style=flat-square&logo=postgresql&logoColor=4169E1) ![MongoDB](https://img.shields.io/badge/MongoDB-161B22?style=flat-square&logo=mongodb&logoColor=47A248) ![FAISS](https://img.shields.io/badge/FAISS-161B22?style=flat-square) ![Debezium](https://img.shields.io/badge/Debezium_CDC-161B22?style=flat-square) ![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-161B22?style=flat-square&logo=awslambda&logoColor=FF9900) ![GCP](https://img.shields.io/badge/GCP_&_BigQuery-161B22?style=flat-square&logo=googlecloud&logoColor=4285F4) |

---

## Education

- **BITS Pilani** (Online): M.Sc. Data Science and Artificial Intelligence, Sep 2026 to Present
- **Mahindra University** (Hyderabad): B.Tech. Artificial Intelligence and Machine Learning, Sep 2021 to Aug 2025
