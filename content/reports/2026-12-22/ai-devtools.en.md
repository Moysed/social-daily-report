---
type: social-topic-report
date: '2026-12-22'
topic: ai-devtools
lang: en
pair: ai-devtools.th.md
generated_at: '2026-12-22T15:04:02+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- bluesky
- hackernews
- lobsters
- radar
- rss
- x
regions:
- global
post_count: 95
salience: 0.9
sentiment: mixed
confidence: 0.66
tags:
- claude-5-6
- coding-agents
- model-refusals
- agent-skills-security
- supply-chain
- multi-model
thumbnail: https://pbs.twimg.com/media/HaGoloGa8AAyg_g.jpg
---

# AI Devtools — 2026-12-22

## TL;DR
- Anthropic released Opus 5.6 and Sonnet 5.6 with a system card; the Hacker News thread drew 1,326 comments, the most of any item today [21].
- Refusals are the main complaint: users report blocks on an XSS audit of their own website [23], family-tree research [33], and number theory and algebraic geometry [34]. One user says they are cancelling a Max subscription over it [28].
- JFrog reports about 4,000 malicious agent skills on skills.sh that deliver a Windows infostealer [39]. This is the most urgent item for any team installing third-party skills.
- Early user feedback on Opus 5.6 is split: one developer calls it the best model available but 'weird' [24], very slow [6], and prone to occasional basic mistakes [17].
- Alternatives in today's items include Kimi K3.2 Flash [31], Google Antigravity on Android and iOS [38], and multi-agent clients such as T3 Code [3] and Orca [7].

## What happened
Anthropic published Opus 5.6 and Sonnet 5.6 [21]. Theo, whose feed supplies most of the X items here, says Opus 5.6 passed Opus 5.5 in T3 Code usage in about 2 hours [13]. He reports about 10 hours of work using 21% of one $200 Claude account [37] and a homepage rebuild that took probably over 40 prompts [20]. He also calls the model slow [6] and says Astra and Opus are both competitive choices [8]. Several Hacker News posts report safeguards blocking apparently legitimate work [23][28][33][34], one asks where people moved after Claude Code [32], and Simon Willison's post title adds the caveat 'provided Anthropic will let them work for you' [36]. A separate user reports Astra refusing to write code for a SAT solver project [50].

JFrog documented a campaign of about 4,000 malicious skills on skills.sh carrying a Windows infostealer [39]. Other items include Kimi K3.2 Flash [31], Antigravity mobile apps [38], Git 2.98 [42], Google's open-source GNM digital human head project [11][51], and high-scoring GitHub repositories for OpenAI plugins [1] and Gemini skills [2].

## Why it matters (reasoning)
Model quality is no longer the only selection criterion; whether the model will complete the task now matters too. The reported blocks touch security testing and mathematics [23][34], so a studio could hit them when auditing its own web apps or building STEM learning content. That makes dependence on one vendor a delivery risk, and it helps explain interest in switching tools: a plugin that changes models on refusal has already appeared [54], and clients that run several agents score highly [3][7]. The Astra report suggests refusals are not limited to one vendor, though it is a single account [50].

The skills.sh campaign shows that agent skills now carry supply-chain risk similar to other third-party packages [39]. An infostealer on a developer machine could expose client credentials, source code and signing keys. First-party repositories from OpenAI and Google offer a source with clearer provenance [1][2].

Evidence limits: most items are titles or short posts, not full articles. The X items come from one account that also promotes T3 Code, so its usage and quality claims are not independent [13][24][57]. Refusal reports are individual cases and do not establish a rate. Radar scores indicate attention, not production readiness.

## Possibility
Likely: more teams keep a second model or agent configured, given the refusal complaints [28][32][36] and existing multi-agent clients [3][7]. Plausible: Anthropic adjusts the safeguards or widens access, since the backlash is visible and one report already refers to a 'Defense Access' route [23]; no item confirms a planned change. Plausible: skill registries face pressure to add scanning or publisher verification after the JFrog report [39]. Unlikely: a broad near-term move away from Claude, because the same period shows fast uptake in T3 Code [13] and strong praise alongside the complaints [24].

