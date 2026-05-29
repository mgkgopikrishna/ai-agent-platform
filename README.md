# 🤖 AI Agent Platform — 4 AI Agents on Kubernetes

> **A real production AI system with 4 specialized AI agents running as Kubernetes pods — where DevOps meets AI**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Status](https://img.shields.io/badge/Status-Building-orange?style=flat-square)

---

## 🧠 What Is an AI Agent?

A regular AI model answers one question at a time.

An AI Agent is smarter — it can:
- Receive a complex task
- Break it into smaller steps by itself
- Use tools like web search and code execution
- Remember what it has done so far
- Decide what to do next based on results
- Complete the full task end-to-end

Difference:
- Regular AI: A student who answers ONE exam question
- AI Agent: A professional who manages an entire PROJECT

## 🗺️ Step-By-Step Build Guide

### Step 1 — Setting Up LangChain

LangChain is a framework that connects AI brains to real-world tools like web search, code execution, and databases.

```bash
pip install langchain langchain-openai langchain-experimental
pip install duckduckgo-search wikipedia chromadb redis
```

### Step 2 — Building the Research Agent

```python
from langchain.agents import AgentExecutor, create_react_agent
from langchain.tools import DuckDuckGoSearchRun, WikipediaQueryRun
from langchain_openai import ChatOpenAI
from langchain.prompts import PromptTemplate

class ResearchAgent:
    def __init__(self):
        self.llm = ChatOpenAI(model="gpt-3.5-turbo", temperature=0)
        self.tools = [DuckDuckGoSearchRun(), WikipediaQueryRun()]
        self.prompt = PromptTemplate.from_template("""
You are a research specialist. Find accurate information.
Tools: {tools}
Task: {input}
Think step by step. {agent_scratchpad}""")
        agent = create_react_agent(self.llm, self.tools, self.prompt)
        self.executor = AgentExecutor(agent=agent, tools=self.tools, verbose=True)

    def research(self, topic: str) -> str:
        result = self.executor.invoke({"input": f"Research: {topic}"})
        return result["output"]
```

### Step 3 — Building the Writer Agent

```python
from langchain_openai import ChatOpenAI
from langchain.prompts import ChatPromptTemplate

class WriterAgent:
    def __init__(self):
        self.llm = ChatOpenAI(model="gpt-3.5-turbo", temperature=0.7)
        self.prompt = ChatPromptTemplate.from_messages([
            ("system", "You are a professional technical writer."),
            ("human", "Research findings:\n{research}\n\nWrite a professional report.")
        ])

    def write_report(self, research: str) -> str:
        chain = self.prompt | self.llm
        return chain.invoke({"research": research}).content
```

### Step 4 — Building the Coder Agent

```python
from langchain.agents import create_openai_functions_agent, AgentExecutor
from langchain_experimental.tools import PythonREPLTool
from langchain_openai import ChatOpenAI

class CoderAgent:
    def __init__(self):
        self.llm = ChatOpenAI(model="gpt-4", temperature=0)
        self.tools = [PythonREPLTool()]

    def write_and_run(self, task: str) -> str:
        agent = create_openai_functions_agent(self.llm, self.tools, self.prompt)
        executor = AgentExecutor(agent=agent, tools=self.tools)
        return executor.invoke({"input": task})["output"]
```

### Step 5 — The Orchestrator

```python
class OrchestratorAgent:
    def __init__(self):
        self.research = ResearchAgent()
        self.writer = WriterAgent()
        self.coder = CoderAgent()

    def handle_task(self, task: str) -> dict:
        research_result = self.research.research(task)
        report = self.writer.write_report(research_result)
        code = self.coder.write_and_run(f"Create a Python script for: {task}")
        return {"report": report, "code": code}

orchestrator = OrchestratorAgent()
result = orchestrator.handle_task("Compare top 5 cloud providers")
print(result["report"])
```

### Step 6 — Kubernetes Deployment

```yaml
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

### Step 7 — GitOps With ArgoCD

```yaml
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
      selfHeal: true
```

### Step 8 — Monitoring With Prometheus and Grafana

```python
from prometheus_client import Counter, Histogram, start_http_server
import time

tasks_total = Counter("agent_tasks_total", "Tasks processed", ["agent", "status"])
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

start_http_server(8080)
```

## 📊 System Stats

| Component | Count | Technology |
|-----------|-------|------------|
| AI Agents | 4 | LangChain + GPT |
| Kubernetes Pods | 4+ | K8s Deployments |
| Deployment | GitOps | ArgoCD |
| Monitoring | Real-time | Prometheus + Grafana |
| Message Queue | High throughput | Redis |

## 🛠️ Tech Stack

| Tool | What It Does |
|------|-------------|
| LangChain | AI agent framework |
| OpenAI GPT | The AI brain for each agent |
| Docker | Package each agent into a container |
| Kubernetes | Run and manage all agents |
| ArgoCD | Automatic deployment from Git |
| Prometheus | Collect metrics |
| Grafana | Visualize metrics in dashboards |
| Redis | Message queue between agents |

## 🔧 How To Run This

```bash
git clone https://github.com/mgkgopikrishna/ai-agent-platform
cd ai-agent-platform
kubectl create secret generic ai-secrets --from-literal=openai-api-key=YOUR_KEY
kubectl apply -f kubernetes/
kubectl apply -f argocd/application.yaml
kubectl get pods -n ai-platform
```

## 💡 Key Lessons

- Specialization beats generalization — 4 specialist agents outperform 1 general agent
- GitOps removes manual work — push code and ArgoCD handles deployment
- Kubernetes is production-ready AI — auto-healing, scaling, load balancing
- Monitoring is not optional — you cannot improve what you cannot measure
- LangChain is the glue — connects AI brains to real-world tools

## 👨‍💻 Built By

**Gopi Krishna Marka** — MLOps Engineer | DevOps Engineer | AI Platform Engineer

*Proving that DevOps skills are the superpower of the AI era*
