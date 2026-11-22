---
type: social-topic-report
date: '2026-11-22'
topic: ai-news
lang: en
pair: ai-news.th.md
generated_at: '2026-11-22T15:06:27+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- lobsters
- radar
- rss
regions:
- global
post_count: 35
salience: 0.55
sentiment: mixed
confidence: 0.5
tags:
- agent-skills
- claude-code
- cursor-plugins
- ai-supply-chain-security
- local-llm
- mobile-compliance
---

# AI News & New Skills — 2026-11-22

## TL;DR
- The most concrete AI release in this set is Inkling-2-Mini: a community repo says it runs the model in 5.4 GB of memory (score 503, 126 comments) [2]. The source does not say what hardware it needs or how much quality drops.
- Two items report AI data-handling failures. OpenRouter published a post on data-processing incidents at its inference providers [5]. Ars Technica reports a researcher planted 2 million canaries in the AI supply chain and found secret user data exposed at what it calls an alarming rate [13].
- One pattern repeats across the skill repos: write a skill once in Markdown and run it in several coding agents. Examples are wshobson/agents (Claude Code, Codex CLI, Cursor, OpenCode, Copilot and others) [34], Google's stitch-skills on the Agent Skills open standard [27], Cursor's official plugin spec repo [21], and diagram-design (45 diagram types, 7 agents) [25].
- Some of the skill bundles are aimed at specific jobs: app-store-compliance documents 124 App Store and Google Play rejection patterns [28], and Claude-BugHunter packs 82 skills and 15 slash commands for security testing [17].
- jingyaogong/minimind claims you can train a 64M-parameter LLM from scratch in 2 hours for about 3 RMB [20].

## What happened
The highest-engagement AI items on Hacker News today are about infrastructure and risk, not launches. A repo reports Inkling-2-Mini quantized to fit in 5.4 GB of memory [2]. OpenRouter disclosed data-processing incidents at its inference providers [5]. Ars Technica covers a canary study that found user secrets leaking through the AI supply chain [13]. A Hacker News thread discusses a claim that 87% of Anthropic's power will come from gas and 11% from coal in 2028 [4]. Smaller items: Pandex serves official EU law to agents over MCP [9]; Muru is an AI-assisted Rust server for Python apps from the creator of mod_wsgi [16]; fast-anything argues for rewriting only the slow 5% of a codebase [11].

The RSS items are GitHub repos with no engagement data and no release dates, so treat them as trending rather than new. Most are agent skill or plugin collections: cross-agent skill generators [34], Google Stitch skills [27], the Cursor plugin spec [21], the Superpowers methodology [18], CLI-Anything for making apps usable by agents [19], diagram generation [25], a multi-source research skill [26], academic research workflows [33], app-store compliance [28], and security bug hunting [17]. Other tools in the set: Firecrawl for agent data access [22], OpenVINO for inference [24], OpenSRE for CI failure diagnosis [29], AutoClip for turning long videos into short clips [32], and minimind for training a small LLM [20].

## Why it matters (reasoning)
Skill packaging is converging. When Google [27], Cursor [21] and community generators [34][25] all ship skills as portable Markdown for several agents, a team can write a skill once and run it in Claude Code, Cursor or Codex, so its choice of agent matters less. The cost is supply-chain exposure: third-party skill bundles and routing layers become a path for leaks, and [5] and [13] both point at data leaving through intermediaries rather than through the model vendor. A studio that routes client code or student data through aggregators or unvetted skills takes on that risk. The 5.4 GB quant [2] and the 2-hour 64M model [20] show small local models becoming practical for demos and offline use, which fits XR and edutech work where cloud calls are a problem. Without benchmarks in either source, quality is unproven. Several items are commentary or off-topic ([1], [3], [6], [10], [12], [14], [15], [23], [30], [31], [35]) and carry no signal for this topic.

## Possibility
Likely: more vendors ship official skill or plugin catalogs on a shared format. Cursor [21] and Google [27] already have, and cross-agent generators [34] lower the cost for everyone else. Likely: more disclosures about inference-provider and supply-chain data handling, since [5] and [13] landed in the same window and both describe systemic issues, not one-off bugs. Plausible: Inkling-2-Mini-class models running locally on 8 GB consumer GPUs become usable for prototyping [2]. Without published quality benchmarks, adoption past hobby use is uncertain. Unlikely in the near term: tiny from-scratch models like minimind replacing hosted models in production [20]. Its stated purpose is teaching.