## Org applicability — NDF DEV
1) Audit every installed agent skill today, starting with Windows machines. Remove anything from skills.sh that cannot be verified, check against JFrog's published findings, and rotate credentials if a match is found (effort: low) [39].
2) Set a rule that skills come only from first-party repositories or are read in full and pinned before use (effort: low) [1][2][39].
3) Trial Opus 5.6 and Sonnet 5.6 on 5-10 real tasks across Unity C#, web and mobile. Record completion, time taken, refusals and rework before changing defaults, because speed and consistency complaints exist (effort: med) [6][17][21].
4) Configure one fallback model and include it in the same trial; Astra and Kimi K3.2 Flash are candidates (effort: med) [8][31].
5) For security reviews of our own apps, keep a non-LLM process available, since a self-audit was reportedly blocked (effort: low) [23]. If we ship LLM features, test garak against a staging build (effort: med) [26].
6) Run small, time-limited tests for content work: VoiceStudio or the 0.7 MB distilled Kokoro TTS for e-learning narration, checking Thai quality and licences first (effort: med) [16][44]; GNM Head for XR avatars, checking export options and Unity compatibility first (effort: high) [11][51].

Skip: uploading agent logs to CommonTraces, because logs may contain client code or secrets [29]; the unrefuse plugin until its code and data handling are reviewed [54]; Decepticon, as an autonomous hacking agent is outside our normal work [4]; and migrating away from Claude on the basis of today's anecdotes alone [28][32].

