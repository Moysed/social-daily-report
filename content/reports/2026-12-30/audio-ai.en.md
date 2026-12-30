---
type: social-topic-report
date: '2026-12-30'
topic: audio-ai
lang: en
pair: audio-ai.th.md
generated_at: '2026-12-30T15:34:07+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 25
salience: 0.42
sentiment: mixed
confidence: 0.45
tags:
- audio-ai
- music-generation
- suno
- licensing
- text-to-speech
- on-device
thumbnail: https://pbs.twimg.com/amplify_video_thumb/2137908461904031744/img/qBfgUUcoM9bHpCK_.jpg
---

# Audio AI — 2026-12-30

## TL;DR
- Songwriter Mark Grissom, who made 400 songs with Suno, is reportedly suing Suno, YouTube, Apple, TIDAL and the RIAA for $180 million, arguing that the "AI-generated" label erases his human contribution [2].
- Suno launched Liner Notes, an unlisted link showing how a song was made, which creators can share with a distributor, collaborator or streaming service; Suno adds the labels automatically [12].
- A Suno user complains that the watermarks Suno places on tracks now appear to be used against creators [11].
- Deepgram will show speech-to-text and text-to-speech running locally on AMD Ryzen AI PCs at CES, with no cloud round trip [24].
- No item gives Thai TTS quality, voice-cloning terms, latency figures or commercial licence text, so today's feed supports no vendor choice.

## What happened
Music provenance dominated the relevant items. A post reports that Mark Grissom is suing Suno, YouTube, Apple, TIDAL and the RIAA for $180 million over "AI-generated" labelling of his music [2]. Suno released Liner Notes, a shareable unlisted link documenting how a song was made, with labels added automatically [12]. One user objected that Suno's watermarks appear to be used against creators [11], and another reported backlash after using Suno only to master songs he had performed himself [15]. Separately, a research project called PMA gave DeepSeek-V4.1-Flash-1214 access to 24 music production tools and compared it with dedicated music generators, without the model hearing its output [5].

On the speech side, Deepgram announced a CES demo of on-device speech-to-text and text-to-speech on AMD Ryzen AI PCs [24]. AssemblyAI updated its Dictation API with smarter formatting and live text [18], and its 2026 recap lists new speech-to-text and text-to-speech models [22]. All items are X posts, several of them truncated; none links to a court filing, licence document or benchmark in the text supplied.

## Why it matters (reasoning)
The music items point to disclosure as a practical risk alongside copyright. If generated tracks carry watermarks [11] and labels are attached automatically [12], a studio should assume that AI origin may be detectable after delivery. That affects client contracts, store submissions and video uploads, where an undisclosed AI track could cause a dispute. The mastering complaint [15] suggests that audiences may not distinguish light AI assistance from full generation, although it is one person's account.

Liner Notes [12] looks like a response to demand for provenance records, but the post does not show that any distributor or platform accepts it as proof. It also documents process, which is different from granting commercial rights.

For speech, local TTS [24] would remove network delay and dependence on connectivity, both relevant to in-game voice and offline classrooms. The post covers AMD Ryzen AI PCs only, and says nothing about Thai, mobile or standalone XR headsets.

## Possibility
Likely: more provenance and labelling features around generated music, since Suno has already shipped one [12] and labelling is now the subject of a reported lawsuit [2]. Plausible: on-device TTS becomes an option for Windows games and kiosks, given Deepgram's AMD demo [24]; language coverage and licensing are unknown. Plausible: tool-using language models become an alternative route to editable music, based on PMA [5], but the post excerpt gives no results to judge quality. Unlikely: the Grissom case settles labelling rules soon, because it names several large defendants and the only evidence here is a social post [2].

## Org applicability — NDF DEV
1. Keep a provenance record for every AI-assisted audio asset: tool, plan, date, prompt, human edits and licence terms at time of generation. Effort: low [2][12].
2. Add an AI-audio disclosure line to client contracts and delivery notes for games and e-learning. Effort: low [11][12].
3. Before shipping any Suno track, read the current commercial terms for the plan in use and test Liner Notes on one internal track. Effort: low [12].
4. Review Deepgram's CES material for Thai support, supported hardware and redistribution terms; prototype in a Windows Unity build only if those check out. Effort: low to review, med to prototype [24].
5. If a project needs voice input, trial the AssemblyAI Dictation API with Thai and mixed Thai/English speech; the post does not confirm Thai support. Effort: med [18].

Skip: the "free alternatives" thread that includes ElevenLabs and Suno, since the excerpt gives no licence information [13]; PMA for production work, as it is presented as research [5]; and celebrity or fan Suno posts [4][16][17]. Do not choose a Thai narration or voice-cloning vendor from today's items.

