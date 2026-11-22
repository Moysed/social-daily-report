---
type: social-topic-report
date: '2026-11-22'
topic: multimodal-ai
lang: en
pair: multimodal-ai.th.md
generated_at: '2026-11-22T15:21:34+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 19
salience: 0.45
sentiment: positive
confidence: 0.5
tags:
- image-generation
- webgpu
- video-generation
- talking-avatars
- mcp
- on-device-ai
thumbnail: https://pbs.twimg.com/amplify_video_thumb/2123807576345501696/img/fEMf_okW778GeTSb.jpg
---

# Multimodal AI — 2026-11-22

## TL;DR
- Jeveration is a new image model on Hugging Face. A frozen vision-language model produces a whole 512×512 image in one forward pass, reportedly in 78 ms [2]. A community demo runs it in real time in the browser on WebGPU on an M2 Pro [9].
- Kyutai's AURA turns voice-AI output into a lip-synced face video in real time on a single GPU. You can pick a preset face or upload your own [3].
- Seedance 2.5 Flash is now on Pika. It is built for batch runs, with clips of up to 30 s at 480p or 720p [7], and is available through Pika's web app and the Pika API Club [16][17].
- Luma's MCP integration now works inside ChatGPT and Claude, shown with a short film made through it [12].
- None of today's items covers 3D or asset generation. Several of the highest-scoring posts are commentary with no product news [1][4][5][15].

## What happened
Two technical releases stand out. Jeveration is a new image model that uses a frozen vision-language model to output a full 512×512 image in a single forward pass, reportedly in 78 ms [2]. It is now on Hugging Face, and a demo runs it in real time in the browser on WebGPU on an M2 Pro laptop [9]. Kyutai Labs released AURA, a demo that animates a chosen or uploaded face with lip-sync to a voice AI's speech, live, on one GPU [3]. The posts do not say whether AURA's weights or code are available.

On hosted video, Pika added Seedance 2.5 Flash. It targets high-volume work such as ad variants and batch runs, with clips of up to 30 s at 480p or 720p [7], and you can reach it through the Pika API Club [17]. Luma's MCP integration is now live in ChatGPT and Claude [12]. Runway's posts were mostly about robotics, with its Praxis-1 video model guiding a robot [10], and about internal engineering: agents created, reviewed and shipped 38% of Runway's PRs in October, up from 0.1% in June [11][13]. Runway's CEO also raised the risk Western companies take on when they build products on Chinese models [14].

## Why it matters (reasoning)
The useful technical signal is image generation fast enough to run on the user's device. If Jeveration's quality holds up beyond demos, one-pass 512 px generation in the browser [2][9] would let web or WebGL edutech apps produce visuals with no server GPU cost and no per-call API fee. That changes the cost model for interactive learning tools. 512 px is low for final game or XR textures, though, and no item gives quality benchmarks or licence terms. AURA [3] points to cheap, real-time talking avatars, which fits tutor or NPC characters in e-learning and VR. Until weights and licence are confirmed, it is a demo, not something to build on. On video, the market is moving toward low-cost batch tiers (Seedance 2.5 Flash at 480p/720p [7]) and toward access through agent tools via MCP [12]. That helps with storyboards and marketing drafts, not finished in-game assets. Runway's agent-PR numbers [13] are a self-reported figure from one company, not a benchmark. The geopolitical point [14] is opinion, but a studio that depends on any single hosted model has a supply risk.

## Possibility
Likely: more fast, few-step image models that run on WebGPU in the browser will appear on Hugging Face, because Jeveration shows the approach working on consumer hardware [2][9]. Plausible: real-time talking-head systems like AURA reach open weights or an API usable for avatar tutors within months, but nothing in the items confirms a release [3]. Likely: more video and image vendors ship MCP connectors so they can be driven from chat assistants, following Luma [12]. Unlikely in the near term: any of today's items yields game-ready 3D assets, because none covers 3D generation.

## Org applicability — NDF DEV
1) Test Jeveration's browser WebGPU demo on the team's lowest-spec target devices. Check output quality, VRAM and load time, and read the model licence on Hugging Face before considering it for edutech web apps (effort: low) [2][9]. 2) Watch Kyutai AURA as a possible talking-tutor or NPC face for e-learning and VR. Try the demo and check whether weights, licence and latency fit (effort: low) [3]. 3) For pitch videos, storyboards or marketing variants, compare Seedance 2.5 Flash on Pika at 480p/720p on cost per clip against current tools, through the API Club if batch runs are needed (effort: low) [7][17]. 4) If the team already drafts with Claude or ChatGPT, try Luma MCP for quick concept clips, not production footage (effort: low) [12]. Skip: the posts about AI and truth or plagiarism [1][4][5][15], the Inkling 2 Small LLM post (text model, off-topic) [6], Runway robotics [10], and the Stability AI song contest [18]. Keep a backup vendor for any hosted video model the team relies on [14].