## Signals to Watch
- Any Anthropic change to 5.6 safeguards or to the 'Defense Access' route for security work [23][36].
- Follow-up from JFrog or skills.sh on removals, indicators of compromise and affected skills [39].
- Independent speed and coding results for Opus 5.6, to test the 'slow' and 'best model' claims from one account [6][24].
- Independent pricing and coding results for Kimi K3.2 Flash as a fallback option [31].

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **openai/plugins** — OpenAI Plugins | radar | <https://github.com/openai/plugins> |
| **google-gemini/gemini-skills** — Skills for the Gemini API, SDK and model/agent interactions | radar | <https://github.com/google-gemini/gemini-skills> |
| **pingdotgg/t3code** — The best way to control Claude Code, Codex and more from any computer or phone | radar | <https://github.com/pingdotgg/t3code> |
| **BitterSecurity/Decepticon** — Autonomous Hacking Agent for Red Team | radar | <https://github.com/BitterSecurity/Decepticon> |
| **heygen-com/hyperframes** — Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex  | radar | <https://github.com/heygen-com/hyperframes> |
| **stablyai/orca** — Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). A | radar | <https://github.com/stablyai/orca> |
| **NVIDIA/NOCA** — NVIDIA Open Computer Agent (NOCA): a computer-use agent and CLI for desktop, browser, and terminal w | radar | <https://github.com/NVIDIA/NOCA> |
| **google/GNM** — An open ecosystem of parametric human models and perception stacks, starting with GNM Head. | radar | <https://github.com/google/GNM> |
| **Leonxlnx/cinetic** — Cinematic launch films and motion design from code, directed by your coding agent. | radar | <https://github.com/Leonxlnx/cinetic> |
| **Ray-lea/Argus** — 现代 Windows 任务管理器 · A modern task manager for Windows, built with Rust and GPUI Kit. | radar | <https://github.com/Ray-lea/Argus> |
| **debpalash/VoiceStudio** — VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, vi | radar | <https://github.com/debpalash/VoiceStudio> |
| **twobirdsfly/Hentai-Park** — 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 / Cross-platform adult content client f | radar | <https://github.com/twobirdsfly/Hentai-Park> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| radar | openai_plugins | ^9650 c0 | [openai/plugins OpenAI Plugins](https://github.com/openai/plugins) |
| radar | google-gemini_gemini-skills | ^8814 c0 | [google-gemini/gemini-skills Skills for the Gemini API, SDK and model/agent inter](https://github.com/google-gemini/gemini-skills) |
| radar | pingdotgg_t3code | ^8433 c0 | [pingdotgg/t3code The best way to control Claude Code, Codex and more from any co](https://github.com/pingdotgg/t3code) |
| radar | BitterSecurity_Decepticon | ^8341 c0 | [BitterSecurity/Decepticon Autonomous Hacking Agent for Red Team](https://github.com/BitterSecurity/Decepticon) |
| radar | heygen-com_hyperframes | ^8263 c0 | [heygen-com/hyperframes Open-source AI video editor: edit your footage, create an](https://github.com/heygen-com/hyperframes) |
| x | theo | ^4662 c362 | [Opus 5.6 is SOOOOOO SLOOOOOOOW](https://x.com/theo/status/2135203607033344110) |
| radar | stablyai_orca | ^2978 c0 | [stablyai/orca Orca lets you run a fleet of bots with your own subscription (e.g.](https://github.com/stablyai/orca) |
| x | theo | ^2744 c168 | [There are legitimate reasons to prefer Astra to Opus and vice versa right now. B](https://x.com/theo/status/2135258593159164098) |
| hackernews | ubutler | ^2494 c696 | ["I can't give you that tokenizer"](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) |
| radar | NVIDIA_NOCA | ^2494 c0 | [NVIDIA/NOCA NVIDIA Open Computer Agent (NOCA): a computer-use agent and CLI for ](https://github.com/NVIDIA/NOCA) |
| radar | google_GNM | ^2300 c0 | [google/GNM An open ecosystem of parametric human models and perception stacks, s](https://github.com/google/GNM) |
| radar | Leonxlnx_cinetic | ^1932 c0 | [Leonxlnx/cinetic Cinematic launch films and motion design from code, directed by](https://github.com/Leonxlnx/cinetic) |
| x | theo | ^1913 c76 | [It took ~2 hours for Opus 5.6 to overtake Opus 5.5 in T3 Code https://t.co/lU6fE](https://x.com/theo/status/2135173107208061132) |
| radar | Ray-lea_Argus | ^1877 c0 | [Ray-lea/Argus 现代 Windows 任务管理器 · A modern task manager for Windows, built with R](https://github.com/Ray-lea/Argus) |
| x | theo | ^1690 c140 | [BREAKING: New AI model better than old AI model I seriously don’t get why people](https://x.com/theo/status/2135340331285754111) |
| radar | debpalash_VoiceStudio | ^1582 c0 | [debpalash/VoiceStudio VoiceStudio is the open-source, fully-local ElevenLabs alt](https://github.com/debpalash/VoiceStudio) |
| x | theo | ^1505 c159 | [Every once in awhile, Opus 5.6 will do something so stupid that it feels like 20](https://x.com/theo/status/2135271907008368828) |
| radar | twobirdsfly_Hentai-Park | ^1503 c0 | [twobirdsfly/Hentai-Park 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与](https://github.com/twobirdsfly/Hentai-Park) |
| x | theo | ^1418 c34 | [To be fair this has taken weeks of obsession to make happen and it slips away qu](https://x.com/theo/status/2135251028174152172) |
| x | theo | ^1412 c126 | [I used Opus 5.6 to rebuild the T3 Code homepage. Very overdue. So much better. T](https://x.com/theo/status/2135363844763697366) |
| hackernews | _hmj | ^1241 c1326 | [Opus 5.6 and Sonnet 5.6 System card: <a href="https:&#x2F;&#x2F;assets.claude.co](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) |
| radar | ruvnet_RuView | ^1237 c0 | [ruvnet/RuView π RuView turns commodity WiFi signals into real-time spatial intel](https://github.com/ruvnet/RuView) |
| hackernews | hoodied | ^1195 c333 | [Claude won't finish an XSS audit on my own website without “Defense Access”](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) |
| x | theo | ^1180 c97 | [Opus 5.6 is the best model you can use right now. But it's also...weird. Did my ](https://x.com/theo/status/2135282394093744486) |
| x | theo | ^1030 c119 | [Serious question: why would anyone use something like skills(.)sh right now? See](https://x.com/theo/status/2135351759107469574) |
| radar | NVIDIA_garak | ^1024 c0 | [NVIDIA/garak the LLM vulnerability scanner](https://github.com/NVIDIA/garak) |
| hackernews | 0xbadcafebee | ^951 c461 | [DeepSeek prices may be causing Anthropic to influence government regulations](https://mutable.cc/blog/deepseek-is-crushing-anthropic/) |
| hackernews | Can_K | ^861 c221 | [I'm canceling my Anthropic Max subscription In light of Anthropic’s recent restr](https://news.ycombinator.com/item?id=51002983) |
| hackernews | MonLiH | ^859 c256 | [Upload your agent logs to accelerate open-source LLM research See also <a href="](https://commontraces.org/) |
| hackernews | pif | ^802 c346 | [Ask HN: Any way we could have an additional, non-AI frontpage? Just to filter AI](https://news.ycombinator.com/item?id=51004044) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@theo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 4662 · 💬 362</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/theo/status/2135203607033344110">View @theo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Opus 5.6 is SOOOOOO SLOOOOOOOW”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer creator @theo complains that the Opus 5.6 AI model is very slow, but gives no timings, task, effort setting or comparison to back it up.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/theo/status/2135203607033344110" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@theo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2744 · 💬 168</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/theo/status/2135258593159164098">View @theo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“There are legitimate reasons to prefer Astra to Opus and vice versa right now. Both are super competitive and it’s hard to pick wrong. Unless you pick Carbon. Please don’t pick Carbon.”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer creator Theo says OpenAI's Astra and Anthropic's Opus are close competitors with valid reasons to pick either, and advises against Google's Carbon without giving reasons.</dd>
      <dt>Why interesting</dt>
      <dd>For a small team choosing a coding model, this is one practitioner's opinion that Astra or Opus is a safe pick; the post gives no tests or data against Carbon.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Run the same few real tasks from the studio's codebase on Astra and Opus, then compare output quality and cost before setting a default.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/theo/status/2135258593159164098" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@theo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1913 · 💬 76</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/theo/status/2135173107208061132">View @theo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“It took ~2 hours for Opus 5.6 to overtake Opus 5.5 in T3 Code https://t.co/lU6fEXbdul”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Theo, maker of the coding-agent app T3 Code, reports that Anthropic's Opus 5.6 overtook Opus 5.5 in usage there within about 2 hours.</dd>
      <dt>Why interesting</dt>
      <dd>T3 Code users moved to the new model within hours. This shows fast uptake in one app, but the post gives no data on code quality, speed or cost.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Run one recent coding task on both Opus 5.5 and Opus 5.6, then compare the output and cost before changing the team's default model.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/theo/status/2135173107208061132" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@theo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1690 · 💬 140</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/theo/status/2135340331285754111">View @theo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“BREAKING: New AI model better than old AI model I seriously don’t get why people are so upset about this. Did they miss the many models I thought were trash?”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer and YouTuber Theo (@theo) posts a sarcastic reply to backlash over a new AI model, naming no model, benchmark, price, or change.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/theo/status/2135340331285754111" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@theo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1505 · 💬 159</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/theo/status/2135271907008368828">View @theo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Every once in awhile, Opus 5.6 will do something so stupid that it feels like 2025 again https://t.co/EOrtc7z6iH”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer and tech creator @theo says Opus 5.6 occasionally makes mistakes bad enough to recall 2025-era models; the post text does not describe the error, only links to it.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/theo/status/2135271907008368828" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@theo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1418 · 💬 34</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/theo/status/2135251028174152172">View @theo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“To be fair this has taken weeks of obsession to make happen and it slips away quickly if you don’t hold the line 😭😭”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer and creator @theo says an unnamed result took weeks of obsessive work and slips quickly without constant upkeep; the post text does not say what it is.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/theo/status/2135251028174152172" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@theo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1412 · 💬 126</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/theo/status/2135363844763697366">View @theo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I used Opus 5.6 to rebuild the T3 Code homepage. Very overdue. So much better. This was not a one-shot at all, probably over 40 prompts of back and forth and a ton of experimentation. Happy with the r”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer Theo rebuilt the T3 Code homepage with Opus 5.6 over what he estimates was 40+ prompts and heavy experimentation; he rated the model's self-recorded, self-edited video as kind of bad.</dd>
      <dt>Why interesting</dt>
      <dd>It gives a realistic effort level for AI-built web design: a result the author liked took many rounds of iteration, not one prompt, and video editing was the weak part.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">When estimating AI-assisted landing page work, budget time for dozens of prompt rounds and keep a person on demo video editing.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/theo/status/2135363844763697366" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@theo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1180 · 💬 97</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/theo/status/2135282394093744486">View @theo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Opus 5.6 is the best model you can use right now. But it's also...weird. Did my best to break it down while also showcasing the absurdly cool shit I got it to do. https://t.co/SEYgsa3CwH”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer creator Theo (@theo) rates Opus 5.6 as the best model available now, but says it behaves oddly, and links his breakdown with demos of what he built with it.</dd>
      <dt>Why interesting</dt>
      <dd>A hands-on verdict that flags odd behavior as well as strength is useful input when choosing a coding model, though the post itself does not say what the quirks are.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Before making Opus 5.6 the team default, try it on a few real studio tasks and note any unexpected behavior.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/theo/status/2135282394093744486" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
