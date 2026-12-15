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

<table>
<tr>
<td width="25%"><b>Multi-agent collusion</b><br><sub>Apart Research · pre-registered</sub></td>
<td>Can collusion between LLM agents be caught from their logs? A two-line detector beat every LLM monitor, which scored 0.32 to 0.66.</td>
<td width="17%" align="center"><h3>0.900</h3><sub>AUROC</sub></td>
</tr>
<tr>
<td><b>Adversarial prompts</b><br><sub>Two papers on Zenodo</sub></td>
<td>Found that 52.5% of a jailbreak benchmark had leaked into my training data, then retrained on clean splits.</td>
<td align="center"><h3>8% → 96%</h3><sub>unseen-attack detection</sub></td>
</tr>
<tr>
<td><b>Agent repair</b><br><sub>Counterfactual replay · early</sub></td>
<td>Replaying failing agent runs with one change at a time, to see which repairs really work.</td>
<td align="center"><h3>+0.30</h3><sub>recovery over placebo</sub></td>
</tr>
<tr>
<td><b>Deterministic agents</b><br><sub>Synthetic benchmark</sub></td>
<td>Runtimes that let an agent act without the LLM only after its behaviour is verified, and hand anything new back to the model.</td>
<td align="center"><h3>0</h3><sub>wrong actions</sub></td>
</tr>
<tr>
<td><b>Agent control</b><br><sub>Apart Research · ongoing</sub></td>
<td>Which signals in a trace tell a rogue agent, a malicious operator and injected content apart.</td>
<td align="center"><sub>in progress</sub></td>
</tr>
</table>

## How I work

- I check the benchmark before I trust the score.
- I replicate before I claim, and I publish the results that did not hold.
- I pin models, cache every call and write tests, so anyone can rerun my numbers.

## Highlights

- Two articles with Diamond curation and two in the week's Top 7 on [DEV](https://dev.to/ayush_singh321).
- Amazon ML Hackathon top 500 of about 80,000 registrations, and MIT-WPU Ignisia top 70 of 1,800+ teams.
- Open-source tools on PyPI: [fie-sdk](https://pypi.org/project/fie-sdk/) and [reqfence](https://pypi.org/project/reqfence/).

<sub>Python · LangGraph · Ollama · Transformers · FastAPI · Docker · pytest &nbsp;|&nbsp; Open to AI safety research and AI engineering roles.</sub>