## Signals to Watch
- Independent quality and licence checks of Jeveration beyond the 78 ms speed claim [2][9]
- Whether Kyutai publishes AURA weights or an API [3]
- Pricing and rate limits for Seedance 2.5 Flash through the Pika API Club [7][17]
- More generative-media vendors adding MCP connectors [12]

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | c_valenzuelab | ^9981 c135 | [RT @tomieinlove: AI is just a plagiarism machine. The proof for the Riemann Hypo](https://x.com/c_valenzuelab/status/2124154227417047360) |
| x | multimodalart | ^365 c8 | [RT @carol00892: Jeveration: a model that generates a 512 × 512 image in just 78 ](https://x.com/multimodalart/status/2123983229552111660) |
| x | multimodalart | ^326 c48 | [RT @kyutai_labs: Meet AURA a face for your voice AI. In real time. On a single G](https://x.com/multimodalart/status/2123822553366208809) |
| x | c_valenzuelab | ^323 c35 | [We need to internalize that we have entered an era where things don't have to be](https://x.com/c_valenzuelab/status/2124155989754892576) |
| x | c_valenzuelab | ^246 c14 | [RT @c_valenzuelab: 7 years of AI progress summarized in one sentence per year: 1](https://x.com/c_valenzuelab/status/2124142050467873111) |
| x | multimodalart | ^175 c5 | [From my initial tests, Inkling 2 Small (26B-A3B) is in spirit the Qwen3.8 35B-A3](https://x.com/multimodalart/status/2123900174325911740) |
| x | pika_labs | ^94 c40 | [Seedance 2.5 Flash is now on Pika. Built for the work where you need a lot of ta](https://x.com/pika_labs/status/2123838678271172693) |
| x | c_valenzuelab | ^65 c25 | [RT @nithinaray: we just published a piece on how we're building a software facto](https://x.com/c_valenzuelab/status/2123905940969652384) |
| x | multimodalart | ^61 c3 | [RT @linoy_tsaban: Realtime image generation running entirely in your browser on ](https://x.com/multimodalart/status/2123817327351431606) |
| x | c_valenzuelab | ^56 c15 | [RT @runwayml: What happens when you put a video model in control of a robot? In ](https://x.com/c_valenzuelab/status/2124128825696997816) |
| x | c_valenzuelab | ^54 c28 | [RT @runwayml: Since the start of October, agents have written nearly every pull ](https://x.com/c_valenzuelab/status/2123889829750640884) |
| x | LumaLabsAI | ^37 c21 | ["One Last Change." A short film by Ian Lihui Wang featuring increasingly unhinge](https://x.com/LumaLabsAI/status/2123852779366298045) |
| x | c_valenzuelab | ^34 c6 | [In October 38% of PRs in Runway were created, reviewed and shipped autonomously ](https://x.com/c_valenzuelab/status/2123953827883659403) |
| x | c_valenzuelab | ^26 c2 | [If geopolitical risk continues to increase, it will be interesting to see what h](https://x.com/c_valenzuelab/status/2123847535030837574) |
| x | c_valenzuelab | ^16 c2 | [This is probably how people felt when, after thousands of years of geocentrism, ](https://x.com/c_valenzuelab/status/2124259782068716012) |
| x | pika_labs | ^8 c2 | [Try it at Pika https://t.co/vOhWKW1yXc](https://x.com/pika_labs/status/2123838680628339077) |
| x | pika_labs | ^6 c0 | [Or through the Pika API Club https://t.co/f383fG4iJi](https://x.com/pika_labs/status/2123838683690475875) |
| x | StabilityAI | ^5 c0 | [RT @stableaudio: Some of our own are 2026 AI Song Contest finalists 🤘 Congrats @](https://x.com/StabilityAI/status/2123831111470006563) |
| x | LumaLabsAI | ^3 c0 | [🔗 Try it → https://t.co/CMeeMgsGig](https://x.com/LumaLabsAI/status/2123852782679842925) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@c_valenzuelab</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 9981 · 💬 135</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/c_valenzuelab/status/2124154227417047360">View @c_valenzuelab on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @tomieinlove: AI is just a plagiarism machine. The proof for the Riemann Hypothesis was already dormant in humanity’s gestalt metaconsciousness”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A repost of a joke claiming AI is a plagiarism machine and that a Riemann Hypothesis proof already existed in humanity's 'metaconsciousness'; it cites no tool, release, or result.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/c_valenzuelab/status/2124154227417047360" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@multimodalart</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 365 · 💬 8</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/multimodalart/status/2123983229552111660">View @multimodalart on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @carol00892: Jeveration: a model that generates a 512 × 512 image in just 78 ms! A frozen vision-language model returns a whole 512 px image as one decision, in a single forward pass. Jeveration: S”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A post shares Jeveration, a model where a frozen vision-language model outputs a full 512×512 image as a single decision in one forward pass, reported at 78 ms per image, with a demo link.</dd>
      <dt>Why interesting</dt>
      <dd>One-pass generation at 78 ms, if it holds up, is far faster than iterative diffusion sampling and would suit real-time image features on modest hardware.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Try the linked demo and check output quality and resolution limits before considering it for any in-app image generation.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/multimodalart/status/2123983229552111660" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@multimodalart</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 326 · 💬 48</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/multimodalart/status/2123822553366208809">View @multimodalart on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @kyutai_labs: Meet AURA a face for your voice AI. In real time. On a single GPU. Pick a face (or upload your own), start talking, and it answers with a lip-synced video generated live. Try the demo”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Kyutai Labs released AURA, an open-source system that turns a voice AI into a real-time lip-synced talking face, running live on a single GPU with a selectable or uploaded face.</dd>
      <dt>Why interesting</dt>
      <dd>A live talking avatar on one GPU puts face-driven voice agents within reach of small teams, for tutors, NPCs and XR guides, with no hosted video API.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Have one dev run the open-source demo on a studio GPU and measure latency and lip-sync quality for an e-learning tutor or NPC prototype.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/multimodalart/status/2123822553366208809" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@c_valenzuelab</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 323 · 💬 35</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/c_valenzuelab/status/2124155989754892576">View @c_valenzuelab on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“We need to internalize that we have entered an era where things don't have to be humanly comprehensible to be true. Truth doesn't depend on us at all.”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>An X post argues AI has reached a point where results can be true without humans being able to comprehend them, since truth does not depend on human understanding.</dd>
      <dt>Why interesting</dt>
      <dd>It is a general opinion with no tool, data, or technique attached, so a dev team gets no concrete takeaway from it.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/c_valenzuelab/status/2124155989754892576" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@c_valenzuelab</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 246 · 💬 14</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/c_valenzuelab/status/2124142050467873111">View @c_valenzuelab on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @c_valenzuelab: 7 years of AI progress summarized in one sentence per year: 1. It's not going to work. 2. OK, it kind of works, but it's not good. 3. Yeah, it's getting better, but it can't do this”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A post from an AI founder (an RT of his own thread) lists seven years of AI progress as a repeating pattern: skeptics move from 'it won't work' to 'it works, I always said so'.</dd>
      <dt>Why interesting</dt>
      <dd>It is a humorous opinion with no tool, release, or data; the only takeaway is that 'it can't do X' judgments about AI go stale quickly.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/c_valenzuelab/status/2124142050467873111" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@multimodalart</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 175 · 💬 5</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/multimodalart/status/2123900174325911740">View @multimodalart on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“From my initial tests, Inkling 2 Small (26B-A3B) is in spirit the Qwen3.8 35B-A3B that we never got jaggedly close to Qwen3.8 27B (better in some things and worse in others), while way faster as an Mo”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A multimodal-art researcher's first tests of Inkling 2 Small (26B-A3B MoE, a looped transformer) show quality near Qwen3.8 27B dense, better on some tasks and worse on others, but faster.</dd>
      <dt>Why interesting</dt>
      <dd>A 3B-active MoE matching a 27B dense model on quality means cheaper, faster local inference for a small team, and looped transformers are a new architecture to watch.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/multimodalart/status/2123900174325911740" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@pika_labs</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 94 · 💬 40</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/pika_labs/status/2123838678271172693">View @pika_labs on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Seedance 2.5 Flash is now on Pika. Built for the work where you need a lot of takes: ad creative, testing an idea ten different ways, batch runs. - Up to 30 seconds per video, in 480p or 720p. - Up to”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Pika added Seedance 2.5 Flash, a video model aimed at high-volume takes (ads, idea variants, batch runs): up to 30s clips at 480p/720p, with up to 10 image, 5 video and 5 audio references.</dd>
      <dt>Why interesting</dt>
      <dd>A cheaper, faster tier with multi-reference input (images, video, audio) makes it practical to prototype trailers, promo clips, or XR/e-learning intro videos without a dedicated video team.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Test it on one promo clip for an upcoming project using existing art and audio as references, and compare output quality and cost against the current workflow.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/pika_labs/status/2123838678271172693" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@c_valenzuelab</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 65 · 💬 25</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/c_valenzuelab/status/2123905940969652384">View @c_valenzuelab on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @nithinaray: we just published a piece on how we're building a software factory. this year, it became clear that coding agents are only as effective as the systems around them. as agent output incr”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>An engineering team published how it built a 'software factory': agents handle CI fixes, PR approvals and proactive QA via computer use, because review, testing and coordination became the bottlenecks as agent output grew.</dd>
      <dt>Why interesting</dt>
      <dd>It shows coding agents only pay off when review, testing and CI are automated too; otherwise the human bottleneck just moves downstream.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Find where agent-written PRs wait longest in our workflow, then pilot an agent on one step, such as fixing CI failures.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/c_valenzuelab/status/2123905940969652384" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
