# ⭐ StreamGraph AI

### Real-Time AI that Responds Instantly and Plans Step-by-Step

---

## 🔍 The Problem We Ran Into

While building AI systems, we discovered a major limitation:

Most AI tools force a trade-off:

* ⚡ Fast responses → but shallow reasoning
* 🧠 Deep reasoning → but slow and blocking

---

### ❌ Chat Systems

* Instant responses
* Smooth UX

But:

* No planning
* No deep reasoning
* Stateless

---

### ❌ Agent Systems

* Step-by-step thinking
* Structured workflows

But:

* Slow
* No streaming
* Poor interactivity

---

### ❌ Memory Systems

* Remember past data

But:

* Don’t plan
* Don’t reason deeply

---

### ⚠️ The Real Problem

**How do we build an AI that can respond instantly, plan intelligently, and improve its answers step-by-step—without breaking user experience?**

---

## 💡 Our Approach

We built **StreamGraph AI**, a hybrid system that combines:

* ⚡ Real-time response handling
* 🧠 Persistent memory (local + scalable)
* 🤖 Agent-based planning and execution
* 🖥️ Lightweight interactive UI

---

### 🧠 Core Idea

**Respond fast → Plan deeply → Improve continuously**

---

## 🎯 Key Capability: Planning + Step-by-Step Reasoning

Instead of giving one-shot answers, the system:

1. Understands the task
2. Creates a structured plan
3. Executes it using agents
4. Improves the answer progressively

---

## 🤖 Planning Agent (Core Innovation)

The Planning Agent is responsible for:

* Breaking problems into steps
* Deciding execution flow
* Coordinating agents

---

### 🧠 Example

**User Input:**

```
Start a SaaS business
```

---

### Step 1: Instant Response

```
Here’s a quick idea: AI-powered resume optimizer...
```

---

### Step 2: Plan Generation

```
1. Research market demand
2. Perform SWOT analysis
3. Estimate costs
4. Define target audience
```

---

### Step 3: Execution

* Research Agent
* SWOT Agent
* Financial Agent

---

### Step 4: Final Output

```
Here’s a detailed breakdown with insights, risks, and projections...
```

---

## 🏗️ System Architecture

```
Streamlit UI (Frontend)
↓
FastAPI Backend (API Layer)
↓
Memory Layer (ChromaDB + Short-term)
↓
LangGraph Orchestrator
↓
Planning Agent (LangChain)
↓
Execution Agents
↓
LLM (Groq API)
↓
Memory Write-back
```

---

## 🔀 Execution Modes

### 🟢 Chat Mode (Fast)

```
User → FastAPI → LLM → Response → Streamlit UI
```

* Instant
* No planning
* Best for simple queries

---

### 🔵 Planning Mode (Deep Reasoning)

```
User → FastAPI → Planning Agent → Execution Agents → LLM
```

* Step-by-step reasoning
* Structured outputs
* Used for complex tasks

---

### 🟣 Hybrid Mode (Core Feature)

```
1. Immediate response (returned to Streamlit)
2. Planning runs in backend
3. Agents execute steps
4. Enhanced answer updated in UI
```

---

## 🔁 Full System Flow

```
User Input (Streamlit)
↓
API Call (FastAPI)
↓
Memory Retrieval (ChromaDB)
↓
Complexity Detection
↓
Fast Response
↓
Planning Agent (if needed)
↓
Execution Agents
↓
Enhanced Answer
↓
Memory Storage
```

---

## 🧠 Memory System

### Short-Term Memory

* Stores recent chat history
* Maintains conversational context

---

### Long-Term Memory (ChromaDB)

* Stores embeddings
* Enables semantic search
* Runs locally

---

## ⚡ Interaction Model

* FastAPI handles all AI logic and orchestration
* Streamlit provides a simple interactive UI
* Responses are returned instantly and updated progressively

---

## 🧰 Tech Stack

### Backend

* FastAPI
* LangGraph
* LangChain

---

### Frontend

* Streamlit

---

### Memory

* ChromaDB
* Redis (optional)

---

### LLM

* Groq API

---

## 🚀 What Makes StreamGraph AI Strong

* Clean separation of UI and backend
* Step-by-step planning via agents
* Hybrid execution (fast + deep reasoning)
* Local-first memory with ChromaDB
* Rapid prototyping with Streamlit

---

## ⚠️ Design Trade-offs

* Streamlit limits real-time streaming UX
* Planning improves quality but adds latency
* Memory improves context but requires filtering
* Hybrid mode must balance speed vs depth

---

## ▶️ Run Locally

### 1. Clone repo

```bash
git clone https://github.com/<your-username>/streamgraph-ai.git
cd streamgraph-ai
```

---

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

---

### 3. Run FastAPI backend

```bash
uvicorn main:app --reload
```

---

### 4. Run Streamlit UI

```bash
streamlit run app.py
```

---

## 🔑 Environment Variables

```bash
GROQ_API_KEY=your_api_key_here
```

---

## 🧠 System Requirements

* RAM: 8GB+
* CPU: Modern multi-core
* GPU: Not required

---

## 🧑‍💻 Author

Tushar Pathak

Building AI systems that don’t just respond—but plan, reason, and evolve in real time.

---

## 🔮 Future Improvements

* True streaming support in UI
* Tool integrations (APIs, scraping)
* Smarter planning strategies
* Memory ranking and filtering
* Agent reasoning visualization

---
