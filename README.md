# 🚀 StreamGraph AI

StreamGraph AI is a modular, high-performance multi-agent orchestration system designed for deep business analysis, reasoning, and synthesis using stateful workflows, parallel AI agents, and real-time streaming responses.

It combines LangGraph orchestration, Groq LLM inference, and ChromaDB semantic memory with a FastAPI + Streamlit interface for real-time interactive AI systems.

---

# 📌 Key Features

* ⚡ Real-time streaming responses via WebSockets / SSE
* 🧠 Multi-agent reasoning system (Market, SWOT, Finance, Strategy agents)
* 🔁 Stateful DAG orchestration using LangGraph
* ⚙️ Parallel execution with asyncio.gather
* 💾 Semantic memory using ChromaDB
* 🔍 Intent-based routing (Simple Chat vs Deep Analysis)
* 🚀 Fast inference powered by Groq (Llama 3.1)
* 📊 Structured business intelligence generation

---

# 🏗️ System Architecture

StreamGraph AI follows a layered architecture:

## 1. Interface Layer

* Streamlit frontend
* FastAPI backend
* WebSockets / SSE streaming for live updates

## 2. Routing Layer (Planner)

Classifies user intent:

* Simple Mode → Direct LLM response
* Analysis Mode → Full multi-agent orchestration

## 3. Orchestration Layer (LangGraph)

Stateful DAG execution

Parallel agent execution:

* Market Agent
* SWOT Agent
* Financial Agent

Aggregation via Strategy Agent

## 4. Intelligence & Memory Layer

* Groq LLM (Llama 3.1) for inference
* ChromaDB for semantic memory retrieval
* Stores reusable “Idea Fragments”

---

# 🔄 Execution Flow

User Query
↓
Streamlit UI
↓
FastAPI Gateway
↓
Planner (Intent Classification)
↓

```
┌───────────────────────────────┐
│ Simple Mode → LLM Response    │
│ Analysis Mode → LangGraph DAG │
└───────────────────────────────┘
```

↓
Parallel Agents Execution
(Market | SWOT | Finance)
↓
State Aggregation (Strategy Agent)
↓
Streaming Response to UI

---

# 🧠 Multi-Agent System

## 📊 Market Agent

* Market trends analysis
* Competitive landscape research
* Demand estimation

## ⚖️ SWOT Agent

* Strengths, Weaknesses, Opportunities, Threats
* Structured strategic insights

## 💰 Financial Agent

* Revenue modeling
* Cost estimation
* Profitability assumptions

## 🧩 Strategy Agent (Aggregator)

* Combines all outputs
* Generates final business insight report

---

# ⚙️ Tech Stack

| Layer         | Technology       |
| ------------- | ---------------- |
| Frontend      | Streamlit        |
| Backend       | FastAPI          |
| Orchestration | LangGraph        |
| LLM Inference | Groq (Llama 3.1) |
| Memory        | ChromaDB         |
| Concurrency   | asyncio          |
| Streaming     | WebSockets / SSE |

---

# 🧩 Core Design Principles

* Stateful DAG Execution
* Asynchronous Concurrency
* Low-latency inference design
* Modular agent architecture
* Memory-augmented reasoning
* Streaming-first UX

---

# 🗂️ Project Structure

```
streamgraph-ai/
│
├── backend/
│   ├── api/              # FastAPI routes
│   ├── core/             # Config & utilities
│   ├── orchestrator/     # LangGraph workflows
│   ├── agents/           # Market, SWOT, Finance agents
│   ├── memory/           # ChromaDB integration
│   └── planner/          # Intent routing logic
│
├── frontend/
│   └── streamlit_app.py
│
├── services/
│   ├── llm_service.py    # Groq integration
│   ├── streaming.py      # SSE/WebSocket handlers
│
├── utils/
│   └── helpers.py
│
├── .env
├── requirements.txt
└── README.md
```

---

# 🚀 Getting Started

## 1. Clone Repository

```bash
git clone https://github.com/your-repo/streamgraph-ai.git
cd streamgraph-ai
```

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

## 3. Setup Environment Variables

```bash
GROQ_API_KEY=your_key_here
CHROMA_DB_PATH=./chroma
```

## 4. Run Backend

```bash
uvicorn backend.api.main:app --reload
```

## 5. Run Frontend

```bash
streamlit run frontend/streamlit_app.py
```

---

# 📈 Future Improvements

* Tool-augmented agents (web search, APIs, scraping)
* Redis caching layer for performance optimization
* Observability (OpenTelemetry + tracing)
* Multi-session memory isolation
* Agent self-reflection loops
* Kubernetes deployment support

---

# 🧠 Why StreamGraph AI?

Most AI apps are:

❌ Single LLM call wrappers

StreamGraph AI is:

✅ A stateful multi-agent reasoning system with memory, parallelism, and real-time streaming

---

# ▶️ Run Locally

## 1. Setup environment

```bash
python -m venv venv
source venv/bin/activate  # or Windows equivalent
pip install -r requirements.txt
```

## 2. Add environment variables

```bash
GROQ_API_KEY=your_api_key_here
```

## 3. Run backend

```bash
uvicorn backend.main:app --reload
```

## 4. Run frontend

```bash
streamlit run frontend/app.py
```

---

# 🧠 System Requirements

* RAM: 8GB+
* CPU: i5 (10th gen or above)
* GPU: Not required

---

# 🚀 Future Roadmap

* Advanced planning (LLM-based planner)
* Tool integration (web search, APIs)
* Memory ranking and retrieval optimization
* Real-time streaming improvements
* Agent evaluation and scoring

---

# 🧑‍💻 Author

Tushar Pathak

Building intelligent systems that analyze, reason, and make structured decisions.
