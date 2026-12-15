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

I am a final-year B.Tech student in AI and Data Science in Pune, working on AI safety and agent reliability. I study how LLM agents fail, whether the failure shows up in their traces, and whether a fix really helped.

## Research

- **Multi-agent collusion.** At Apart Research, we tested whether collusion between LLM agents can be detected from their logs. A two-line detector reached 0.900 AUROC, while LLM monitors scored 0.32 to 0.66 in a pre-registered replication.
- **Adversarial prompts.** I found that 52.5% of a jailbreak benchmark had leaked into my training data. After retraining on clean splits, detection of unseen attacks rose from 8% to 96%. Published as two papers on Zenodo.
- **Agent repair.** I replay failing agent runs with one change at a time to see which repairs actually work. Early results show that wording matters: one clause raised recovery by +0.30 over a placebo.
- **Agent control.** I study who or what is steering an agent, and what evidence in a trace tells a rogue agent, a malicious operator and injected content apart.
- **Deterministic agents.** I build runtimes that let an agent act without the LLM only after its behaviour has been verified, and hand anything new back to the model.

## How I work

- I check the benchmark before I trust the score.
- I replicate before I claim, and I publish the results that did not hold.
- I pin models, cache every call and write tests, so anyone can rerun my numbers.

## Highlights

- Two articles with Diamond curation and two in the week's Top 7 on [DEV](https://dev.to/ayush_singh321).
- Amazon ML Hackathon top 500 of about 80,000 registrations, and MIT-WPU Ignisia top 70 of 1,800+ teams.
- Open-source tools on PyPI: [fie-sdk](https://pypi.org/project/fie-sdk/) and [reqfence](https://pypi.org/project/reqfence/).

<sub>Python · LangGraph · Ollama · Transformers · FastAPI · Docker · pytest &nbsp;|&nbsp; Open to AI safety research and AI engineering roles.</sub>
