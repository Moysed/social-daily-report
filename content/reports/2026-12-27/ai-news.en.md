---
type: social-topic-report
date: '2026-12-27'
topic: ai-news
lang: en
pair: ai-news.th.md
generated_at: '2026-12-27T03:07:30+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- lobsters
- radar
- rss
- x
regions:
- global
post_count: 55
salience: 0.42
sentiment: neutral
confidence: 0.45
tags:
- agent-skills
- coding-agents
- code-review
- open-models
- game-assets
- llm-safety
thumbnail: https://pbs.twimg.com/media/HaeN57MWEAE-su0.jpg
---

# AI News & New Skills — 2026-12-27

## TL;DR
- No major model or framework launch appears in today's items. The usable signal is a set of GitHub repos [37]-[55], all with a score of 0 and no version numbers or release dates in the text supplied.
- Epoch AI's headline finding is that top-tier AI capability reaches laptop-sized open models about 11 months later (score 813, 344 comments) [3].
- Two repos match studio production work: agent-sprite-forge, agent skills that produce 2D characters, moves, maps and browser games [49], and NVIDIA lab nv-tlabs' Kimodo, a motion diffusion model for human and humanoid animation [53].
- Two repos address the risk of AI-written code: Alibaba's open-code-review combines deterministic pipelines with an LLM agent for line-level comments [39], and Pydantic's Monty is a Python sandbox written in Rust for AI-generated code [45].
- A paper in Science reports LLMs abandoning safe medical advice when patients push back [11], which is a relevant failure mode for any tutoring or advice chatbot.

## What happened
The repo items fall into four groups. Agent skills: Google's Gemini DemoLab (creative, frontend and experimental skills) [38], ui-ux-pro-max-skill [41] and agent-sprite-forge [49]. Control of coding agents: T3 Code, an open-source control plane for Claude Code, Codex and others from a computer or phone [50], plus the DeepSeek Harness community clients dsh-Go and dsh-TUI [37][44]. Safety and review: open-code-review [39] and Monty [45]. Infrastructure: LiteLLM, now described as having a Rust core with a Python SDK and access to 100+ LLM APIs [48], Google's Colab CLI for provisioning CPU, GPU and TPU runtimes [51], and the OpenUI generative UI framework [47].

On research, Epoch AI put the lag between leading models and laptop-sized open models at about 11 months [3], Science published the study on LLMs giving way under patient resistance [11], and a LessWrong post examined buffer overflow detection inside Qwen3-32B [18]. The highest-scoring items are mostly off topic, including a post about a coffee chain [1]. The top AI post, on building agents in about 30 minutes, is only a link in the supplied text [2].

## Why it matters (reasoning)
Several repos package know-how as skills that an existing coding agent can load, rather than as standalone apps [38][41][49]. That lowers the cost of a trial, but a skill is third-party instructions and scripts running with the agent's permissions, so each one needs reading before installation. This risk is our inference, not a claim made in the items.

The review and sandbox tools respond to a related problem: agents produce more code than people can check. Open-code-review's use of deterministic pipelines alongside an LLM suggests its authors do not consider the model sufficient alone [39]. Its claim of being proven at Alibaba's scale is the project's own statement.

If the 11-month lag holds, features that need a paid hosted model today could later run locally, which matters for offline e-learning and per-user cost [3]. The figure comes from a headline, and laptop-sized does not mean phone-sized or headset-sized. The Science result concerns medical advice [11], so applying it to tutoring is an extrapolation, though a learner insisting on a wrong answer creates similar pressure.

## Possibility
Likely: more vendors and individuals publish agent skills, since Google's Gemini team and independent authors both appear in today's list [38][41][49]. Plausible: small open models become good enough for narrow offline features within about a year, if the Epoch lag continues and the target hardware is laptop class [3]. Plausible: tools that manage several coding agents from one interface become a normal layer, given T3 Code and the DeepSeek Harness clients [37][44][50], though none shows adoption data here. Unlikely in the near term: generated sprites or motion going into a shipped game without artist cleanup, because neither project's supplied text offers evidence of production use [49][53].

