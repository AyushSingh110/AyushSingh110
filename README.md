<div align="center">

<h1>Hi, I am Ayush Singh</h1>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/typing-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/typing-light.svg" />
  <img alt="I build LLM agents, then test where they break." src="assets/typing-light.svg" />
</picture>

<a href="https://portfolio.ayushsingh355vns.workers.dev/"><img src="https://img.shields.io/badge/Portfolio-24292f?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://linkedin.com/in/ayush-singh-27a589285"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://dev.to/ayush_singh321"><img src="https://img.shields.io/badge/DEV-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="DEV" /></a>
<a href="mailto:ayushsingh15vns@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

---

I am a final-year B.Tech student in Computer Science (AI and Data Science) at Pimpri Chinchwad University, Pune, graduating in 2027.

I work on AI safety and agent reliability. I build LLM systems, test where they break, and write up what I find, including the results that did not hold. I check benchmarks for leakage before I trust a score, pre-register tests where I can, and pin model versions and cache every LLM call so anyone can rerun my numbers.

I am working on two projects right now. Both are private for the moment.

- **HABIT** is a research prototype of a runtime that watches an agent work, turns its repeated, verified behaviour into deterministic workflows, and hands anything new back to the LLM.
- **ControlTrace** is a dataset for telling who or what is controlling an AI agent, and whether its actions were authorized. It started at the Apart Research Rogue AI Hackathon and stays private until an infohazard review is done.

---

### Research

- **Detecting collusion between LLM agents** · [repo](https://github.com/AyushSingh110/collusion-evidence-lab) · [article](https://dev.to/ayush_singh321/a-two-line-function-caught-ai-collusion-better-than-the-ai-did-3nmd)<br>
  I co-developed this at Apart Research's collusion sprint. A two-line, model-free detector reached 0.900 AUROC on 48 new games. In a pre-registered replication, every LLM monitor scored between 0.32 and 0.66.
- **Adversarial prompt detection** · [repo](https://github.com/AyushSingh110/Failure_Intelligence_System)<br>
  I found that 52.5% of JailbreakBench had leaked into the training data of my guardrail, FIE. After retraining on clean splits, detection of previously unseen attacks rose from 8% to 96%.
- **Which repairs help a failing agent** · [repo](https://github.com/AyushSingh110/agent-surface-lab) · [article](https://dev.to/ayush_singh321/not-all-repair-helps-what-i-learned-trying-to-fix-a-failing-ai-agent-55cc)<br>
  I replay failing agent runs with one change at a time. In early results, a clause that only makes a requirement more salient raised recovery by +0.30 over a placebo. Naming the available tools made recovery worse.

---

### Writing and community

I write on [DEV Community](https://dev.to/ayush_singh321) about LLM reliability, agent evaluation and RAG. Two of my articles received Diamond curation and two were featured among the week's Top 7. A few to start with:

- [I Made My RAG Safer. It Got Worse Under Load](https://dev.to/ayush_singh321/i-made-my-rag-safer-it-got-worse-under-load-3olm)
- [A Two-Line Function Caught AI Collusion Better Than the AI Did](https://dev.to/ayush_singh321/a-two-line-function-caught-ai-collusion-better-than-the-ai-did-3nmd)
- [My Simulation Exaggerated the Cost of My Own Safety Feature](https://dev.to/ayush_singh321/my-simulation-exaggerated-the-cost-of-my-own-safety-feature-565p)

I also have open pull requests to [outlines](https://github.com/dottxt-ai/outlines), [llama_index](https://github.com/run-llama/llama_index) and [ramen-foundry](https://github.com/ramen-ai-dev/ramen-foundry).

In hackathons, my team placed in the top 100 of 450 teams at an Apart Research hackathon and in the top 70 of 1,800+ teams at MIT-WPU Ignisia, a national-level AI hackathon. At the Amazon ML Hackathon I reached the top 500 of about 80,000 registrations.

---

### Tech stack

| Category | Tools |
| - | - |
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white) |
| **LLMs and agents** | ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat) ![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=flat&logo=huggingface&logoColor=black) |
| **ML and retrieval** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white) |
| **Backend and data** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white) |
| **Testing and infra** | ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white) |

---

### Get in touch

I am looking for AI safety research and AI engineering roles, including internships and research fellowships. I am always glad to talk about agent evaluation, safety research or any of the work above. The easiest way to reach me is [LinkedIn](https://linkedin.com/in/ayush-singh-27a589285) or [email](mailto:ayushsingh15vns@gmail.com).
