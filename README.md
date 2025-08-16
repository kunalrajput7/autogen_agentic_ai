# Autogen Agentic AI Orchestration

This repository contains the Jupyter Notebook **`autogen_agentic_ai.ipynb`**, which demonstrates multiple approaches to orchestrating a virtual team of AI agents for planning and simulating the development of a **mobile expense tracking app**.  

The notebook explores how modern AI agent frameworks—**AutoGen, LangChain, and LangGraph**—can be used to coordinate agents representing different software engineering roles.

---

## 🚀 Key Concepts

- **Agents**: Each agent simulates a specific role in the software engineering process:
  - Customer Proxy  
  - Project Manager  
  - Requirement Engineer  
  - System Engineer  
  - Software Engineer  
  - Test Engineer  
  - Documentation Engineer  

- **Project Flow**:  
  Agents collaborate in sequence, passing along requirements, designs, code, tests, and documentation.

- **Experiments**:  
  The notebook includes **four experiments**, each demonstrating a different orchestration method.

---

## 📂 Main Sections

### 1. Experiment 1: Round Robin Order
- Uses **AutoGen GroupChat**.  
- Agents are defined with system messages and responsibilities.  
- A **GroupChatManager** organizes conversation flow in a round-robin style.  

### 2. Experiment 2: Nested Chat
- Implements a **nested chat queue** where the Project Manager interacts with each agent sequentially.  
- Aggregates responses step by step.  
- Produces a **final compiled report** for the Customer Proxy.  

### 3. Experiment 3: Multi-agent Sequential Chain
- Uses **LangChain SequentialChain**.  
- Each agent receives the cumulative output from the previous agent.  
- Outputs from all agents are displayed at the end.  

### 4. Experiment 4: Multi-agent Graph Pipelines
- Uses **LangGraph** to create a directed agent graph.  
- Follows a **waterfall model**:  
  `Project Manager → Requirement Engineer → System Engineer → Software Engineer → Test Engineer → Documentation Engineer → Conclusion`.  
- Streams outputs for each agent as the graph executes.  

---

## 🛠️ Technologies Used

- **[AutoGen](https://microsoft.github.io/autogen/)** – agent definition & group chat management  
- **[LangChain](https://www.langchain.com/)** – sequential orchestration of LLM-powered agents  
- **[LangGraph](https://www.langchain.com/langgraph)** – graph-based agent pipelines  
- **OpenAI API** – LLM responses  
- **Jupyter Notebook** – interactive experimentation  

---

## 🎯 Purpose

The notebook is a **demonstration and experiment** in orchestrating multi-agent AI workflows for **software project planning**.  
It showcases how **different orchestration strategies** (round robin, nested, sequential, graph) can be implemented with modern frameworks.

---

## ⚙️ How It Works

1. **Customer Proxy** provides requirements.  
2. **Project Manager** coordinates workflow.  
3. **Requirement Engineer** documents use cases and requirements.  
4. **System Engineer** creates design documentation.  
5. **Software Engineer** writes implementation code.  
6. **Test Engineer** builds and executes test plans.  
7. **Documentation Engineer** compiles user & technical documentation.  
8. **Conclusion**: Project effort and final outputs are reported.  

Each experiment implements this workflow **with a different orchestration approach**.

---

## Installation
1. Clone this repository:

```bash
git clone https://github.com/kunalrajput7/autogen_agentic_ai
```

2. Install dependencies

Set up your OpenAI API key by creating a configuration file (OAI_CONFIG.json) with the following format:
```bash
[
 {
     "model": "gpt-4.1",
     "api_key": "enter your Open AI key",
     "tags": ["gpt-4.1", "tool"]
 }
]
```

---
## 📌 Notes

1. This project is experimental and for educational purposes.
2. Each orchestration method highlights trade-offs between coordination complexity and workflow transparency.