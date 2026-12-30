---
type: social-topic-report
date: '2026-12-30'
topic: ai-news
lang: en
pair: ai-news.th.md
generated_at: '2026-12-30T03:08:22+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- lobsters
- radar
- rss
- x
regions:
- global
post_count: 48
salience: 0.66
sentiment: mixed
confidence: 0.52
tags:
- on-device-ai
- speech-to-text
- small-models
- agent-skills
- game-art
- security
thumbnail: https://pbs.twimg.com/media/HauFySabcAETofF.jpg
---

# AI News & New Skills — 2026-12-30

## TL;DR
- Telegram released TinyASR, an on-device speech-to-text model covering 75 languages. Pavel Durov says it is #1 on Hugging Face across all categories and open for anyone to use [1].
- Marlin-4B is a 2.6 GB open model whose authors claim it beats Mistral 24B and Gemma 12B at 115 tokens/s. The item does not name the benchmark or the hardware [10].
- Hugging Face's Training Agents course is now complete. The last three units cover OpenEnv RL environments, Async GRPO, and training inside a real agent harness [19].
- agent-sprite-forge packages agent skills that turn a text request into 2D characters, moves, maps and browser-playable games. It is the item closest to NDF DEV's game work [36].
- Two Linux flaws affect machines that host AI workloads: a 26-year-old glibc bug giving local root [6], and ConfusedTCP, a remote kernel memory corruption on default configuration [18].

## What happened
Small models that run locally led the day. Telegram published TinyASR for on-device speech recognition in 75 languages [1], and Marlin-4B appeared on GitHub as a 2.6 GB model with claimed wins over much larger ones [10]. Skydive, an open-source proof of concept under 1 MB, lets an open model carry out spoken or typed instructions on a Mac entirely locally [11], and one user reports using it to set up and control a Microduck robot [27]. Hugging Face's Training Agents course received its final units [19]. Several agent repos also surfaced through RSS with no engagement data: agent-sprite-forge for 2D game art [36], Lusor for cloud-hosted real iPhones and Android devices [41], MinerU for document-to-markdown conversion [45], and Agent-Reach for web reading and search [44].

Security was the second theme. Google published a post titled 'Unauthorized exfiltration from a testing environment', which drew the most comments of any item (778); the supplied text gives only the title [3]. Researchers disclosed a glibc local privilege escalation [6] and a remote Linux kernel memory corruption issue [18]. Separately, an AlphaFold2 coauthor alleged that Anthropic used his free tool Foldseek to find enzymes it now seeks to patent, while Claude blocks his own biology work [2].

## Why it matters (reasoning)
If the claims hold, speech input and small-model text features could run on the user's device with no per-call API cost and without audio leaving the device. That suits e-learning, mobile and XR products, where latency, connectivity and student privacy are constraints [1][10]. The evidence is thin, though: the TinyASR ranking comes from the company that built it [1], and Marlin's comparison comes from its own repo [10]. A #1 position on Hugging Face may reflect popularity rather than accuracy, and the item does not say which.

Agent tooling is moving toward narrow, installable skills such as sprite generation [36], LinkedIn posting [46] and YouTube production [47]. These are quick to trial, but each adds third-party instructions or code to an agent that may hold repo and credential access. The Google post title [3] and the two Linux disclosures [6][18] point to the same practical concern: the environment an agent runs in needs isolation and patching.

Dependence on a single hosted model is also a risk. Hugging Face's incident responders reportedly found that a leading model's guardrails could not distinguish them from attackers, so they analysed logs with the open-weight GLM 5.2 instead [34]. The Foldseek complaint makes a similar point about legitimate users being blocked [2].

## Possibility
Likely: more apps adopt on-device speech recognition, because TinyASR was trained for Telegram's own apps and is available to others [1]. Plausible: small local models take over narrow tasks such as classification, hints and short rewrites, if independent tests support Marlin's claims [10]. Plausible: local computer-control agents become usable beyond demos, but Skydive describes itself as a proof of concept and the evidence is a few holiday projects [11][27]. Plausible: teams keep an open-weight fallback for security work after the experience described in [34]. Unlikely in the near term: prompt-to-game skills replacing a production art pipeline, since nothing in [36] shows style consistency, rights clearance or Unity-ready output.

