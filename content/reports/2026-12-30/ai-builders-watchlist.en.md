---
type: social-topic-report
date: '2026-12-30'
topic: ai-builders-watchlist
lang: en
pair: ai-builders-watchlist.th.md
generated_at: '2026-12-30T03:41:14+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 79
salience: 0.45
sentiment: mixed
confidence: 0.5
tags:
- ai-video
- blender
- coding-agents
- llms-txt
- indie-builders
- prompting
thumbnail: https://pbs.twimg.com/media/HasdJDaWQAEVj4B.jpg
---

# AI Builders Watchlist — 2026-12-30

## TL;DR
- AmirMushich published a 3-step agent workflow for 3D-looking video: rough gray scene and camera move in Blender, a finished first frame in Nano Banana 3, then a render with LTX "Layout to Render" via the Comfy Cloud API. The agent skill and scripts are free [7][35][40].
- marclou compared bot requests on 702 DataFast sites where bots requested both files: robots.txt drew 2,447,021 requests. The llms.txt count is cut off in our copy, so the ratio is unknown here [10].
- rileybrown reports his current model use as about 60% Astra, 30% Opus 5.6 and 10% Neon, and says "OpenAI is back" [6].
- MengTo released an open-source companion app for Codex and Claude that creates images, videos and 3D assets, with APIs at cost and direct MCP access [5].
- godofprompt says OpenAI now lets users describe an iOS app in Codex Cloud and see a live preview beside the chat, including from an iPhone. This is a secondhand account, not an OpenAI source [59].

## What happened
The most detailed posts were about 3D and video production. AmirMushich described blocking out a scene in Blender with a coding agent, generating one polished first frame, and rendering the shot with LTX [7][35]. He says a single building can be swapped while camera and proportions stay fixed by the gray model [38], and he shared the skill and scripts for free [40]. He also showed a three.js lighting-control demo made with Astra 6.3 that takes the user's own video as a light map and keeps data on the machine [24][53]. MengTo released an open-source asset-generation app that works with Codex and Claude [5].

Elsewhere, marclou published bot-request data on llms.txt versus robots.txt [10], rileybrown shared his model split [6] and a Chrome extension that blocks social feeds, built in about 10 minutes [25], and godofprompt summarized an OpenAI prompting guide for GPT-6.3 Astra [45] and iOS app building in Codex Cloud [59]. levelsio argued that staying with a project after others quit at 30 days is a kind of moat [2][9]. Much of the rest is off-topic: levelsio alone accounts for 18 of the 60 items, mostly travel, health and short replies [4][11][13].

## Why it matters (reasoning)
The Blender workflow matters because of where it puts control. The gray model fixes camera and proportions, and the image and video models supply the surface detail [35][38]. That addresses a common weakness of text-only video generation, which is holding layout steady across variations, and it cuts the time and tokens spent on detailed 3D scenes [7]. The output is a rendered shot, not game-ready geometry, so the benefit falls on trailers, pitches and lesson videos rather than Unity or XR runtime assets.

A second theme is that building is getting cheaper while finishing and distribution are not. A 10-minute extension [25] and app previews from a phone [59] lower the cost of starting. levelsio's persistence argument [2][9] and gregisenberg's claim that marketers who can use AI agents are the most in-demand hire [17] both place the scarce skill after the build. vasuman makes a related point about buyers: a CFO should not pay app margins for commodity work, and another AI app does not move the needle [31]. These are opinions from people with audiences or services to sell, not market data.

On prompting, AmirMushich says advanced prompting is no longer needed [56], and godofprompt says OpenAI's own advice runs opposite to common practice [45]. The two agree in direction, but the guide's actual content is not visible in the item.

## Possibility
Likely: more agent workflows that pair a rough 3D layout with a generative render, because the scripts are free [40] and similar asset tooling is open source with MCP access [5].