## Signals to Watch
- Court filings or defendant responses that confirm the claims in the reported $180 million Grissom suit [2].
- Whether distributors or streaming services formally accept Suno Liner Notes as provenance evidence [12].
- Language list, hardware requirements and licence terms for Deepgram's on-device TTS around CES [24].
- Published audio samples or evaluation results from the PMA project [5].

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | 0xclayo | ^324 c2 | [My Opus 5.6 makes 3D that doesn't look like AI, these 20 GitHub repos are why th](https://x.com/0xclayo/status/2137911575109341428) |
| x | PostHuman_Swarm | ^276 c59 | [🚨 HE MADE 400 SONGS USING SUNO. NOW HE'S SUING SUNO FOR $180 MILLION. along with](https://x.com/PostHuman_Swarm/status/2138002364057444407) |
| x | reflectivepain | ^148 c2 | [i saw so many leaked demos and songs on the tl these past two days, did suno ai ](https://x.com/reflectivepain/status/2137928807743107195) |
| x | nojumper | ^123 c19 | [DJ Akademiks reacts to Lil Baby allegedly using ChatGPT and Suno AI during a stu](https://x.com/nojumper/status/2137942284218056842) |
| x | DidoofficialM | ^108 c9 | [DeepSeek just competed against dedicated AI music generators without ever hearin](https://x.com/DidoofficialM/status/2138022449237127384) |
| x | nicksaraev | ^69 c30 | [This is happening all over the world right now. Businesses you walk by daily—caf](https://x.com/nicksaraev/status/2137961593296367981) |
| x | josephflaherty | ^57 c8 | [I'm glad Whoop, Suno, Shield AI, Verkada, and Formabs didn't take this advice! I](https://x.com/josephflaherty/status/2138093372082684184) |
| x | HiaiUrei | ^56 c5 | [Good morning, everyone. Happy Wetnessday! 🌧️ Vespera: “I'm all wet... 🤭” Produce](https://x.com/HiaiUrei/status/2138049937527189656) |
| x | SpringPhoenix76 | ^53 c12 | [So, we lost our dogs last Saturday. Fred and Rufus. Our blind girl learned how t](https://x.com/SpringPhoenix76/status/2138252212555878515) |
| x | chineseLLM | ^53 c5 | [for christmas, i made my mom an AI music video with her favorite suno song. she ](https://x.com/chineseLLM/status/2137983623080943922) |
| x | luisvillcruz | ^52 c7 | [@suno You placed watermarks on our music, and now those watermarks appear to be ](https://x.com/luisvillcruz/status/2138014038831386641) |
| x | RedSpiceX | ^51 c11 | [Suno just launched Liner Notes: an unlisted link that shows how a song was made.](https://x.com/RedSpiceX/status/2138047849145536701) |
| x | dexyxbt | ^51 c24 | [stop paying for software/apps you can replace for free found 10 free alternative](https://x.com/dexyxbt/status/2137895611009810903) |
| x | Daniel_Farinax | ^47 c7 | [Okay pay attention 🚨🚨🚨 This is probably the most epic thing I've built with AI, ](https://x.com/Daniel_Farinax/status/2137970411786903682) |
| x | BFrankzetta | ^41 c9 | [It won't matter. I used Suno just for mastering some old songs of mine, songs wh](https://x.com/BFrankzetta/status/2138105516517732521) |
| x | HiaiUrei | ^38 c5 | [666 FOLLOWERS! 😈🌹 The ritual is complete. Welcome to the cult of coffee, music, ](https://x.com/HiaiUrei/status/2138148760123257323) |
| x | HiaiUrei | ^35 c8 | [Good night, everyone. 🌙 Behind the five voices of HiaiUrei, there are two minds ](https://x.com/HiaiUrei/status/2137883025438580886) |
| x | AssemblyAI | ^34 c19 | [⚡ Today we're releasing an update to the Dictation API with smarter formatting, ](https://x.com/AssemblyAI/status/2138039881418916184) |
| x | triptitips | ^32 c3 | [50 AI tools that will save you hundreds of hours in 2026. 1. Claude — Solve any ](https://x.com/triptitips/status/2138233990272385142) |
| x | GrimfelOfficial | ^30 c1 | [@suno The future is hybrid, if you don't understand the optics of AI and how its](https://x.com/GrimfelOfficial/status/2137997786260099290) |
| x | AssemblyAI | ^17 c4 | [Build your first Voice AI Agent before 2027! 🚀 @iHarnoorSingh explains the diffe](https://x.com/AssemblyAI/status/2138079983348429269) |
| x | AssemblyAI | ^16 c2 | [Everything we launched in 2026, in 98 seconds. New speech-to-text and text-to-sp](https://x.com/AssemblyAI/status/2138022198686208123) |
| x | DeepgramAI | ^6 c2 | [Track 11 goes out to anyone who’s wired STT, an LLM, and TTS together at 2:00 AM](https://x.com/DeepgramAI/status/2137976707344666862) |
| x | DeepgramAI | ^2 c0 | [Voice AI usually means a round trip to the cloud. At @CES, our speech models ski](https://x.com/DeepgramAI/status/2137650326974947463) |
| x | AssemblyAI | ^0 c0 | [Everything we shipped this year: https://t.co/zI296Tbf2E](https://x.com/AssemblyAI/status/2138022199768265210) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@0xclayo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 324 · 💬 2</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/0xclayo/status/2137911575109341428">View @0xclayo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“My Opus 5.6 makes 3D that doesn't look like AI, these 20 GitHub repos are why this is a f*cking goldmine for everyone making 3D with Claude 400K+ GitHub stars and all 20 are free: models, light, motio”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>X user @0xclayo lists free GitHub repos for making 3D with Claude, including Blender MCP, Infinigen and TRELLIS.2; the post claims 20, but the supplied text cuts off at the ninth.</dd>
      <dt>Why interesting</dt>
      <dd>Blender MCP (Claude builds scenes in Blender) and TRELLIS.2 (photo to 3D object) are candidates for faster prop prototyping in game and XR work.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Have the Unity team test Blender MCP on one prop, then check mesh quality, poly count and license before using the output in a project.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/0xclayo/status/2137911575109341428" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@PostHuman_Swarm</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 276 · 💬 59</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/PostHuman_Swarm/status/2138002364057444407">View @PostHuman_Swarm on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“🚨 HE MADE 400 SONGS USING SUNO. NOW HE'S SUING SUNO FOR $180 MILLION. along with YouTube, Apple, TIDAL and the RIAA! songwriter Mark Grissom argues that labeling his music “AI-generated” erases his hu”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A post says songwriter Mark Grissom, who made 400 songs with Suno, is suing Suno, YouTube, Apple, TIDAL and the RIAA for $180M, arguing an &quot;AI-generated&quot; label erases his human contribution.</dd>
      <dt>Why interesting</dt>
      <dd>Teams shipping AI-assisted audio face an open question on labeling human work versus AI output; the post reports a claim in a pending case, not a ruling.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">When using AI audio in a project, the team can record who wrote the lyrics and composition and which parts a tool such as Suno generated.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/PostHuman_Swarm/status/2138002364057444407" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@reflectivepain</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 148 · 💬 2</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/reflectivepain/status/2137928807743107195">View @reflectivepain on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“i saw so many leaked demos and songs on the tl these past two days, did suno ai make a year end free trial deal or what?”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>An X user reports seeing many leaked demos and songs over two days and asks whether Suno, an AI music generator, ran a year-end free trial; the post confirms no offer.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/reflectivepain/status/2137928807743107195" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@nojumper</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 123 · 💬 19</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/nojumper/status/2137942284218056842">View @nojumper on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“DJ Akademiks reacts to Lil Baby allegedly using ChatGPT and Suno AI during a studio session to help create his song “Dead Fresh,” “They caught him.””</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Hip-hop commentator DJ Akademiks reacted to an allegation that rapper Lil Baby used ChatGPT and Suno AI, a music generator, in a studio session for his song “Dead Fresh”.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/nojumper/status/2137942284218056842" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@DidoofficialM</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 108 · 💬 9</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/DidoofficialM/status/2138022449237127384">View @DidoofficialM on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“DeepSeek just competed against dedicated AI music generators without ever hearing the music it created. A new research project called PMA gives DeepSeek-V4.1-Flash-1214 access to 24 music production t”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>PMA research lets DeepSeek-V4.1-Flash-1214 compose through 24 MCP music tools; over 20 prompts it beat ACE-Step 1.5 XL on two automated scores but trailed ACE Music V1 overall.</dd>
      <dt>Why interesting</dt>
      <dd>The output is an editable music project, so a team making game or e-learning audio could revise parts and mix instead of regenerating a finished waveform.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Skim the paper's MCP tool design as a reference for letting an LLM agent drive the studio's own creative tools and produce editable files.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/DidoofficialM/status/2138022449237127384" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@nicksaraev</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 69 · 💬 30</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/nicksaraev/status/2137961593296367981">View @nicksaraev on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“This is happening all over the world right now. Businesses you walk by daily—cafes, bakeries, &amp; sandwich shops—are being swallowed up by AI. Menus are full of ChatGPT images of food that doesn't exist”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>X user @nicksaraev says cafes, bakeries and sandwich shops are adopting AI content, such as ChatGPT images of nonexistent food and Suno music in lobbies; no data is given.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/nicksaraev/status/2137961593296367981" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@josephflaherty</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 57 · 💬 8</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/josephflaherty/status/2138093372082684184">View @josephflaherty on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I'm glad Whoop, Suno, Shield AI, Verkada, and Formabs didn't take this advice! If you're an entrepreneur in Boston, @fcollective is founder-aligned, fast-moving, has backed over two dozen $1B startups”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@josephflaherty promotes @fcollective, a Harvard Square investor, to Boston founders, saying it has backed over two dozen $1B startups; Suno is among the companies the post names.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/josephflaherty/status/2138093372082684184" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@HiaiUrei</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 56 · 💬 5</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/HiaiUrei/status/2138049937527189656">View @HiaiUrei on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Good morning, everyone. Happy Wetnessday! 🌧️ Vespera: “I'm all wet... 🤭” Producer-san: “Of course you are. You went out in the rain.” Vespera: “...You're no fun.” Take care, everyone, and don't catch ”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>An X user posted a &quot;Wetnessday&quot; morning greeting with a short roleplay between a character and a producer, tagged as AI art and Suno, with no technique, release or workflow detail.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/HiaiUrei/status/2138049937527189656" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