## Org applicability — NDF DEV
1) Add mjmirza/app-store-compliance as a pre-submission check for mobile releases. It covers 124 rejection patterns plus privacy-manifest and Data-safety items. Effort: low [28]. 2) Read the OpenRouter incident post and the Ars canary report, list where client or learner data passes through third-party inference routers or community skills, and set a rule that no secrets or student PII go to unvetted providers. Effort: med [5][13]. 3) Pick one way to write in-house skills. Trial wshobson/agents' write-once approach, or the Agent Skills standard used by stitch-skills, so skills work in both Claude Code and Cursor. Effort: med [34][27][21]. 4) Try diagram-design for architecture and course diagrams in proposals and e-learning material. Effort: low [25]. 5) Test AutoClip for cutting recorded lessons into short clips for edutech marketing. Check output quality and the license first. Effort: low [32]. 6) Benchmark the Inkling-2-Mini quant on a studio GPU for offline or XR prototype use before relying on it. Effort: med [2]. Skip: Claude-BugHunter, unless the studio is authorized to test client systems [17]; minimind, unless you are building ML teaching material [20]; Pandex, which only matters for EU-regulated client work [9].

## Signals to Watch
- Whether OpenRouter names specific providers or changes its data-retention policy after this disclosure [5]
- Follow-up on the 2 million-canary study, especially which tools or vendors leaked [13]
- Adoption of the Agent Skills standard and of Cursor's plugin spec beyond Google and Cursor themselves [27][21]
- Published quality benchmarks for Inkling-2-Mini at 5.4 GB [2]

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **ShinMegamiBoson/lookatmyquant** — Inkling-2-Mini in 5.4 GB Memory | radar | <https://github.com/ShinMegamiBoson/lookatmyquant> |
| **sebaandrada-cell/PcapAnalyzer** — PcapAnalyzer – self-hosted pcap analyzer with 27 problem detectors | radar | <https://github.com/sebaandrada-cell/PcapAnalyzer> |
| **EL4CTEO/fast-anything** — Fast-Anything: Don't rewrite it in Rust. Rewrite the 5% that's slow | radar | <https://github.com/EL4CTEO/fast-anything> |
| **tamnd/riemann-handbook** — Show HN: The Riemann Proof Handbook | radar | <https://github.com/tamnd/riemann-handbook> |
| **elementalsouls/Claude-BugHunter** — A Claude Code skill bundle for bug hunting and external red-team work - 82 skills, 15 slash commands | rss | <https://github.com/elementalsouls/Claude-BugHunter> |
| **obra/superpowers** — An agentic skills framework & software development methodology that works.Superpowers Superpowers is | rss | <https://github.com/obra/superpowers> |
| **HKUDS/CLI-Anything** — "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/https://clianyth | rss | <https://github.com/HKUDS/CLI-Anything> |
| **jingyaogong/minimind** — 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.https://jingyaogong.github.io/m | rss | <https://github.com/jingyaogong/minimind> |
| **cursor/plugins** — Cursor plugin specification and official pluginsCursor plugins Official Cursor plugins for popular d | rss | <https://github.com/cursor/plugins> |
| **firecrawl/firecrawl** — Knowledge infrastructure to make your agents smarter. Search, scrape and access 550+ data providers  | rss | <https://github.com/firecrawl/firecrawl> |
| **nginx/nginx** — The official NGINX Open Source repository.https://nginx.org/ NGINX (pronounced "engine x" or "en-jin | rss | <https://github.com/nginx/nginx> |
| **openvinotoolkit/openvino** — OpenVINO™ is an open source toolkit for optimizing and deploying AI inferencehttps://docs.openvino.a | rss | <https://github.com/openvinotoolkit/openvino> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| radar | zdw | ^767 c460 | [Toyota, Nissan, and Honda to standardize parts to lower costs](https://www.caranddriver.com/news/a74490092/toyota-nissan-honda-standardize-parts-lower-costs/) |
| radar | k__ | ^503 c126 | [Inkling-2-Mini in 5.4 GB Memory](https://github.com/ShinMegamiBoson/lookatmyquant) |
| radar | subdomain | ^372 c134 | [Sandwich Simulator](https://stulle.app/) |
| radar | happosai | ^304 c415 | [87% of the Anthropic power will come from gas and 11% from coal in 2028](https://betterdatacenterproject.com/2026/11/16/how-ai-is-powered-a-breakdown-of-byop-and-grid-power/) |
| radar | sdko | ^215 c72 | [Data Processing Incidents on Inference Providers](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) |
| radar | raphlinus | ^212 c95 | [Advice for the next 100 Rust GUIs](https://linebender.org/blog/next-100-guis/) |
| radar | sebaandrada | ^134 c19 | [PcapAnalyzer – self-hosted pcap analyzer with 27 problem detectors](https://github.com/sebaandrada-cell/PcapAnalyzer) |
| radar | f311a | ^134 c65 | [Upload2Shell (CVE-2026-125396)](https://pwn.ai/upload2shell) |
| radar | vasie | ^116 c29 | [Pandex – Official European Law for AI Agents, over MCP](https://www.pandex.io) |
| radar | Anon84 | ^100 c245 | [The Mythology of Conscious AI](https://www.noemamag.com/the-mythology-of-conscious-ai/) |
| radar | BaselAshraf81 | ^90 c66 | [Fast-Anything: Don't rewrite it in Rust. Rewrite the 5% that's slow](https://github.com/EL4CTEO/fast-anything) |
| radar | tamnd | ^74 c46 | [Show HN: The Riemann Proof Handbook](https://github.com/tamnd/riemann-handbook) |
| lobsters | itamarst | ^58 c10 | [Researcher plants 2m canaries into the AI supply chain. A privacy disaster surfa](https://arstechnica.com/security/2026/11/a-leaky-ai-supply-chain-is-exposing-secret-user-data-at-an-alarming-rate/) |
| radar | kouosi | ^51 c5 | [Notes on the discrete Fourier transform (DFT)](https://eli.thegreenplace.net/2026/notes-on-the-discrete-fourier-transform-dft/) |
| radar | turbocon | ^23 c22 | [Prisons get OK to jam contraband phones](https://arstechnica.com/tech-policy/2026/11/prisons-get-ok-to-jam-contraband-phones-ctia-says-nearby-phones-will-be-jammed-too/) |
| radar | joshcsimmons | ^20 c0 | [Muru – AI-assisted Rust server for Python apps by mod_WSGI's creator](https://simonwillison.net/2026/Nov/21/muru/) |
| rss | unknown | ^0 c0 | [elementalsouls/Claude-BugHunter A Claude Code skill bundle for bug hunting and e](https://github.com/elementalsouls/Claude-BugHunter) |
| rss | unknown | ^0 c0 | [obra/superpowers An agentic skills framework & software development methodology ](https://github.com/obra/superpowers) |
| rss | unknown | ^0 c0 | [HKUDS/CLI-Anything "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: ](https://github.com/HKUDS/CLI-Anything) |
| rss | unknown | ^0 c0 | [jingyaogong/minimind 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch i](https://github.com/jingyaogong/minimind) |
| rss | unknown | ^0 c0 | [cursor/plugins Cursor plugin specification and official pluginsCursor plugins Of](https://github.com/cursor/plugins) |
| rss | unknown | ^0 c0 | [firecrawl/firecrawl Knowledge infrastructure to make your agents smarter. Search](https://github.com/firecrawl/firecrawl) |
| rss | unknown | ^0 c0 | [nginx/nginx The official NGINX Open Source repository.https://nginx.org/ NGINX (](https://github.com/nginx/nginx) |
| rss | unknown | ^0 c0 | [openvinotoolkit/openvino OpenVINO™ is an open source toolkit for optimizing and ](https://github.com/openvinotoolkit/openvino) |
| rss | unknown | ^0 c0 | [cathrynlavery/diagram-design Editorial diagram design for Claude Code, Codex, Gi](https://github.com/cathrynlavery/diagram-design) |
| rss | unknown | ^0 c0 | [mvanhorn/last30days-skill AI agent skill that researches any topic across Reddit](https://github.com/mvanhorn/last30days-skill) |
| rss | unknown | ^0 c0 | [google-labs-code/stitch-skills A library of Agent Skills designed to work with t](https://github.com/google-labs-code/stitch-skills) |
| rss | unknown | ^0 c0 | [mjmirza/app-store-compliance Avoid common App Store and Google Play rejections. ](https://github.com/mjmirza/app-store-compliance) |
| rss | unknown | ^0 c0 | [Tracer-Cloud/opensre The open-source agent for CI/CD reliability.https://opensre](https://github.com/Tracer-Cloud/opensre) |
| rss | unknown | ^0 c0 | [toeverything/AFFiNE There can be more than Notion and Miro. AFFiNE(pronounced [ə](https://github.com/toeverything/AFFiNE) |
