---
type: social-topic-report
date: '2026-12-22'
topic: ai-research
lang: en
pair: ai-research.th.md
generated_at: '2026-12-22T15:19:20+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- radar
- rss
- x
regions:
- global
post_count: 45
salience: 0.68
sentiment: mixed
confidence: 0.55
tags:
- model-evaluation
- open-weight-models
- coding-benchmarks
- model-pruning
- ai-security
- arxiv
thumbnail: https://pbs.twimg.com/amplify_video_thumb/2135071395302313985/img/wpWdCyW_CPfUH1U5.jpg
---

# AI Research — 2026-12-22

## TL;DR
- Kimi K3.2 Flash (Max) is reported as the new #1 open-weight model in Code Arena: WebDev, 70 points ahead of the #2 open-weight model and #5 overall, at a median cost of $0.30 per task [4].
- Artificial Analysis scores Kimi K3.2 Flash at 43 on its Intelligence Index, equal to Moonshot's own Kimi K3.1 Pro [5].
- Anthropic released Opus 5.6 and Sonnet 5.6 (1,326 comments) [6]. One developer reports Claude would not finish an XSS audit of his own site without 'Defense Access' [7], and Simon Willison's post title also raises whether Anthropic will let the models work for you [11].
- A post shared by Yann LeCun claims about 97% of MoE neurons were carved out of a 35B Qwen model with zero retraining. The item text is cut off before any retained-accuracy figures [1].
- DeskEval-Slides, a new arXiv benchmark, targets AI presentation generation with fine-grained, production-aligned evaluation. It is the listed paper closest to e-learning content work [30].

## What happened
Moonshot released Kimi K3.2 Flash [9]. Arena places the Max variant first among open-weight models in Code Arena: WebDev and fifth overall, at a median $0.30 per task [4]. Artificial Analysis gives it 43 on its Intelligence Index, level with Kimi K3.1 Pro [5]. Anthropic released Opus 5.6 and Sonnet 5.6 [6]; early discussion includes a complaint about a blocked XSS audit [7] and a Simon Willison post whose title questions access limits [11].

In research, a widely shared post claims a 35B Qwen MoE model can lose about 97% of its MoE neurons without retraining, framed as evidence of a small 'reasoning core' surrounded by memorized knowledge [1]. New arXiv listings include DeskEval-Slides for presentation generation [30], a cost and rollout framework for enterprise agents that compares 12 independently developed systems or approaches (the abstract is truncated) [38], and RIPPLE on unsupervised self-improvement of a language agent's weights [42]. Dawn Song's thread argues that releasing a patch now effectively releases an exploit, citing PHP2Shell [21].

## Why it matters (reasoning)
The Kimi result matters because two separate evaluators point the same way: a web development arena [4] and a composite index [5]. A Flash-tier model matching the same vendor's earlier Pro tier [5] suggests that routine web coding may not need the most expensive model. The limits are real: arena rankings generally reflect preference on short tasks, not maintainability or performance in an existing codebase, and the $0.30 median says nothing about costly outliers [4].

The Claude 5.6 discussion shows that capability scores miss a practical variable: whether the model will complete the task. If legitimate security work can be refused or gated [7][11], refusal rate belongs in model selection next to quality and cost. The evidence is one user report and one post title, so it does not establish how often this happens. It carries more weight alongside [21], because faster exploit development after a patch shortens the time teams have to audit and update.

The Qwen pruning claim would matter for local and on-device inference if it holds, since memory is the main constraint there. The available text does not show which tasks survived, what knowledge was lost, or whether real memory use fell [1]. It is a research lead, not a deployment option.

## Possibility
Likely: more teams trial Kimi K3.2 Flash for web coding, given its open-weight ranking and stated per-task cost [4][5]. Plausible: access tiers for security work become a normal part of choosing a model, based on the 'Defense Access' report [7] and Willison's framing [11]; the evidence is still thin. Plausible: heavy MoE pruning leads to small task-specific models that depend on retrieval for facts, if the 'reasoning core' claim is reproduced [1]. Unlikely in the near term: a 97%-pruned model replacing a full model for general production use, because the claim itself implies most memorized knowledge is removed [1].

