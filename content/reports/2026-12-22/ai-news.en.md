---
type: social-topic-report
date: '2026-12-22'
topic: ai-news
lang: en
pair: ai-news.th.md
generated_at: '2026-12-22T15:07:36+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- lobsters
- radar
- rss
- x
regions:
- global
post_count: 50
salience: 0.85
sentiment: mixed
confidence: 0.6
tags:
- claude-5-6
- agent-skills
- ai-security
- open-source
- data-privacy
- generative-assets
thumbnail: https://pbs.twimg.com/media/HaGAlBbasAARNvS.jpg
---

# AI News & New Skills — 2026-12-22

## TL;DR
- Anthropic released Opus 5.6 and Sonnet 5.6; the launch thread is the most-discussed item today, with 1,322 comments [3].
- Early complaints focus on refusals: one user reports Claude would not finish an XSS audit of their own website without 'Defense Access' (323 comments) [5], and Simon Willison's write-up is titled 'provided Anthropic will let them work for you' [11].
- Moonshot published Kimi K3.2 Flash (score 771, 145 comments), another model option to test alongside Claude [10].
- Repos relevant to a studio: scenario-labs/skills for image, video, audio and 3D generation with pricing before spend [38], google/GNM for parametric human heads [32], and OpenHack for local source review and authorized pentesting [33].
- An X post claims Anthropic can train on inputs and outputs from safety-flagged conversations even if the user opted out [4]. This is a secondhand claim; check it against the current terms.

## What happened
Anthropic released Opus 5.6 and Sonnet 5.6 [3]. Reaction is mixed. One user says Claude stopped partway through an XSS audit of their own site pending 'Defense Access' [5], Simon Willison's post qualifies the release on whether Anthropic will let the models work [11], and a repost by a practitioner calls 5.6 'a slap in the face' compared with Opus 4.5 [12]. A separate repost claims safety-flagged conversations can be used for training despite an opt-out [4]. Moonshot published Kimi K3.2 Flash [10], and Google DeepMind shared an early assessment of a security oversight agent for autonomous AI work [13].

The feed also lists several repos: a catalog of 3,899+ agent skills for Claude Code, Codex, Cursor and Gemini CLI [30], Scenario's media-generation skills [38], the Cinetic motion design skill [31], Google's GNM human models [32], the OpenHack scanner [33], NVIDIA's garak LLM vulnerability scanner [37], Google Research's harness2 [47] and the local voice tool VoiceStudio [34]. These arrived by RSS with no engagement data, and the items do not say whether each is new or only recently updated. CommonTraces is asking developers to upload agent logs for open-source LLM research [9].

## Why it matters (reasoning)
For a team using coding agents, the practical issue in the 5.6 release is reliability on security-related work. If a model declines an audit of a site the user owns [5], any review step that depends on it can stall. The evidence is one detailed user report plus commentary [5][11][12], so the refusal rate is unknown. It still supports keeping a second tool available for security checks.

Data handling is the second issue. If the claim in [4] is accurate, an opt-out would not cover flagged conversations, which matters for client code under NDA. CommonTraces raises a related risk from the other direction: agent logs can contain source code, file paths and credentials, so voluntary uploads need the same care [9].

The repo list shows reusable skills being packaged for several agents at once [30][38][39]. That lowers switching costs between assistants, but third-party skills are instructions an agent will follow, so a catalog of 3,899+ entries [30] is a supply-chain review problem as much as a convenience.

## Possibility
Likely: more user reports on where 5.6 refuses security work, given the volume of discussion already present [3][5][11]. Plausible: Anthropic clarifies or adjusts access for owners testing their own sites, since the complaint is specific and visible [5]; no item confirms such a plan. Plausible: teams route some tasks to lower-cost models, as Kimi K3.2 Flash [10] and debate over DeepSeek pricing [7] keep attention on alternatives. The claim that DeepSeek's prices are causing Anthropic to influence regulation is one blog's argument, hedged in its own title, and should not be treated as established [7]. Unlikely: a single skills catalog becomes a safe default without curation, because of its size [30].

## Org applicability — NDF DEV
1. Run Opus 5.6 and Sonnet 5.6 on 5-10 of your own recent Unity and web tasks before changing defaults; record completion, refusals and cost (effort: low) [3][11].
2. Trial OpenHack on one internal web app you own, as a second route for security review if Claude declines (effort: med) [33][5].
3. Read Anthropic's current data-use terms on safety-flagged conversations before sending NDA-covered client code; do not rely on the X post (effort: low) [4].
4. Test scenario-labs/skills on one small asset batch for a game or e-learning prototype, checking its price-before-spend step and style consistency (effort: med) [38].
5. Evaluate google/GNM for XR avatar or face work; confirm license, export formats and Unity compatibility first, as the item states none of these (effort: med) [32].
6. If you ship an LLM feature in an edutech product, run garak against it before release (effort: med) [37].
7. Try VoiceStudio for draft e-learning narration; it claims 646 languages, so have a native speaker judge Thai quality, and check the license (effort: med) [34].

