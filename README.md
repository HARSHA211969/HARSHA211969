# Hi, I'm Guru Sai Harsha 👋

**Data Science & AI undergraduate at IIIT Dharwad (B.Tech, 2027)**, building RAG systems, AI agents and the evaluations that prove they work.

🌐 **Portfolio:** [harsha211969.github.io](https://harsha211969.github.io)  
🔍 **Currently looking for:** AI / ML engineering internships (remote or Hyderabad)  
📫 **Reach me:** gurusaiharsha30@gmail.com · [LinkedIn](https://www.linkedin.com/in/guru-sai-harsha-akula-52151b2a1)

---

## 🚀 Featured Projects

### 💸 [FinAgent](https://github.com/HARSHA211969/finagent): auditable money ledger from Indian bank alerts
Turns UPI SMS, card alerts, Razorpay / Cashfree / Petpooja / IRCTC emails and PDF bank statements into an **idempotent ledger**, then answers questions about it with **SQL that cites every transaction it used**.  
🌐 **[Try the live demo →](https://finagent-j9mw.onrender.com)**
- Rules + LLM extraction graph (**LangGraph**) with Pydantic contracts; low-confidence extractions pause for **one-click human approval** and survive restarts
- Refunds and IRCTC cancellations **reconciled** to the original payment; duplicates and failed mandates never count as spend
- **Guarded text-to-SQL**: AST firewall + read-only DB + 3-attempt self-correction; Python does all the math
- **MCP server** for Claude Desktop / Cursor · React + FastAPI app · 46 tests
- **Results:** extraction F1 on unseen bank formats **0.78 → 0.93** with the LLM fallback; text-to-SQL **13/13** on a perfect ledger, **12/13** end to end

`LangGraph` `FastAPI` `React` `SQLite` `MCP` `Gemini`

### 🚆 [Railways RAG Evaluation](https://github.com/HARSHA211969/railways-rag-eval): measuring and fixing a RAG system
RAG over Indian Railways passenger rules plus an **82-question evaluation harness**. Rules changed in 2026, so retrieving the 2015 page gives an answer that *used to be* right.
- Test set with rule-change traps, source conflicts and unanswerable questions; **hit@5 / MRR** for retrieval, a **separate LLM judge** for correctness and faithfulness
- Found a table-parsing bug and outdated-rule retrieval; fixed with **date- and trust-aware re-ranking**
- **Results:** answers correct **84% → 91%**, rule-change traps **3/6 → 6/6**, retrieval hit@5 **100%**

`Qdrant` `BM25 + dense` `Cross-encoder` `LLM-as-judge` `Groq`

### 🏦 [RBI Regulatory Assistant](https://github.com/HARSHA211969/rbi-regulatory-assistant): multi-tenant hybrid RAG
Question answering over **46 RBI Master Directions (~2,900 pages)**, where each bank's users also see their own private policies and never another bank's.  
🌐 **[Try the live demo →](https://rbi-regulatory-assistant.streamlit.app)**
- **Hybrid search** (BM25 + dense) in Qdrant with cross-encoder reranking; answers cite their sources
- Role-based retrieval filtering per bank and role, audit log, and an **adversarial cross-tenant leakage test suite** (passes for all 4 test users)

`Docling` `Qdrant` `Hybrid search` `Reranking` `Streamlit`

---

## 🛠️ Tech Stack

**Languages:** Python · JavaScript / TypeScript · SQL · Java  
**AI / LLM:** RAG · LangGraph · Agents & tool use · Text-to-SQL · LLM evaluation · MCP · Gemini / Groq / Ollama  
**Retrieval:** Qdrant · BM25 + dense hybrid search · Cross-encoder reranking · Docling  
**ML / DL:** PyTorch · Transfer learning · OpenCV · ONNX  
**Backend & Tools:** FastAPI · React · Streamlit · SQLite · Docker · Git · GitHub Actions