## Org applicability — NDF DEV
1) Run Kimi K3.2 Flash against your current coding model on 10-15 real tickets from web projects. Record acceptance rate, rework time, and both median and worst-case cost. Effort: med [4][5].
2) Before switching to Opus 5.6 or Sonnet 5.6, run your existing prompts plus a few authorized security-review tasks and log refusals. Keep a second model or a conventional scanner available for audits. Effort: low [6][7][11].
3) Shorten the patch window for internet-facing PHP sites and dependencies, and confirm whether any client site is exposed to PHP2Shell. Effort: low to med [21].
4) If you generate slides or course decks with AI, read DeskEval-Slides and borrow its criteria for an internal review checklist. Check first whether code and data are published. Effort: low [30].
5) For on-device or local model work, read the full Qwen pruning source, but do not plan product work around it until accuracy and memory results are confirmed. Effort: low [1].
Skip: RIPPLE [42] and the point-trajectory world model [39], which are research-stage with no adoption evidence in these items; Diana [40], unless you fine-tune on private data; and the medical, materials, hardware and policy items [14][18][28][13][12].

## Signals to Watch
- Whether Kimi K3.2 Flash holds its WebDev position and $0.30 median cost as more votes and tasks accumulate [4].
- Independent replication of the 97% MoE pruning claim, with per-task accuracy and measured memory use [1].
- Clear Anthropic documentation on who qualifies for 'Defense Access' and which tasks it covers [7].
- Public code and data for DeskEval-Slides, which would decide whether it can be used as an internal test suite [30].

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | ylecun | ^8298 c287 | [RT @shonuudle: What if big AI models are mostly a giant memorized encyclopedia w](https://x.com/ylecun/status/2135375399425048885) |
| x | airesearchtools | ^5525 c711 | [RT @_mohansolo: Launching the Antigravity mobile app on both Android and iOS tod](https://x.com/airesearchtools/status/2135279110435782937) |
| radar | ubutler | ^2497 c697 | ["I can't give you that tokenizer"](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) |
| x | airesearch12 | ^1420 c77 | [RT @arena: Kimi K3.2 Flash (Max) by @Kimi_Moonshot will be the new #1 open-weigh](https://x.com/airesearch12/status/2135283300881010992) |
| x | airesearch12 | ^1397 c77 | [RT @ArtificialAnlys: Kimi K3.2 Flash matches Kimi K3.1 Pro’s score of 43 on the ](https://x.com/airesearch12/status/2135283540799492172) |
| radar | _hmj | ^1241 c1326 | [Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) |
| radar | hoodied | ^1202 c336 | [Claude won't finish an XSS audit on my own website without “Defense Access”](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) |
| radar | 0xbadcafebee | ^953 c463 | [DeepSeek prices may be causing Anthropic to influence government regulations](https://mutable.cc/blog/deepseek-is-crushing-anthropic/) |
| radar | tocariimaa | ^776 c146 | [Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash) |
| x | ylecun | ^613 c79 | [RT @rohanpaul_ai: Yann LeCun: human-level AI is still a few conceptual breakthro](https://x.com/ylecun/status/2135367796766781855) |
| radar | acossta | ^603 c96 | [Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you](https://simonwillison.net/2026/Dec/21/claude-5-6/) |
| x | ylecun | ^224 c4 | [RT @pentagoniac: As cofounder and chief architect of Project Tapestry, which at ](https://x.com/ylecun/status/2135177129834791274) |
| radar | n03dic0de3 | ^187 c93 | [Bosch launches official heat pump APIs for local and remote access](https://developer.bosch-homecomfortgroup.com/) |
| radar | thelastgallon | ^176 c43 | [A simple shot shows promise to reverse osteoarthritis within weeks](https://www.colorado.edu/today/2026/04/06/simple-shot-shows-promise-reverse-osteoarthritis-within-weeks) |
| radar | jgoyvaerts | ^144 c75 | [Linux on Apple Silicon M1-M6](https://aurorasilicon.org/) |
| x | berkeley_ai | ^127 c3 | [RT @talking_kim: Robots don’t need to sense like us. Beyond hearing sound, what ](https://x.com/berkeley_ai/status/2135246023199224130) |
| x | berkeley_ai | ^101 c2 | [RT @serinachang5: Excited to share that our lab has three papers accepted to #IC](https://x.com/berkeley_ai/status/2135248774406824374) |
| radar | Topfi | ^93 c11 | [Endometriosis: A Cancer-Like Phenomenon](https://www.intechopen.com/chapters/1241764) |
| x | ylecun | ^80 c1 | [@SenSchumer @SenWarren @SenAdamSchiff @SenatorCantwell https://t.co/Z5Wln7aTKf](https://x.com/ylecun/status/2135177192946422154) |
| x | berkeley_ai | ^78 c4 | [RT @yuezhouhu: Today we are releasing brickcad, an open-source LEGO CAD for agen](https://x.com/berkeley_ai/status/2135247605886288130) |
| x | berkeley_ai | ^54 c7 | [RT @dawnsongtweets: 1/3 🚨The release of a patch is now effectively the release o](https://x.com/berkeley_ai/status/2135248545695625480) |
| x | hwchase17 | ^28 c2 | [RT @Hrushikeshhhh: https://t.co/bHlnNO0bJg](https://x.com/hwchase17/status/2135366180131188939) |
| x | hwchase17 | ^26 c1 | [RT @CobusGreylingZA: raven-1: Trajectory Models, a New Model Class for Analysing](https://x.com/hwchase17/status/2135365511366291816) |
| x | hwchase17 | ^25 c10 | [Agent lake and Raven-1 A pairing better than pb&j](https://x.com/hwchase17/status/2135370396895715704) |
| x | PyTorch | ^23 c2 | [A new model puts new demands on frameworks, compilers, kernels, inference engine](https://x.com/PyTorch/status/2135284255076835534) |
| x | berkeley_ai | ^21 c0 | [RT @Ishan__Gaur: Join us in SF this Spring! So excited to be co-organizing with ](https://x.com/berkeley_ai/status/2135246646707712366) |
| x | berkeley_ai | ^20 c1 | [RT @2plus2make5: New paper: SAEarth! We create interpretable earth embeddings: v](https://x.com/berkeley_ai/status/2135244238753595506) |
| rss | Hengwei Luan, Ying Li, Hengtong Bu | ^0 c0 | [AI-resistance of materials science: the ch\^ateau fort in the AI era arXiv:2612.](https://arxiv.org/abs/2612.31364) |
| rss | Qichuan Yin, Linwei Xin | ^0 c0 | [Better Reviews, Busier Area Chairs: Why a Little Human Judgment Matters in AI-As](https://arxiv.org/abs/2612.31382) |
| rss | Jiaxin Hong, Jian Hu, Kehan Wang, Yanpei Guo, Xinhao Zhong, Qianyu Li, Mengxuan Wu, Chonghua Liao, Hao Tan, Yinsong Liu, Yunfei Wu, Ziheng Qin, Yuhang Jiang, Xuanlei Zhao, Haiyang Guo, Wanbo Zhang, Zichang Tan, Mingjia Shi, Jason Li, Zheng Zhu, Shangchen Zhou, Kaijing Chen, Mingcai Jiang, Xiao Xiao, Weijie Chen, Zihan Xu, Ke Li, Yongxiang Hua, Zhixiang Wei, Xin Li, Xing Sun, Junyuan Hong, Yixiao Chen, Qiang Lin, Huazhe Xu, Atlas Wang, Haoyu Cao, Ruicheng Feng, Kai Wang | ^0 c0 | [DeskEval-Slides: A Production-Aligned, Fine-Grained Benchmark for AI Presentatio](https://arxiv.org/abs/2612.31455) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 8298 · 💬 287</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2135375399425048885">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @shonuudle: What if big AI models are mostly a giant memorized encyclopedia wrapped around a tiny &quot;reasoning core&quot;? We carved out ~97% of the MoE neurons from a 35B Qwen model (with zero retraining”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A thread by @shonuudle, reposted by Yann LeCun, reports removing about 97% of MoE neurons from a 35B Qwen model without retraining, keeping those found to help reasoning.</dd>
      <dt>Why interesting</dt>
      <dd>Model pruning affects the cost of running LLMs on your own hardware, but this first of 6 posts gives no accuracy or speed results.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2135375399425048885" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@airesearchtools</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 5525 · 💬 711</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/airesearchtools/status/2135279110435782937">View @airesearchtools on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @_mohansolo: Launching the Antigravity mobile app on both Android and iOS today. It's been a pleasure to use for both managing remote agents and remote control. We know you've been waiting so pleas”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Varun Mohan announced that Antigravity, Google's agentic coding platform, now has Android and iOS apps for managing remote agents and remote control.</dd>
      <dt>Why interesting</dt>
      <dd>A small team can check on and steer coding agents from a phone, so long-running tasks do not wait until someone is back at the desk.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Have one developer try the app on a non-sensitive repo with a remote agent, and check permissions and code access before wider use.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/airesearchtools/status/2135279110435782937" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@airesearch12</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1420 · 💬 77</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/airesearch12/status/2135283300881010992">View @airesearch12 on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @arena: Kimi K3.2 Flash (Max) by @Kimi_Moonshot will be the new #1 open-weight model in the Code Arena: WebDev by +70 pts from the #2. Overall, it is #5! At a median cost of $0.30 per task, Kimi K3”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Arena reports Moonshot's Kimi K3.2 Flash (Max) will be the #1 open-weight model in Code Arena: WebDev, 70 pts ahead of #2 and #5 overall, at a median $0.30 per task.</dd>
      <dt>Why interesting</dt>
      <dd>Arena puts it on par with GPT-6.2 Astra (Max) at 94.5% lower cost per task, which matters for a small team paying for AI coding on web and game work (Gaming: #5).</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Run a few real web and game coding tasks on Kimi K3.2 Flash and the team's current model, then compare output quality and cost per task.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/airesearch12/status/2135283300881010992" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@airesearch12</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1397 · 💬 77</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/airesearch12/status/2135283540799492172">View @airesearch12 on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @ArtificialAnlys: Kimi K3.2 Flash matches Kimi K3.1 Pro’s score of 43 on the Artificial Analysis Intelligence Index @Kimi_Moonshot 's Kimi K3.2 Flash is similar in Intelligence level as MiniMax-M4 ”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Artificial Analysis scores Moonshot's Kimi K3.2 Flash at 43 on its Intelligence Index, level with Kimi K3.1 Pro, but it uses 277K output tokens per task, 3.4x as many.</dd>
      <dt>Why interesting</dt>
      <dd>A Flash-tier name does not guarantee low usage: heavy output can raise cost and wait time in agent or coding work, even when the benchmark score matches a Pro model.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">When the team compares models, record output tokens, cost and time per task on its own sample tasks alongside benchmark scores.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/airesearch12/status/2135283540799492172" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 613 · 💬 79</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2135367796766781855">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @rohanpaul_ai: Yann LeCun: human-level AI is still a few conceptual breakthroughs away, and Silicon Valley has a financial reason to say otherwise. &quot;There is no question that machines will eventual”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Meta's former chief AI scientist Yann LeCun says human-level AI needs a few more conceptual breakthroughs, is not arriving within 5 years, and that IPO incentives drive Silicon Valley's claims.</dd>
      <dt>Why interesting</dt>
      <dd>A leading AI researcher's timeline gives a small team a reason to plan around what current models do today, not around promised human-level AI.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">When planning AI features, the team scopes them to what current models can be tested to do.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2135367796766781855" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 224 · 💬 4</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2135177129834791274">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @pentagoniac: As cofounder and chief architect of Project Tapestry, which at its core is about the democratization of intelligence, I strongly endorse this message from @ylecun. @SenWarren and @Sen”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Yann LeCun reposted Project Tapestry's cofounder, who backs a LeCun message and urges Senators Warren and Schumer to act against opponents of &quot;intelligence democracy&quot;.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2135177129834791274" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@berkeley_ai</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 127 · 💬 3</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/berkeley_ai/status/2135246023199224130">View @berkeley_ai on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @talking_kim: Robots don’t need to sense like us. Beyond hearing sound, what if they could “see” sound? Introducing Acoustic-Video Robot Perception: it reveals evolving contact remotely, like a cam”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Berkeley AI reposted @talking_kim's research on Acoustic-Video Robot Perception, which turns sounds from robot manipulation into a camera-like remote view of changing physical contact.</dd>
      <dt>Why interesting</dt>
      <dd>It shows sound can reveal physical contact from a distance, a sensing idea relevant to teams following XR interaction and physical AI; the post gives no results, code, or release.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/berkeley_ai/status/2135246023199224130" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@berkeley_ai</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 101 · 💬 2</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/berkeley_ai/status/2135248774406824374">View @berkeley_ai on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @serinachang5: Excited to share that our lab has three papers accepted to #ICLR2027! 🎉 Two papers led by @JosephJSSuh - 1) quantifying the utility of user simulators based on how well LLM assistant”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Serina Chang's lab, via @berkeley_ai, reports 3 ICLR 2027 papers; one rates user simulators by how LLM assistants trained on them do with real people, another finds lasting human-AI data traits.</dd>
      <dt>Why interesting</dt>
      <dd>A simulated user is useful only if the assistant trained with it works well with real people, which matters for teams using AI-generated conversations to build or test chat features.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">When testing a chat or tutoring feature with AI-simulated users, the team should also check a small sample with real users before trusting the results.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/berkeley_ai/status/2135248774406824374" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
