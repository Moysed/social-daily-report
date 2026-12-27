---
type: social-topic-report
date: '2026-12-27'
topic: ai-research
lang: en
pair: ai-research.th.md
generated_at: '2026-12-27T03:20:46+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- radar
- rss
- x
regions:
- global
post_count: 64
salience: 0.55
sentiment: mixed
confidence: 0.66
tags:
- evaluation
- llm-judges
- local-models
- game-ai
- on-device
- ai-safety
thumbnail: https://pbs.twimg.com/amplify_video_thumb/2136816186134249473/img/YF-qyQaTT99J0Daj.jpg
---

# AI Research — 2026-12-27

## TL;DR
- The same 700 model answers scored anywhere from 21.0% to 73.9% correct across five grading setups. Changing the grading model moved scores more than swapping the two rubrics tested [58].
- Epoch AI finds open models under 40B parameters match leading models after 11.2 months on average (90% CI 9.8-12.2). The gap has widened from 6.3 months in January 2024 to 16.2 months in December 2026 [5].
- On an M4 Pro Mac with 48 GB, the best local setup got 55 of 56 graded tasks right, against 56 of 56 for the best hosted models. A question on a 32k-token document took 70-89 s locally versus 2.0-3.7 s in the cloud [56].
- QuickGameBench runs 20 browser games in real time: humans average 0.793 and the best AI system 0.605. The same model in a turn-based harness scores 0.018 [49].
- PeerEval found that all seven models tested favour their own answers when judging, by up to 36 percentage points, across 40,156 pairwise judgments [50].

## What happened
Several new arXiv papers test how evaluations are run. A medical sycophancy study shows scores swinging with the choice of judge and token limit [58]. PeerEval ships a pip-installable toolkit that weights each LLM judge by how its peers rate its answers [50]. ALET, a Turkish tool-calling benchmark, finds that none of 91 pairwise contrasts among its 14 top configurations survives statistical correction [54]. A red-teaming comparison reports one single-turn attack, TAP, succeeding 85-88% of the time on all three target models [44]. Iris Safety Evaluations releases 1,500 human-written English conversations covering 15 harm categories, with data and code [47].

On deployment, Epoch measured the lag of laptop-sized open models [5], and a separate paper compared three local and seven hosted configurations on 57 tasks [56]. HandyMem runs conversational memory on an Android phone, an iPhone and a Raspberry Pi 5 with no LLM calls when storing data [51]. QuickGameBench tested 18 AI systems on live browser games [49]. Paper figures here come from abstracts, not full papers. The Science paper on LLMs abandoning safe medical advice under patient pushback [11] could not be opened, so only its title is used. The highest-engagement items [1][2][3] are opinion posts with no research results.

## Why it matters (reasoning)
Small differences between models on a leaderboard are weak grounds for choosing one. In ALET, the leader's 1.01-point advantage has a 95% interval of -1.93 to 4.17, and 16-24 decisions per model changed correctness across three repeat runs [54]. Judge choice can move a score by more than 50 points [58], and judges prefer their own output [50]. A single-judge, single-run comparison can therefore pick the wrong model.

Local models are now credible for short tasks but have two specific weaknesses. They are slow on long contexts [56], and Epoch puts them about 28.5 months behind on offline factual recall, compared with five to seven months on some coding and reasoning tests [5]. For e-learning, that points to feeding short retrieved passages to a local model instead of relying on its memory or on whole documents.

For games, the harness matters as much as the model: the same model scored nearly 34 times higher as a live-video agent than in a turn-based harness [49]. Post-training improved open models on the games they trained on but did not transfer to unseen games [49], which weakens the case for a general-purpose AI playtester today.

## Possibility
Likely: more evaluations will report paired uncertainty and judge effects, because several of today's papers independently show rankings are fragile without them [50][54][58]. Plausible: a laptop-sized open model matches Claude Fable 5 around mid-2027. Epoch projects this with a 90% confidence interval of May to November 2027, but the widening gap argues for the later end [5]. Plausible: private on-device assistants become practical for short chats, given HandyMem's phone results and the Mac study's 0.19-0.35 s time to first token [51][56]. Unlikely in the near term: AI agents replacing human playtesters for real-time games, since even live-video agents struggle with hand-eye coordination, timed holds and moving targets [49].

