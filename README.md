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

I am a final-year B.Tech student in AI and Data Science at Pimpri Chinchwad University, Pune. I build LLM systems and agents, then test where they break, and I write up the results on DEV, including the ones that did not hold.

Most of my work sits in AI safety and agent reliability. I want to know how agents fail, whether that failure shows up in their traces, and whether a fix really helped or only looked like it did.

## Questions I am working on

- Can collusion between LLM agents be detected from their logs, and what should count as proof of it?
- Do agents act on the surface wording of a cue, or on the property the cue stands for?
- Who or what is controlling an agent, and what evidence lets a defender tell a rogue agent, a steering human and injected content apart?
- When has an agent's repeated behaviour earned the right to run deterministically, without an LLM planning every step?

## How I work

- I audit the benchmark before I trust the score. In FIE, 52.5% of JailbreakBench had leaked into my training data, so I retrained on clean splits before reporting anything.
- I replicate before I claim. In the collusion study an early 0.896 result from an LLM monitor did not hold up on new games, and the write-up says so.
- I drop tools that fail validation. In the Hiver support agent, an LLM judge failed in four configurations and I removed it instead of using it.
- I pin model versions, cache every LLM call and write the tests, so someone else can rerun the numbers.

## Research

<table>
<tr>
<td width="50%" valign="top">

### [Collusion Evidence Lab](https://github.com/AyushSingh110/collusion-evidence-lab)
<sub>Co-developed at Apart Research's collusion sprint · Oct 2026</sub>

Five local Qwen2.5 agents play an 8-round bar game, some with hidden alliances. A two-line, model-free detector reached **0.900 AUROC** on 48 new games. In a pre-registered replication, every LLM monitor view scored between 0.32 and 0.66.

