<div align="center">

# NEXUS Analytics Studio

### From raw datasets to explainable business intelligence

A full-stack analytics workbench for data profiling, domain-specific metrics, cross-file analysis, conversational data exploration and executive decision support.

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

[Overview](#overview) · [Capabilities](#capabilities) · [Architecture](#system-architecture) · [Quickstart](#local-development) · [API](#api-reference) · [Research](#research-and-evaluation)

</div>

---

## Overview

Business datasets often arrive fragmented, inconsistent and without a clear analytical workflow. NEXUS Analytics Studio brings ingestion, data-quality diagnostics, analytical computation and reporting into a single application. It separates the Python analytical services from a responsive Next.js interface, enabling structured exploration without treating generated narrative as a substitute for numerical evidence.

| **12** | **Multi-file** | **Conversational** |
| :---: | :---: | :---: |
| Analytics domains | Relationship and comparison workflows | Dataset-driven analyst |

These describe implemented project scope, not customer adoption or measured benchmark performance.

## Capabilities

| Capability | Technical approach | Business value |
| --- | --- | --- |
| Dataset ingestion | Uploaded files parsed into tabular data | Start analysis from existing business data |
| Data quality | Missing values, duplicates, outlier and format diagnostics | Identify unreliable inputs before interpretation |
| Domain analytics | Domain-specific metric computation | Explore relevant indicators for the dataset |
| Cross-file intelligence | Candidate column matching, overlap and relationship analysis | Compare related datasets and investigate possible joins |
| Dashboard generation | KPI, chart and visualization services | Inspect patterns, trends and distributions |
| AI Analyst | Dataset-context-driven questions, metric matching, ranking and trend analysis | Explore results using natural-language questions |
| Executive intelligence | Analytical summaries, risks and reporting | Communicate findings to decision-makers |

## Analytics domains

| Commercial | Enterprise | Specialist |
| --- | --- | --- |
| Sales | Operations | Fraud |
| Customer | Supply chain | Healthcare |
| Marketing | Human resources | Manufacturing |
| Finance | Product | E-commerce |

Available analyses depend on the dataset schema, data quality and domain selected. Healthcare and fraud analysis are exploratory, not substitutes for professional decisions.

## Analytical workflow

```mermaid
flowchart TD
    A["Upload dataset(s)"] --> B["Parse and profile"]
    B --> C["Data quality diagnostics"]
    C --> D["Domain-specific analytics"]
    B --> E["Cross-file relationship analysis"]
    D --> F["KPI and visualization services"]
    E --> F
    F --> G["Interactive dashboard"]
    F --> H["Dataset-context AI Analyst"]
    F --> I["Executive intelligence"]
```

Example: a sales analyst can upload transaction data, inspect missing values and duplicate records, examine revenue trends and ask questions about top-performing segments. When another related dataset is available, candidate relationships can be inspected before further analysis.

## System architecture

```mermaid
flowchart LR
    U["Analyst / browser"] --> F["Next.js + React"]
    F --> A["FastAPI REST API"]
    A --> P["Ingestion and analytics"]
    A --> Q["Data quality service"]
    A --> C["Cross-file service"]
    A --> V["Dashboard and visualization services"]
    A --> N["Context-aware AI Analyst"]
    A --> E["Executive intelligence"]
    P --> T["Pandas / NumPy"]
    Q --> T
    C --> T
    N --> T
```

### Engineering highlights

- **Separation of concerns:** HTTP API, ingestion, domain analytics and presentation are distinct components.
- **Quality-aware analysis:** diagnostics flag missing data, duplicates, outliers, invalid dates, high-cardinality fields and potential sensitive columns.
- **Relationship discovery:** normalized column comparison, value overlap and confidence signals support candidate join identification.
- **Context-aware analyst:** the analytical question service uses dataset context and computed results for supported metric, ranking, trend, correlation and comparison questions.
- **Interpretable reporting:** visualizations and executive summaries bring structured analytical results into the user interface.

The analyst is described according to its implemented analytical logic; this README does not imply an external LLM integration, autonomous decision-making or validated answer accuracy.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js, React, TypeScript |
| Visualization | Recharts, Tailwind CSS |
| Backend | Python, FastAPI |
| Data processing | pandas, NumPy |
| Interface | REST API, OpenAPI |

## Repository structure

```text
nexus-analytics-studio/
├── api/
│   ├── main.py                       # FastAPI routes
│   ├── ai_routes.py                  # Analyst API
│   └── requirements-api.txt
├── app/
│   ├── analytics/                    # Domain analytics
│   ├── core/                         # Shared analytical components
│   ├── ingestion/                    # Dataset ingestion
│   └── main.py
├── frontend/
│   ├── app/
│   │   └── page.tsx                  # Analytics interface
│   └── package.json
├── quality_service.py
├── cross_file_service.py
├── advanced_ai_service.py
├── ai_context_service.py
├── dashboard_service.py
├── enterprise_dashboard_service.py
├── visualization_service.py
├── executive_intelligence_service.py
├── requirements.txt
└── README.md
```

## Local development

Install Git, Python and a Node.js version compatible with the frontend dependencies. The commands below use Windows PowerShell.

### 1. Start the backend

```powershell
git clone https://github.com/karthikpolasi1818-cmyk/nexus-analytics-studio.git
cd nexus-analytics-studio

python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -r .\api\requirements-api.txt

python -m uvicorn api.main:app --reload --host 127.0.0.1 --port 8000
```

### 2. Start the frontend

Open a second terminal from the repository root.

```powershell
cd frontend
npm ci
npm run dev
```

| Local service | URL |
| --- | --- |
| Analytics Studio | http://localhost:3000 |
| API documentation | http://127.0.0.1:8000/docs |
| Backend health | http://127.0.0.1:8000/api/health |

Use synthetic or authorized sample datasets. Keep credentials and confidential data out of the repository.

## API reference

FastAPI exposes interactive request schemas through its local OpenAPI documentation. The following table summarizes key routes; use the generated schemas for exact payloads.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Service health |
| GET | `/api/modules` | Available analytics modules |
| POST | `/api/analyze` | Dataset analysis |
| POST | `/api/cross-file/analyze` | Cross-file analysis |
| POST | `/api/ai/v2/ask` | Dataset-context analyst |
| POST | `/api/executive/intelligence` | Executive analytical output |

### Verification

```powershell
# Backend (repository root, virtual environment active)
python -m pip check
python -m compileall -q api app
Invoke-RestMethod http://127.0.0.1:8000/api/health
Invoke-RestMethod http://127.0.0.1:8000/api/modules

# Frontend (separate terminal)
cd frontend
npm run lint
npx tsc --noEmit
npm run build
```

For functional verification, upload a small synthetic dataset with known totals, missing values and duplicates; compare output with manually calculated reference metrics. Test a second file with known shared keys and evaluate the analyst against known answers. These are recommended checks, not a claim that a new test suite has passed.

## Research and evaluation

NEXUS Analytics Studio is an independent engineering project and a candidate research platform for investigating quality-aware, explainable analytics. One proposed question is whether combining data-quality diagnostics and relationship discovery with dataset-grounded question answering improves analytical correctness over simpler workflows.

| Component | Suggested baseline | Proposed evaluation |
| --- | --- | --- |
| KPI computation | Hand-calculated reference or SQL aggregation | Exact match, MAE |
| Quality diagnostics | Labeled injected data defects | Precision, recall, F1 |
| Relationship discovery | Exact column-name matching | Join precision/recall, row multiplication |
| Analyst responses | Static templates or standalone question answering | Numerical correctness, evidence support, abstention |
| System performance | Identical workloads across configurations | Latency, success rate, memory use |

Use reproducible public or synthetic datasets, fixed task definitions and documented configurations. Report failures and limitations alongside results. No experimental benchmark, peer-reviewed publication or superiority claim is asserted.

## Reliability and responsible use

- Automated field matching may be incorrect for ambiguous or poorly structured datasets. Validate relationships before joining.
- Correlation does not establish causation; verify business interpretations against source data.
- Potential sensitive-data detection is heuristic, not an anonymization or compliance guarantee.
- Deployment, authentication, privacy controls, load testing and operational monitoring require separate validation before production use.
- Do not submit customer records, credentials or restricted data to an unapproved deployment.

## Development priorities

- Expand reproducible analytical and cross-file regression tests.
- Build benchmark datasets with known ground-truth results.
- Improve explanations and uncertainty handling for ambiguous questions.
- Strengthen validation, privacy controls and deployment observability.

## Author

**Karthik Polasi** — AI and Data Science engineering portfolio.

[GitHub profile](https://github.com/karthikpolasi1818-cmyk) · [NEXUS Academy](https://github.com/karthikpolasi1818-cmyk/nexus-academy) · [NEXUS AI](https://github.com/karthikpolasi1818-cmyk/nexus-ai)

---

<div align="center">

**Explore data. Understand evidence. Make informed decisions.**

</div>