Plausible: builders keep splitting work across several models instead of standardizing on one, as rileybrown does [6]. This is one person's usage, so it is weak evidence of a wider shift.

Plausible: phone-based app building increases the number of simple iOS prototypes clients bring to studios [59]. The item does not cover signing, store review or code export, which decide whether it goes beyond prototypes.

Unlikely on current evidence: AmirMushich's forecast that 90% of videos will be fully 3D or built on 3D within 12 months [29]. He gives no data and presents it as a feeling.

## Org applicability — NDF DEV
Do:
- Test the Blender block-out to LTX workflow on one short trailer or e-learning intro shot. Record total time, API cost and how well the layout holds across two variations. Effort: med [7][35][40]
- Treat llms.txt as optional on client sites and do not sell it as a visibility feature. Open the original post for the missing number and check bot requests in your own server logs. Effort: low [10]
- Review MengTo's open-source app as a concept-art and placeholder-asset tool. Check licence, API key handling and 3D export formats before using it on client work. Effort: low to med [5]
- Try the Codex Cloud iOS preview on one throwaway prototype, after confirming the feature in OpenAI's own documentation. Effort: low [59]
- Read OpenAI's GPT-6.3 Astra guide directly, then test shorter versions of your longest prompts against the current ones. Effort: low [45]
- For proposals, state the cost or time saved for the client rather than listing AI features. Effort: low [31]

Skip:
- The claim of 5.5M views in 14 days from a Grok Bot page, and the claim of about 30 automated ads a day. Both are self-reported or secondhand, with no method shown [43][42]
- The theory that Anthropic is deliberately sabotaging power users. It is speculation without evidence [18]
- The general "automate any business" course, unless someone needs an introduction [16]

