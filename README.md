<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img alt="Ayush Singh. I build LLM agents and then test where they break." src="assets/banner-light.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://portfolio.ayushsingh355vns.workers.dev/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://dev.to/ayush_singh321">Writing</a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/ayush-singh-27a589285">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:ayushsingh15vns@gmail.com">Email</a>
</p>

I am a final-year B.Tech student in AI and Data Science in Pune, working on AI safety and agent reliability. I study how LLM agents fail, whether the failure shows up in their traces, and whether a fix really helped. I audit benchmarks before trusting scores and replicate before claiming results.

## Selected work

| Project | What it is | Result |
|---|---|---|
| [Collusion Evidence Lab](https://github.com/AyushSingh110/collusion-evidence-lab) | Detecting collusion between LLM agents from their logs. Co-developed at Apart Research. | A two-line detector reached 0.900 AUROC. LLM monitors scored 0.32 to 0.66. |
| [agent-surface-lab](https://github.com/AyushSingh110/agent-surface-lab) | Counterfactual replay of failing agent runs, to test which repairs work. | Early finding: a salience-only clause raised recovery by +0.30 over placebo. |
| [FIE](https://github.com/AyushSingh110/Failure_Intelligence_System) · [PyPI](https://pypi.org/project/fie-sdk/) | Offline guardrail that screens prompts in about 33 ms. | Found 52.5% benchmark leakage. Unseen-attack detection rose from 8% to 96%. |
| [The Relay](https://github.com/AyushSingh110/The-Relay) | RAG over your own PDFs that checks every sentence against its source. | Refused all 17 out-of-scope questions. |
| [ReqFence](https://github.com/AyushSingh110/ReqFence) · [PyPI](https://pypi.org/project/reqfence/) | CI tool that replays agent traces to catch regressions. | Catch rate 1.00 against 0.19 for a text diff, on its own benchmark. |
| [ROTE](https://github.com/AyushSingh110/ROTE) | Runtime that decides when an agent's behaviour can run without the LLM. | 174 records automated with 0 wrong actions, on a synthetic benchmark. |

Now working on HABIT (compiling repeated agent behaviour into deterministic workflows), [ARIA](https://github.com/AyushSingh110/ARIA) (diagnosing failed agent runs, alpha) and ControlTrace (attributing who controls an agent, Apart Research hackathon, private pending review).

## Papers and writing

- [Hard-Positive Training and Threshold Calibration for OOD Adversarial Prompt Detection](https://doi.org/10.5281/zenodo.20536639) (Zenodo, 2026)
- [Adversarial LLM Detection: First-Contact Attack Recall and Hard-Positive Retraining](https://doi.org/10.5281/zenodo.20623360) (Zenodo, 2026)
- [DEV](https://dev.to/ayush_singh321): two articles with Diamond curation and two in the week's Top 7, including [I Made My RAG Safer. It Got Worse Under Load](https://dev.to/ayush_singh321/i-made-my-rag-safer-it-got-worse-under-load-3olm) and [A Two-Line Function Caught AI Collusion Better Than the AI Did](https://dev.to/ayush_singh321/a-two-line-function-caught-ai-collusion-better-than-the-ai-did-3nmd).

## Recognition

Amazon ML Hackathon top 500 of about 80,000 registrations · MIT-WPU Ignisia top 70 of 1,800+ teams · Android Developer Intern at CollaMeta (2025)

---

<sub>Python · LangGraph · Ollama · Groq · Transformers · FAISS · FastAPI · React · Redis · Docker · pytest &nbsp;|&nbsp; Open to AI safety research and AI engineering roles, including internships and fellowships.</sub>
