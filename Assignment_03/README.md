## AGENTIC AI ASSIGNMENT 3

**Course:** Agentic AI (AI4015), FAST-NUCES Karachi, Fall 2026
**Instructor:** Dr. Muhammad Farrukh Shahid
**Name:** Arsh | **Roll No:** 23K-0078

### Contents

| Path | Description |
|---|---|
| `Agentic_AI_Class_Activities_Solutions_23K-0078.pdf` | Typed, step-by-step solutions of Class Activities 1–4 |
| `Q2_Class_Activity_Notebooks/` | Code for each class activity (Question 2) |
| `Q3_Market_Monitoring/` | Agentic AI-based Local Market Monitoring System (Question 3) |

### Question 2: Class Activity Notebooks

| Notebook | Topic |
|---|---|
| `CA1_Traffic_Agents_Attention.ipynb` | Simple reflex and model-based traffic agents, global state-space equation, height rule, attention embedding |
| `CA2_LoRA_Fine_Tuning.ipynb` | LoRA layer output, memory of full fine-tuning vs LoRA, LoRA training step (checked with PyTorch autograd), TrafficMind.AI design |
| `CA3_MCP_SmartCity.ipynb` | MCP discovery and latency, warm vs cold start, tool reliability, asyncio simulation of the workflow |
| `CA4_A2A_Airport.ipynb` | A2A Agent Card discovery, sequential vs parallel execution, network utilization, reliability with retries, Monte Carlo check |

### Question 3: Local Market Monitoring System (LangChain / LangGraph)

A multi-agent system that monitors local market shops:

- **Agents:** Supervisor, Sales & Inventory, Supply Chain, Security/Fraud, Customer, Pricing, Forecast and Decision agents, orchestrated with LangGraph (stage-1 agents run in parallel).
- **Advanced RAG:** query rewriting, hybrid retrieval (word TF-IDF, character n-grams, LSA embeddings), Reciprocal Rank Fusion and re-ranking over policy documents and customer reviews.
- **Open-source LLM:** Ollama (`llama3.2:3b` by default) through `ChatOllama`, with a local fallback model when Ollama is not running.
- **Memory and tools:** per-shop baselines, sales history and alert log in the LangGraph Store; checkpointer for each shop's runs; LangChain `@tool` analytics.
- **Inter-agent communication:** agents post messages on a shared bus (e.g. the Pricing Agent reads the Supply Agent's message to separate supply-driven price rises from gouging).
- **Real-time decision making:** prioritized alerts with actions and policy references for each shop event.

![Workflow](Q3_Market_Monitoring/Q3_workflow_diagram.png)

#### Results

| Comparison | Result |
|---|---|
| Detection macro F1 | Multi-agent **0.92** vs single agent **0.42** (0.59 without memory, 0.86 without inter-agent communication) |
| Stockout root-cause accuracy | **0.93** with inter-agent communication vs 0 without |
| Policy retrieval Hit@1 | Advanced RAG **0.80** vs naive RAG 0.55 |
| Next-day demand forecast (MAPE) | **16.5 %** vs 18.2 % (7-day average) and 20.2 % (naive) |
| Latency per shop event | Parallel **0.67 s** vs ~1.4 s (single agent / sequential); only parallel meets the 1 s deadline |

Latency figures use an emulated LLM delay of 0.2 s per call because Ollama was not installed for this run; detection, forecasting and RAG results do not depend on the LLM.

![Results](Q3_Market_Monitoring/Q3_results_summary.png)

### Running the notebooks

```bash
pip install langchain langgraph langchain-ollama scikit-learn pandas numpy matplotlib torch
# optional, for a real open-source LLM in Question 3:
ollama pull llama3.2:3b
```