## Signals to Watch
- Whether the gray-model workflow holds up on moving characters and longer shots; the examples visible here are city and building scenes [38][40].
- The full llms.txt request count and which bots fetch it, since that decides if the file deserves any client time [10].
- Which AI models people adopt for video editing, a question rileybrown plans to follow over the next six months [23].
- Official OpenAI details on Codex Cloud iOS builds, especially code export and App Store submission [59].

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | egeberkina | ^2491 c10 | [O Fenômeno https://t.co/UdXFw6Tyi0](https://x.com/egeberkina/status/2137834968818585624) |
| x | levelsio | ^1417 c363 | [I do think "sticking with it when everyone's abandoning projects 30 days after i](https://x.com/levelsio/status/2137840638540312913) |
| x | vasuman | ^1149 c26 | ["Ok Claude they caught us, write an apology note" https://t.co/Kz3RcQ3kul](https://x.com/vasuman/status/2137791526868799976) |
| x | levelsio | ^1134 c73 | [@sumxxt Everyone I know who went to India said "it changed my life" and then "I ](https://x.com/levelsio/status/2137822029713924197) |
| x | MengTo | ^745 c86 | [I made a Codex/Claude companion app for creating assets, videos and 3d https://t](https://x.com/MengTo/status/2137850716891013527) |
| x | rileybrown | ^721 c76 | [I'm about 60% Astra, 30% Opus 5.6, 10% Neon. OpenAI is back.](https://x.com/rileybrown/status/2137956181780103535) |
| x | AmirMushich | ^634 c48 | [Stop spending a ton of time & tokens on 3D scenes Use this workflow: 1. Open Cod](https://x.com/AmirMushich/status/2137613396744777778) |
| x | levelsio | ^613 c63 | [There's gorgeous architecture in and coming to China No matter what the politica](https://x.com/levelsio/status/2137876636863471741) |
| x | levelsio | ^485 c140 | [Very good point Because people with no passion will jump from project to project](https://x.com/levelsio/status/2137959744191213757) |
| x | marclou | ^404 c182 | [Does anyone care about llms.txt? I was curious how often bots request llms.txt v](https://x.com/marclou/status/2137876546035806692) |
| x | levelsio | ^393 c103 | [Phuket feels like a Russian enclave There's Russian signs, shops and restaurants](https://x.com/levelsio/status/2137906895260455315) |
| x | AmirMushich | ^331 c13 | [@OpenAIDevs hol' my beer now https://t.co/bxrxO8PMnc](https://x.com/AmirMushich/status/2137634409763230182) |
| x | levelsio | ^319 c155 | [Sports shoes are really bad for your feet I learnt this from @nosilverv who wear](https://x.com/levelsio/status/2137790280891813972) |
| x | levelsio | ^312 c45 | [This is a great point Many of the people building great things around the world ](https://x.com/levelsio/status/2137878981005197412) |
| x | levelsio | ^219 c26 | [🏋️‍♀️ Lifting saves lives!](https://x.com/levelsio/status/2137824777125453921) |
| x | EXM7777 | ^216 c22 | [just posted a free course on exactly how to automate ANY business with Claude Co](https://x.com/EXM7777/status/2137617738885415059) |
| x | gregisenberg | ^184 c75 | [the most in demand job right now is the cracked marketer aka the marketing engin](https://x.com/gregisenberg/status/2138068963082780816) |
| x | eptwts | ^180 c35 | [i believe that anthropic is consciously sabotaging its unprofitable power users.](https://x.com/eptwts/status/2137894108274270230) |
| x | egeberkina | ^148 c1 | [Caught in blue --sref 1571725897 https://t.co/eqqShLKqoI](https://x.com/egeberkina/status/2137905478198026662) |
| x | levelsio | ^145 c19 | [@sumxxt Relatedly this is why I don't think India will ever be a geopolitical or](https://x.com/levelsio/status/2137852879700640250) |
| x | egeberkina | ^136 c4 | [You're a wizard, Harry https://t.co/aUvfN8W9AU](https://x.com/egeberkina/status/2137958060002021439) |
| x | levelsio | ^107 c47 | [Grok confirms sports shoes are terrible for your feet!](https://x.com/levelsio/status/2137972777579954477) |
| x | rileybrown | ^85 c34 | [Which AI models are people using to edit videos? This will be very interesting t](https://x.com/rileybrown/status/2137941394559746234) |
| x | AmirMushich | ^84 c9 | [Design control is getting ridiculously simple (phone camera + flashlinght, three](https://x.com/AmirMushich/status/2138017016430952648) |
| x | rileybrown | ^84 c36 | [If you struggle with focus you can ask claude / codex to make a chrome extension](https://x.com/rileybrown/status/2137988446623019427) |
| x | vasuman | ^79 c1 | [If you’re building agents but you don’t understand their underlying technology, ](https://x.com/vasuman/status/2138019179030835249) |
| x | rileybrown | ^72 c16 | [This isn't true btw.](https://x.com/rileybrown/status/2138055430492307800) |
| x | levelsio | ^70 c6 | [@CTO_Scott_007 You mean like the iPhone you typed this on?](https://x.com/levelsio/status/2137909018551267709) |
| x | AmirMushich | ^69 c11 | [In 12 months 90% of videos will be either "fully 3D" or "built on 3D", it feels ](https://x.com/AmirMushich/status/2137670175076090136) |
| x | steipete | ^63 c4 | [@badlogicgames this is threatening me with a good time. bring on that future](https://x.com/steipete/status/2137719046439379137) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@egeberkina</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2491 · 💬 10</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/egeberkina/status/2137834968818585624">View @egeberkina on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“O Fenômeno https://t.co/UdXFw6Tyi0”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@egeberkina posted only the caption &quot;O Fenômeno&quot; (Portuguese for &quot;The Phenomenon&quot;) and a link; the text names no tool, technique or release.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/egeberkina/status/2137834968818585624" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1417 · 💬 363</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2137840638540312913">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I do think &quot;sticking with it when everyone's abandoning projects 30 days after is what works&quot; Is a kind of moat (moat starting to become a cringe word now too btw) Because most people have the attenti”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Indie founder Pieter Levels (@levelsio) argues that staying with one project, while many builders drop theirs after 30 days, is a kind of moat and a way to stand out.</dd>
      <dt>Why interesting</dt>
      <dd>For a small team, long-term upkeep of one product is an edge that does not depend on headcount; this is one founder's opinion, with no data in the post.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Pick one in-house project and set a check-in after day 30 to decide on purpose whether to keep building it, instead of letting it fade.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2137840638540312913" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@vasuman</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1149 · 💬 26</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/vasuman/status/2137791526868799976">View @vasuman on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“&quot;Ok Claude they caught us, write an apology note&quot; https://t.co/Kz3RcQ3kul”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@vasuman posted a one-line joke about asking Claude to write an apology note after being caught, with a link whose content is not included, so no incident or actor can be confirmed.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/vasuman/status/2137791526868799976" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1134 · 💬 73</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2137822029713924197">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“@sumxxt Everyone I know who went to India said &quot;it changed my life&quot; and then &quot;I will never go back&quot;”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Indie founder @levelsio replied to another user that everyone he knows who visited India called it life-changing and then said they would never return.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2137822029713924197" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@MengTo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 745 · 💬 86</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/MengTo/status/2137850716891013527">View @MengTo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I made a Codex/Claude companion app for creating assets, videos and 3d https://t.co/eiWCzwC5Kt It's fully open-source. All the apis are at cost and you can use the MCP directly in your favorite harnes”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Meng To released an open-source Codex/Claude companion app for assets, video and 3D, with MCP. It runs locally on your own API keys; a paid hosted plan adds collaboration and hosting.</dd>
      <dt>Why interesting</dt>
      <dd>Game, XR and e-learning work needs 3D and video assets, and MCP support lets a team generate them from the coding harness it already uses.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Run the open-source version locally with the studio's own API keys on one sample asset task, and check its license and output quality before wider use.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/MengTo/status/2137850716891013527" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@rileybrown</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 721 · 💬 76</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/rileybrown/status/2137956181780103535">View @rileybrown on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I'm about 60% Astra, 30% Opus 5.6, 10% Neon. OpenAI is back.”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>AI builder Riley Brown says his usage is now about 60% Astra, 30% Opus 5.6 and 10% Neon, and takes this as a sign OpenAI is back; he gives no tasks or test results.</dd>
      <dt>Why interesting</dt>
      <dd>It shows one active builder splitting work across several tools with Astra taking the largest share, a useful data point for model choice but not a benchmark.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Run a few real coding tasks from the studio's stack on both Astra and the team's current model, then compare output quality, speed and cost.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rileybrown/status/2137956181780103535" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@AmirMushich</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 634 · 💬 48</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/AmirMushich/status/2137613396744777778">View @AmirMushich on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Stop spending a ton of time &amp; tokens on 3D scenes Use this workflow: 1. Open Codex or Claude Code 2. Build a rough blocky scene &amp; animate it in Blender with your agent 3. Make a final-looking first fr”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Creator @AmirMushich shares a 3D previs workflow: block and animate in Blender with Codex or Claude Code, style frame one in Nano Banana 3, then render with LTX &quot;Layout to Render&quot;.</dd>
      <dt>Why interesting</dt>
      <dd>Teams can check a scene's look and motion before building final assets; per the post, LTX renders in minutes via Comfy Cloud API or free on local hardware.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Test the workflow on one short cutscene or XR scene: build a blockout in Blender, render it with LTX, and compare time and quality with the current previs process.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/AmirMushich/status/2137613396744777778" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 613 · 💬 63</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2137876636863471741">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“There's gorgeous architecture in and coming to China No matter what the political anti-China hawks will keep telling you We should all visit and learn from them!”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Indie founder @levelsio praises existing and upcoming architecture in China and urges people to visit and learn from it, despite anti-China political hawks.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2137876636863471741" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
