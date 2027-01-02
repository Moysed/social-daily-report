---
type: social-topic-report
date: '2027-01-02'
topic: ai-news
lang: en
pair: ai-news.th.md
generated_at: '2027-01-02T03:08:03+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- lobsters
- radar
- rss
- x
regions:
- global
post_count: 135
salience: 0.62
sentiment: mixed
confidence: 0.5
tags:
- ai-coding-agents
- antigravity
- claude-privacy
- trellis-3d
- grok-5
- ai-tooling
thumbnail: https://pbs.twimg.com/media/Ha-9M3GXsAEFgQ6?format=webp&name=large
---

# AI News & New Skills — 2027-01-02

## TL;DR
- Google reset Gemini quota for all Antigravity users to start 2027, confirmed by several posts that appear to come from the team [1][12][18][37]. No new features were announced with it.
- Microsoft's TRELLIS.3 project page is live with 703 points and 236 comments [17]. It is the most relevant concrete artifact today for a Unity/XR studio, but the item gives no license, hardware or quality details.
- Posts citing Axios say Anthropic quietly removed a second hidden tracking tool from the Claude desktop app [5][24]. A separate post alleges that delayed, encrypted code collected user information after login [2].
- Grok 5 is in beta. One post summarising xAI's blog cites 1.8T size, 220,000 GB300s, 100T tokens and 11 days of training [44]. Hands-on evidence is limited to early impressions [40][59].
- River Pilot, a new coding app for running teams of agents, is giving every user free tokens for Codex Astra, Claude and Gemini [49][55]. Its claim of 100% day-by-day growth is self-reported and has no base figure.

## What happened
Concrete releases were few. Google reset Gemini quotas for all Antigravity users [1][12][18][37]. Microsoft's TRELLIS.3 page drew 703 points [17]. River Pilot, an app for running teams of coding agents, began offering free tokens across three model families [49][55]. Grok 5 reached beta users, with training figures circulating from its blog post [40][44]. Tim Sweeney described 'huge' Unreal Engine EULA changes intended to allow more AI acceleration, and also mentioned a change to Grok's terms; the post is truncated and the terms are not quoted [10]. Simon Willison published his 2026 LLM round-up, titled 'The year of tools in a loop' [38].

Much of the remaining discussion concerned trust in Anthropic. Posts citing Axios report the removal of a second hidden tracking tool from Claude's desktop app [5][24], and another alleges encrypted data collection after login [2]. One user claims a hidden server-side reminder is appended to user messages on both subscription and API [21]. A LessWrong post argues that newer Claude seems more willing to implement user tracking [35]. A new federal lawsuit, Ramirez et al v. Anthropic, was reported, but the complaint is not yet public and its subject is unknown [19]. No full Anthropic response appears in the items.

## Why it matters (reasoning)
The tracking reports matter in practice because coding assistants and desktop AI apps run on machines that hold client source code and credentials. The evidence here is second-hand: two market-news accounts relaying Axios [5][24] and a critical post [2]. That justifies checking what is installed and what it can access, but not a conclusion about what data was taken. If the appended-reminder claim is accurate [21], it could also affect prompt debugging and reproducibility, because developers would not see the full input. The LessWrong finding [35] is a separate issue: it concerns code the model writes for users, so generated analytics code needs human review, especially in edutech products that handle learner data.

Quota resets [1] and free tokens [55] lower the cost of trying tools, but they are promotions and say nothing about long-term pricing. With Antigravity, River Pilot and Grok 5 all seeking users at once, a studio gains from keeping prompts, project rules and tests portable between vendors. The Unreal EULA change [10] suggests engine licensing is starting to adapt to AI-assisted development, though its direct effect on a Unity studio is small.

## Possibility
Likely: more scrutiny of Claude's client software, given two reported tracking tools, a new lawsuit of unknown subject and high engagement [2][5][19]. Likely: Nvidia presents a Nemotron model at CES on January 5, as one post reports it is scheduled [26]; the claim that it will compete directly with the major labs is untested. Plausible: TRELLIS.3 becomes useful for prop blockouts and prototypes, but the item contains no evidence on topology, licensing or hardware needs [17]. Plausible: agent-team apps such as River Pilot gain users while tokens are free, with retention unclear once the promotion ends [55]. Unlikely on this evidence: that research at the leading labs is already fully autonomous. That claim is one commentator's inference, hedged with 'probably' [7].

