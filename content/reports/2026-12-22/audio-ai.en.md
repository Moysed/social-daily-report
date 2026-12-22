---
type: social-topic-report
date: '2026-12-22'
topic: audio-ai
lang: en
pair: audio-ai.th.md
generated_at: '2026-12-22T15:29:14+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 3
salience: 0.3
sentiment: neutral
confidence: 0.5
tags:
- audio-ai
- text-to-speech
- speech-to-text
- deepgram
- vercel-ai-gateway
- voice-agents
thumbnail: https://pbs.twimg.com/media/HaFpwZ9boAA0Yzb.jpg
---

# Audio AI — 2026-12-22

## TL;DR
- Five Deepgram models are now on Vercel's AI Gateway: Nova-3, Nova-3 Medical, Flux STT, Aura-2 and Flux TTS [1][2].
- The set covers recorded and real-time speech-to-text, live transcription with turn detection, and text-to-speech for replies [1][2].
- None of the items mention Thai support, latency figures, pricing or commercial license terms, so suitability for Thai narration is unproven [1][2].
- There is no news today on voice cloning or music generation. The third item is an AssemblyAI ice cream truck promotion with no technical content [3].

## What happened
Deepgram and Vercel announced that Deepgram audio models are available through Vercel's AI Gateway [1][2]. Deepgram describes Nova-3 as its model for accurate transcription, Nova-3 Medical as the clinical version, Flux STT as the model for knowing when to respond in a conversation, and Aura-2 and Flux TTS as the speech output models [2]. The Vercel post lists recorded and real-time speech-to-text and live transcription with turn detection [1].

The only other item is an AssemblyAI post about giving out ice cream during SF Tech Week, which has no product information [3].

## Why it matters (reasoning)
This is a distribution change, not evidence of a quality improvement. The announcement concerns where the models can be accessed, and neither post gives benchmarks [1][2]. For teams already using AI Gateway, the likely benefit is less integration work, because speech input and output can sit behind the same gateway as their other model calls [1].

The lineup is aimed at conversational voice agents: transcription, turn detection, then a spoken reply [2]. That fits interactive tutors or spoken NPC dialogue better than pre-rendered narration, where turn detection adds nothing. Both substantive items come from the vendors themselves and engagement is low (scores of 21 and 3), so there is no independent validation here [1][2].

## Possibility
Likely: web teams already on AI Gateway will prototype voice features with these models, since transcription, turn detection and speech output are now available in one place [1][2]. Plausible: other speech vendors will seek similar gateway listings, though no item reports this and it is an inference from the Deepgram listing [1]. Unlikely on current evidence: this listing alone settles Thai narration or character voice needs, because neither post mentions Thai or voice cloning [1][2].

## Org applicability — NDF DEV
1. Check Deepgram's documentation for Thai support in Nova-3, Flux STT, Aura-2 and Flux TTS before writing any code; stop there for Thai products if it is missing (effort: low) [2].
2. If a web or e-learning project needs English voice interaction, build a small speech-in, speech-out prototype through AI Gateway and measure round-trip latency from Chiang Mai (effort: med) [1].
3. Before shipping generated audio in a game or course, confirm commercial use, redistribution and caching terms with both Deepgram and Vercel, since the posts state none (effort: low) [1][2].

Skip: Nova-3 Medical, unless a healthcare client requires it [2]; replacing any existing narration workflow on the basis of this announcement, which includes no quality data [1][2]; the AssemblyAI post [3].

## Signals to Watch
- Published language lists for Aura-2 and Flux TTS, specifically whether Thai is included [2].
- Gateway pricing and measured latency for real-time transcription and speech output, both absent from the posts [1].
- Independent tests of Flux STT turn detection, which is currently only a vendor claim [2].

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | DeepgramAI | ^21 c1 | [RT @vercel_dev: Audio models from @DeepgramAI are now available on AI Gateway, s](https://x.com/DeepgramAI/status/2135134104761008360) |
| x | DeepgramAI | ^3 c1 | [▲ Five Deepgram models just joined @vercel's AI Gateway. Nova-3 for accurate tra](https://x.com/DeepgramAI/status/2135106360857735437) |
| x | AssemblyAI | ^3 c0 | [We drove an ice cream truck around San Francisco for SF Tech Week. Jackson Squar](https://x.com/AssemblyAI/status/2135050999983157353) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@DeepgramAI</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 21 · 💬 1</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/DeepgramAI/status/2135134104761008360">View @DeepgramAI on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @vercel_dev: Audio models from @DeepgramAI are now available on AI Gateway, spanning Nova-3, Flux, and Aura-2. • Speech-to-text, recorded and real-time • Live transcription with turn detection • Te”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Vercel announced that Deepgram's Nova-3, Flux and Aura-2 audio models are now on AI Gateway, covering speech-to-text, live transcription with turn detection and text-to-speech.</dd>
      <dt>Why interesting</dt>
      <dd>A team already on AI Gateway can add voice input, narration or voice agents to web and e-learning apps through the same gateway.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Run a short speech-to-text and text-to-speech test through AI Gateway, checking first that the models support the languages the studio needs, especially Thai.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/DeepgramAI/status/2135134104761008360" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