## Org applicability — NDF DEV
DO:
- Patch Linux hosts, CI runners and rented GPU machines for the glibc and ConfusedTCP issues. Check your distribution's advisories first, because affected versions are not listed in the items. Effort: low-med [6][18].
- Test TinyASR on real Thai and English classroom or voice-command audio, on a mid-range phone and a target headset. Confirm Thai is among the 75 languages, and check the licence and model size before planning a feature. Effort: med [1].
- Trial agent-sprite-forge on one throwaway 2D prototype. Judge frame consistency, transparency and Unity import, and keep it to placeholder art until output rights are clear. Effort: low [36].
- Benchmark Marlin-4B against your current model on one narrow task, such as quiz hints or text tagging, using your own prompts and hardware. Effort: low-med [10].
- Try MinerU for converting client PDFs and Office files into markdown or JSON for e-learning content. Test Thai text and tables specifically. Effort: low [45].
- Run third-party skills and agents in an isolated environment without production credentials, and read the skill files before installing. Effort: low [3][36][44].

CONSIDER LATER:
- Lusor for agent-driven testing on real iOS and Android devices, once pricing and data handling are checked. Effort: med [41].
- The Training Agents course for one engineer, only if the studio plans to train or fine-tune agents. Effort: high [19].

SKIP:
- Moltskin-Browser: anti-detect fingerprinting carries terms-of-service and reputational risk [43].
- Decepticon: an autonomous hacking agent, not suitable without an authorised security-testing scope [39].
- LinkedIn and YouTube skills, unless marketing asks for them [46][47].
- gs-quant: no fit with studio work [48].