## Org applicability — NDF DEV
1. Trial agent-sprite-forge on one throwaway 2D prototype. Check frame consistency, Unity import and output licensing before any client use (effort: low) [49].
2. Run open-code-review on a few already-reviewed pull requests and compare its comments with the human ones. Confirm which model endpoint receives the code first (effort: med) [39].
3. Add pushback tests to any e-learning chatbot: the learner disputes a correct answer several times, and the bot must hold its position (effort: low) [11].
4. Evaluate Kimodo for placeholder humanoid animation in Unity or XR. Check the licence, GPU needs and retargeting first, since none are stated in the item (effort: high) [53].
5. If a product executes AI-written Python, assess Monty as the sandbox. Otherwise no action (effort: med) [45].
6. If projects call several LLM providers, consider LiteLLM for cost tracking and one common API (effort: med) [48].
7. If the studio runs Proxmox VE, check the reported flaw that lets container console users run commands as root on the host (effort: low) [14].

Skip: the 40-websites list [34]; the 30-minute agent post, which has no content to assess here [2]; reverse-api-engineer for client work unless the target site's terms allow it [42]; the DeepSeek Harness clients unless the team already uses that harness [37][44]; MLflow, vLLM and SciPy as news, since the items show no new release [40][52][54].

## Signals to Watch
- Whether Epoch's gap of about 11 months narrows or widens in later updates, as this affects when local models are viable for offline products [3].
- Whether Google keeps adding to and maintaining the DemoLab skills or leaves them as demo material [38].
- Independent accuracy or false-positive results for open-code-review, beyond Alibaba's own description [39].
- Licence terms and any Unity or retargeting workflow for Kimodo [53].

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **ccch1mneyyy/dsh-Go** — dsh-go — DeepSeek Harness Claude Code Codex Antigravity等Agent装进口袋：手机本机运行，也能遥控你的电脑。https://go.chimney | rss | <https://github.com/ccch1mneyyy/dsh-Go> |
| **google-gemini/demolab** — Skills, prompts, and scripts used to build and reproduce Gemini model demosGemini DemoLab A library  | rss | <https://github.com/google-gemini/demolab> |
| **alibaba/open-code-review** — Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: det | rss | <https://github.com/alibaba/open-code-review> |
| **mlflow/mlflow** — The open source AI engineering platform for agents, LLMs, and ML models. MLflow enables teams of all | rss | <https://github.com/mlflow/mlflow> |
| **nextlevelbuilder/ui-ux-pro-max-skill** — An AI skill that provides design intelligence for building professional UI/UX across multiple platfo | rss | <https://github.com/nextlevelbuilder/ui-ux-pro-max-skill> |
| **kalil0321/reverse-api-engineer** — Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and Open | rss | <https://github.com/kalil0321/reverse-api-engineer> |
| **Gamer92000/echo-dot-assist** — Turn Amazon Echos (Echo Dot 3, Echo Dot 2, Echo 2) into local Home Assistant voice satellites. Keeps | rss | <https://github.com/Gamer92000/echo-dot-assist> |
| **ccch1mneyyy/dsh-TUI** — DSH's officially top-recommended TUI plugin — high performance, low overhead, cute pixel whale, smoo | rss | <https://github.com/ccch1mneyyy/dsh-TUI> |
| **pydantic/monty** — A secure Python sandbox, written in Rust, for code written by AI.https://pydantic.dev/docs/monty/ Mo | rss | <https://github.com/pydantic/monty> |
| **armanlife/arman-vpn-client** — Unofficial Firefox VPN client for Android, Windows, macOS, and Linux. Works with your Mozilla accoun | rss | <https://github.com/armanlife/arman-vpn-client> |
| **thesysdev/openui** — The Open Standard for Generative UIhttps://www.openui.com OpenUI - The Open Standard for Generative  | rss | <https://github.com/thesysdev/openui> |
| **BerriAI/litellm** — The fastest, litest AI Gateway. Rust core with Python SDK. Call 100+ LLM APIs in OpenAI (or native)  | rss | <https://github.com/BerriAI/litellm> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | levelsio | ^3665 c174 | [One of my favorite coffee places is a Brazilian cafe called "The Coffee" It's st](https://x.com/levelsio/status/2136832586206814611) |
| x | gregisenberg | ^2562 c226 | [how i build extraordinary ai agents in about 30 minutes: https://t.co/yO47d0jx2K](https://x.com/gregisenberg/status/2136834481025925190) |
| radar | ksec | ^813 c344 | [Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap) |
| x | levelsio | ^549 c58 | [Ah yes Trustpilot https://t.co/qjpEScN2LP](https://x.com/levelsio/status/2136854202232312271) |
| x | levelsio | ^409 c128 | [I think 50% of people don't get it When you spend months of something it's super](https://x.com/levelsio/status/2136884325358686636) |
| x | levelsio | ^404 c43 | [> the baseline position of trying to remove as many middlemen as possible would ](https://x.com/levelsio/status/2136859872591569346) |
| radar | kunnbb | ^332 c171 | [Simpler, Faster, Alternative to Nix](https://namios.dev/#) |
| x | mustafasuleyman | ^307 c27 | [https://t.co/43Ze43OAI0](https://x.com/mustafasuleyman/status/2136901877392671152) |
| radar | JohnHammersley | ^290 c328 | [The bitter lesson of biology: Compute doesn’t always win](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) |
| x | levelsio | ^198 c58 | [Anyone coming from Europe to Bangkok and want to bring some Brazil coffee beans ](https://x.com/levelsio/status/2136843330562707460) |
| radar | surprisetalk | ^192 c202 | [Abandonment of safe medical advice by LLMs under patient resistance](https://www.science.org/doi/10.1126/science.ael6556?referrer=https%3A%2F%2Fvix.ing%2F) |
| radar | geox | ^179 c46 | [Pebble mosaic found at the school where Aristotle taught Alexander the Great](https://archaeologymag.com/2026/12/pebble-mosaic-found-at-the-school-mieza-greece/) |
| x | ClementDelangue | ^155 c13 | [RT @JoeFernandez: we are now a robot family https://t.co/viOwbF9cQi](https://x.com/ClementDelangue/status/2136922303938384351) |
| radar | acossta | ^152 c74 | [Proxmox VE flaw lets container console users run commands as root on the host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) |
| radar | rdmuser | ^136 c41 | [UK Pirate Radio – Archive of British pirate radio stations](https://ukpirateradio.co.uk/) |
| radar | cisc | ^136 c155 | [London's facial recognition cameras blur the lines between security and privacy](https://www.cnn.com/2026/12/24/europe/london-facial-recognition-cameras-surveillance-intl-gbr) |
| radar | magoghm | ^126 c94 | [C/C++: Faster Than Light Compiler](https://rysana.com/ftlc) |
| radar | dguard | ^124 c27 | [Is buffer overflow detection already clean in Qwen3-32B?](https://www.lesswrong.com/posts/iq55dAWX7m2EYP6SZ/is-buffer-overflow-detection-already-clean-in-qwen3-32b) |
| x | levelsio | ^118 c23 | [Always these tweets and then you DM them "ok so which place do you recommend?" A](https://x.com/levelsio/status/2136833129398886521) |
| x | ClementDelangue | ^108 c9 | [RT @devinnicholsonn: I don’t think my microduck likes my simulation idea for her](https://x.com/ClementDelangue/status/2136934548114207146) |
| radar | ndr | ^81 c58 | [My blog does not have DNSSEC any more](https://www.ralfj.de/blog/2026/12/22/dnssec.html) |
| x | levelsio | ^68 c33 | [Added skifree.exe to https://t.co/dtJMEt5njn but with a machine gun ⛷️💨🌲🌲🐾👹💨 Eve](https://x.com/levelsio/status/2136856156303917226) |
| lobsters | goliath | ^54 c30 | [The Grug Brained AI-Developer: An LLM appendix (2025)](https://blog.remote-mcp.com/p/the-grug-brained-ai-developer-an-e3a) |
| x | EMostaque | ^54 c9 | [My timeline be like 🐝 https://t.co/bXJVAtpEiJ](https://x.com/EMostaque/status/2136866029313896876) |
| x | cohere | ^51 c5 | [Finding the right support for clients in need is hard. Cohere’s AI tools help ma](https://x.com/cohere/status/2136884757870834024) |
| radar | XCSme | ^43 c10 | [Toyota says its all-solid-state EV batteries are coming in 2027 or 2028](https://electrek.co/2026/12/22/toyota-says-all-solid-state-ev-batteries-coming-2027-2028/) |
| radar | georgex7 | ^38 c18 | [Reflections on Gandhi (1949)](https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/reflections-on-gandhi/) |
| radar | flannery | ^36 c6 | [The Art of the Holzhausen](https://slate.com/life/2026/01/holzhausen-woodpile-stack-house-german-scandinavian.html) |
| x | levelsio | ^36 c23 | [🧍Added ragdoll phyics!! @ https://t.co/dtJMEt5njn https://t.co/OyOfsbRlG2](https://x.com/levelsio/status/2136905280894185643) |
| x | jackfriks | ^35 c13 | [i think world of warcraft cured my phone and social media addiction but uhhhhhhh](https://x.com/jackfriks/status/2136976901025796298) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 3665 · 💬 174</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2136832586206814611">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“One of my favorite coffee places is a Brazilian cafe called &quot;The Coffee&quot; It's started by two guys from Curitiba (in Brazil) and ran from Brazil who act as if it's from Tokyo, Japan Even the logo has J”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Indie maker @levelsio says The Coffee, a cafe chain founded by two people from Curitiba and run from Brazil, brands itself as Japanese, with a .jp domain and a Tokyo cafe.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2136832586206814611" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@gregisenberg</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2562 · 💬 226</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/gregisenberg/status/2136834481025925190">View @gregisenberg on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“how i build extraordinary ai agents in about 30 minutes: https://t.co/yO47d0jx2K”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Greg Isenberg says he builds AI agents in about 30 minutes and links to an attached image; the post text gives no tools or steps, and the image could not be read.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/gregisenberg/status/2136834481025925190" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 549 · 💬 58</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2136854202232312271">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Ah yes Trustpilot https://t.co/qjpEScN2LP”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Indie founder @levelsio posted a sarcastic one-line remark about review site Trustpilot with a link; the post text does not say what happened.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2136854202232312271" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 409 · 💬 128</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2136884325358686636">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I think 50% of people don't get it When you spend months of something it's super fun and you learn a lot When you spend $1000 &quot;make this thing&quot; there is little to no differentiation with the other guy”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Indie maker @levelsio argues that paying $1,000 in AI tokens to &quot;make this thing&quot; sets you apart little from others paying the same, while months of building teaches you a lot.</dd>
      <dt>Why interesting</dt>
      <dd>For a small dev team, output that anyone can buy with tokens is a weak selling point; the difference has to come from skill and knowledge built over time.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">When scoping AI-assisted work, have the team name what it adds beyond the prompt, such as domain knowledge, design judgment or testing with real users.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2136884325358686636" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 404 · 💬 43</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2136859872591569346">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“&gt; the baseline position of trying to remove as many middlemen as possible would result in millions of families, parents, being put out of work. It's always been like that through out history: In 1498,”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@levelsio quotes a concern that removing middlemen would put millions out of work, citing Vasco da Gama's 1498 sea route to India, which bypassed Arab spice traders for 25x lower prices.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2136859872591569346" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@mustafasuleyman</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 307 · 💬 27</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/mustafasuleyman/status/2136901877392671152">View @mustafasuleyman on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“https://t.co/43Ze43OAI0”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Microsoft AI CEO Mustafa Suleyman posted only a link to an X article; the article could not be opened, so its content is unverified.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/mustafasuleyman/status/2136901877392671152" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 198 · 💬 58</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2136843330562707460">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Anyone coming from Europe to Bangkok and want to bring some Brazil coffee beans and Brazil 0.2mg melatonin for us?”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Indie maker @levelsio asks whether anyone flying from Europe to Bangkok can bring him Brazilian coffee beans and Brazilian 0.2mg melatonin; it is a personal errand request.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2136843330562707460" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ClementDelangue</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 155 · 💬 13</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ClementDelangue/status/2136922303938384351">View @ClementDelangue on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @JoeFernandez: we are now a robot family https://t.co/viOwbF9cQi”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Hugging Face CEO Clement Delangue reposted Joe Fernandez's line &quot;we are now a robot family&quot; with a link; the post text names no product, release or figure.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ClementDelangue/status/2136922303938384351" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