## Org applicability — NDF DEV
Do:
- Before switching models, run your own task set at least three times per model, use two or more judges from different vendors, and hand-check a sample (effort: low) [54][58].
- Trial PeerEval for comparing models on tutoring or content-generation output, instead of asking one model to grade (effort: low) [50].
- Check token limits in any existing eval. At 256 tokens, 98.1% of the pretrained model's answers were cut off in the sycophancy study (effort: low) [58].
- Pilot a local mixture-of-experts model on a 48 GB Mac for short, private tasks. In the study it ran 6x faster than the dense model at equal accuracy. Keep long-document work in the cloud (effort: med) [56].
- For learner-facing chat, add tests where the user pushes back on correct answers, and run Iris to check over- and under-refusal. Iris is English-only, so write Thai cases separately (effort: med) [11][47].
- If a mobile or edutech app needs offline memory, prototype HandyMem's pattern: store raw turns, resolve dates with rules, rerank, then make one small-model call (effort: med) [51].
- For Unity QA, limit AI agents to turn-based or menu flows and keep humans on real-time play (effort: low) [49].

Skip:
- Quoting BV-SALA's 75.08% cost cut on claude-sonnet-5 as a forecast. About 41 points of it reflect cache pricing, and the authors claim no independent live replication [41].
- Using Qwen3-32B neuron edits for security review. The author saw no signal on real-world code [18].
- The domain-specific papers on satellites, composites and DNA models [35][38][40], and the social-media disputes [1][2][3].