Skip: bulk-installing the 3,899+ skill catalog; pick and read individual skills instead [30]. Skip uploading client agent logs to CommonTraces [9]. Skip the trading tools and the $68-to-$6,732 trading bot claim, which is unverified and off-topic [24][36][45]. Skip 3FS, which targets AI training and inference storage at a scale the studio is unlikely to need [44].

## Signals to Watch
- Whether Anthropic explains or changes 'Defense Access' requirements for people auditing their own sites [5].
- Independent pricing and coding results for Kimi K3.2 Flash; the item gives only the announcement title [10].
- Documentation and license details for google/GNM beyond the initial GNM Head release [32].
- Whether harness2 from Google Research yields agent patterns usable outside research settings [47].

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **sickn33/agentic-awesome-skills** — 3,899+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local c | rss | <https://github.com/sickn33/agentic-awesome-skills> |
| **Leonxlnx/cinetic** — Cinematic launch films and motion design from code, directed by your coding agent. Watch with sound  | rss | <https://github.com/Leonxlnx/cinetic> |
| **google/GNM** — An open ecosystem of parametric human models and perception stacks, starting with GNM Head.https://g | rss | <https://github.com/google/GNM> |
| **openhackai/OpenHack** — The #1 Open Source Pentest Harnesshttps://openhack.comOpenHack OpenHack is a local AI security scann | rss | <https://github.com/openhackai/OpenHack> |
| **debpalash/VoiceStudio** — VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, vi | rss | <https://github.com/debpalash/VoiceStudio> |
| **fastrepl/anarlog** — Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust | rss | <https://github.com/fastrepl/anarlog> |
| **HKUDS/Vibe-Trading** — "Vibe-Trading: Your Personal Trading Agent"https://vibetrading.wiki/ English / 中文 / 日本語 / 한국어 / العر | rss | <https://github.com/HKUDS/Vibe-Trading> |
| **NVIDIA/garak** — the LLM vulnerability scannerhttps://discord.gg/uVch4puUCsgarak, LLM vulnerability scanner Generativ | rss | <https://github.com/NVIDIA/garak> |
| **scenario-labs/skills** — Get production-ready images, video, audio, and 3D from any AI agent: skills that pick the right mode | rss | <https://github.com/scenario-labs/skills> |
| **affaan-m/ECC** — The agent harness performance optimization system. Skills, instincts, memory, security, and research | rss | <https://github.com/affaan-m/ECC> |
| **1jehuang/jcode** — High performance coding agent harness written in Rust, built for heavy multi-agent dev workflowshttp | rss | <https://github.com/1jehuang/jcode> |
| **HuskerMinion/techo5** — Open firmware for the Echo Show 5, 1st and 2nd gen: Alpine Linux instead of Android, no Alexa. A loc | rss | <https://github.com/HuskerMinion/techo5> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | levelsio | ^2992 c133 | [RT @KyleConnor04: Will wait to post this in 10 years https://t.co/b7CO3UepAm](https://x.com/levelsio/status/2135296401500409927) |
| radar | ubutler | ^2480 c694 | ["I can't give you that tokenizer"](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) |
| radar | _hmj | ^1237 c1322 | [Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) |
| x | giffmana | ^1189 c28 | [RT @deredleritt3r: PSA - when your conversations or account are flagged by Anthr](https://x.com/giffmana/status/2135305117691727918) |
| radar | hoodied | ^1174 c323 | [Claude won't finish an XSS audit on my own website without “Defense Access”](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) |
| x | ClementDelangue | ^944 c28 | [RT @saranormous: “Of all tyrannies, a tyranny sincerely exercised for the good o](https://x.com/ClementDelangue/status/2135359490749034624) |
| radar | 0xbadcafebee | ^934 c455 | [DeepSeek prices may be causing Anthropic to influence government regulations](https://mutable.cc/blog/deepseek-is-crushing-anthropic/) |
| x | Cohere_Labs | ^896 c35 | [RT @aidangomez: Imagine if we’d restricted access to the research behind the Tra](https://x.com/Cohere_Labs/status/2135386876290748926) |
| radar | MonLiH | ^856 c256 | [Upload your agent logs to accelerate open-source LLM research](https://commontraces.org/) |
| radar | tocariimaa | ^771 c145 | [Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash) |
| radar | acossta | ^593 c94 | [Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you](https://simonwillison.net/2026/Dec/21/claude-5-6/) |
| x | giffmana | ^593 c7 | [RT @wightmanr: Trust me. It's a *very* different feeling. Opus 4.5 was exactly t](https://x.com/giffmana/status/2135304439397282012) |
| x | GoogleDeepMind | ^310 c80 | [We’re sharing an early assessment of our security oversight agent: a built-in de](https://x.com/GoogleDeepMind/status/2135379373309960493) |
| x | levelsio | ^224 c46 | [Price drops expected from AGI https://t.co/LbHrxei2D2](https://x.com/levelsio/status/2135381546328838246) |
| radar | n03dic0de3 | ^175 c82 | [Bosch launches official heat pump APIs for local and remote access](https://developer.bosch-homecomfortgroup.com/) |
| radar | thelastgallon | ^169 c41 | [A simple shot shows promise to reverse osteoarthritis within weeks](https://www.colorado.edu/today/2026/04/06/simple-shot-shows-promise-reverse-osteoarthritis-within-weeks) |
| x | hardmaru | ^144 c3 | [RT @buffett_code: Sakana AIが先日発表した論文があまりに面白かったので、弊社の機械学習エンジニアが早速実装して検証してみました。 この](https://x.com/hardmaru/status/2135377442986738121) |
| x | levelsio | ^103 c32 | [More interesting chart is this, indexed to 2027 Prime land and IRL events go up ](https://x.com/levelsio/status/2135383248587067510) |
| radar | jgoyvaerts | ^97 c49 | [Linux on Apple Silicon M1-M6](https://aurorasilicon.org/) |
| x | ClementDelangue | ^78 c6 | [RT @boristoledano: My intern arrived just before Xmas. He’s a bit lazy, but I gu](https://x.com/ClementDelangue/status/2135357918899835062) |
| x | mimu_ai1 | ^68 c12 | [RT @tec_sany: What happens when the best AI recast model gets an upgrade? Meet L](https://x.com/mimu_ai1/status/2135378837345353799) |
| x | cohere | ^47 c12 | [2026 was the year of AI agents. What about 2027? From Cohere’s Future(s) of Work](https://x.com/cohere/status/2135360322982629523) |
| x | hardmaru | ^43 c3 | [Latest update of our Sakana AI App has “Neural Slime Volleyball” game inside htt](https://x.com/hardmaru/status/2135371233621622878) |
| x | mimu_ai1 | ^26 c12 | [RT @zakiraicoder: 19 year old Japanese student built a trading bot with Grok bot](https://x.com/mimu_ai1/status/2135386040957563378) |
| x | ClementDelangue | ^21 c5 | [RT @MarioNawfal: 🇺🇸 NVIDIA CEO SAYS AI CAN MAKE AMERICA A NATION OF BUILDERS AGA](https://x.com/ClementDelangue/status/2135390390786109677) |
| x | hardmaru | ^15 c0 | [RT @andy_shuhei: 新しくSakana AI Appに追加した「さかなバレー」は2015年に公開した「Neural Slime Volleybal](https://x.com/hardmaru/status/2135375924518588736) |
| lobsters | pl | ^7 c3 | [Investigating Pangram's false positives and building my own AI detector](https://www.xda-developers.com/spent-three-months-investigating-pangram-building-own-ai-detector/) |
| x | cohere | ^2 c0 | [Read the full blog: https://t.co/iRmcXKuqDf](https://x.com/cohere/status/2135360327718244839) |
| x | Meer_AIIT | ^2 c0 | [most service robots in hotels and malls can drive right up to your table and the](https://x.com/Meer_AIIT/status/2135305588922007836) |
| rss | unknown | ^0 c0 | [sickn33/agentic-awesome-skills 3,899+ reusable AI agent skills for Claude Code, ](https://github.com/sickn33/agentic-awesome-skills) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2992 · 💬 133</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2135296401500409927">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @KyleConnor04: Will wait to post this in 10 years https://t.co/b7CO3UepAm”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@levelsio reshared a post by @KyleConnor04 saying they will wait 10 years to post something, with only a shortened link; the text does not say what the linked content is.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2135296401500409927" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@giffmana</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1189 · 💬 28</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/giffmana/status/2135305117691727918">View @giffmana on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @deredleritt3r: PSA - when your conversations or account are flagged by Anthropic for safety review, Anthropic gets to use your inputs and outputs for model training *even if you have opted out*. T”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A repost of @deredleritt3r says Anthropic can train on inputs and outputs flagged for safety review despite opt-out, and that its December 11, 2026 policy update added “or account”.</dd>
      <dt>Why interesting</dt>
      <dd>Teams sending code or client data to Claude need to know the limits of opt-out; the post says it is unclear whether a flagged account exposes all its data to training.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Check Anthropic's current privacy policy and your plan's terms to confirm this clause, and keep confidential client data out of Claude until the team has checked.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/giffmana/status/2135305117691727918" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ClementDelangue</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 944 · 💬 28</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ClementDelangue/status/2135359490749034624">View @ClementDelangue on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @saranormous: “Of all tyrannies, a tyranny sincerely exercised for the good of its victims may be the most oppressive. It would be better to live under robber barons than under omnipotent moral bus”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Hugging Face CEO Clement Delangue reposted investor Sarah Guo's C. S. Lewis quote on moralistic tyranny; the post mentions no AI tool, release, or policy.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ClementDelangue/status/2135359490749034624" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@Cohere_Labs</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 896 · 💬 35</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/Cohere_Labs/status/2135386876290748926">View @Cohere_Labs on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @aidangomez: Imagine if we’d restricted access to the research behind the Transformer in 2017. AI wouldn’t be where it is today. Progress depends on building on each other’s discoveries. That’s why”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Cohere CEO Aidan Gomez, a co-author of the 2017 Transformer paper, argues against restricting access to AI research and says Cohere works with the open-source community.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/Cohere_Labs/status/2135386876290748926" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@giffmana</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 593 · 💬 7</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/giffmana/status/2135304439397282012">View @giffmana on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @wightmanr: Trust me. It's a *very* different feeling. Opus 4.5 was exactly that, possibilities, with just an idea what can we build? 5.6 is the opposite, it is a slap in the face. It has become cl”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Ross Wightman, creator of the timm library, says an unnamed &quot;5.6&quot; model restricts what he can build, even legal ideas, unlike the open-ended feel of Opus 4.5. He cites no specific refusal.</dd>
      <dt>Why interesting</dt>
      <dd>A vendor's usage rules can change between model versions and block legal work, a risk for any dev workflow or product tied to one model. This post is one developer's opinion.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Before moving to a new model version, run a few of the team's real prompts on it and note any refusals.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/giffmana/status/2135304439397282012" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@GoogleDeepMind</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 310 · 💬 80</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/GoogleDeepMind/status/2135379373309960493">View @GoogleDeepMind on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“We’re sharing an early assessment of our security oversight agent: a built-in defense to help autonomous AI work independently while keeping safety at the center. Working alongside our existing safegu”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Google DeepMind shared an early assessment of a security oversight agent that checks autonomous AI actions before they run, using rule-based code and selective AI reasoning.</dd>
      <dt>Why interesting</dt>
      <dd>Teams running coding agents can apply the same layering: fixed rules handle routine checks and AI review covers selected actions. DeepMind says routine work is not slowed.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Review the team's coding-agent setup and add rule-based checks that run before risky actions such as file deletion, deploys or database changes.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/GoogleDeepMind/status/2135379373309960493" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 224 · 💬 46</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2135381546328838246">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Price drops expected from AGI https://t.co/LbHrxei2D2”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@levelsio, an indie founder, posted an image captioned &quot;Price drops expected from AGI&quot;; the image could not be opened, so its figures and source are unknown.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2135381546328838246" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@hardmaru</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 144 · 💬 3</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/hardmaru/status/2135377442986738121">View @hardmaru on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @buffett_code: Sakana AIが先日発表した論文があまりに面白かったので、弊社の機械学習エンジニアが早速実装して検証してみました。 この技術が解こうとしているのは、正解が存在しない意思決定において、AIはどうすれば人間に優れた選択肢を提示できるかという問題です。 ということでその代表格のお題として、M&amp;Aの買収候補探索についてこの技術を使って検証してみました。 Sakana”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Japanese firm buffett_code tested a recent Sakana AI evolutionary method on M&amp;A target search over 1.6M companies, reporting 30–40% more hypotheses than random search at equal evaluation count.</dd>
      <dt>Why interesting</dt>
      <dd>A generate, score, keep and regenerate loop applies to open-ended work with no single right answer, and the test reports more diverse ideas without lower average quality.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Try a small version of this loop with an LLM on one ideation task, such as game concepts or lesson activities, and compare the results with one-shot prompting.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/hardmaru/status/2135377442986738121" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
