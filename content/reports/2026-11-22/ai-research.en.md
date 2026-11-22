---
type: social-topic-report
date: '2026-11-22'
topic: ai-research
lang: en
pair: ai-research.th.md
generated_at: '2026-11-22T15:15:58+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- radar
regions:
- global
post_count: 15
salience: 0.25
sentiment: mixed
confidence: 0.35
tags:
- quantization
- inference-providers
- data-privacy
- on-device-ai
- ai-energy
---

# AI Research — 2026-11-22

## TL;DR
- Today's items include no arXiv papers, benchmark releases, model cards or eval suites. The AI research signal is thin.
- A community repo, 'lookatmyquant', says it runs Inkling-2-Mini in 5.4 GB of memory. It had the second-highest engagement of the day (score 507, 127 comments) [2].
- OpenRouter published a post titled 'Data Processing Incidents on Inference Providers', so the provider layer of the stack had incidents [5].
- A Better Datacenter Project analysis says 87% of Anthropic's power will come from gas and 11% from coal in 2028. It drew 440 comments [4].
- Pandex offers official European law to AI agents over MCP [9]. This is a tooling release, not a research result.

## What happened
No item today is a peer-reviewed or preprint research result. The closest to an adoption-relevant result is a GitHub repo saying Inkling-2-Mini runs in 5.4 GB of memory [2]. The title gives no quality or accuracy figures, so it is unclear what the compression costs. OpenRouter posted about data processing incidents at the inference providers it routes to [5]. The title does not say which providers were involved, what data was affected, or how many incidents there were.

The other AI-adjacent items are not research. One is an energy-sourcing analysis of Anthropic's planned 2028 power supply [4]. One is an MCP server that serves EU law to agents [9]. One is an essay arguing against conscious-AI claims [10], and one is a small game where the player acts as an LLM's subagent [15]. Items [1], [3], [6], [7], [8], [11], [12], [13] and [14] are off-topic for AI research.

## Why it matters (reasoning)
The two items that bear on adoption decisions are [2] and [5]. A model that fits in 5.4 GB [2] would run on consumer GPUs, and possibly on high-end mobile or standalone XR hardware. That matters for any on-device or offline feature. But a memory figure without accuracy deltas against the full-precision model does not support adoption. Quantization claims often hold up on memory and break down on task quality, and nothing here measures quality. The OpenRouter post [5] matters more for a studio that sends user or client data through aggregated inference. An incident disclosure from a router means the actual data handling depends on the downstream provider, not just the router's own terms. For edutech and client work involving student or personal data, that affects provider selection and contracts. The energy figures in [4] are a reputational and ESG point for clients who ask about AI sourcing. They do not change any technical choice.

## Possibility
It is likely that more aggressive quantizations of small models appear in the coming weeks, given the engagement on [2]. Whether they hold accuracy is unknown until someone publishes evals. It is plausible that OpenRouter or the affected providers add per-provider data-handling controls or disclosures after [5], since a public incident post usually comes with remediation. Without the post body, the scope cannot be confirmed. It is unlikely that today's items change model selection on their own: there are no benchmark numbers, model cards or reproducible evals to act on.

## Org applicability — NDF DEV
1) Read the OpenRouter incident post in full [5]. Check whether any NDF project routes client or student data through the affected providers, and if so, pin those requests to providers with stated retention terms (effort: low).
2) If an on-device model is on the roadmap for Quest/XR or mobile edutech, run the Inkling-2-Mini quant from [2] against a small in-house task set before trusting the 5.4 GB claim. Compare it with the full-precision outputs and record latency and memory on the target device (effort: med).
3) Keep a one-line answer ready for clients who ask about AI energy sourcing, citing [4] as one third-party estimate rather than a fact (effort: low).
Skip: the conscious-AI essay [10], the Pandex EU-law MCP unless an EU-regulated client project comes up [9], the subagent game [15], and all non-AI items.

## Signals to Watch
- Whether anyone publishes accuracy or perplexity comparisons for the 5.4 GB Inkling-2-Mini quant [2].
- Which providers the OpenRouter post names, and whether OpenRouter adds per-provider data-retention routing controls [5].
- Follow-up reporting or disputes about the 87% gas / 11% coal figures for Anthropic's 2028 power supply [4].

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **ShinMegamiBoson/lookatmyquant** — Inkling-2-Mini in 5.4 GB Memory | radar | <https://github.com/ShinMegamiBoson/lookatmyquant> |
| **sebaandrada-cell/PcapAnalyzer** — PcapAnalyzer – self-hosted pcap analyzer with 27 problem detectors | radar | <https://github.com/sebaandrada-cell/PcapAnalyzer> |
| **EL4CTEO/fast-anything** — Fast-Anything: Don't rewrite it in Rust. Rewrite the 5% that's slow | radar | <https://github.com/EL4CTEO/fast-anything> |
| **tamnd/riemann-handbook** — Show HN: The Riemann Proof Handbook | radar | <https://github.com/tamnd/riemann-handbook> |
| **gulivan/worker755** — Show HN: I built a game where you are an LLM's subagent | radar | <https://github.com/gulivan/worker755> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| radar | zdw | ^800 c474 | [Toyota, Nissan, and Honda to standardize parts to lower costs](https://www.caranddriver.com/news/a74490092/toyota-nissan-honda-standardize-parts-lower-costs/) |
| radar | k__ | ^507 c127 | [Inkling-2-Mini in 5.4 GB Memory](https://github.com/ShinMegamiBoson/lookatmyquant) |
| radar | subdomain | ^388 c137 | [Sandwich Simulator](https://stulle.app/) |
| radar | happosai | ^330 c440 | [87% of the Anthropic power will come from gas and 11% from coal in 2028](https://betterdatacenterproject.com/2026/11/16/how-ai-is-powered-a-breakdown-of-byop-and-grid-power/) |
| radar | sdko | ^224 c79 | [Data Processing Incidents on Inference Providers](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) |
| radar | raphlinus | ^215 c101 | [Advice for the next 100 Rust GUIs](https://linebender.org/blog/next-100-guis/) |
| radar | f311a | ^139 c68 | [Upload2Shell (CVE-2026-125396)](https://pwn.ai/upload2shell) |
| radar | sebaandrada | ^137 c19 | [PcapAnalyzer – self-hosted pcap analyzer with 27 problem detectors](https://github.com/sebaandrada-cell/PcapAnalyzer) |
| radar | vasie | ^116 c29 | [Pandex – Official European Law for AI Agents, over MCP](https://www.pandex.io) |
| radar | Anon84 | ^102 c267 | [The Mythology of Conscious AI](https://www.noemamag.com/the-mythology-of-conscious-ai/) |
| radar | BaselAshraf81 | ^95 c69 | [Fast-Anything: Don't rewrite it in Rust. Rewrite the 5% that's slow](https://github.com/EL4CTEO/fast-anything) |
| radar | tamnd | ^77 c48 | [Show HN: The Riemann Proof Handbook](https://github.com/tamnd/riemann-handbook) |
| radar | kouosi | ^54 c7 | [Notes on the discrete Fourier transform (DFT)](https://eli.thegreenplace.net/2026/notes-on-the-discrete-fourier-transform-dft/) |
| radar | joshcsimmons | ^27 c2 | [Muru – AI-assisted Rust server for Python apps by mod_WSGI's creator](https://simonwillison.net/2026/Nov/21/muru/) |
| radar | ivantgam | ^18 c2 | [Show HN: I built a game where you are an LLM's subagent](https://github.com/gulivan/worker755) |
