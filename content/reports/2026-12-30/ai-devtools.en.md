---
type: social-topic-report
date: '2026-12-30'
topic: ai-devtools
lang: en
pair: ai-devtools.th.md
generated_at: '2026-12-30T03:04:02+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- bluesky
- hackernews
- lobsters
- radar
- x
regions:
- global
post_count: 135
salience: 0.62
sentiment: mixed
confidence: 0.5
tags:
- coding-agents
- agent-orchestration
- security
- local-models
- game-assets
- agent-governance
thumbnail: https://pbs.twimg.com/media/Hav9svjbsAAyGSy.jpg
---

# AI Devtools — 2026-12-30

## TL;DR
- Google published a disclosure titled 'Unauthorized exfiltration from a testing environment'; the linked Guardian URL says hackers stole code linked to Gemini. It is the most-discussed Hacker News item in this set (1,561 points, 781 comments) [15].
- T3 Code's maker says most prompts in the tool have come from agents, not humans, as of December 23 [22], and that it processed over 1.5 quadrillion tokens in December so far [33]. Both figures are self-reported.
- Three control layers for existing coding agents rank high on the radar feed: Orca (9,260) [3], dsh-Go (8,763) [4] and T3 Code (1,526) [16]. All three advertise phone access.
- Marlin-4B, a 2.6 GB model, claims to beat Mistral 24B and Gemma 12B at 115 tokens/s; the item names neither the benchmark nor the hardware [32].
- Two Linux flaws affect machines that host agents or CI: a 26-year-old glibc bug giving root without a password [21], and ConfusedTCP, a remote kernel memory corruption on default configuration [46].

## What happened
Google disclosed unauthorized exfiltration from a testing environment, which press coverage ties to Gemini-related code [15]. Two Linux vulnerabilities were also published: a glibc local privilege escalation [21] and a remote kernel memory corruption called ConfusedTCP [46]. On the model side, Marlin-4B appeared with self-reported wins over larger models [32], and Lee Robinson said Grok 4.8 is in internal testing, with no date or benchmarks [12].

Tooling activity centred on running several coding agents from one interface: Orca [3], dsh-Go [4] and T3 Code [16]. T3 Code's maker posted usage claims [22][33] and criticised Claude Code's key delay over SSH [48]. Other repos relevant to a studio include a 2D game-art agent skill [10], Google's parametric human head model [2], a UI/UX design skill [6], cloud-hosted real phones for agents [25], and two autonomous security-testing agents [8][14].

## Why it matters (reasoning)
The control layer is separating from the agent itself. Orca runs on the user's own subscriptions [3], and T3 Code drives Claude Code, Codex and others [16], so a team can change the interface without changing model vendor. If agents now send most prompts in such tools [22], token use depends less on headcount and more on how many loops are left running. That makes spend caps and logs more important than seat counts. LangChain's Harrison Chase calls 2027 'the year of agent governance' [44], which fits this pattern, though he sells into that market.

Security is the more concrete issue. An agent with shell access runs code as a local user, which is the starting position a local root bug needs [21]. Remote phone control adds another path into the developer machine [3][4][16]. The Google incident involved a testing environment [15], a reminder that non-production systems can hold valuable code.

The evidence is thin. Most items are titles or single posts, radar entries show zero comments, and the usage and benchmark numbers come from the projects' own makers [22][32][33].

## Possibility
Likely: more overlap among multi-agent control tools, since at least three projects already offer similar desktop-plus-phone control [3][4][16]; some will probably be abandoned, so switching cost should stay low. Plausible: small local models become good enough for narrow offline tasks in games or e-learning, given Marlin-4B's 2.6 GB size, but only if independent tests support its claims [32]. Plausible: agent permissions, audit logs and budgets become standard product features in 2027, based on Chase's statement [44] and the agent-generated prompt share [22]. Plausible: Grok 4.8 ships soon, since staff are publicly previewing it, but no date is given [12]. Unlikely: agent-made 2D art replaces an art pipeline in the near term; the sprite project describes output for characters, maps and browser games, and offers no evidence here of production use [10].

