<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0c10,100:22d3ee&height=190&section=header&text=Guru%20Sai%20Harsha&fontColor=ffffff&fontSize=44&fontAlignY=36&desc=Data%20Science%20and%20AI%20-%20IIIT%20Dharwad%202027&descSize=18&descAlignY=58&animation=fadeIn" alt="Guru Sai Harsha banner" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=20&pause=1200&color=22D3EE&center=true&vCenter=true&width=620&lines=RAG+systems+with+measured+results;AI+agents+with+human-in-the-loop+review;Evaluation+harnesses+that+find+the+bugs" alt="Typing intro" />
</p>

<p align="center">
  <a href="https://harsha211969.github.io"><img src="https://img.shields.io/badge/Portfolio-0a0c10?style=for-the-badge&logo=githubpages&logoColor=22d3ee" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/guru-sai-harsha-akula-52151b2a1"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:gurusaiharsha30@gmail.com"><img src="https://img.shields.io/badge/Email-22d3ee?style=for-the-badge&logo=gmail&logoColor=0a0c10" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Open%20to-AI%2FML%20internships-16a34a?style=for-the-badge" alt="Open to AI/ML internships" />
</p>

**Data Science & AI undergraduate at IIIT Dharwad (B.Tech, 2027)**, building RAG systems, AI agents and the evaluations that prove they work. Looking for AI / ML engineering internships (remote or Hyderabad).

## 👋 About Me

- 🔭 Currently building **AI agents with human-in-the-loop review** and the evals behind them
- 🌱 Learning **system design, databases and networking** for production AI
- 🧪 My rule: *if it isn't measured, it isn't done.* Every project ships with a golden test set and a benchmark table
- 💬 Ask me about **RAG evaluation, text-to-SQL guardrails, LangGraph and MCP**
- 📍 Hyderabad, India · ⚡ Fun fact: my expense agent reads my own bank SMS 😄

## 🔁 How I Build

| Step | What I do |
|---|---|
| 1️⃣ Contract | Define strict schemas (Pydantic) before writing any logic |
| 2️⃣ Golden set | Hand-label a test set, plus a holdout I never tune on |
| 3️⃣ Build | Rules first, LLM as fallback, humans for low-confidence cases |
| 4️⃣ Measure | F1, hit@5, MRR, faithfulness, leakage tests |
| 5️⃣ Ship | Docker, CI, live demo and an honest README with failure modes |

---

## 🚀 Featured Projects

### 💸 [FinAgent](https://github.com/HARSHA211969/finagent): auditable money ledger from Indian bank alerts

