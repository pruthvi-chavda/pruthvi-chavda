### Hi, I'm Pruthvi Chavda

Final-year AI & ML student building LangGraph agents, prompt-cached LLM systems, hybrid RAG pipelines, and FastAPI backends. My focus is shipping evaluated AI systems that actually run in production, built around real user needs, latency, and cost limits, backed by prior hands-on ownership in early-stage startup growth.

**Open to:** 6-month internships and entry-level / junior roles in Applied AI, GenAI, Machine Learning, Data Science, or Python Backend Engineering (available Jan-Feb 2027).

---

### Featured Systems

- **PaySetu UPI Helpdesk Bot**  | ([Repo](https://github.com/pruthvi-chavda/pay-setu)) **Live Demo:** [Live Demo](https://paysetu-helpdesk.onrender.com/) *(Render free-tier instance sleeps after 15 minutes of inactivity; the first cold request takes ~50s to wake up.)*
  - **Stack:** Python, OpenAI Python SDK, PyYAML, LangSmith, FastAPI, Pydantic, Groq API, pytest, Vanilla HTML5, CSS3, JavaScript,
  - Prompt-cached FastAPI helpdesk over 36 versioned policies using the OpenAI SDK and Groq (`gpt-oss-120b` with monotonic `429` cooldown failover to `gpt-oss-20b`), deterministic XML escaping, citation allowlist guardrails, live INR/USD cost telemetry, and a single-file Vanilla HTML/CSS/JS frontend.
  - Benchmarked on 25 queries: 24/25 (96%) strict factual accuracy, 25/25 (100%) exact citations and prompt-injection resistance, 636.9 ms overall mean latency (₹0.1741/query, 58.9% of total prompt tokens cached across 15/25 warm hits), and 6 offline `pytest` unit tests.
  - Warm cache impact (15/25 hits): 98.2% mean prefix reuse cut latency from 853.5 ms (cold) to 492.5 ms (warm) and reduced per-query cost on `120b` by 44.7% (₹0.2445 cold to ₹0.1353 warm; ₹1.67 saved on a ₹4.35 total run, 27.7% overall bill reduction).

- **Autonomous IT Ops Resolver** ([Repo](https://github.com/pruthvi-chavda/autonomous-it-ops-resolver))
  - **Stack:** Python, LangGraph, FastMCP, Qdrant, SQLite, FastAPI, Pydantic, Groq API, Ollama, Streamlit
  - Built a deterministic 6-node LangGraph workflow (intake gate, runbook retrieval, read-only SQL/MCP diagnostics, action planning, HITL approval, execution) instead of an open-ended agent loop to control token burn and prevent unauthorised tool calls.
  - Added prompt-injection detection, XML escaping, and a structured LLM triage gate to block off-topic inputs early; combined Qdrant hybrid search (Ollama dense + FastEmbed BM25) with CrossEncoder reranking, read-only SQLite tools, and FastMCP server telemetry.
  - Implemented persistent Human-in-the-Loop pausing via LangGraph `interrupt()` and `SqliteSaver` checkpoints, exposing FastAPI endpoints (`/tickets/resolve`, `/tickets/{thread_id}/approve`) and a Streamlit approve/reject UI verified across all 4 branching test paths.

- **Financial Due Diligence RAG** ([Repo](https://github.com/pruthvi-chavda/financial-due-diligence-rag))
  - **Stack:** Python, LangChain, Qdrant, Docling, BGE Reranker, FastAPI, Pydantic, Groq API, Ollama, Ragas, LangSmith
  - Built a financial RAG pipeline parsing table-heavy filings (TCS FY26, NVIDIA 10-K) via Docling OCR and LLM table summaries into Qdrant hybrid search (768-dim dense + BM25, UUIDv5 IDs) with BGE cross-encoder reranking.
  - Connected a FastAPI backend and Streamlit UI with input/retrieval guardrails, XML-fenced prompt-injection defence, 4-tier Groq/Ollama failover, and LangSmith tracing.
  - Evaluated retrieval and answer quality with Ragas (5-query smoke test across 278 indexed chunks), hitting 1.00 Faithfulness, 0.97 Answer Relevancy, and 0.87 Context Precision.

  - **ML, Deep Learning & Data Foundations**
  - **Industrial Defect Engine:** 3-stage PyTorch metal surface defect classifier (custom CNN, frozen ResNet18/EfficientNet-B0, selective unfreezing with mixed-precision AMP) served via FastAPI.
  - **Inventory Intelligence Suite:** Multi-horizon e-commerce demand forecasting pipeline (Olist 9-table dataset) built with Pandas, Scikit-Learn, XGBoost, and FastAPI.
---

### Technical Skills

#### GenAI & Agent Systems
LangGraph (`StateGraph`, HITL, `SqliteSaver`), LangChain, OpenAI SDK, Prompt Caching, Structured Outputs (Pydantic), FastMCP, Hybrid RAG (Dense + BM25), Qdrant, FastEmbed, Cross-Encoder Reranking, Docling OCR, Ragas, LangSmith, Groq API, Ollama

#### Backend, Testing & Frontend
FastAPI, Pydantic v2, Uvicorn, REST APIs, `pytest`, Vanilla HTML/CSS/JavaScript, Streamlit

#### Languages, Data Analysis & ML/DL
Python, SQL, SQLite, Pandas, NumPy, Scikit-Learn, XGBoost, PyTorch (AMP, Transfer Learning), Statistical Analysis, Time-Series Modeling

#### Tooling & Deployment
Git, GitHub, Render, Postman, Swagger / OpenAPI

---

### Startup & Community Ownership

- Scaled **Nexflow (Phicsit)** to 4,000+ active users in 6 months at ₹0 CAC as Growth Marketing Manager, owning growth strategy and B2B partnerships.
- Former **Stellar DevRel Advocate** (1 year) and Founder of **DevXpanse** (solo-organized a 3,000-participant 72-hour virtual hackathon and managed a 1,500-member tech community).

---

### Contact

- **LinkedIn:** [linkedin.com/in/pruthvi-chavda](https://www.linkedin.com/in/pruthvi-chavda/)
- **Email:** pruthvich30@gmail.com