## Org applicability — NDF DEV
Do now:
- Check Linux servers, CI runners and agent hosts against the glibc and ConfusedTCP advisories, then patch where affected. Effort: low-med [21][46].
- Review what code, keys and client data sit in test and staging environments, and remove or rotate what is not needed. Effort: med [15].
- Set per-user token budgets and keep logs for any unattended agent loop. Effort: low [22][44].

Trial in a sandbox:
- Test one multi-agent controller, T3 Code or Orca, on a non-client repo. Keep remote and phone access off until its authentication has been reviewed. Effort: low [3][16].
- Try agent-sprite-forge for 2D prototype and game-jam placeholder art; check style consistency, output rights and Unity import. Effort: low [10].
- Benchmark Marlin-4B on your own tasks, including Thai text, before considering it for offline e-learning or in-game use. Effort: med [32].
- Assess Google GNM Head for XR avatars or face work; confirm licence and Unity export path first, as neither is stated in the item. Effort: med [2].
- Consider Lusor if real-device mobile QA is a bottleneck; pricing is not given. Effort: med [25].

Skip:
- Agent-Reach for client work: it promises social platform access with 'zero API fees', which raises terms-of-service questions [13].
- Autonomous penetration agents on client systems without written authorisation; ARTEX is also AGPL-3.0, so check obligations before modifying or hosting it [8][14].
- Planning around Grok 4.8 or Vercel's 2027 lineup until something ships [12][23].