<img src="https://img.shields.io/badge/extraction%20F1-0.78%20%E2%86%92%200.93-22d3ee?style=flat-square" alt="extraction F1: 0.78 → 0.93" /> <img src="https://img.shields.io/badge/text-to-SQL-13%2F13-22d3ee?style=flat-square" alt="text-to-SQL: 13/13" /> <img src="https://img.shields.io/badge/noise%20rejection-100%25-22d3ee?style=flat-square" alt="noise rejection: 100%" /> <img src="https://img.shields.io/badge/tests-46%20passing-16a34a?style=flat-square" alt="tests: 46 passing" />
Turns UPI SMS, card alerts, Razorpay / Cashfree / Petpooja / IRCTC emails and PDF bank statements into an **idempotent ledger**, then answers questions about it with **SQL that cites every transaction it used**.  
🌐 **[Try the live demo →](https://finagent-j9mw.onrender.com)**
- Rules + LLM extraction graph (**LangGraph**) with Pydantic contracts; low-confidence extractions pause for **one-click human approval** and survive restarts
- Refunds and IRCTC cancellations **reconciled** to the original payment; duplicates and failed mandates never count as spend
- **Guarded text-to-SQL**: AST firewall + read-only DB + 3-attempt self-correction; Python does all the math
- **MCP server** for Claude Desktop / Cursor · React + FastAPI app · 46 tests
- **Results:** extraction F1 on unseen bank formats **0.78 → 0.93** with the LLM fallback; text-to-SQL **13/13** on a perfect ledger, **12/13** end to end

`LangGraph` `FastAPI` `React` `SQLite` `MCP` `Gemini`

### 🚆 [Railways RAG Evaluation](https://github.com/HARSHA211969/railways-rag-eval): measuring and fixing a RAG system

<img src="https://img.shields.io/badge/correct-84%25%20%E2%86%92%2091%25-22d3ee?style=flat-square" alt="correct: 84% → 91%" /> <img src="https://img.shields.io/badge/rule-change%20traps-3%2F6%20%E2%86%92%206%2F6-22d3ee?style=flat-square" alt="rule-change traps: 3/6 → 6/6" /> <img src="https://img.shields.io/badge/retrieval%20hit%405-100%25-22d3ee?style=flat-square" alt="retrieval hit@5: 100%" />
RAG over Indian Railways passenger rules plus an **82-question evaluation harness**. Rules changed in 2026, so retrieving the 2015 page gives an answer that *used to be* right.
- Test set with rule-change traps, source conflicts and unanswerable questions; **hit@5 / MRR** for retrieval, a **separate LLM judge** for correctness and faithfulness
- Found a table-parsing bug and outdated-rule retrieval; fixed with **date- and trust-aware re-ranking**
- **Results:** answers correct **84% → 91%**, rule-change traps **3/6 → 6/6**, retrieval hit@5 **100%**

`Qdrant` `BM25 + dense` `Cross-encoder` `LLM-as-judge` `Groq`

### 🏦 [RBI Regulatory Assistant](https://github.com/HARSHA211969/rbi-regulatory-assistant): multi-tenant hybrid RAG

<img src="https://img.shields.io/badge/corpus-46%20Master%20Directions-22d3ee?style=flat-square" alt="corpus: 46 Master Directions" /> <img src="https://img.shields.io/badge/cross-tenant%20leakage-0%20(4%2F4%20pass)-16a34a?style=flat-square" alt="cross-tenant leakage: 0 (4/4 pass)" />
Question answering over **46 RBI Master Directions (~2,900 pages)**, where each bank's users also see their own private policies and never another bank's.  
🌐 **[Try the live demo →](https://rbi-regulatory-assistant.streamlit.app)**
- **Hybrid search** (BM25 + dense) in Qdrant with cross-encoder reranking; answers cite their sources
- Role-based retrieval filtering per bank and role, audit log, and an **adversarial cross-tenant leakage test suite** (passes for all 4 test users)

`Docling` `Qdrant` `Hybrid search` `Reranking` `Streamlit`

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,js,ts,java,react,fastapi,sqlite,docker,git,githubactions,pytorch,opencv&theme=dark" alt="Tech stack icons" />
</p>

**AI / LLM:** RAG · LangGraph · Agents & tool use · Text-to-SQL · LLM evaluation · MCP · Gemini / Groq / Ollama  
**Retrieval:** Qdrant · BM25 + dense hybrid search · Cross-encoder reranking · Docling  
**ML / DL:** PyTorch · Transfer learning · OpenCV · ONNX

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=HARSHA211969&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0a0c10&title_color=22d3ee&icon_color=22d3ee&include_all_commits=true&count_private=true" height="165" alt="GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=HARSHA211969&layout=compact&theme=tokyonight&hide_border=true&bg_color=0a0c10&title_color=22d3ee" height="165" alt="Top languages" />
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=HARSHA211969&theme=tokyonight&no-frame=true&no-bg=true&margin-w=6&column=6" alt="Trophies" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=HARSHA211969&label=Profile%20views&color=22d3ee&style=flat-square" alt="Profile views" />
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:22d3ee,100:0a0c10&height=110&section=footer" alt="" />
</p>
