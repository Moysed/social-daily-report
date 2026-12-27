---
type: social-topic-report
date: '2026-12-27'
topic: ai-builders-watchlist
lang: en
pair: ai-builders-watchlist.th.md
generated_at: '2026-12-27T03:32:58+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 79
salience: 0.62
sentiment: mixed
confidence: 0.55
tags:
- ai-game-dev
- coding-agents
- threejs
- token-costs
- 3d-pipelines
- differentiation
thumbnail: https://pbs.twimg.com/amplify_video_thumb/2136450891377205248/img/NM5DXwQwWp1Oxm9r.jpg
---

# AI Builders Watchlist — 2026-12-27

## TL;DR
- MengTo reports building a Bloodborne-inspired isometric ARPG with Opus 5.6 in 3 days and 5 billion tokens [1], then a Fallout-inspired turn-based game in 4 days and 9 billion tokens at 99% cache [4].
- The only cost figure given is $2,840 in token usage with 95% cache. It appears in a reply that does not name the build [23].
- AmirMushich turned an iPhone capture of his table into a tactical shooter level with GPT Astra 6.3 in Codex, using 6 prompts, Three.js and a custom engine [9].
- levelsio argues that spending $1,000 on 'make this thing' leaves little or no differentiation. The post drew 130 comments on a score of 417, a high reply ratio for this set [6].
- MengTo's games are not released. He says they are in active development and will ship soon [18].

## What happened
MengTo posted the two most detailed build reports. The first is an isometric ARPG made with Opus 5.6, using Seedream 5.0 Pro for concepts [1]. The second is a turn-based game using Tripo3D for models and Muse Video 2 for VFX [4]. In replies he said the ARPG-style work needed substantial art direction, including instructions on gun stagger and shield behaviour, and that early output looked too plastic [27]. He also described prompting the model to generate Muse Video 2 clips as animation targets [25], and said code-built models start out very poor on faces and hands [59]. He finds Astra 'more generous but lazier' and Opus 5.6 better at motion design, gameplay and world building [30].

AmirMushich showed smaller Three.js experiments with Astra 6.3 and Codex: a table turned into a shooter level [9], a physical flashlight controlling light in a 3D scene [10][39], and simple physics [16]. levelsio added a SkiFree-style mode and ragdoll physics to his own project [22][29], while arguing that generated work is becoming 'token economics' [46] and loses the pride that made people share handmade work [50]. Elsewhere, EXM7777 reported the same video getting nearly 1.5M views on X and 36k on YouTube [14], and rileybrown asked for an expert on the business of selling agent traces and codebases [31].

## Why it matters (reasoning)
The useful signal is the workflow, not the claim that a model can make a game. MengTo's process chains specialist tools: image generation for concepts [1], a video model for motion reference [25], a 3D generator for models [4], and a coding model to assemble them. His replies place the human work in art direction and correction [27][59], so the skill in demand is directing and judging output.

Cost is now a production variable. Billions of tokens over a few days were affordable only because most were cached [4][23][47]. If the $2,840 figure refers to the 5-billion-token build, the blended rate is about $0.57 per million tokens. That link is an inference, and a lower cache rate would raise the cost.

levelsio's objection is the main counterweight. If anyone can convert paid tokens into models and games, the output alone does not set a studio apart [6][37]. For client studios, this suggests value moves toward design judgement, domain knowledge and finished delivery. The evidence is thin: the largest claims come from one person, the games are unreleased [18], and no item reports frame rate, code quality, or maintenance effort.

## Possibility
Likely: more short-cycle game prototypes from this group, since MengTo says the cycle is speeding up as models improve [18] and AmirMushich is running several real-world-to-3D experiments [41]. Plausible: multi-tool pipelines with video-generated animation references become common in small teams, because the method is simple to copy [25], though only one practitioner here reports it. Plausible: pushback on undifferentiated AI-made games grows, given the reply volume on levelsio's post [6]. Unlikely in the near term: these workflows replace production work on shipped titles, because the showcased games are unreleased [18] and still need heavy steering [27][59].

## Org applicability — NDF DEV
Do:
- (med) Run one timeboxed prototype of a small game or e-learning interaction in Three.js with a coding agent, following the table-to-level example [9]. Record prompts, hours, token cost and defects. Treat it as a pitch or previsualisation tool, since no item shows Unity output.
- (low) Set a spend cap and log cache hit rate before any long agent run. The reported $2,840 depended on 95% cache [23][47].
- (low) Test video-generated animation references on one character: generate a clip from the current design, then have the coding model match it [25].
- (med) Compare generated meshes with code-built models on one asset, checking faces and hands first, where MengTo reports code is weakest [59]. Check topology and Unity import yourselves; the items do not cover either.
- (low) Give Opus 5.6 and Astra 6.3 the same in-house task before choosing a default. The comparison in [30] is one person's opinion.
- (med) For XR concepts, prototype a physical object as a scene controller, based on the flashlight demo [10][39].
- (low) In client proposals, emphasise design decisions, subject expertise and support over build speed, in line with the differentiation argument [6][37].