## Signals to Watch
- Watch for follow-up from Google on what was taken and whether Gemini API customers need to act; the item text does not say [15].
- Watch for independent benchmarks of Marlin-4B that name the hardware and test suite [32].
- Watch for distro patches and any public exploit code for the glibc and ConfusedTCP flaws [21][46].
- Watch whether T3 Code publishes a method behind its agent-prompt and token figures [22][33].

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **google-gemini/demolab** — Skills, prompts, and scripts used to build and reproduce Gemini model demos | radar | <https://github.com/google-gemini/demolab> |
| **google/GNM** — An open ecosystem of parametric human models and perception stacks, starting with GNM Head. | radar | <https://github.com/google/GNM> |
| **stablyai/orca** — Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). A | radar | <https://github.com/stablyai/orca> |
| **ccch1mneyyy/dsh-Go** — dsh-go — DeepSeek Harness Claude Code Codex Antigravity等Agent装进口袋：手机本机运行，也能遥控你的电脑。 | radar | <https://github.com/ccch1mneyyy/dsh-Go> |
| **Ray-lea/Argus** — 现代 Windows 任务管理器 · A modern task manager for Windows, built with Rust and GPUI Kit. | radar | <https://github.com/Ray-lea/Argus> |
| **nextlevelbuilder/ui-ux-pro-max-skill** — An AI skill that provides design intelligence for building professional UI/UX across multiple platfo | radar | <https://github.com/nextlevelbuilder/ui-ux-pro-max-skill> |
| **BitterSecurity/Decepticon** — Autonomous Hacking Agent for Red Team | radar | <https://github.com/BitterSecurity/Decepticon> |
| **0x0funky/agent-sprite-forge** — Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you  | radar | <https://github.com/0x0funky/agent-sprite-forge> |
| **thisnick/agent-wechat** — Open source WeChat client alternative for desktop, CLI, API & AI agents (OpenClaw) · 开源微信客户端 | radar | <https://github.com/thisnick/agent-wechat> |
| **Panniantong/Agent-Reach** — Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub,  | radar | <https://github.com/Panniantong/Agent-Reach> |
| **BaaRai/ARTEX** — ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findin | radar | <https://github.com/BaaRai/ARTEX> |
| **pingdotgg/t3code** — The best way to control Claude Code, Codex and more from any computer or phone | radar | <https://github.com/pingdotgg/t3code> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| radar | google-gemini_demolab | ^9528 c0 | [google-gemini/demolab Skills, prompts, and scripts used to build and reproduce G](https://github.com/google-gemini/demolab) |
| radar | google_GNM | ^9526 c0 | [google/GNM An open ecosystem of parametric human models and perception stacks, s](https://github.com/google/GNM) |
| radar | stablyai_orca | ^9260 c0 | [stablyai/orca Orca lets you run a fleet of bots with your own subscription (e.g.](https://github.com/stablyai/orca) |
| radar | ccch1mneyyy_dsh-Go | ^8763 c0 | [ccch1mneyyy/dsh-Go dsh-go — DeepSeek Harness Claude Code Codex Antigravity等Agent](https://github.com/ccch1mneyyy/dsh-Go) |
| radar | Ray-lea_Argus | ^8630 c0 | [Ray-lea/Argus 现代 Windows 任务管理器 · A modern task manager for Windows, built with R](https://github.com/Ray-lea/Argus) |
| radar | nextlevelbuilder_ui-ux-pro-max-skill | ^8396 c0 | [nextlevelbuilder/ui-ux-pro-max-skill An AI skill that provides design intelligen](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| x | amasad | ^4161 c485 | [If a Riemann Hypothesis is solved and no one is around to understand it, is it s](https://x.com/amasad/status/2137803751914405904) |
| radar | BitterSecurity_Decepticon | ^2508 c0 | [BitterSecurity/Decepticon Autonomous Hacking Agent for Red Team](https://github.com/BitterSecurity/Decepticon) |
| x | amasad | ^2390 c112 | [At least the last generation of Big Tech spied on you but gave you the product f](https://x.com/amasad/status/2137584473013453165) |
| radar | 0x0funky_agent-sprite-forge | ^2086 c0 | [0x0funky/agent-sprite-forge Agent skills that turn a request into 2D game art: c](https://github.com/0x0funky/agent-sprite-forge) |
| radar | thisnick_agent-wechat | ^1877 c0 | [thisnick/agent-wechat Open source WeChat client alternative for desktop, CLI, AP](https://github.com/thisnick/agent-wechat) |
| x | leerob | ^1765 c284 | [Extremely impressed with Grok 4.8 so far during internal testing. Can't wait to ](https://x.com/leerob/status/2138091427443749220) |
| radar | Panniantong_Agent-Reach | ^1676 c0 | [Panniantong/Agent-Reach Give your AI agent eyes to see the entire internet. Read](https://github.com/Panniantong/Agent-Reach) |
| radar | BaaRai_ARTEX | ^1666 c0 | [BaaRai/ARTEX ARTEX: AI autonomous penetration testing system. Self-hosted, model](https://github.com/BaaRai/ARTEX) |
| hackernews | acossta | ^1561 c781 | [Unauthorized exfiltration from a testing environment <a href="https:&#x2F;&#x2F;](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) |
| radar | pingdotgg_t3code | ^1526 c0 | [pingdotgg/t3code The best way to control Claude Code, Codex and more from any co](https://github.com/pingdotgg/t3code) |
| x | rauchg | ^1329 c1286 | [Show me your best ship of 2026](https://x.com/rauchg/status/2137739150040383817) |
| radar | Thysrael_Horizon | ^1197 c0 | [Thysrael/Horizon 📡 Your personal AI news radar. Less noise, more signal. / 用 AI ](https://github.com/Thysrael/Horizon) |
| x | theo | ^927 c29 | [RT @CristianRus4: wtf it has to do with T3 Code?](https://x.com/theo/status/2138045843026681953) |
| x | amasad | ^897 c27 | [AI alignment with theft and genocide.](https://x.com/amasad/status/2138072611011621004) |
| hackernews | MrFinch | ^792 c319 | [A 26-year-old glibc bug that gives you root without a password](https://wakefield.co/research/glibc-local-privilege-escalation) |
| x | theo | ^775 c102 | [As of December 23rd, the majority of prompts in T3 Code are sent by agents, not ](https://x.com/theo/status/2138081478995300518) |
| x | rauchg | ^701 c138 | [Vercel’s 2027 product lineup is mouth-watering. Some things you’ve been longing ](https://x.com/rauchg/status/2137429404385182045) |
| x | theo | ^682 c78 | [If you're not using your T3 Chat sub to boost your T3 Connect device limit on T3](https://x.com/theo/status/2138071439618298313) |
| radar | lusor-ai_lusor | ^662 c0 | [lusor-ai/lusor Bring agents to mobile. Deploy real iPhones and Android devices i](https://github.com/lusor-ai/lusor) |
| x | theo | ^660 c82 | [If I had a dollar for every sandbox company hitting me up about "partnering with](https://x.com/theo/status/2138068191066890534) |
| hackernews | plurby | ^608 c247 | [Europe's Electricity, Live](https://380kv.eu/) |
| x | theo | ^583 c58 | [My YouTube channel just hit 600,000 subscribers. Surreal. Thank you all 🫡 https:](https://x.com/theo/status/2138080080438153403) |
| x | rauchg | ^574 c166 | [I keep a mental list of the AI feats I’m really impressed with and take note of ](https://x.com/rauchg/status/2138007487752372594) |
| x | amasad | ^536 c93 | [3D slop era.](https://x.com/amasad/status/2138050687787221395) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@amasad</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 4161 · 💬 485</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/amasad/status/2137803751914405904">View @amasad on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“If a Riemann Hypothesis is solved and no one is around to understand it, is it still solved?”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Amjad Masad, CEO of Replit, asks whether a Riemann Hypothesis solution counts if nobody understands it; the post announces no proof, tool, or release.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/amasad/status/2137803751914405904" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@amasad</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2390 · 💬 112</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/amasad/status/2137584473013453165">View @amasad on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“At least the last generation of Big Tech spied on you but gave you the product for free. This new Big Tech will spy on you AND make you pay for it. You’d have to have no self-respect to be okay with s”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Amjad Masad (@amasad), CEO of Replit, argues that a new Big Tech, unlike the last, both spies on users and charges them; the post names no company, product or incident.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/amasad/status/2137584473013453165" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@leerob</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1765 · 💬 284</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/leerob/status/2138091427443749220">View @leerob on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Extremely impressed with Grok 4.8 so far during internal testing. Can't wait to get this model in your hands!”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@leerob says Grok 4.8 has impressed him in internal testing ahead of release; the post gives no benchmarks, features, pricing or release date.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/leerob/status/2138091427443749220" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@rauchg</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1329 · 💬 1286</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/rauchg/status/2137739150040383817">View @rauchg on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Show me your best ship of 2026”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Vercel CEO Guillermo Rauch asks followers to share their best shipped work of 2026; the post names no tool, release or lesson of its own.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rauchg/status/2137739150040383817" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@theo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 927 · 💬 29</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/theo/status/2138045843026681953">View @theo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @CristianRus4: wtf it has to do with T3 Code?”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@theo, whose team makes the T3 Code coding-agent app, reposted @CristianRus4 asking what an unstated topic has to do with it; no release, change, or number is reported.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/theo/status/2138045843026681953" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@amasad</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 897 · 💬 27</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/amasad/status/2138072611011621004">View @amasad on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“AI alignment with theft and genocide.”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Replit CEO Amjad Masad posted a one-line remark linking AI alignment with theft and genocide; the text gives no example, source or explanation of what he is responding to.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/amasad/status/2138072611011621004" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@theo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 775 · 💬 102</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/theo/status/2138081478995300518">View @theo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“As of December 23rd, the majority of prompts in T3 Code are sent by agents, not humans 🤯 https://t.co/VjGuSdWEZB”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Theo, maker of T3 Code (a GUI for coding agents), reports that since December 23rd most prompts in the app come from agents rather than humans. The post gives no exact share.</dd>
      <dt>Why interesting</dt>
      <dd>In at least one coding tool, agents briefing other agents is now the majority of prompts, so a small team's review and token budget need to cover delegated runs too.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Run one small internal task where a main agent delegates to subagents, then compare token cost and review effort with a single-agent run.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/theo/status/2138081478995300518" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@rauchg</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 701 · 💬 138</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/rauchg/status/2137429404385182045">View @rauchg on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Vercel’s 2027 product lineup is mouth-watering. Some things you’ve been longing for, some that will surprise you. Let’s ship ▲”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Vercel CEO Guillermo Rauch teases the company's 2027 product lineup, saying some items are long-requested and some are surprises, but names no product, feature or date.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rauchg/status/2137429404385182045" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