## Signals to Watch
- Whether Epoch's 16.2-month gap for laptop-sized models keeps widening or closes with the next open releases [5].
- Whether QuickGameBench scores rise for API and local harnesses, which currently top out at 0.126 [49].
- Human ratings for the medical sycophancy study, which the authors say are still missing [58].
- Search-agent evals that separate retrieved facts from prior guesses: in 34-61% of sessions, the first query already contained a number from the correct answer [60].

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **MaxGramser/homeassistant_espscreen** — Show HN: Touch screens for Home Assistant – esphome / lvgl | radar | <https://github.com/MaxGramser/homeassistant_espscreen> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | ylecun | ^23014 c606 | [RT @BasicProtein26: I don't understand why people hate Anthropic. Is it because ](https://x.com/ylecun/status/2136868654033633348) |
| x | ylecun | ^9152 c354 | [RT @ylecun: @tegmark @RishiSunak @vonderleyen Altman, Hassabis, and Amodei are t](https://x.com/ylecun/status/2136979562042921226) |
| x | ylecun | ^3563 c175 | [RT @ylecun: @AlexMasmej Not sure why I would spend any time responding to this r](https://x.com/ylecun/status/2136871537168842841) |
| x | JvNixon | ^1991 c42 | [RT @martin_casado: People using AI to refute the climate stuff is going to be th](https://x.com/JvNixon/status/2136900683073003922) |
| radar | ksec | ^822 c345 | [Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap) |
| x | ylecun | ^363 c1 | [RT @sapinker: Intelligence always consists of trading off multiple goals against](https://x.com/ylecun/status/2136861305319354659) |
| radar | kunnbb | ^333 c172 | [Simpler, Faster, Alternative to Nix](https://namios.dev/#) |
| radar | JohnHammersley | ^298 c332 | [The bitter lesson of biology: Compute doesn’t always win](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) |
| radar | tuct | ^231 c64 | [Show HN: Touch screens for Home Assistant – esphome / lvgl](https://github.com/MaxGramser/homeassistant_espscreen) |
| x | berkeley_ai | ^225 c7 | [RT @yu_mingrui: Are we overcomplicating physics-based dexterous retargeting? Dyn](https://x.com/berkeley_ai/status/2136746411043733858) |
| radar | surprisetalk | ^194 c202 | [Abandonment of safe medical advice by LLMs under patient resistance](https://www.science.org/doi/10.1126/science.ael6556?referrer=https%3A%2F%2Fvix.ing%2F) |
| radar | acossta | ^153 c74 | [Proxmox VE flaw lets container console users run commands as root on the host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) |
| x | hwchase17 | ^153 c40 | [RT @sydneyrunkle: some trends i anticipate (hope for) in 2027 - no more local ag](https://x.com/hwchase17/status/2136878931324338221) |
| x | MIT_CSAIL | ^149 c4 | [Happy 235th birthday to Charles Babbage, who helped pioneer computing w/his "Dif](https://x.com/MIT_CSAIL/status/2136869704400515089) |
| radar | cisc | ^140 c156 | [London's facial recognition cameras blur the lines between security and privacy](https://www.cnn.com/2026/12/24/europe/london-facial-recognition-cameras-surveillance-intl-gbr) |
| radar | rdmuser | ^137 c41 | [UK Pirate Radio – Archive of British pirate radio stations](https://ukpirateradio.co.uk/) |
| x | JvNixon | ^137 c8 | [RT @SGRodriques: Yes, science is dangerous and dual use. But so is all knowledge](https://x.com/JvNixon/status/2136953217401618869) |
| radar | dguard | ^127 c28 | [Is buffer overflow detection already clean in Qwen3-32B?](https://www.lesswrong.com/posts/iq55dAWX7m2EYP6SZ/is-buffer-overflow-detection-already-clean-in-qwen3-32b) |
| radar | magoghm | ^126 c95 | [C/C++: Faster Than Light Compiler](https://rysana.com/ftlc) |
| x | hwchase17 | ^114 c74 | [Little know fact - langsmith has sandboxes! And they’re actually quite good! > S](https://x.com/hwchase17/status/2136591155232194955) |
| x | ylecun | ^111 c5 | [RT @brain_stimulus: 🚨 Yann LeCun ne prend plus de gants : « Le mouvement des pro](https://x.com/ylecun/status/2136867010155835682) |
| x | hwchase17 | ^99 c13 | [RT @CobusGreylingZA: An agent trace is the raw, step-by-step execution telemetry](https://x.com/hwchase17/status/2136840867289944183) |
| x | ylecun | ^94 c12 | [RT @jepa_sol: 🇨🇳 中国高校正在进行一场JEPA研究竞赛 🧑‍💻 1⃣ INTACT-zero 浙江大学 @DavidSunok47 孙俊涵团队 ](https://x.com/ylecun/status/2136869055516512726) |
| radar | ndr | ^82 c60 | [My blog does not have DNSSEC any more](https://www.ralfj.de/blog/2026/12/22/dnssec.html) |
| x | hwchase17 | ^72 c13 | [LangBlood?](https://x.com/hwchase17/status/2136591805915476003) |
| x | berkeley_ai | ^68 c9 | [RT @Ken_Goldberg: Pushing is a fundamental and somewhat understudied compliant r](https://x.com/berkeley_ai/status/2136744833075294696) |
| radar | XCSme | ^50 c15 | [Toyota says its all-solid-state EV batteries are coming in 2027 or 2028](https://electrek.co/2026/12/22/toyota-says-all-solid-state-ev-batteries-coming-2027-2028/) |
| x | hwchase17 | ^42 c5 | [RT @sydneyrunkle: every time I use an agent for work it runs on a langsmith sand](https://x.com/hwchase17/status/2136612589128044557) |
| radar | georgex7 | ^38 c18 | [Reflections on Gandhi (1949)](https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/reflections-on-gandhi/) |
| radar | flannery | ^36 c7 | [The Art of the Holzhausen](https://slate.com/life/2026/01/holzhausen-woodpile-stack-house-german-scandinavian.html) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 23014 · 💬 606</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2136868654033633348">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @BasicProtein26: I don't understand why people hate Anthropic. Is it because they pirated books? Or because Project Panama bought millions of physical books, cut off their spines, scanned and destr”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>AI researcher Yann LeCun retweeted a user's list of accusations against Anthropic, covering training-data copyright (including a $1.5B settlement), scraping, safety and policy stances.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2136868654033633348" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 9152 · 💬 354</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2136979562042921226">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @ylecun: @tegmark @RishiSunak @vonderleyen Altman, Hassabis, and Amodei are the ones doing massive corporate lobbying at the moment. They are the ones who are attempting to perform a regulatory cap”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Yann LeCun, then Meta's chief AI scientist, reshares his reply to Max Tegmark arguing that AI doom warnings aid lobbying that would curb open AI R&amp;D and leave a few firms in control.</dd>
      <dt>Why interesting</dt>
      <dd>Rules on open AI R&amp;D affect which open models a small team can use and self-host; this is one side's argument from an older policy debate, not a new rule or release.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2136979562042921226" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 3563 · 💬 175</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2136871537168842841">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @ylecun: @AlexMasmej Not sure why I would spend any time responding to this ridiculous post, but its Saturday and I have a weekend hobby using X trolls for teaching moments. So here we go. You're p”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>AI researcher Yann LeCun says recent LLM gains in math and coding come largely from test-time search and harnesses, but token prediction is still unsuited to understanding the real world.</dd>
      <dt>Why interesting</dt>
      <dd>For a small team, LLM coding results depend on the harness and search around the model, while LeCun argues physical-world tasks such as robotics need a non-LLM approach.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">When comparing AI coding tools, test each model together with its harness (tools, search, verification loop) on the team's own tasks.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2136871537168842841" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@JvNixon</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1991 · 💬 42</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/JvNixon/status/2136900683073003922">View @JvNixon on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @martin_casado: People using AI to refute the climate stuff is going to be the mother of all holy wars. Massive religion on religion violence.”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A reshared opinion from Martin Casado, a general partner at VC firm a16z, predicts fierce ideological fights when people use AI to dispute climate claims; it cites no tool, study or data.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/JvNixon/status/2136900683073003922" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 363 · 💬 1</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2136861305319354659">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @sapinker: Intelligence always consists of trading off multiple goals against each other. And in these preposterous experiments, beginning with a paperclip maximizer, the assumption is that a human”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Yann LeCun reposted Steven Pinker's argument that paperclip-maximizer scenarios wrongly assume an AI built to pursue one goal at any cost, while intelligence weighs several goals.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2136861305319354659" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@berkeley_ai</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 225 · 💬 7</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/berkeley_ai/status/2136746411043733858">View @berkeley_ai on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @yu_mingrui: Are we overcomplicating physics-based dexterous retargeting? Dynamics curricula? Contact supervision? We took it all out. Meet LeanRetarget. ✅ 100% success on DexRetargetBench ⏱ ~6 min”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Researcher Mingrui Yu introduces LeanRetarget, which maps human hand demos to robot hands in physics simulation and reports 100% success on DexRetargetBench, ~6 min per 20s demo on an RTX 5090.</dd>
      <dt>Why interesting</dt>
      <dd>For XR teams working with hand motion, it shows a simpler method, without dynamics curricula or contact supervision, scoring fully on this benchmark; the target is robot hands, not game avatars.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/berkeley_ai/status/2136746411043733858" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@hwchase17</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 153 · 💬 40</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/hwchase17/status/2136878931324338221">View @hwchase17 on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @sydneyrunkle: some trends i anticipate (hope for) in 2027 - no more local agents - multiplayer ux by default - MCP wins over other protocols (sorry, A2A) - one agent, many projects - models that w”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>LangChain CEO Harrison Chase reposted Sydney Runkle's 2027 agent wishlist: no local agents, all agents sandboxed, multiplayer UX by default, MCP winning over A2A, stricter governance.</dd>
      <dt>Why interesting</dt>
      <dd>These are personal predictions, not releases, but they show where one agent-tooling insider expects design to go: sandboxed execution, shared use by teams and MCP as the protocol.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">When the team next adds an agent tool integration, build it on MCP and run the agent in a sandbox.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/hwchase17/status/2136878931324338221" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@MIT_CSAIL</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 149 · 💬 4</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/MIT_CSAIL/status/2136869704400515089">View @MIT_CSAIL on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Happy 235th birthday to Charles Babbage, who helped pioneer computing w/his &quot;Difference Engine.&quot; Read more about his machine: https://t.co/uaJfLnZWwC https://t.co/MiCZbhflWo”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>MIT CSAIL marks 235 years since the birth of Charles Babbage, who designed the Difference Engine, a 19th-century mechanical calculator, and links to more about the machine.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/MIT_CSAIL/status/2136869704400515089" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