[Repository](https://github.com/AyushSingh110/collusion-evidence-lab) · [Article](https://dev.to/ayush_singh321/a-two-line-function-caught-ai-collusion-better-than-the-ai-did-3nmd)

</td>
<td width="50%" valign="top">

### [agent-surface-lab](https://github.com/AyushSingh110/agent-surface-lab)
<sub>Counterfactual replay of failing agent runs · early findings</sub>

I record each agent step, rewind failing runs, apply one repair and replay against a no-op control. A clause that only makes a requirement more salient raised recovery by **+0.30** over a length-matched placebo. Naming the available tools made it worse (−0.22).

[Repository](https://github.com/AyushSingh110/agent-surface-lab) · [Article](https://dev.to/ayush_singh321/not-all-repair-helps-what-i-learned-trying-to-fix-a-failing-ai-agent-55cc)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ControlTrace
<sub>Apart Research Rogue AI Hackathon · Dec 2026 · team project</sub>

Matched, counterfactual agent traces where only the source and degree of control changes: a rogue agent, an agent steered by a malicious human, and an agent hijacked by injected content, against clean runs. The question is which signals in a trace actually separate them.

The repository stays private until an infohazard review is done.

</td>
<td width="50%" valign="top">

### Adversarial prompt detection
<sub>Two papers on Zenodo · 2026</sub>

Out-of-distribution attack detection for FIE. After retraining on clean splits, detection of previously unseen attacks rose from 8% to 96%.

[Hard-Positive Training and Threshold Calibration for OOD Adversarial Prompt Detection](https://doi.org/10.5281/zenodo.20536639)

[Adversarial LLM Detection: First-Contact Attack Recall and Hard-Positive Retraining](https://doi.org/10.5281/zenodo.20623360)

</td>
</tr>
</table>

## Tools I built

| Project | What it does | Result |
|---|---|---|
| [**FIE**](https://github.com/AyushSingh110/Failure_Intelligence_System) · [PyPI](https://pypi.org/project/fie-sdk/) | Offline guardrail that screens prompts before the LLM sees them. 12 detection layers run in parallel around a 23M-parameter classifier. | About 33 ms per prompt. 85.8% detection after clean retraining. |
| [**The Relay**](https://github.com/AyushSingh110/The-Relay) | Q&A over your own PDFs with hybrid retrieval. Each sentence is checked against the passage it cites before it is streamed. | Refused all 17 out-of-scope questions. 30 burst requests needed 6 model calls. |
| [**ReqFence**](https://github.com/AyushSingh110/ReqFence) · [PyPI](https://pypi.org/project/reqfence/) | CI tool that replays saved agent traces on every prompt, model or tool change and returns PASS, FAIL or UNCERTAIN per requirement. | Catch rate 1.00 against 0.19 for a text diff, on its own benchmark. |
| [**ROTE**](https://github.com/AyushSingh110/ROTE) · [Demo](https://rote-runtime.onrender.com) | Authority layer for payment-operations agents. Repeated behaviour is compiled into guarded, replayable plans, and anything ambiguous goes back as an exception. | 174 records automated with 0 wrong actions, on a 500-case synthetic benchmark. |
| [**Hiver Support Agent**](https://github.com/AyushSingh110/hiver-support-agent) | Evaluation-first support agent: intent classification, retrieval of past resolutions, reply drafting and escalation with reason codes. | Intent accuracy 0.472 against a 0.117 baseline, on 248 held-out messages. |

## In progress

- **HABIT**, a runtime layer that turns an agent's repeated, verified behaviour into deterministic workflows and hands anything new back to the LLM. Research prototype, private for now.
- **[ARIA](https://github.com/AyushSingh110/ARIA)**, which reads an agent trace and returns which requirements were missed, the failure class and a suggested fix. Alpha, with a [live demo](https://aimrs-aria-demo.hf.space).

## Writing

I write on [DEV](https://dev.to/ayush_singh321) about LLM reliability, agent evaluation and RAG. Two of my articles received Diamond curation and two were featured among the week's Top 7.

- [I Made My RAG Safer. It Got Worse Under Load](https://dev.to/ayush_singh321/i-made-my-rag-safer-it-got-worse-under-load-3olm)
- [My Simulation Exaggerated the Cost of My Own Safety Feature](https://dev.to/ayush_singh321/my-simulation-exaggerated-the-cost-of-my-own-safety-feature-565p)
- [A Two-Line Function Caught AI Collusion Better Than the AI Did](https://dev.to/ayush_singh321/a-two-line-function-caught-ai-collusion-better-than-the-ai-did-3nmd)
- [The 480 Outputs That Never Became Actions](https://dev.to/ayush_singh321/the-480-outputs-that-never-became-actions-1odk)
- [Not All Repair Helps: What I Learned Trying to Fix a Failing AI Agent](https://dev.to/ayush_singh321/not-all-repair-helps-what-i-learned-trying-to-fix-a-failing-ai-agent-55cc)
- [Your LLM guardrail speaks English. Your attacker doesn't.](https://dev.to/ayush_singh321/your-llm-guardrail-speaks-english-your-attacker-doesnt-4bf2)

## Recognition

- Amazon ML Hackathon: reached Round 2, top 500 of about 80,000 registrations.
- MIT-WPU Ignisia national-level AI hackathon: top 70 of 1,800+ teams.
- Android Developer Intern at CollaMeta (May to July 2025), on a three-person team building a cognitive-assessment app for senior citizens.

## Tools I use

Python, LangGraph, LangChain, Ollama, Groq, Hugging Face Transformers, FAISS, scikit-learn, pytest, FastAPI, React, Redis, MongoDB, Docker, GitHub Actions.

## Contact

I am looking for AI safety research and AI engineering roles, including internships and research fellowships. I am based in Pune and open to remote work.

[Portfolio](https://portfolio.ayushsingh355vns.workers.dev/) · [DEV](https://dev.to/ayush_singh321) · [LinkedIn](https://linkedin.com/in/ayush-singh-27a589285) · [Email](mailto:ayushsingh15vns@gmail.com)
