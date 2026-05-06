# ⭐ StreamGraph AI

### Multi-Agent AI System for Business Idea Analysis

---

## 🔍 Problem Statement

Most AI systems today fail at **serious decision-making tasks** like business analysis.

They typically fall into three categories:

---

### ❌ Chat Systems

* Fast responses
* Good UX

But:

* No structured reasoning
* No decomposition of problems
* Shallow outputs

---

### ❌ Agent Systems

* Step-by-step workflows
* Better reasoning

But:

* Slow
* No real-time interaction
* Poor user experience

---

### ❌ Memory Systems

* Store past data

But:

* No planning
* No structured analysis

---

## ⚠️ Core Problem

**How do we build an AI system that can:**

* Understand complex business ideas
* Break them into structured components
* Analyze them using specialized agents
* Deliver both fast and deep responses

---

## 💡 Solution — StreamGraph AI

StreamGraph AI is a **multi-agent AI system** that:

* ⚡ Responds quickly like a chat system
* 🧠 Thinks step-by-step like an agent system
* 🤖 Uses specialized agents for deep analysis

---

## 🧠 Core Idea

**Fast Response → Structured Planning → Multi-Agent Execution → Aggregated Insight**

---

## 🤖 Multi-Agent System

Instead of one LLM doing everything, the system uses **specialized agents**:

---

### 🧩 Agents Overview

#### 1. Market Research Agent

* Validates demand
* Identifies trends
* Analyzes competitors

---

#### 2. SWOT Agent

* Strengths
* Weaknesses
* Opportunities
* Threats

---

#### 3. Financial Agent

* Cost estimation
* Pricing strategy
* Revenue projections

---

#### 4. User Persona Agent

* Target audience
* Pain points
* Behavior insights

---

#### 5. Strategy Agent (Aggregator)

* Combines outputs from all agents
* Produces final structured response

---

## 🧠 System Flow

```text
User Input
   ↓
Chat Engine
   ↓
Planner (decides execution strategy)
   ↓
Orchestrator
   ↓
Multi-Agent Execution
   ↓
Strategy Agent (aggregation)
   ↓
Final Response
```

---

## 🔀 Execution Modes

### 🟢 Simple Mode

* Direct LLM response
* Used for basic queries

---

### 🔵 Analysis Mode

* Planner activates agents
* Multi-step reasoning
* Structured output

---

### 🟣 Hybrid Mode

1. Fast initial response
2. Background agent execution
3. Enhanced answer returned

---

## 🏗️ System Architecture

```text
Streamlit (UI Layer)
   ↓
FastAPI (API Layer)
   ↓
Chat Engine (Domain Logic)
   ↓
Planner
   ↓
Orchestrator
   ↓
Agents (Market, SWOT, Finance, Persona)
   ↓
Strategy Agent (Aggregator)
   ↓
LLM Service (Groq)
   ↓
Memory Layer (ChromaDB)
```

---

## 🧱 Project Structure

```bash
backend/
│
├── main.py
│
├── api/
│   └── v1/
│       └── chat.py
│
├── core/
│   └── config.py
│
├── services/
│   └── llm_service.py
│
├── domain/
│   ├── chat_engine.py
│   ├── planner.py
│   ├── orchestrator.py
│   └── agents/
│       ├── market_agent.py
│       ├── swot_agent.py
│       ├── finance_agent.py
│       ├── persona_agent.py
│       └── strategy_agent.py
│
├── schemas/
│   └── chat_schema.py
│
frontend/
│   └── app.py
```

---

## ⚙️ Tech Stack

### Backend

* FastAPI
* LangChain
* LangGraph

---

### Frontend

* Streamlit

---

### LLM

* Groq API

---

### Memory

* ChromaDB

---

## ⚡ Key Capabilities

* Multi-agent architecture
* Structured business analysis
* Planner-driven execution
* Clean separation of concerns
* Extensible system design

---

## ⚠️ Design Trade-offs

* Multi-agent systems increase latency
* Requires careful orchestration
* Prompt design impacts output quality
* Streamlit limits advanced UI interactions

---

## ▶️ Run Locally

### 1. Setup environment

```bash
python -m venv venv
source venv/bin/activate  # or Windows equivalent
pip install -r requirements.txt
```

---

### 2. Add environment variables

```bash
GROQ_API_KEY=your_api_key_here
```

---

### 3. Run backend

```bash
uvicorn backend.main:app --reload
```

---

### 4. Run frontend

```bash
streamlit run frontend/app.py
```

---

## 🧠 System Requirements

* RAM: 8GB+
* CPU: i5 (10th gen or above)
* GPU: Not required

---

## 🚀 Future Roadmap

* Advanced planning (LLM-based planner)
* Tool integration (web search, APIs)
* Memory ranking and retrieval optimization
* Real-time streaming improvements
* Agent evaluation and scoring

---

## 🧑‍💻 Author

Tushar Pathak

Building intelligent systems that analyze, reason, and make structured decisions.

---
