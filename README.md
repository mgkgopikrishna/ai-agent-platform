# 🤖 AI Agent Platform — 4 AI Agents on Kubernetes

> **A real production AI system with 4 specialized AI agents running as Kubernetes pods — where DevOps meets AI**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Status](https://img.shields.io/badge/Status-Building-orange?style=flat-square)

---

## 🧒 What Is This? (Explain Like I Am 10 Years Old)

Imagine building a super team of robots. Each robot is an expert at one specific job:

- 🔍 **Robot 1 (Research Agent):** Goes on the internet and finds information
- ✍️ **Robot 2 (Writer Agent):** Takes information and writes reports
- 💻 **Robot 3 (Coder Agent):** Writes and tests computer code
- 📊 **Robot 4 (Analyst Agent):** Reads data and creates summaries

These 4 robots work TOGETHER as a team. You give them a big task and they divide it up and help each other complete it!

All these robots live in a magical city called Kubernetes. The city makes sure all robots are always working, replaces a broken robot instantly, and adds more robots when there is too much work.

**That is exactly what this project does — but with AI instead of robots!**

---

## 🧠 What Is an AI Agent?

A regular AI model answers one question at a time.

An AI Agent is smarter — it can:
1. Receive a complex task
2. Break it into smaller steps by itself
3. Use tools like web search and code execution
4. Remember what it has done so far
5. Decide what to do next based on results
6. Complete the full task end-to-end

Difference:
- Regular AI: A student who answers ONE exam question
- AI Agent: A professional who manages an entire PROJECT

---

## 🏗️ System Architecture

```
USER REQUEST
     ↓
┌─────────────────────────────────────────┐
│         KUBERNETES CLUSTER              │
│                                         │
│  ┌─────────────┐  ┌─────────────────┐  │
│  │ Orchestrator│  │  Message Queue  │  │
│  │    (Pod)    │◄►│    (Redis)      │  │
│  └──────┬──────┘  └─────────────────┘  │
│         │ assigns tasks                 │
│    ┌────┴──────────────────────┐        │
│    ▼          ▼           ▼   ▼        │
│ ┌──────┐  ┌──────┐  ┌──────┐ ┌──────┐ │
│ │Resrch│  │Write │  │Code  │ │Analyz│ │
│ │Agent │  │Agent │  │Agent │ │Agent │ │
│ │(Pod) │  │(Pod) │  │(Pod) │ │(Pod) │ │
│ └──────┘  └──────┘  └──────┘ └──────┘ │
│                                         │
│  Monitored by Prometheus + Grafana      │
│  Deployed by ArgoCD GitOps              │
└─────────────────────────────────────────┘
```

---

## 🗺️ Step-By-Step Build Guide

### Step 1 — Setting Up LangChain

**What is LangChain?**
LangChain is a framework that connects AI brains to real-world tools like web search, code execution, and databases. Think of it as LEGO blocks for AI.

```bash
pip install langchain langchain-openai langchain-experimental
pip install duckduckgo-search wikipedia chromadb redis
```

---

### Step 2 — Building the Research Agent

```python
# agents/research_agent.py
from langchain.agents import AgentExecutor, create_react_agent
from langchain.tools import DuckDuckGoSearchRun, WikipediaQueryRun
from langchain_openai import ChatOpenAI
from langchain.prompts import PromptTemplate

class ResearchAgent:
    """Finds information from the internet — like a smart librarian!"""
    
    def __init__(self):
        self.llm = ChatOpenAI(model="gpt-3.5-turbo", temperature=0)
        self.tools = [
            DuckDuckGoSearchRun(),
            WikipediaQueryRun(),
        ]
        self.prompt = PromptTemplate.from_template("""
            You are a research specialist. Find accurate information.
            Tools: {tools}
            Task: {input}
            Think step by step. {agent_scratchpad}
        """)
        agent = create_react_agent(self.llm, self.tools, self.prompt)
        self.executor = AgentExecutor(agent=agent, tools=self.tools, verbose=True)
    
    def research(self, topic: str) -> str:
        result = self.executor.invoke({"input": f"Research: {topic}"})
        return result["output"]
```

---

### Step 3 — Building the Writer Agent

```python
# agents/writer_agent.py
from langchain_openai import ChatOpenAI
from langchain.prompts import ChatPromptTemplate

class WriterAgent:
    """Takes research and writes professional reports — like a journalist!"""
    
    def __init__(self):
        self.llm = ChatOpenAI(model="gpt-3.5-turbo", temperature=0.7)
        self.prompt = ChatPromptTemplate.from_messages([
            ("system", "You are a professional technical writer. Create clear, well-structured reports."),
            ("human", "Research findings:\n{research}\n\nWrite a professional report.")
        ])
    
    def write_report(self, research: str) -> str:
        chain = self.prompt | self.llm
        return chain.invoke({"research": research}).content
```

---

### Step 4 — Building the Coder Agent

```python
# agents/coder_agent.py
from langchain.agents import create_openai_functions_agent, AgentExecutor
from langchain_experimental.tools import PythonREPLTool
from langchain_openai import ChatOpenAI

class CoderAgent:
    """Writes and runs Python code — like a software engineer in a box!"""
    
    def __init__(self):
        self.llm = ChatOpenAI(model="gpt-4", temperature=0)
        self.tools = [PythonREPLTool()]  # Can actually EXECUTE code!
    
    def write_and_run(self, task: str) -> str:
        agent = create_openai_functions_agent(self.llm, self.tools, self.prompt)
        executor = AgentExecutor(agent=agent, tools=self.tools)
        return executor.invoke({"input": task})["output"]
```

---

### Step 5 — The Orchestrator

```python
# agents/orchestrator.py
from research_agent import ResearchAgent
from writer_agent import WriterAgent
from coder_agent import CoderAgent

class OrchestratorAgent:
    """The team manager — delegates tasks to the right specialist!"""
    
    def __init__(self):
        self.research = ResearchAgent()
        self.writer = WriterAgent()
        self.coder = CoderAgent()
    
    def handle_task(self, task: str) -> dict:
        print(f"Starting task: {task}")
        
        # Step 1: Research
        research_result = self.research.research(task)
        print("Research done!")
        
        # Step 2: Write report
        report = self.writer.write_report(research_result)
        print("Report written!")
        
        # Step 3: Write code
        code = self.coder.write_and_run(f"Create a Python script for: {task}")
        print("Code written!")
        
        return {"report": report, "code": code}

# Usage
orchestrator = OrchestratorAgent()
result = orchestrator.handle_task("Compare top 5 cloud providers")
print(result["report"])
```

---

### Step 6 — Kubernetes Deployment

```yaml
# kubernetes/research-agent.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: research-agent
spec:
  replicas: 1
  selector:
    matchLabels:
      agent: research
  template:
    metadata:
      labels:
        agent: research
      annotations:
        prometheus.io/scrape: "true"
    spec:
      containers:
      - name: research-agent
        image: mgkgopikrishna/research-agent:latest
        ports:
        - containerPort: 8080
        env:
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: ai-secrets
              key: openai-api-key
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
```

---

### Step 7 — GitOps With ArgoCD

**What is GitOps?**
When you push code to GitHub, ArgoCD automatically deploys it to Kubernetes. No manual steps!

```yaml
# argocd/application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ai-agent-platform
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/mgkgopikrishna/ai-agent-platform
    targetRevision: main
    path: kubernetes/
  destination:
    server: https://kubernetes.default.svc
    namespace: ai-platform
  syncPolicy:
    automated:
      prune: true
      selfHeal: true  # Auto-heals if something breaks!
```

---

### Step 8 — Monitoring With Prometheus and Grafana

```python
# metrics.py
from prometheus_client import Counter, Histogram, start_http_server
import time

# Count how many tasks each agent completes
tasks_total = Counter("agent_tasks_total", "Tasks processed", ["agent", "status"])

# Measure how long each task takes
task_duration = Histogram("agent_task_seconds", "Task duration", ["agent"])

def process_with_metrics(agent_name, task_fn, task):
    start = time.time()
    try:
        result = task_fn(task)
        tasks_total.labels(agent=agent_name, status="success").inc()
        return result
    except Exception as e:
        tasks_total.labels(agent=agent_name, status="error").inc()
        raise
    finally:
        task_duration.labels(agent=agent_name).observe(time.time() - start)

# Start metrics endpoint for Prometheus to scrape
start_http_server(8080)
```

---

## 📊 System Stats

| Component | Count | Technology |
|-----------|-------|------------|
| AI Agents | 4 | LangChain + GPT |
| Kubernetes Pods | 4+ | K8s Deployments |
| Deployment | GitOps | ArgoCD |
| Monitoring | Real-time | Prometheus + Grafana |
| Message Queue | High throughput | Redis |

---

## 🛠️ Tech Stack

| Tool | What It Does |
|------|--------------|
| **LangChain** | AI agent framework |
| **OpenAI GPT** | The AI brain for each agent |
| **Docker** | Package each agent into a container |
| **Kubernetes** | Run and manage all agents |
| **ArgoCD** | Automatic deployment from Git |
| **Prometheus** | Collect metrics |
| **Grafana** | Visualize metrics in dashboards |
| **Redis** | Message queue between agents |

---

## 🔧 How To Run This

```bash
git clone https://github.com/mgkgopikrishna/ai-agent-platform
cd ai-agent-platform
kubectl create secret generic ai-secrets --from-literal=openai-api-key=YOUR_KEY
kubectl apply -f kubernetes/
kubectl apply -f argocd/application.yaml
kubectl get pods -n ai-platform
```

---

## 💡 Key Lessons

1. **Specialization beats generalization** — 4 specialist agents outperform 1 general agent
2. **GitOps removes manual work** — push code and ArgoCD handles deployment
3. **Kubernetes is production-ready AI** — auto-healing, scaling, load balancing
4. **Monitoring is not optional** — you cannot improve what you cannot measure
5. **LangChain is the glue** — connects AI brains to real-world tools

---

## 👨‍💻 Built By

**Gopi Krishna Marka** — MLOps Engineer | DevOps Engineer | AI Platform Engineer

*Proving that DevOps skills are the superpower of the AI era*