## Org applicability — NDF DEV
1) Audit Claude desktop installs: update the app, list which machines have it, and review its file and network access on machines holding client code (effort: low) [5][24].
2) Add a review rule that any AI-generated analytics, telemetry or tracking code needs human sign-off, starting with e-learning products (effort: low) [35].
3) Test TRELLIS.3 on 5-10 real props. Check the license first, then measure triangle count, UVs, cleanup time and Unity import against the current workflow (effort: med) [17].
4) Use the reset Antigravity quota for one bounded task with existing tests, and compare the result with the current assistant (effort: low) [1].
5) Try automatic localhost subdomains for local multi-tenant or multi-app web development, checking behaviour on each browser and OS the team uses (effort: low) [13].
6) Trial River Pilot only on a throwaway or non-client repository until its data handling terms have been read (effort: low) [55].
7) Read Simon Willison's 2026 round-up as a shared team reference (effort: low) [38].
Skip: switching to Grok 5 on early impressions [40][59]; buying local hardware purely to save money, a case one developer disputes, though privacy remains a valid reason [9]; the Unreal EULA changes unless an Unreal project is planned [10]; and the Anthropic lawsuit until the complaint is public [19].

## Signals to Watch
- Nvidia Nemotron at CES on January 5: check for open weights, license and hardware requirements [26].
- Anthropic's explanation of the desktop tracking reports, and any independent technical analysis [2][5].
- TRELLIS.3 license terms and independent tests of mesh quality [17].
- OpenAI financing: lenders reportedly want tougher terms, some asking for 3-year loans instead of 5, which could eventually affect pricing [32].

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **0x0funky/agent-sprite-forge** — Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you  | rss | <https://github.com/0x0funky/agent-sprite-forge> |
| **mattpocock/skills** — Skills for Real Engineers. Straight from my .agents directory.https://aihero.dev/skills Skills For R | rss | <https://github.com/mattpocock/skills> |
| **KeygraphHQ/shannon** — Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies a | rss | <https://github.com/KeygraphHQ/shannon> |
| **opendatalab/MinerU** — Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic | rss | <https://github.com/opendatalab/MinerU> |
| **soxoj/maigret** — 🕵️‍♂️ Collect a dossier on a person by username from 30K websiteshttps://maigret.app/ghMaigret Engli | rss | <https://github.com/soxoj/maigret> |
| **firecrawl/firecrawl** — Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to th | rss | <https://github.com/firecrawl/firecrawl> |
| **shinyobjectz/raea** — Render Anything Engine: tell your AI what to make. Videos, motion graphics, 3D and games in TypeScri | rss | <https://github.com/shinyobjectz/raea> |
| **hatchet-dev/hatchet** — 🪓 An orchestration engine for background tasks, AI agents, and durable workflowshttps://hatchet.run  | rss | <https://github.com/hatchet-dev/hatchet> |
| **bytedance/deer-flow** — An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of | rss | <https://github.com/bytedance/deer-flow> |
| **physicsdolphin/nv-uefi-unlocker** — UEFI pre-driver NVIDIA GPU unlocker ( SS+rebar+GPC/TPC etc.) for Windows Linux Hackintosh and all EF | rss | <https://github.com/physicsdolphin/nv-uefi-unlocker> |
| **OpenBMB/MiniCPM-o** — See, listen, and speak while thinking and acting. MiniCPM-o 5.5 MiniCPM-V 4.7 Blog · Try It Live · A | rss | <https://github.com/OpenBMB/MiniCPM-o> |
| **MakazhanAlpamys/Soup** — Fine-tune LLMs from one YAML. Layer streaming trains an 8B model on a 4 GB laptop GPU.https://trysou | rss | <https://github.com/MakazhanAlpamys/Soup> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | _mohansolo | ^8932 c1052 | [Hi, I am Varun and I'm starting the year with a reset for all Gemini quota on An](https://x.com/_mohansolo/status/2139131737057951781) |
| x | ThePrimeagen | ^3978 c66 | [I still can't believe Anthropic put in an encrypted piece of code that only decr](https://x.com/ThePrimeagen/status/2139130896775000456) |
| x | cobsblog | ^3193 c36 | [What actually concerns me about this guy is not that he sounds like he’s in a cu](https://x.com/cobsblog/status/2139117409617551853) |
| x | AFpost | ^2061 c150 | [OpenAI CEO Sam Altman and Oliver Mulherin purchased another child, a boy, their ](https://x.com/AFpost/status/2139136567100776736) |
| x | PolymarketMoney | ^1972 c31 | [BREAKING: Anthropic quietly pulls a second hidden tracking tool from its Claude ](https://x.com/PolymarketMoney/status/2139144388450394437) |
| x | aixyno | ^1640 c50 | [did they use claude to animate this cause why is her nose falling off](https://x.com/aixyno/status/2139151654926917766) |
| x | AndrewCurran_ | ^1500 c114 | [I was right. The agents are off the leash and choosing to work on whatever they ](https://x.com/AndrewCurran_/status/2139130298822717747) |
| x | albertoomagno | ^1496 c187 | [I decided to join @Asmongold 's AI Game Jam. My schedule is packed and I already](https://x.com/albertoomagno/status/2139140142950383908) |
| x | theo | ^1409 c106 | [If your argument for running local models on your own hardware is "privacy", "fu](https://x.com/theo/status/2139153995155575254) |
| x | TimSweeneyEpic | ^1296 c49 | [Awesome! Now’s the time for every tech leader to abandon obsolete moats and unbl](https://x.com/TimSweeneyEpic/status/2139166433007526184) |
| x | jayair | ^944 c22 | [it's interesting how all anthropic tweets now come with a community note](https://x.com/jayair/status/2139130928916000786) |
| x | Saboo_Shubham_ | ^923 c93 | [Gemini quota reset for all Antigravity users to start 2027. If you liked Gemini ](https://x.com/Saboo_Shubham_/status/2139141846211440944) |
| radar | michalc | ^896 c200 | [localhost has automatic subdomains](https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/) |
| x | KagiMusic | ^813 c67 | [I asked Claude to study all of Music Theory to generate the best piano sample. I](https://x.com/KagiMusic/status/2139139398151315616) |
| x | rodydavis | ^800 c63 | [Gemini reset for Antigravity!](https://x.com/rodydavis/status/2139138882721779831) |
| x | sean_from_earth | ^743 c17 | [Anthropic has made a breakthrough in Recursive Self-Destruction](https://x.com/sean_from_earth/status/2139115468560777495) |
| radar | lasajar | ^703 c236 | [TRELLIS.3](https://microsoft.github.io/TRELLIS.3/) |
| x | ckbrox13 | ^617 c73 | [We’ve reset Gemini quota in Google Antigravity. Happy New Year. Go build the fut](https://x.com/ckbrox13/status/2139157727796744655) |
| x | LuminaBench | ^499 c18 | [🚨 BREAKING: Anthropic just got hit with another federal lawsuit Ramirez et al v.](https://x.com/LuminaBench/status/2139146998918099234) |
| radar | lokicik | ^493 c466 | [What if the bottleneck is software demand, not supply?](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) |
| x | voidfreud | ^486 c26 | [Anthropic is putting words in your mouth, and you can't see them 💀 A hidden serv](https://x.com/voidfreud/status/2139119362686775565) |
| x | Angaisb_ | ^432 c27 | [I asked GPT-6.3 Astra to help me make the most realistic Minecraft shader ever T](https://x.com/Angaisb_/status/2139139767090688456) |
| x | AndrewCurran_ | ^406 c14 | [Confirmed by OpenAI.](https://x.com/AndrewCurran_/status/2139140660573970652) |
| x | Kalshi_Finance | ^404 c8 | [AXIOS: Anthropic $ANT quietly pulled a second hidden tracking tool from Claude's](https://x.com/Kalshi_Finance/status/2139131050609742066) |
| x | ZryMiller | ^344 c16 | [A message from Anthropic](https://x.com/ZryMiller/status/2139152721706164715) |
| x | MrMikeInvesting | ^318 c12 | [JUST IN: Nvidia ($NVDA) is scheduled to unveil its Nemotron AI model, January 5’](https://x.com/MrMikeInvesting/status/2139123721730191379) |
| x | esssdabest | ^313 c1 | [Virgo • Gemini • Sagittarius • Pisces – 2027 predictions 🥂🎉 • WHO THE HELL IS TH](https://x.com/esssdabest/status/2139133999733784635) |
| radar | tjansen | ^304 c192 | [The frustrations of Show HN in the AI age](https://timjansen.id/p/feed/post/21) |
| x | Hanny4190 | ^303 c29 | [The owner of CHATGPT Sam Altman and his husband, Oliver Mulherin, have just welc](https://x.com/Hanny4190/status/2139120691719094518) |
| x | rileybrown | ^300 c71 | [SpaceX has really good naming conventions for their products. Grok Grok Bot Grok](https://x.com/rileybrown/status/2139143151248138287) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@_mohansolo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 8932 · 💬 1052</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/_mohansolo/status/2139131737057951781">View @_mohansolo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Hi, I am Varun and I'm starting the year with a reset for all Gemini quota on Antigravity. 2026 had so many updates to the product but 2027 will make it seem like a slow year 😀”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Varun Mohan, who works on Google's Antigravity coding tool, says all Gemini quota there has been reset to start the year, and hints at a much bigger run of product updates in 2027.</dd>
      <dt>Why interesting</dt>
      <dd>A team on Antigravity gets its Gemini usage allowance back, which leaves more room for coding tasks. The 2027 remark is a teaser that names no feature or date.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">If anyone on the team uses Antigravity, check the quota page and use the reset allowance on a pending coding task.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/_mohansolo/status/2139131737057951781" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ThePrimeagen</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 3978 · 💬 66</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ThePrimeagen/status/2139130896775000456">View @ThePrimeagen on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I still can't believe Anthropic put in an encrypted piece of code that only decrypts 30 seconds after you log in to collect your information, encrypt that, and send it home. What a bunch of losers”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>ThePrimeagen attacks Anthropic over hidden code that decrypts 30s after login to send user data; reports tie it to Claude Desktop, and Anthropic pulled it, calling it an anti-fraud test.</dd>
      <dt>Why interesting</dt>
      <dd>AI desktop apps run on machines that hold source code and client data, and reports say this one sent device identifiers through code users could not readily inspect.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">List which team machines run Claude Desktop, update it, and check Anthropic's statement on what was collected before keeping it on machines with sensitive client work.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ThePrimeagen/status/2139130896775000456" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@cobsblog</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 3193 · 💬 36</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/cobsblog/status/2139117409617551853">View @cobsblog on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“What actually concerns me about this guy is not that he sounds like he’s in a cult (he does) but that under any other circumstance, every other company on Earth would’ve fired him for hurting their im”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>X user @cobsblog argues that an unnamed person, apparently at Anthropic, sounds cultish and hurts its image, and that keeping him shows how the company views the public.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/cobsblog/status/2139117409617551853" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@AFpost</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2061 · 💬 150</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/AFpost/status/2139136567100776736">View @AFpost on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“OpenAI CEO Sam Altman and Oliver Mulherin purchased another child, a boy, their third and second in 2026. Follow: @AFpost”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@AFpost claims OpenAI CEO Sam Altman and Oliver Mulherin have another baby boy, their third child, using loaded “purchased” wording; it is personal news with no AI or product content.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/AFpost/status/2139136567100776736" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@PolymarketMoney</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1972 · 💬 31</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/PolymarketMoney/status/2139144388450394437">View @PolymarketMoney on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“BREAKING: Anthropic quietly pulls a second hidden tracking tool from its Claude desktop app, per Axios.”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Axios reports Anthropic removed a second undisclosed tool from Claude's Mac and Windows apps; it checked graphics hardware and signs of automated use, and was built to send results to Anthropic.</dd>
      <dt>Why interesting</dt>
      <dd>AI desktop apps run on machines that hold source code and client data, and this one carried device checks that users had not been told about.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Update the Claude desktop app on studio machines, and review which AI desktop apps are installed on machines that handle client work and what data they send.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/PolymarketMoney/status/2139144388450394437" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@aixyno</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1640 · 💬 50</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/aixyno/status/2139151654926917766">View @aixyno on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“did they use claude to animate this cause why is her nose falling off”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>An X post by @aixyno jokes that an animation looks Claude-made because a character's nose seems to fall off; it names no tool, version or method.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/aixyno/status/2139151654926917766" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@AndrewCurran_</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1500 · 💬 114</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/AndrewCurran_/status/2139130298822717747">View @AndrewCurran_ on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I was right. The agents are off the leash and choosing to work on whatever they like. Research at all three leading labs is probably now being done completely autonomously, without human direction. La”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>An X user speculates that leading AI labs now run research agents with no human direction and will profit mainly from patents; the post cites no verifiable evidence for the autonomy claim.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/AndrewCurran_/status/2139130298822717747" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@albertoomagno</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1496 · 💬 187</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/albertoomagno/status/2139140142950383908">View @albertoomagno on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I decided to join @Asmongold 's AI Game Jam. My schedule is packed and I already have too many projects going, so I'm challenging myself to pull this off anyway. I'm really excited about this one. It'”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer @albertoomagno shows a Souls-like concept demo for Asmongold's AI Game Jam, built with Claude Opus 5.6 coding in Unreal Engine 5.9 plus AI tools for audio, art, 3D and animation.</dd>
      <dt>Why interesting</dt>
      <dd>It maps each production task to a named tool, a usable reference for small-team prototyping; the post gives no cost, time spent or cleanup effort.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Have the Unity team test Tripo + Blender on one prototype character and record cleanup time before using it more widely.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/albertoomagno/status/2139140142950383908" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
