# 🧠 Applied AI & LLM Engineering Specialization → DocuMind

![Python](https://img.shields.io/badge/python-3.11-blue)
![OpenAI](https://img.shields.io/badge/LLM-gpt--4o--mini-412991)
![RAG](https://img.shields.io/badge/RAG-ChromaDB-orange)
![MCP](https://img.shields.io/badge/tools-MCP--style%20servers-green)
![Streamlit](https://img.shields.io/badge/app-Streamlit-FF4B4B)

**[▶ Live demo (DocuMind)](https://end-to-end-ai-eng-automated-agent-capstone-alijr.streamlit.app)** · **[📝 Medium: The AI Engineer Blueprint](https://medium.com/ai-in-plain-english/the-ai-engineer-blueprint-my-journey-to-bridging-data-science-ml-and-production-llms-faac94a7ae79)** · **[🌐 Portfolio](https://alijrizvi.github.io)**

Five courses, five projects, one capstone. This repo traces the climb from **prompt engineering** to a **multi-agent RAG system with an automated quality judge**: *DocuMind*.

---

## 1. The Business Problem

Teams sit on piles of documents (reports, policies, research) and spend hours finding and summarizing answers. A plain chatbot isn't enough: it **makes things up** and **can't show its work**. The goal was a system that:

1. Answers questions **from your own documents** (retrieval, not memory),
2. Breaks hard questions into steps and **checks its own drafts** before answering,
3. **Scores its answers** for groundedness, so quality is measured rather than assumed.

## 2. What It Does (30 seconds)

DocuMind takes a question and runs a small team of agents:

1. **Planner** splits the question into subtasks.
2. **Worker** answers each subtask using retrieved document chunks (and tools: calculator, web search, file manager).
3. **Critic** scores each draft; anything below 0.7 goes back with feedback.
4. **Writer** combines approved drafts into a final report.
5. **Evaluator** (LLM-as-judge) scores groundedness, relevance and completeness.

Think of it as a **newsroom**: the editor assigns stories (planner), reporters research from the archive (worker + RAG), the fact-checker sends weak drafts back (critic), and the chief editor publishes the final piece (writer).

---

## 3. Methodology: The Learning Path

| # | Course (provider) | Project in this repo | Core technique |
|---|---|---|---|
| 1 | ChatGPT Prompt Engineering for Developers (DeepLearning.AI) | `01_prompt_engineering/`: **AI Executive Insight Assistant** | Structured, role-based prompts; three output modes (executive, analyst, action) |
| 2 | Building Systems with the ChatGPT API (DeepLearning.AI) | `02_chatgpt_systems/`: **AI Workflow Automation Assistant** for data pipelines | Moderation layer, workflow modes (ETL, ELT, medallion, monitoring), conversation state |
| 3 | LangChain for LLM Application Development (DeepLearning.AI) | `03_langchain_apps/`: **AI Knowledge & Retrieval Assistant** | Chunking, embeddings, vector search, document Q&A, LLM-assisted evaluation |
| 4 | Agentic AI (DeepLearning.AI) | `04_agentic_ai/`: **Football Intelligence Network** | Multi-agent research → analysis → trend detection with tool use |
| 5 | Building RAG and MCP Servers with Claude (edureka!, Coursera) | `05_rag-mcp-multi-agent-systems/`: **email-triggered agent pipeline** | RAG store, tool servers, Gmail API trigger and reply |
| ★ | Capstone | `CAPSTONE-applied-agentic-workflow_DocuMind/` | Everything above, combined and deployed |

### Capstone toolkit

| Technique | Where it's used | Why it matters |
|---|---|---|
| **Pydantic schemas** | `schemas.py` | Every agent returns typed, validated output (`PlannerOutput`, `WorkerDraft`, `CriticReview`, `FinalReport`). |
| **RAG with ChromaDB** | `rag_store.py` | PDF/TXT ingestion, `text-embedding-3-small` embeddings, top-k retrieval. |
| **Planner → Worker → Critic → Writer** | `agents.py` | Decomposition plus a self-correction loop (critic threshold 0.7). |
| **Tool servers** | `mcp_servers/` | Calculator, web search and file manager exposed as callable tools. |
| **Conversation memory** | `memory.py` | Rolling context window across turns. |
| **LLM-as-judge evaluation** | `evals.py` | Scores groundedness, relevance, completeness; pass if overall ≥ 0.7; smoke test included. |

## 4. Key Lessons

- **Retrieval beats memory.** Grounding answers in retrieved chunks is the single biggest lever against hallucination.
- **Typed outputs make agents debuggable.** Pydantic schemas turn vague text into data you can inspect and test.
- **Measure quality, don't assume it.** An evaluator with explicit criteria turns "seems good" into a number.

---

## 5. Architecture (DocuMind)

```text
            documents (PDF/TXT) ──▶ rag_store.ingest_document ──▶ ChromaDB (embeddings)
                                                                        │
user question ──▶ pipeline.run_pipeline                                 │
                        │                                               │
                        ▼                                               │
                  planner_agent ──▶ subtasks                            │
                        │                                               │
                        ▼                                               ▼
                  worker_agent  ◀── retrieve(top-k chunks) ◀────────────┘
                        │   ◀── tools: calculator · web_search · file_manager
                        ▼
                  critic_agent ── score < 0.7 ──▶ back to worker with feedback
                        │ pass
                        ▼
                  writer_agent ──▶ FinalReport ──▶ evals.evaluate_report ──▶ scores
                        │
                        ▼
              app.py (Streamlit)  ·  main.py (CLI)  ·  memory.py (context window)
```

---

## 6. Repository Structure

```text
applied-ai_llms-engineering-specialization/
├── 01_prompt_engineering/
│   ├── README.md
│   └── project01_ai_executive_insight_assistant.ipynb
├── 02_chatgpt_systems/
│   ├── README.md
│   └── project02_ai_workflow_automation_assistant.ipynb
├── 03_langchain_apps/
│   ├── README.md
│   └── project03_ai_knowledge_retrieval_assistant.ipynb
├── 04_agentic_ai/
│   ├── README.md
│   ├── project04_agentic-ai-football-info-network.ipynb
│   ├── project04_executive-workflow-diagram.applescript
│   └── project04_generated-infographic.png
├── 05_rag-mcp-multi-agent-systems/
│   ├── README.md
│   └── end-to-end_automated-agent-system/
│       ├── agents.py            # planner, researcher, analyst, writer agents
│       ├── pipeline.py          # manual mode or email-triggered mode
│       ├── rag_store.py         # embeddings + cosine-similarity retrieval
│       ├── tools.py             # fetch, summarize, store tools
│       ├── gmail_auth.py        # Gmail API OAuth
│       ├── email_trigger.py     # watches the inbox for requests
│       ├── email_sender.py      # sends the finished report
│       └── config.py
├── CAPSTONE-applied-agentic-workflow_DocuMind/
│   ├── app.py                   # Streamlit dashboard (deployed)
│   ├── main.py                  # CLI entry point
│   ├── pipeline.py              # run_pipeline(), ingest_mode()
│   ├── agents.py                # planner / worker / critic / writer
│   ├── schemas.py               # Pydantic contracts between agents
│   ├── rag_store.py             # ChromaDB ingestion + retrieval
│   ├── memory.py                # conversation memory
│   ├── evals.py                 # LLM-as-judge scoring + smoke test
│   ├── config.py                # model names (gpt-4o-mini, text-embedding-3-small)
│   ├── mcp_servers/             # calculator.py, web_search.py, file_manager.py
│   ├── chroma_db/               # persisted vector store
│   └── requirements.txt
├── portfolio_showcase.md
└── LICENSE
```

**Study tip:** compare `05_.../agents.py` (4 agents, no critic) with the capstone's `agents.py` (adds a critic loop and typed schemas). The diff between them *is* the lesson.

---

## 7. Quick Start (DocuMind)

```bash
git clone https://github.com/alijrizvi/applied-ai_llms-engineering-specialization.git
cd applied-ai_llms-engineering-specialization/CAPSTONE-applied-agentic-workflow_DocuMind
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

export OPENAI_API_KEY="your-key"
streamlit run app.py          # dashboard
python main.py                # or the CLI
```

## 8. Limitations

- The evaluator is itself an LLM; its scores are a useful signal, not ground truth.
- Tool servers are called as Python modules (MCP-style), not over a separate MCP transport.
- `sample_credentials.json` in folder 05 is a placeholder; real Gmail credentials must never be committed.

## 9. Credits

Courses by **DeepLearning.AI** (taught by Andrew Ng and partners) and **edureka!** on Coursera.

---

*Built by [Ali Jazib Rizvi](https://alijrizvi.github.io) · [LinkedIn](https://www.linkedin.com/in/ali-jazib-rizvi) · [Medium](https://medium.com/@alijrizvi). Questions and critiques welcome.*