## Signals to Watch
- Watch for independent TinyASR accuracy results, especially for Thai, since the current claim comes from Telegram [1].
- Watch for third-party Marlin-4B benchmarks that state hardware and quantisation [10].
- Read Google's full exfiltration post for concrete changes to how test environments and agents should be isolated [3].
- Watch for distribution patches and any exploitation reports for ConfusedTCP, which is described as remote and present in default configurations [18].

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **simeronAI/marlin** — Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s | radar | <https://github.com/simeronAI/marlin> |
| **0x0funky/agent-sprite-forge** — Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you  | rss | <https://github.com/0x0funky/agent-sprite-forge> |
| **Thysrael/Horizon** — 📡 Your personal AI news radar. Less noise, more signal. / 用 AI 构建你专属的新闻雷达https://www.horizon1123.top | rss | <https://github.com/Thysrael/Horizon> |
| **thisnick/agent-wechat** — Open source WeChat client alternative for desktop, CLI, API & AI agents (OpenClaw) · 开源微信客户端https:// | rss | <https://github.com/thisnick/agent-wechat> |
| **BitterSecurity/Decepticon** — Autonomous Hacking Agent for Red Teamhttps://decepticon.red Decepticon — Autonomous Red Team Agent W | rss | <https://github.com/BitterSecurity/Decepticon> |
| **NVIDIA/warp** — A Python framework for GPU-accelerated simulation, robotics, and machine learning.https://nvidia.git | rss | <https://github.com/NVIDIA/warp> |
| **lusor-ai/lusor** — Bring agents to mobile. Deploy real iPhones and Android devices in the cloud at scale.https://lusor. | rss | <https://github.com/lusor-ai/lusor> |
| **google/or-tools** — Google's Operations Research tools:https://developers.google.com/optimization/OR-Tools - Google Opti | rss | <https://github.com/google/or-tools> |
| **yushui2022/Moltskin-Browser** — Open-source anti-detect fingerprint browser built on patched Chromium — isolated profiles, proxies & | rss | <https://github.com/yushui2022/Moltskin-Browser> |
| **Panniantong/Agent-Reach** — Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub,  | rss | <https://github.com/Panniantong/Agent-Reach> |
| **opendatalab/MinerU** — Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic | rss | <https://github.com/opendatalab/MinerU> |
| **sergebulaev/linkedin-skills** — Claude skills for LinkedIn. 12 Claude Code and Codex skills that write human-sounding LinkedIn posts | rss | <https://github.com/sergebulaev/linkedin-skills> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | ClementDelangue | ^13211 c563 | [RT @durov: Telegram’s TinyASR is now the #1 model on Hugging Face across all cat](https://x.com/ClementDelangue/status/2137989635229847729) |
| x | ClementDelangue | ^2847 c81 | [RT @unusual_whales: AlphaFold2 coauthor Martin Steinegger says Anthropic, $ANT, ](https://x.com/ClementDelangue/status/2137991917237326293) |
| radar | acossta | ^1560 c778 | [Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) |
| x | mustafasuleyman | ^1419 c68 | [RT @nfergus: I urge everyone interested in the future of humanity to read the la](https://x.com/mustafasuleyman/status/2138049968808009805) |
| x | ClementDelangue | ^845 c30 | [RT @julien_c: Infosys intern!!](https://x.com/ClementDelangue/status/2138046954122969237) |
| radar | MrFinch | ^791 c317 | [A 26-year-old glibc bug that gives you root without a password](https://wakefield.co/research/glibc-local-privilege-escalation) |
| x | steipete | ^725 c13 | [RT @sundeep: “Data collection test” 😂](https://x.com/steipete/status/2138012604560003124) |
| radar | plurby | ^608 c246 | [Europe's Electricity, Live](https://380kv.eu/) |
| x | mustafasuleyman | ^605 c4 | [RT @FareedZakaria: If you read one thing on AI to prepare for the next year, ple](https://x.com/mustafasuleyman/status/2138107698269004125) |
| radar | CostasSarantino | ^460 c117 | [Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s](https://github.com/simeronAI/marlin) |
| x | huggingface | ^392 c47 | [RT @julien_c: Holiday project: Skydive, but it runs locally 🤯 Tell your Mac what](https://x.com/huggingface/status/2138003187277935087) |
| radar | cainxinth | ^383 c125 | [1700 rave tapes uploaded to the Internet Archive](https://boingboing.net/2026/12/27/1700-rave-tapes-uploaded-to-the-internet-archive.html) |
| radar | chungusman | ^339 c236 | [Why is everyone making the same game?](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/) |
| radar | freelaptops | ^246 c27 | [Small, quirky, needy: building language models from scratch [video]](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) |
| x | ClementDelangue | ^218 c35 | [Two weeks ago with @Kantrowitz about the risk of AI frontier companies getting h](https://x.com/ClementDelangue/status/2138001037445476409) |
| x | ClementDelangue | ^195 c9 | [RT @marksoares: Imagine a world where Big AI sets the regulatory framework that ](https://x.com/ClementDelangue/status/2138006558357196975) |
| radar | giuliomagnifico | ^188 c19 | [Japan engineer behind QR code drew inspiration from Go board games with father](https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c) |
| radar | agusnicco | ^167 c29 | [ConfusedTCP: Linux remote kernel memory corruption on default configuration](https://www.openwall.com/lists/oss-security/2026/12/29/9) |
| x | huggingface | ^167 c4 | [RT @Xudong07452910: 之前推荐过的 Hugging Face 这门 Training Agents 课程终于更新完了。 尤其是这次更新的最后三](https://x.com/huggingface/status/2138003223151628378) |
| x | gregisenberg | ^164 c66 | [the most in demand job right now is the cracked marketer aka the marketing engin](https://x.com/gregisenberg/status/2138068963082780816) |
| radar | layer8 | ^157 c77 | [We have forgotten that privacy is a means, not a goal [video]](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) |
| x | ClementDelangue | ^154 c2 | [RT @championswimmer: best AI company by Bangalore founders turns out to be..... ](https://x.com/ClementDelangue/status/2137989072815595786) |
| radar | notfried | ^151 c7 | [Happy 17th Birthday to Krebsonsecurity.com](https://krebsonsecurity.com/2026/12/happy-17th-birthday-to-krebsonsecurity-com/) |
| x | EMostaque | ^138 c5 | [162 days from the Jacobian conjecture to langlands/kinda all math](https://x.com/EMostaque/status/2138072132898681086) |
| x | ClementDelangue | ^129 c11 | [RT @theallinpod: Hugging Face CEO: Frontier AI Companies Are Not Being Fully Tra](https://x.com/ClementDelangue/status/2137992067301446068) |
| radar | usdogu | ^125 c44 | [Troomi: “Military-grade security” for kids, zero-grade security in practice](https://pentester.ca/blog/troomi) |
| x | huggingface | ^109 c10 | [RT @Kaiwen66lc: Finally got my #microduck and couldn’t wait to see #skydive to c](https://x.com/huggingface/status/2138003268886483069) |
| radar | BoppreH | ^92 c46 | [String operations are evil](https://boppreh.com/strings) |
| radar | ykgoon | ^88 c76 | [ChatGPT is not your friend](http://schwitzsplinters.blogspot.com/2026/05/chatgpt-is-not-your-friend-guest-post.html) |
| x | giffmana | ^78 c2 | [Oh no here we go again https://t.co/aED8Uvk4qU](https://x.com/giffmana/status/2138040972282049020) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ClementDelangue</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 13211 · 💬 563</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ClementDelangue/status/2137989635229847729">View @ClementDelangue on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @durov: Telegram’s TinyASR is now the #1 model on Hugging Face across all categories. It’s the best on-device speech-to-text model in 75 languages. We trained it for our apps, but anyone can use it”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Telegram's Pavel Durov says its TinyASR on-device speech-to-text model, covering 75 languages and free for anyone to use, is now #1 on Hugging Face across all categories.</dd>
      <dt>Why interesting</dt>
      <dd>On-device transcription can add voice input or captions to games, XR, e-learning and mobile apps without a per-request cloud fee. The “best” claim is Telegram's own.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Test TinyASR on a short set of Thai and English clips against the current speech-to-text option, after checking its license, Thai support and target-device performance.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ClementDelangue/status/2137989635229847729" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ClementDelangue</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2847 · 💬 81</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ClementDelangue/status/2137991917237326293">View @ClementDelangue on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @unusual_whales: AlphaFold2 coauthor Martin Steinegger says Anthropic, $ANT, used his free tool Foldseek to find DNA-cutting enzymes it's now seeking a patent on, while Claude blocks his own biolog”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Foldseek co-creator Martin Steinegger says Anthropic used his free tool in Claude-led enzyme research now under a provisional patent filing, while Claude's safeguards block his biology work.</dd>
      <dt>Why interesting</dt>
      <dd>A vendor's safety filters can interrupt legitimate work, so a team that depends on one AI model carries a workflow risk.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">List the AI-dependent tasks in the team's workflow and test a fallback model on any that hit refusals.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ClementDelangue/status/2137991917237326293" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@mustafasuleyman</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1419 · 💬 68</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/mustafasuleyman/status/2138049968808009805">View @mustafasuleyman on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @nfergus: I urge everyone interested in the future of humanity to read the latest thoughts of @mustafasuleyman. His book &quot;The Coming Wave&quot; was prescient when it came out three years ago. He remains”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Microsoft AI CEO Mustafa Suleyman retweeted historian Niall Ferguson's praise for his latest thoughts and his 2023 book &quot;The Coming Wave&quot;; the post does not say what those thoughts are.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/mustafasuleyman/status/2138049968808009805" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ClementDelangue</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 845 · 💬 30</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ClementDelangue/status/2138046954122969237">View @ClementDelangue on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @julien_c: Infosys intern!!”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Hugging Face CEO Clement Delangue reposted a two-word remark, &quot;Infosys intern!!&quot;, by co-founder Julien Chaumond, with no link or context explaining what it refers to.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ClementDelangue/status/2138046954122969237" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@steipete</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 725 · 💬 13</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/steipete/status/2138012604560003124">View @steipete on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @sundeep: “Data collection test” 😂”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer Peter Steinberger (@steipete) reposted a joke from @sundeep captioned “Data collection test”; the text gives no product, event, or detail on what the phrase refers to.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/steipete/status/2138012604560003124" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@mustafasuleyman</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 605 · 💬 4</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/mustafasuleyman/status/2138107698269004125">View @mustafasuleyman on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @FareedZakaria: If you read one thing on AI to prepare for the next year, please read this. So wise.”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Mustafa Suleyman, CEO of Microsoft AI, reposted Fareed Zakaria urging people to read one AI piece to prepare for next year; the post text does not name or link it.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/mustafasuleyman/status/2138107698269004125" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@huggingface</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 392 · 💬 47</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/huggingface/status/2138003187277935087">View @huggingface on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @julien_c: Holiday project: Skydive, but it runs locally 🤯 Tell your Mac what to do, and an open model does it, entirely on your Mac. It's a small (under 1 MB) open source proof of concept. Runs on”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Hugging Face's Julien Chaumond shared an open-source proof of concept (under 1 MB) by @erusev that lets H Company's 22 GB Holo4 model carry out typed tasks on a Mac, fully locally.</dd>
      <dt>Why interesting</dt>
      <dd>A small team can study how a local model operates a desktop without sending data to the cloud; the demo used an M5 Max with 128 GB and is sped up 4×, so real use is slower.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">If the team has an Apple Silicon Mac with enough memory for a 22 GB model, try the proof of concept on one simple, non-sensitive desktop task and record speed and accuracy.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/huggingface/status/2138003187277935087" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ClementDelangue</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 218 · 💬 35</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ClementDelangue/status/2138001037445476409">View @ClementDelangue on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Two weeks ago with @Kantrowitz about the risk of AI frontier companies getting hacked. Concentration of capabilities, power and ressources in a few companies is the riskiest scenario for AI because if”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Hugging Face CEO Clement Delangue, citing a talk with Kantrowitz, argues that putting AI power in a few firms is riskiest: if one is hacked or misuses it, no one can match it.</dd>
      <dt>Why interesting</dt>
      <dd>A team that relies on a few AI providers shares their security and control risks; this is Delangue's opinion, with no incident or data given in the post.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ClementDelangue/status/2138001037445476409" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
