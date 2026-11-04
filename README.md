# CIVORA

### A Universal AI-Powered Civil Engineering Prediction, Analysis, and Decision Support System

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python Version](https://img.shields.io/badge/Python-3.10%20%7C%203.11-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688.svg)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL%20%2B%20pgvector-336791.svg)](https://github.com/pgvector/pgvector)
[![Architecture](https://img.shields.io/badge/Architecture-Agentic%20RAG-8A2BE2.svg)](#updated-system-architecture)
[![Status](https://img.shields.io/badge/Status-Active%20Architecture%20%26%20Specification-orange.svg)](#project-status--implementation-roadmap)

---

## 1. Project Title and Introduction

**CIVORA** is an open-source, AI-powered civil engineering decision support platform engineered to provide intelligent project analysis, predictive estimations, engineering knowledge retrieval, and data-driven recommendations.

Civil infrastructure projects—ranging from residential structures and commercial buildings to transportation and municipal utilities—are inherently complex. They require synthesizing vast amounts of heterogeneous data: regulatory building codes, material rate indices, geographical terrain constraints, workforce availability trends, and historical risk factors. 

CIVORA addresses these multifaceted challenges by deploying a **unified Central Civil Engineering Agent** powered by **Agentic Retrieval-Augmented Generation (Agentic RAG)**. Rather than relying on disconnected single-purpose scripts or fragmented calculators, CIVORA unifies knowledge retrieval and analytical machine learning models under an adaptive agentic orchestration layer.

----

## 2. Project Overview

CIVORA operates as an intelligent engineering companion for civil engineers, project managers, infrastructure planners, and academic researchers. 

The core architecture converges three foundational pillars:
1. **Agentic Knowledge Retrieval:** Grounding queries against codified standards (e.g., IS, ASTM, ACI, Eurocodes), technical manuals, and empirical construction reports via vector similarity search using `pgvector`.
2. **Predictive Machine Learning Services:** Delivering specialized quantitative estimations for project expenditure, construction delay risks, and regional labor market dynamics.
3. **Spatial and Environmental Intelligence:** Integrating Geographic Information System (GIS) analysis to assess terrain elevation, land-use zoning, proximity to transit and resources, and site suitability.

```
                    ┌───────────────────────────────────────────────┐
                    │               CIVORA Platform                 │
                    ├──────────────────────┬────────────────────────┤
                    │   Predictive Tools   │   Knowledge Retrieval  │
                    │  • Cost Estimation   │   • Building Codes     │
                    │  • Risk Probability  │   • Engineering Manuals│
                    │  • Labor Dynamics    │   • Regulatory Specs   │
                    │  • Duration Forecast │   • Case Studies       │
                    └──────────────────────┴────────────────────────┘
```

The Central Agent dynamically evaluates the scope of every engineering inquiry, plans an optimal multi-step resolution strategy, invokes only the necessary domain tools, and synthesizes findings into an evidence-backed, actionable engineering report.

---

## 3. Problem Statement

Modern civil engineering and construction management workflows suffer from significant information silos and fragmented predictive tooling:

- **Siloed Regulatory Knowledge:** Building codes, safety standards, and regional municipal guidelines are distributed across thousands of pages of unstructured PDF manuals. Locating compliant specifications is time-intensive and error-prone.
- **Fragmented Estimation Tools:** Cost calculation, risk management, and scheduling are typically performed in disconnected spreadsheets or isolated software suites, ignoring real-time dependencies between regional labor shortages, material supply chains, and terrain factors.
- **Decoupled Spatial Analysis:** Geographical suitability, slope gradients, and infrastructure accessibility are often evaluated separately from project budgeting and timeline forecasting.
- **Lack of Adaptive Reasoning:** Conventional automated systems lack the contextual intelligence required to formulate nuanced recommendations that balance structural guidelines against budgetary and environmental trade-offs.

---

## 4. Project Objectives

CIVORA is engineered to solve these operational bottlenecks with the following targeted objectives:

1. **Unify Multi-Domain Intelligence:** Establish a single point of interaction where natural language queries trigger coordinated execution across document retrieval, spatial analysis, and numerical ML models.
2. **Deliver Evidence-Grounded Responses:** Ensure all recommendations cite official civil engineering codes, design guidelines, and historical project benchmarks to prevent generative hallucinations.
3. **Interlink Labor Supply with Construction Timelines:** Dynamically link regional labor availability forecasts to project duration estimations for schedule planning.
4. **Provide Selective, Efficient Tool Invocation:** Eliminate computational waste by determining exact tool execution paths based on query intent rather than running exhaustive, redundant pipelines.
5. **Facilitate Transparent Decision Support:** Accompany every quantitative prediction with confidence indicators, underlying assumptions, spatial considerations, and regulatory references.

---

## 5. Key Features

- **Centralized Agentic Coordination:** Dynamic query decomposition, tool planning, intermediate result validation, and contextual synthesis handled by a single Central Civil Engineering Agent.
- **Agentic RAG Knowledge Base:** Dense semantic retrieval over engineering standards and construction literature powered by PostgreSQL and `pgvector`.
- **Integrated Cost Prediction:** Granular estimation of direct material expenses, labor allocations, equipment overhead, and total capital expenditure.
- **Multi-Factor Risk Assessment:** Quantitative evaluation of geological, structural, environmental, and contractual risks with probability and severity scoring.
- **GIS Terrain & Suitability Analysis:** Spatial evaluation including elevation slope profiling, flood zone proximity, zoning compliance, and transport accessibility.
- **Coupled Labor & Duration Forecasting:** Real-time labor availability modeling (skilled vs. unskilled regional workforce) linked directly to critical-path construction duration estimations.
- **Unified Civil Engineering Dashboard:** Intuitive interface for entering project specifications, inspecting visual breakdowns, reviewing citations, and exporting decision dossiers.

---

## 6. Updated System Architecture

The updated CIVORA architecture transitions away from legacy multi-agent pipelines and standalone vision/query modules into an integrated **Agentic RAG Layer** coordinating specialized domain services over a robust PostgreSQL and `pgvector` data layer.

### Architecture Diagram

```mermaid
flowchart TD
    subgraph UserLayer["1. User Interface Layer"]
        Users["Civil Engineers · Project Planners · Estimators · Students"]
        WebUI["CIVORA Web Interface\n(Project Dashboard · NL Query Console · Analytical Reports)"]
        Users <--> WebUI
    end

    subgraph APILayer["2. API Gateway Layer"]
        API["FastAPI Backend Gateway\n(/api/v1/agent · /api/v1/predict · /api/v1/rag)"]
        WebUI <--> API
    end

    subgraph AgentLayer["3. Central Civil Engineering Agent Layer"]
        Agent["Central Civil Engineering Agent (Agentic RAG)"]
        QueryUnderstanding["1. Query Understanding & Context Parsing"]
        Planner["2. Dynamic Planning & Tool Selection"]
        Evaluator["3. Result Evaluation & Cross-Service Synthesis"]
        ResponseGen["4. Evidence-Grounded Report Generation"]

        Agent --> QueryUnderstanding
        QueryUnderstanding --> Planner
        Planner --> Router{"Selective Tool\nExecution Router"}
        Evaluator --> ResponseGen
    end

    subgraph ToolLayer["4. Tool & Analytical Service Layer"]
        subgraph RAGModule["Knowledge Retrieval System"]
            DocEngine["Semantic Search & Re-ranking Engine"]
        end

        subgraph MLModules["Predictive & Analytical Services"]
            CostTool["Cost Prediction Service\n(Materials, Labor, Equipment, Contingency)"]
            RiskTool["Risk Prediction Service\n(Probability, Severity, Hazard Matrix)"]
            GISTool["GIS Analysis Service\n(Terrain, Land-Use, Site Accessibility)"]
            LaborTool["Labor Availability Predictor\n(Regional Supply & Skill Distribution)"]
            DurationTool["Construction Duration Estimator\n(Productivity & Schedule Modeling)"]
        end
    end

    subgraph DataLayer["5. Data & Storage Layer"]
        VectorDB[("pgvector Index\n(Codes, Standards, Manuals, Research Chunks)")]
        ProjectDB[("PostgreSQL Relational DB\n(Project Records, Parametric Costs, Audit Logs)")]
        GISData[("Spatial Repositories\n(DEM Rasters, Shapefiles, Zoning Datasets)")]
        LaborData[("Labor Market Datasets\n(Regional Wage Indices, Availability Stats)")]
    end

    %% API to Agent
    API <--> Agent

    %% Router to Tools
    Router -->|"Civil Standards / Guidance"| DocEngine
    Router -->|"Cost Estimation Query"| CostTool
    Router -->|"Risk Evaluation Query"| RiskTool
    Router -->|"Spatial Analysis Query"| GISTool
    Router -->|"Workforce Query"| LaborTool
    Router -->|"Timeline Query"| DurationTool

    %% Coupled services
    LaborTool -.->|"Workforce constraints feed duration"| DurationTool

    %% Tools to Data
    DocEngine <--> VectorDB
    CostTool <--> ProjectDB
    RiskTool <--> ProjectDB
    GISTool <--> GISData
    LaborTool <--> LaborData
    DurationTool <--> ProjectDB

    %% Tool Results returning to Agent Synthesis
    DocEngine --> Evaluator
    CostTool --> Evaluator
    RiskTool --> Evaluator
    GISTool --> Evaluator
    LaborTool --> Evaluator
    DurationTool --> Evaluator

    %% Agent Output to API
    ResponseGen --> API

    classDef ui fill:#e1f5fe,stroke:#0288d1,stroke-width:1.5px;
    classDef agent fill:#ede7f6,stroke:#512da8,stroke-width:2px;
    classDef tool fill:#e8f5e9,stroke:#2e7d32,stroke-width:1.5px;
    classDef data fill:#fff3e0,stroke:#e65100,stroke-width:1.5px;

    class Users,WebUI ui;
    class Agent,QueryUnderstanding,Planner,Evaluator,ResponseGen,Router agent;
    class DocEngine,CostTool,RiskTool,GISTool,LaborTool,DurationTool tool;
    class VectorDB,ProjectDB,GISData,LaborData data;
```

### Component Responsibilities

| Subsystem | Component | Core Responsibility |
|---|---|---|
| **User Interface** | Web Dashboard | Collects project parameters (area, location, structural type, soil), handles natural language engineering questions, and displays charts, risk matrices, and citations. |
| **Backend Gateway** | FastAPI Service | Authenticates requests, enforces rate-limiting, validates request schemas, and orchestrates async communication with the agent layer. |
| **Agent Layer** | Central Agent (Agentic RAG) | Acts as the cognitive brain: decomposes queries, decides which tools to invoke, manages tool execution, checks reasoning validity, and drafts contextual synthesis. |
| **Retrieval Layer** | Vector Search (`pgvector`) | Houses high-dimensional embeddings of building codes (IS, ACI, Eurocodes) and design specifications for sub-second semantic retrieval. |
| **Analytical Layer** | Machine Learning Services | Executes domain-specific regressors, classifiers, and geospatial algorithms for cost, risk, GIS, labor availability, and construction duration. |
| **Persistence Layer** | PostgreSQL Storage | Manages relational project data, audit logs, spatial datasets, and vector embeddings within a unified, high-reliability database engine. |

---

## 7. Architecture Workflow

CIVORA processes user inquiries through a controlled, deterministic multi-stage execution lifecycle:

```mermaid
sequenceDiagram
    autonumber
    actor Engineer as Civil Engineer / Planner
    participant UI as CIVORA Dashboard
    participant API as Backend Gateway
    participant Agent as Central Agent (Agentic RAG)
    participant RAG as Knowledge Base (pgvector)
    participant ML as Prediction & GIS Services

    Engineer->>UI: Submits inquiry or project parameters
    UI->>API: POST /api/v1/agent/query
    API->>Agent: Initialize reasoning session with project context
    Agent->>Agent: Query parsing & dynamic tool planning
    
    rect rgb(240, 248, 255)
        note over Agent,RAG: Knowledge Retrieval Branch (if regulatory/standard context needed)
        Agent->>RAG: Vector similarity search (IS, ASTM, ACI codes)
        RAG-->>Agent: Relevant chunks & regulatory constraints
    end

    rect rgb(245, 255, 245)
        note over Agent,ML: Quantitative / Spatial Analytical Branch (selective execution)
        alt Project Estimation Query
            Agent->>ML: Invoke Cost & Risk Prediction Models
            ML-->>Agent: Numerical estimates & risk probabilities
        else Location / Site Suitability Query
            Agent->>ML: Invoke GIS Analysis Service
            ML-->>Agent: Terrain suitability & spatial constraints
        else Scheduling & Workforce Query
            Agent->>ML: Invoke Labor Availability Predictor
            ML-->>ML: Feed regional labor index into Duration Estimator
            ML-->>Agent: Projected completion timeline & workforce curve
        end
    end

    Agent->>Agent: Evaluate outputs, reconcile constraints, synthesize insights
    Agent-->>API: Contextual engineering report with cited sources
    API-->>UI: Return structured JSON payload
    UI-->>Engineer: Render interactive metrics, timelines, and cited report
```

### Step-by-Step Execution Sequence

1. **Query & Project Ingestion:** The user submits project metadata (e.g., location, built-up area, foundation type, estimated budget) alongside an open-ended natural language question.
2. **Intent Analysis & Constraint Parsing:** The Central Agent parses query intent, extracts engineering parameters, and checks against active project variables.
3. **Dynamic Tool Planning:** The Agentic RAG reasoning loop constructs an execution plan. Unlike fixed-pipeline systems, the agent executes only the specific tools relevant to the inquiry:
   - Queries regarding regulatory compliance trigger the Knowledge Retrieval System.
   - Budget inquiries trigger the Cost Prediction Model.
   - Foundation or slope inquiries trigger the GIS Analysis Service.
   - Timeline planning triggers both the Labor Availability and Duration Estimation modules.
4. **Knowledge Retrieval:** When domain guidance is required, the agent issues vectorized semantic queries against `pgvector`, retrieving exact paragraphs from standard codes and safety manuals.
5. **Predictive & Spatial Computation:** The selected ML models receive structured inputs (engineered features, spatial boundaries) and calculate target metrics.
6. **Coupled Cross-Service Evaluation:** If duration estimation is triggered, the agent passes regional workforce capacity outputs from the Labor Prediction Service directly into the Duration Estimator to account for site labor bottlenecks.
7. **Synthesis & Grounding:** The Central Agent aggregates analytical numbers, spatial findings, and retrieved literature, validating that numeric predictions do not conflict with codified minimum safety standards.
8. **Structured Delivery:** The system delivers a comprehensive report complete with quantitative cards, confidence metrics, geospatial summaries, and direct standard citations.

---

## 8. Agentic RAG Explained

Traditional Retrieval-Augmented Generation (RAG) blindly retrieves text chunks based on semantic similarity and appends them to a prompt. **Agentic RAG** elevates this paradigm by empowering the retrieval engine with autonomous reasoning, iterative query reformulation, selective tool invocation, and self-reflection.

```mermaid
flowchart LR
    subgraph Ingestion["Document Ingestion Pipeline"]
        A["1. Engineering Docs\n(PDF/Standards)"] --> B["2. Text Extraction &\nClean Preprocessing"]
        B --> C["3. Semantic & Recursive\nChunking"]
        C --> D["4. Embedding Generation\n(Dense Vectors)"]
        D --> E[("5. Vector Indexing\n(pgvector)")]
    end

    subgraph Retrieval["Agentic Query & Retrieval Pipeline"]
        F["User Query"] --> G["6. Central Agent Reasoning\n& Query Expansion"]
        G --> H["7. Hybrid / Cosine Search\nin pgvector"]
        H --> I["8. Cross-Encoder\nReranking"]
        I --> J["9. Contextual Grounding\n& Synthesis"]
    end

    E -.-> H
```

### The 9-Stage Ingestion and Retrieval Pipeline

1. **Document Ingestion:** Systematic ingestion of civil engineering manuals, national building codes (e.g., IS 456, IS 1893, ACI 318, Eurocode 2), standard specifications, and historical project closeout reports.
2. **Text Extraction & Preprocessing:** Layout-aware extraction preserving engineering tables, formulas, heading hierarchies, and unit definitions while filtering noise.
3. **Domain-Specific Document Chunking:** Recursive chunking utilizing structural boundaries (clauses, sections, sub-clauses) to ensure mathematical specifications and code provisions remain intact within single context windows.
4. **Embedding Generation:** High-dimensional dense vector embeddings generated using state-of-the-art transformer text embedding models.
5. **Vector Indexing:** Storing embeddings alongside rich metadata (standard code, clause number, publication year, topic) within PostgreSQL utilizing the `pgvector` HNSW index for ultra-low latency approximate nearest neighbor search.
6. **Query Reformulation:** The Central Agent expands raw user questions with civil engineering terminology and standard references prior to querying the vector space.
7. **Semantic Similarity Search:** Execution of cosine distance / inner-product searches against `pgvector` to identify candidate clauses.
8. **Retrieval & Reranking:** Candidate chunks are scored and reranked using a cross-encoder to eliminate irrelevant context and prioritize authoritative primary codes over secondary commentary.
9. **Contextual Knowledge Integration:** Top-ranked clauses and regulatory constraints are passed into the Central Agent's reasoning context for evidence-backed answer generation.

---

## 9. Prediction and Analytical Modules

CIVORA incorporates five specialized predictive and analytical tools. Each service is encapsulated as a callable agent tool, exposing defined parameter schemas and returning structured outputs.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Predictive & Analytical Services                │
├───────────────────────┬────────────────────────┬───────────────────────┤
│ 1. Cost Prediction    │ 2. Risk Prediction     │ 3. GIS Analysis       │
│ • Direct Materials    │ • Structural Hazards   │ • Digital Elevation   │
│ • Labor Rates         │ • Delay Probability    │ • Slope Suitability   │
│ • Equipment Overhead  │ • Safety Class         │ • Zoning Verification │
├───────────────────────┴────────────────────────┴───────────────────────┤
│ 4. Labor Availability Predictor ───► 5. Construction Duration Model   │
│ • Regional Workforce Indices        • Labor-Constrained Schedule       │
│ • Skilled vs. Unskilled Supply      • Critical Path Productivity       │
└────────────────────────────────────────────────────────────────────────┘
```

### 1. Cost Prediction Model
- **Scope:** Estimates total capital expenditure and segmented cost distributions for civil construction projects.
- **Sub-Estimations:**
  - *Direct Material Costs:* Structural concrete, reinforcement steel, masonry, finishing materials, and transport logistics.
  - *Direct Labor Costs:* Trade-specific labor expenditures based on local wage rates.
  - *Equipment & Overhead:* Heavy plant leasing (cranes, excavators, batching plants) and contingency reserves.
- **Model Approach:** Gradient-boosted regression algorithms (e.g., XGBoost, LightGBM) trained on historical parametric project rate cards and cost breakdown structures.

### 2. Risk Prediction Model
- **Scope:** Evaluates multidimensional project risk factors across pre-construction, operational, and site phases.
- **Sub-Estimations:**
  - *Hazard Identification:* Classification of soil instability, ground-water risks, structural complexity risks, and supply-chain vulnerabilities.
  - *Quantitative Risk Scoring:* Joint probability and severity metrics producing a 5x5 project risk matrix.
- **Model Approach:** Multi-output classification and ensemble trees incorporating historical project delay records and soil-investigation incident reports.

### 3. GIS Analysis Service
- **Scope:** Geospatial and terrain suitability assessment for candidate construction sites.
- **Sub-Estimations:**
  - *Topographical Analysis:* Digital Elevation Model (DEM) processing for slope steepness, cut-and-fill volume estimations, and runoff flow paths.
  - *Land-Use & Zoning:* Verification against municipal zoning layers, environmental conservation boundaries, and flood-plain hazard zones.
  - *Accessibility Metrics:* Proximity calculations to major transport arteries, water mains, power grids, and concrete batching hubs.
- **Technical Engine:** Geospatial computation libraries (`GeoPandas`, `Shapely`, `GDAL/Rasterio`) interfacing with GIS spatial layers and coordinate reference systems.

### 4. Labor Availability Prediction Model
- **Scope:** Forecasts regional workforce supply indices across construction categories.
- **Sub-Estimations:**
  - *Skilled Workforce Supply:* Availability of certified masons, steel-fixers, heavy equipment operators, and electricians.
  - *General Labor Pool:* Regional availability of unskilled and semi-skilled site labor.
  - *Shortage Risk & Seasonal Indices:* Quantifies migration patterns, monsoon agricultural harvest competition, and market wage inflation.
- **Model Approach:** Time-series and regression forecasting models trained on regional labor census datasets and construction employment indicators.

### 5. Construction Duration Estimation Model
- **Scope:** Forecasts total project completion duration and milestone scheduling under real-world constraints.
- **Sub-Estimations:**
  - *Productivity Modeling:* Calculates daily output rates adjusted for site geometry, equipment density, and structural scale.
  - *Schedule Dependency:* Evaluates critical path activities (foundation, superstructure, facade, MEP, commissioning).
  - *Workforce-Coupled Calibration:* **Directly ingests outputs from the Labor Availability Prediction Model.** If regional skilled labor availability is constrained, the duration estimator automatically recalculates productivity curves and projects delay contingencies.
- **Model Approach:** Parametric duration regression models combined with critical-path activity simulations.

---

## 10. Technology Stack

| Layer | Technology | Purpose | Implementation Status |
|---|---|---|---|
| **User Interface** | React / Modern Web Dashboard | Interactive engineering dashboard, query interface, and report renderer | Architecture Specification |
| **Backend Framework** | FastAPI (Python 3.10+) | High-performance asynchronous REST API, OpenAPI docs, dependency injection | Architecture Specification |
| **Agentic Core** | LangChain / LangGraph / LlamaIndex | Agentic workflow loop, tool calling, memory management, and structured synthesis | Architecture Specification |
| **Vector Database** | PostgreSQL + `pgvector` | HNSW/IVFFlat vector indexing for semantic similarity over engineering standards | Supported in Architecture / DB Setup |
| **Relational Database** | PostgreSQL 16+ | Project parameters, cost tables, user sessions, audit records | Supported in Architecture / DB Setup |
| **ML & Analytics** | scikit-learn, XGBoost, LightGBM | Numerical regressors and classifiers for cost, risk, and labor estimation | Target ML Framework |
| **Geospatial Processing**| GeoPandas, Shapely, Rasterio | GIS spatial intersection, slope analysis, and proximity computations | Target GIS Framework |
| **Validation & Schema** | Pydantic v2 | Strict data contracts for API requests, tool calls, and model outputs | Framework Standard |
| **Data Ingestion** | PyPDF, pdfplumber, Unstructured | Extraction and chunking of complex building codes and tables | Ingestion Pipeline Target |

---

## 11. System Requirements

### Hardware Requirements
- **CPU:** Minimum 4 physical cores (8 cores recommended for concurrent GIS and vector operations).
- **RAM:** Minimum 8 GB (16 GB recommended for running local embedding generation and spatial analysis).
- **Disk Storage:** Minimum 10 GB free SSD storage (additional storage required based on ingested document corpus and GIS raster sizes).

### Software Requirements
- **Operating System:** Windows 10/11, Ubuntu 20.04+, or macOS 12+
- **Python:** Version `3.10` or `3.11`
- **Database Engine:** PostgreSQL 15+ with the `pgvector` extension installed
- **C/C++ Build Tools:** Required for compiling geospatial dependencies (GDAL/GEOS) if installed from source

---

## 12. Repository Structure

The target repository structure organizing CIVORA into clean, decoupled layers:

```text
CIVORA/
├── README.md                           # Comprehensive architectural and project documentation
├── requirements.txt                    # Python dependencies (FastAPI, pgvector, scikit-learn, etc.)
├── .env.example                        # Example environment configuration template
├── .gitignore                          # Standard git ignore definitions
│
├── app/
│   ├── __init__.py
│   ├── main.py                         # FastAPI application entrypoint & middleware configuration
│   │
│   ├── api/                            # REST API route handlers
│   │   ├── __init__.py
│   │   ├── routes_agent.py             # Agent query and chat endpoints
│   │   ├── routes_predict.py           # Direct prediction endpoints (cost, risk, labor, duration)
│   │   ├── routes_gis.py               # Spatial and site analysis endpoints
│   │   └── routes_rag.py               # Document ingestion and vector query endpoints
│   │
│   ├── core/                           # Application core logic & configuration
│   │   ├── __init__.py
│   │   ├── config.py                   # Pydantic Settings & environment variable loader
│   │   ├── database.py                 # PostgreSQL connection pool & SQLAlchemy/SQLModel setup
│   │   └── security.py                 # API authentication & rate limiting
│   │
│   ├── agent/                          # Central Civil Engineering Agent (Agentic RAG)
│   │   ├── __init__.py
│   │   ├── central_agent.py            # Unified agent reasoning, planning & execution loop
│   │   ├── prompt_templates.py         # Domain-tuned civil engineering prompts
│   │   ├── tool_registry.py            # Tool dispatcher and validation schema register
│   │   └── synthesizer.py              # Multi-result evaluation & report generator
│   │
│   ├── rag/                            # Knowledge base ingestion & retrieval subsystem
│   │   ├── __init__.py
│   │   ├── ingestion.py                # Document parsing, table extraction, and chunking
│   │   ├── embeddings.py               # Embedding model interfaces
│   │   ├── vector_store.py             # pgvector connection, indexing, and similarity search
│   │   └── reranker.py                 # Cross-encoder semantic reranking
│   │
│   ├── tools/                          # Domain prediction & analytical services
│   │   ├── __init__.py
│   │   ├── cost_prediction.py          # Material, labor, and total expenditure estimation
│   │   ├── risk_prediction.py          # Construction hazard and risk scoring model
│   │   ├── gis_service.py              # Terrain elevation, land-use, and accessibility analysis
│   │   ├── labor_prediction.py        # Regional workforce availability forecasting
│   │   └── duration_estimator.py       # Workforce-coupled schedule duration estimator
│   │
│   └── schemas/                        # Pydantic request/response schemas
│       ├── __init__.py
│       ├── agent_schemas.py            # Natural language query and agent report schemas
│       ├── prediction_schemas.py       # Feature inputs and prediction output payloads
│       └── spatial_schemas.py          # GeoJSON and terrain query schemas
│
├── data/                               # Data storage (git-ignored in production)
│   ├── raw_documents/                  # Building codes, manuals, and standards (PDFs)
│   ├── spatial/                        # GeoTIFF DEMs, shapefiles, and zoning datasets
│   └── rate_cards/                     # Historical construction cost and schedule records
│
├── models/                             # Serialized ML model weights and pipelines (.pkl, .onnx)
│   ├── cost/
│   ├── risk/
│   ├── labor/
│   └── duration/
│
└── tests/                              # Comprehensive test suite
    ├── test_agent_planning.py          # Tests for dynamic tool selection logic
    ├── test_rag_retrieval.py           # Tests for vector similarity and reranker accuracy
    ├── test_prediction_tools.py        # Unit tests for cost, risk, labor, and duration models
    └── test_api_endpoints.py           # Integration tests for FastAPI endpoints
```

---

## 13. Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/alchemist-sourav/CIVORA.git
cd CIVORA
```

### 2. Create and Activate a Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Core Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

*(If setting up a development workspace before packages are locked, standard requirements include: `fastapi`, `uvicorn[standard]`, `pydantic`, `psycopg[binary]`, `pgvector`, `sqlalchemy`, `scikit-learn`, `xgboost`, `geopandas`, `shapely`, `pypdf`, `sentence-transformers`, `python-dotenv`).*

### 4. Configure PostgreSQL and pgvector

CIVORA utilizes PostgreSQL equipped with the `pgvector` extension for storing structured project data and vector embeddings.

1. Connect to your PostgreSQL instance:
   ```bash
   psql -U postgres
   ```
2. Create the project database:
   ```sql
   CREATE DATABASE civora_db;
   \c civora_db;
   CREATE EXTENSION IF NOT EXISTS vector;
   ```
3. Verify that `pgvector` is enabled:
   ```sql
   SELECT * FROM pg_extension WHERE extname = 'vector';
   ```

---

## 14. Environment Variables

Create a `.env` file in the project root by copying the template below:

```bash
cp .env.example .env
```

Configure the following environment variables:

| Variable | Description | Example / Default | Required |
|---|---|---|---|
| `ENVIRONMENT` | Runtime environment (`development`, `staging`, `production`) | `development` | Yes |
| `API_HOST` | Host address for FastAPI server | `0.0.0.0` | Yes |
| `API_PORT` | Port for FastAPI server | `8000` | Yes |
| `DATABASE_URL` | PostgreSQL connection string with pgvector support | `postgresql+psycopg://user:password@localhost:5432/civora_db` | Yes |
| `LLM_API_KEY` | API key for underlying Agentic reasoning model | `sk-...` | Yes |
| `LLM_MODEL_NAME` | Model identifier for central agent reasoning | `gpt-4o` / `gemini-1.5-pro` / `claude-3-5-sonnet` | Yes |
| `EMBEDDING_MODEL` | Dense embedding model for document vectorization | `text-embedding-3-small` / `all-MiniLM-L6-v2` | Yes |
| `VECTOR_DIMENSION` | Dimensionality of selected embedding vectors | `1536` (OpenAI) or `384` (MiniLM) | Yes |
| `GIS_DATA_PATH` | Path to local spatial and DEM rasters | `./data/spatial` | No |
| `MODEL_DIR` | Directory containing serialized ML prediction weights | `./models` | Yes |

> **Security Warning:** Never commit `.env` files, API keys, or database credentials to version control.

---

## 15. Running the Application

### 1. Initialize Database Tables and Vector Schema

Run the database migration or initialization script to create tables and vector indexes:

```bash
python -m app.core.database
```

### 2. Ingest Civil Engineering Standards (Optional / Pre-computation)

To populate the vector database with reference civil engineering standards:

```bash
python -m app.rag.ingestion --docs-dir ./data/raw_documents
```

### 3. Launch the Backend API Server

Start the FastAPI application using `uvicorn`:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Once running, interactive API documentation is available at:
- **Swagger UI:** [http://localhost:8000/docs](http://localhost:8000/docs)
- **ReDoc:** [http://localhost:8000/redoc](http://localhost:8000/redoc)

---

## 16. API Documentation

CIVORA exposes clean REST endpoints covering agent interaction, direct predictions, and knowledge retrieval.

### Key Endpoints Overview

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/agent/query` | Submit natural language engineering queries with optional project parameters to the Central Agent. |
| `POST` | `/api/v1/predict/cost` | Direct invocation of the Cost Prediction model for expenditure breakdown. |
| `POST` | `/api/v1/predict/risk` | Direct invocation of the Risk Prediction model for probability and severity scoring. |
| `POST` | `/api/v1/gis/analyze-site` | Ingest coordinates or GeoJSON boundaries to evaluate terrain slope and zoning constraints. |
| `POST` | `/api/v1/predict/labor` | Forecast regional workforce availability and shortage indices. |
| `POST` | `/api/v1/predict/duration`| Estimate construction duration incorporating workforce availability factors. |
| `POST` | `/api/v1/rag/search` | Direct semantic search over indexed engineering standards. |

### Example Request: Agent Query Endpoint

`POST /api/v1/agent/query`

```json
{
  "query": "Evaluate the estimated concrete cost, foundation risks, and project timeline for a 5-story commercial structure in Sector 42, given steep slope terrain and regional mason shortages.",
  "project_context": {
    "project_type": "commercial",
    "built_up_area_sqm": 4500,
    "stories": 5,
    "location": {
      "latitude": 28.4595,
      "longitude": 77.0266,
      "region": "NCR"
    },
    "soil_type": "sandy_loam"
  }
}
```

### Example Response: Unified Engineering Decision Dossier

```json
{
  "status": "success",
  "query_intent": "multi_objective_project_assessment",
  "executed_tools": [
    "knowledge_retrieval",
    "cost_prediction",
    "risk_prediction",
    "gis_analysis",
    "labor_availability_prediction",
    "construction_duration_estimation"
  ],
  "predictions": {
    "cost_estimation": {
      "currency": "USD",
      "total_estimated_cost": 1820000,
      "breakdown": {
        "materials": 980000,
        "labor": 540000,
        "equipment_and_overhead": 300000
      },
      "confidence_score": 0.88
    },
    "risk_assessment": {
      "overall_risk_level": "Medium-High",
      "critical_factors": [
        {
          "hazard": "Slope Instability & Foundation Settlement",
          "probability": 0.65,
          "severity": "High",
          "mitigation": "Deep pile foundations recommended in accordance with IS 2911."
        }
      ]
    },
    "spatial_insights": {
      "slope_gradient_degrees": 12.4,
      "zoning_compliant": true,
      "flood_zone_risk": "Low"
    },
    "labor_and_timeline": {
      "regional_skilled_workforce_index": "Shortage (-24% below NCR median)",
      "estimated_duration_months": 16.5,
      "delay_risk_due_to_labor_months": 2.5
    }
  },
  "regulatory_citations": [
    {
      "code": "IS 456:2000",
      "clause": "Table 5 & Clause 6.1",
      "guideline": "Minimum grade of reinforced concrete for severe environmental exposure is M30."
    },
    {
      "code": "IS 1893 (Part 1):2016",
      "clause": "Section 6.4",
      "guideline": "Seismic zone IV response spectra criteria applied."
    }
  ],
  "synthesis_summary": "The proposed 5-story commercial structure exhibits a viable baseline expenditure ($1.82M), but terrain slope (12.4°) mandates deep pile foundations per IS 2911, increasing structural concrete requirements. Furthermore, acute regional shortages in skilled masons are estimated to extend nominal duration by 2.5 months unless precast structural elements are adopted."
}
```

---

## 17. Dataset Information

The predictive services and knowledge systems in CIVORA are designed around distinct empirical datasets:

| Dataset Category | Contents & Parameters | Target Format | Use Case |
|---|---|---|---|
| **Engineering Codes & Guidelines** | National and international structural standards (IS 456, IS 1893, ACI 318, Eurocode), safety regulations, and public works rate manuals | PDF / Structured Text / Markdown Chunks | Agentic RAG Vector Retrieval |
| **Historical Construction Costs** | Parametric project records: built-up area, structural frame type, material quantities, labor hours, and final audited expenditures | Tabular (CSV / Parquet / Relational DB) | Cost Prediction Model Training |
| **Project Risk & Incident Logs** | Geological reports, soil testing records, schedule delay logs, and environmental failure reports | Structured Records | Risk Model Training & Classification |
| **GIS & Spatial Cartography** | High-resolution Digital Elevation Models (DEMs), land-use shapefiles, transport network layers | GeoTIFF / Shapefile / GeoJSON | GIS Analysis Service |
| **Workforce & Wage Statistics** | Regional labor market indicators, trade skill categorization, seasonal migration reports, and prevailing wage indices | Time-Series Tabular Data | Labor Availability Forecasting |

---

## 18. Model Training and Evaluation

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Machine Learning Lifecycle                      │
├──────────────────────┬─────────────────────────┬───────────────────────┤
│ Feature Engineering  │ Model Training & Tuning │ Evaluation & Audit    │
│ • Geometric metrics  │ • Gradient Boosting     │ • RMSE / MAE / MAPE   │
│ • Material ratios    │ • Random Forests        │ • F1 / Precision      │
│ • Spatial gradients  │ • Cross-Validation      │ • RAG Faithfulness    │
└──────────────────────┴─────────────────────────┴───────────────────────┘
```

### Analytical Model Evaluation Metrics
- **Cost Prediction:** Evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and Mean Absolute Percentage Error (MAPE) against audited final project accounts.
- **Risk Assessment:** Evaluated via Precision, Recall, and ROC-AUC curves across binary and multi-class hazard categorizations.
- **Labor Availability Forecasting:** Evaluated using Mean Absolute Scaled Error (MASE) across regional temporal holdout windows.
- **Construction Duration Estimation:** Calibrated against critical-path scheduling baselines and evaluated with R² and absolute timeline deviation in working weeks.

### RAG System Evaluation
The Agentic RAG pipeline is evaluated using standard RAG triad metrics:
1. **Context Relevance:** Measuring whether retrieved code clauses are directly relevant to the user's structural query.
2. **Groundedness / Faithfulness:** Validating that every engineering statement generated by the agent is strictly substantiated by retrieved standards.
3. **Answer Relevance:** Verifying that final synthesized recommendations directly address the civil engineer's input constraints.

---

## 19. Future Enhancements

The CIVORA development roadmap includes:

- [ ] **BIM & IFC Model Parsing:** Direct ingestion and spatial query capability over Industry Foundation Classes (IFC) and Building Information Modeling (BIM) files.
- [ ] **Automated Code Compliance Checking:** Automated algorithmic checking of structural CAD designs against national building code rule bases.
- [ ] **Multi-Modal Satellite Ingestion:** Integrating high-frequency optical satellite imagery (e.g., Sentinel-2) for automated site progress monitoring.
- [ ] **IoT Sensor Ingestion:** Streaming telemetry from structural health monitoring sensors (strain gauges, piezometers, accelerometers) into the risk engine.
- [ ] **Collaborative Multi-User Workspaces:** Enterprise role-based access control (RBAC), team annotations, and PDF dossier generation for municipal submission.

---

## 20. Team and Contributors

CIVORA is actively developed and maintained as an open-source initiative. Contributions from civil engineers, AI researchers, software engineers, and domain specialists are warmly welcomed.

- **Author / Lead Maintainer:** Sourav ([@alchemist-sourav](https://github.com/alchemist-sourav))
- **Contributions:** Please review our contribution guidelines before submitting pull requests. To suggest architectural improvements or report bugs, open an issue in the GitHub repository.

---

## 21. License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for complete terms and details.

---

### Project Status & Implementation Roadmap

> **Note on Implementation Status:** CIVORA is under active engineering development. The architectural blueprints, agent orchestration protocols, and data schemas documented above reflect the latest system specification. Machine learning models and vector pipelines are progressively being transitioned from development benchmarks into production services.