Skip:
- The 30-minute agent post [2] and the 'steal this' agent post [49]: the visible text contains no method to evaluate.
- The Gemini quota reset in Antigravity [57], unless the team already uses it.
- Selling agent traces or codebases [31]: this is only an open question, and client code would raise ownership and confidentiality issues.

## Signals to Watch
- Whether MengTo releases playable builds, which would allow checks on performance and depth beyond video clips [18].
- Cost per finished prototype, with cache rate stated. Current figures are partial and self-reported [4][23].
- Whether a real market forms for agent traces and codebases, and on what terms [31].
- Whether the X versus YouTube gap (nearly 1.5M against 36k views) repeats for other creators. This is one video [14].

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | MengTo | ^5827 c422 | [I spent 3 days and 5 billion tokens on this Bloodborne-inspired isometric ARPG w](https://x.com/MengTo/status/2136478194568188283) |
| x | gregisenberg | ^2601 c229 | [how i build extraordinary ai agents in about 30 minutes: https://t.co/yO47d0jx2K](https://x.com/gregisenberg/status/2136834481025925190) |
| x | egeberkina | ^1214 c10 | [Marvel: Christmas Edition https://t.co/2z6uueQYHl](https://x.com/egeberkina/status/2136528331487191111) |
| x | MengTo | ^592 c57 | [Seriously, Opus 5.6 is a game designer's dream. This Fallout-inspired turn-based](https://x.com/MengTo/status/2136863849504788721) |
| x | levelsio | ^556 c59 | [Ah yes Trustpilot https://t.co/qjpEScN2LP](https://x.com/levelsio/status/2136854202232312271) |
| x | levelsio | ^417 c130 | [I think 50% of people don't get it When you spend months of something it's super](https://x.com/levelsio/status/2136884325358686636) |
| x | levelsio | ^411 c44 | [> the baseline position of trying to remove as many middlemen as possible would ](https://x.com/levelsio/status/2136859872591569346) |
| x | steipete | ^394 c9 | [@christiannonis unfortunate name choice. taken.](https://x.com/steipete/status/2136604466384355763) |
| x | AmirMushich | ^282 c30 | [Turned my table into a tactical shooter game level Shoot on iPhone, built with G](https://x.com/AmirMushich/status/2136932909579923839) |
| x | AmirMushich | ^277 c16 | [Used my $10 pocket flashlight to control 3D light on this scene with Astra 6.3 h](https://x.com/AmirMushich/status/2136602431362576801) |
| x | egeberkina | ^270 c2 | [Adrenaline https://t.co/IKc2v0pDxK](https://x.com/egeberkina/status/2136798818356097445) |
| x | eptwts | ^229 c8 | [hard to be pessimistic right now... yes the world is changing, but that's the go](https://x.com/eptwts/status/2136910167312638461) |
| x | levelsio | ^200 c58 | [Anyone coming from Europe to Bangkok and want to bring some Brazil coffee beans ](https://x.com/levelsio/status/2136843330562707460) |
| x | EXM7777 | ^188 c21 | [this got nearly 1.5M views on X the exact same video got 36k views on youtube](https://x.com/EXM7777/status/2136498220339761478) |
| x | eptwts | ^161 c14 | [claude is the european union of AI models](https://x.com/eptwts/status/2136942337406439874) |
| x | AmirMushich | ^144 c10 | [Astra 6.3 is cooking with simple physics https://t.co/r04sRBGofr](https://x.com/AmirMushich/status/2136556567994458260) |
| x | egeberkina | ^116 c1 | [Posthuman https://t.co/ZAzvn7ALUZ](https://x.com/egeberkina/status/2136918480259604759) |
| x | MengTo | ^116 c11 | [whoa, this blew up. i want to clarify that the games i shared are in active dev ](https://x.com/MengTo/status/2136516455328096272) |
| x | levelsio | ^107 c0 | [@Jorgey_x Nope it's a complete LARP :D But funny](https://x.com/levelsio/status/2136884106499953125) |
| x | eptwts | ^86 c8 | [the biggest advantage lean teams have over massive corps is not getting stuck in](https://x.com/eptwts/status/2136951481098293544) |
| x | 0xROAS | ^76 c9 | [if you want to be relatable in 2027, start learning agentic video. this is proba](https://x.com/0xROAS/status/2136855993204048322) |
| x | levelsio | ^68 c34 | [Added skifree.exe to https://t.co/dtJMEt5njn but with a machine gun ⛷️💨🌲🌲🐾👹💨 Eve](https://x.com/levelsio/status/2136856156303917226) |
| x | MengTo | ^62 c13 | [@reggiescold $2,840 in token usage considering that 95% is cache.](https://x.com/MengTo/status/2136487708373700713) |
| x | levelsio | ^59 c1 | [@CrookedDe_light I mean 2x as good as OpenAI and Anthropic!](https://x.com/levelsio/status/2136855284362686501) |
| x | MengTo | ^56 c3 | [@NickDoesDesign You can prompt to “use Muse Video 2 for animation refs”. It gene](https://x.com/MengTo/status/2136483730663588270) |
| x | levelsio | ^55 c2 | [@frederickjames Thailand my brother Come to Thailand](https://x.com/levelsio/status/2136836717302673542) |
| x | MengTo | ^46 c1 | [@giacomomasseron this one required quite a bit of art direction. for example, i ](https://x.com/MengTo/status/2136482079135383818) |
| x | jackfriks | ^37 c13 | [i think world of warcraft cured my phone and social media addiction but uhhhhhhh](https://x.com/jackfriks/status/2136976901025796298) |
| x | levelsio | ^37 c25 | [🧍Added ragdoll phyics!! @ https://t.co/dtJMEt5njn https://t.co/OyOfsbRlG2](https://x.com/levelsio/status/2136905280894185643) |
| x | MengTo | ^36 c0 | [@likeuilab They seem to have distinct styles for 3d and design. Astra is more ge](https://x.com/MengTo/status/2136481174675685725) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@MengTo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 5827 · 💬 422</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/MengTo/status/2136478194568188283">View @MengTo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I spent 3 days and 5 billion tokens on this Bloodborne-inspired isometric ARPG with Opus 5.6. It's incredible at character animations, gameplay and motion design. I used Seedream 5.0 Pro for concepts,”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Designer Meng To says he built a Bloodborne-inspired isometric ARPG with Opus 5.6 in 3 days on 5 billion tokens, using other AI tools for concept art, animation references and 3D models.</dd>
      <dt>Why interesting</dt>
      <dd>It shows a game pipeline with a separate AI tool per task and gives a token figure for judging cost. The quality claims are the author's own assessment.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Have the Unity team trial this tool split on one animated character with a fixed token budget, then check the result inside Unity.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/MengTo/status/2136478194568188283" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@gregisenberg</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2601 · 💬 229</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/gregisenberg/status/2136834481025925190">View @gregisenberg on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“how i build extraordinary ai agents in about 30 minutes: https://t.co/yO47d0jx2K”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Greg Isenberg shared a link said to show how he builds AI agents in about 30 minutes; the post text itself names no tools, steps, or results.</dd>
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
    <span class="ndf-author">@egeberkina</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1214 · 💬 10</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/egeberkina/status/2136528331487191111">View @egeberkina on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Marvel: Christmas Edition https://t.co/2z6uueQYHl”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@egeberkina shared a link titled &quot;Marvel: Christmas Edition&quot; with 1,214 likes; the post text names no tool, prompt, or method behind it.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/egeberkina/status/2136528331487191111" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@MengTo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 592 · 💬 57</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/MengTo/status/2136863849504788721">View @MengTo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Seriously, Opus 5.6 is a game designer's dream. This Fallout-inspired turn-based game was made after 4 days and 9 billion tokens. 99% cache. Tripo3D for models, Muse Video 2 for vfx. https://t.co/IoA3”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Designer Meng To reports building a Fallout-inspired turn-based game with Opus 5.6 in 4 days, using 9 billion tokens (99% cached), Tripo3D for 3D models and Muse Video 2 for VFX.</dd>
      <dt>Why interesting</dt>
      <dd>It gives a game team one concrete data point on time, token volume and tool mix for an AI-built prototype, though the post states no cost and shares no method.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Have the Unity team time-box a small turn-based prototype with an AI coding agent and Tripo3D models, logging hours, tokens, cache rate and cost.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/MengTo/status/2136863849504788721" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 556 · 💬 59</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2136854202232312271">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Ah yes Trustpilot https://t.co/qjpEScN2LP”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Indie maker @levelsio posted a sarcastic remark about the review site Trustpilot with a link; the linked content is not included, so no specific event or claim can be confirmed.</dd>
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
    <span class="ndf-engagement">♥ 417 · 💬 130</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2136884325358686636">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I think 50% of people don't get it When you spend months of something it's super fun and you learn a lot When you spend $1000 &quot;make this thing&quot; there is little to no differentiation with the other guy”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Indie maker @levelsio argues that months spent building teach a lot, while paying $1000 in AI tokens to &quot;make this thing&quot; gives little edge over anyone else who spends the same.</dd>
      <dt>Why interesting</dt>
      <dd>Output that anyone can buy with the same token budget is easy to copy, so a small team's edge has to come from its own knowledge, taste and time spent on the problem.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">At project kickoff, name the parts that set the product apart and keep the team hands-on there, using AI generation mainly for routine work.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2136884325358686636" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 411 · 💬 44</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2136859872591569346">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“&gt; the baseline position of trying to remove as many middlemen as possible would result in millions of families, parents, being put out of work. It's always been like that through out history: In 1498,”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A post from indie maker @levelsio frames job loss from cutting middlemen as a historical pattern, citing Vasco da Gama's 1498 sea route to India for spices it says were 25x cheaper.</dd>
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
    <span class="ndf-author">@steipete</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 394 · 💬 9</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/steipete/status/2136604466384355763">View @steipete on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“@christiannonis unfortunate name choice. taken.”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer Peter Steinberger (@steipete) replies to @christiannonis that a chosen name is already taken; the post does not say which name or product it refers to.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/steipete/status/2136604466384355763" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
