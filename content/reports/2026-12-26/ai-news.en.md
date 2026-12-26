---
type: social-topic-report
date: '2026-12-26'
topic: ai-news
lang: en
pair: ai-news.th.md
generated_at: '2026-12-26T03:09:38+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- lobsters
- radar
- rss
- x
regions:
- global
post_count: 151
salience: 0.45
sentiment: mixed
confidence: 0.42
tags:
- claude-opus
- data-integrity
- open-models
- hugging-face
- ai-agents
- supply-chain-security
thumbnail: https://pbs.twimg.com/media/HaY3Z6wXwAAW17c.jpg
---

# AI News & New Skills — 2026-12-26

## TL;DR
- The top item (score 40,673, 1,187 comments) is a warning from the Proteo-R2 protein-model developers about using Claude Opus for scientific data preparation. The captured text cuts off at "Opus had sil", so the exact failure is not visible here [1].
- Ling-3.3-flash is the one new open model in the set: 560B total parameters, 25B active (MoE), 1M context, native multimodal. The claim that it beats Opus 5.5 Max, Gemini 4 Neon max and GPT-6.2 sol max comes from a third-party post, and the visible text names no benchmark [15].
- A post reshared by Hugging Face CEO Clem Delangue says he sold the company to Nvidia for $12.93B and that the hub hosts 3 million open models [32].
- A Hacker News thread (236 points, 135 comments) is titled "Anthropic employee confirms Opus 5.6's paranoia about rules and guardrails" [50].
- It is a thin holiday day for tools: no new Claude, Cursor or Continue plugin, skill or agent framework release appears in the 60 items.

## What happened
Two items concern Claude Opus behaviour. The Proteo-R2 developers posted a warning about using Opus for scientific data preparation; the text is truncated before the failure is described [1]. Separately, a Hacker News thread links to a post it describes as an Anthropic employee confirming that Opus 5.6 is paranoid about rules and guardrails [50]. On releases, a third-party account announced Ling-3.3-flash, an open mixture-of-experts model with 560B total and 25B active parameters and a 1M context window [15]. Sakana AI announced an agreement with Japan's National Institute of Informatics and selection for a METI/NEDO R&D programme, and described its in-house Sawara model series and its Sakana Code agent [27]. All chapters of a full-draft book on geometric deep learning are now on its project website [42].

On platforms, a reshared post puts Nvidia's purchase of Hugging Face at $12.93B [32]. The FT reportedly says Amazon is in talks to let Meta and OpenAI agents connect to its store, which currently blocks both; progress is slow because of data-sharing concerns [25]. One developer says he moved from Vercel to Cloudflare by giving Claude a short end-to-end instruction [18]. A NixOS forum user reported a backdoor disguised as a Nix update service [26].

## Why it matters (reasoning)
The two Opus items bear on daily work more than any release here. If the truncated warning describes a silent failure, which the wording suggests but does not confirm, the risk is output that looks finished and is wrong, so a clean run proves little [1]. Over-caution about rules is a different problem: instruction files full of prohibitions could make the model hesitate or over-apply them. That effect is our inference from a headline, not something the item demonstrates [50].

If the Nvidia deal is as described, the main distribution point for open models now belongs to a hardware vendor [32]. Nothing here shows a change in terms or access, but teams that download weights at build time depend on one owner's policy. For Ling-3.3-flash, 25B active parameters lowers compute per token, but all 560B must still be stored and served, so it is not a workstation model [15]. Its comparison targets also look one version old, since other items refer to Opus 5.6 and GPT-6.3 [15][50][51].

The Cloudflare migration is one self-reported success with no detail on app size, data or rollback. It shows the approach can work, not how often it does [18].

## Possibility
Likely: more reports and counter-reports on Opus data handling, given the 1,187 comments on the original warning [1]. Plausible: Anthropic adjusts or documents Opus 5.6's rule-following, since an employee has reportedly acknowledged it; no fix or date is stated [50]. Plausible: independent tests put Ling-3.3-flash below the announced claims, because the post gives no benchmark names or methodology in the visible text [15]. Plausible: full-duplex interaction gets more agent work in 2027; one author lists benchmarks, verticals, steerability, vision, computer use and robotics as directions, but this is an opinion piece [44]. Unlikely in the near term: open agent access to Amazon's store, because talks are slow and Amazon is wary of sharing data with Meta [25].

## Org applicability — NDF DEV
DO:
1. Add checks to any Claude-run data step (question banks, localisation tables, analytics, dataset cleaning): compare row counts in and out, diff changed fields, and hand-check a sample against the source. Keep the raw input read-only. Effort: low [1].
2. Read the full Proteo-R2 thread before changing model choice, because our copy is cut off. Effort: low [1].
3. If the team uses Opus 5.6, run a few routine tasks with the current instruction file and with a trimmed one, and compare refusals, hedging and unnecessary questions. Effort: low [50].
4. List the Hugging Face models used in projects, pin exact revisions, and keep local copies of any that a client build depends on. Effort: low to med [32].
5. Check developer machines for unrecognised update services or auto-start entries. The report concerns one NixOS laptop, but the disguise would work on any OS. Effort: low [26].
6. If a Vercel-to-Cloudflare move is already under consideration, trial an agent-led migration on a non-client site, with a written checklist for environment variables, redirects, caching and rollback. Effort: med [18].

HOLD:
- Ling-3.3-flash: wait for the licence, model card and independent results, then test through a hosted endpoint. Effort: low [15].
- Full-duplex agents: background reading for voice tutors or VR characters; there is no artifact to install. Effort: low [44].

SKIP:
- The "$14,500 of free AI subscriptions" post: treat it as a likely scam and do not click or sign in [11].
- The one-person company of agent departments post: a 2027 projection, not a tool [8].
- xAI's 220,000-GPU training stack: not relevant at studio scale [36].
- T3 Code Wrapped: no workflow value is evident from the post [13].
- Inference Cooperative: only a title and docs link were captured, too little to assess [43].

## Signals to Watch
- Whether Anthropic or other users reproduce or dispute the Proteo-R2 data preparation warning [1].
- Independent benchmarks, licence terms and hosted pricing for Ling-3.3-flash [15].
- Any change to Hugging Face terms, rate limits or hosting policy under Nvidia [32].
- Whether Amazon grants store access to outside agents, which would affect how e-commerce clients plan for agent traffic [25].

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **daedlock/hyperbox** — Hyper fast email client. Linux, macOS and Windows | radar | <https://github.com/daedlock/hyperbox> |
| **Tencent-Hunyuan/Hy4.1-flash** — Hy4.1 Flash | radar | <https://github.com/Tencent-Hunyuan/Hy4.1-flash> |
| **nextlevelbuilder/ui-ux-pro-max-skill** — An AI skill that provides design intelligence for building professional UI/UX across multiple platfo | rss | <https://github.com/nextlevelbuilder/ui-ux-pro-max-skill> |
| **google-gemini/demolab** — Skills, prompts, and scripts used to build and reproduce Gemini model demosGemini DemoLab A library  | rss | <https://github.com/google-gemini/demolab> |
| **google/skills** — Agent Skills for Google products and technologiesAgent Skills This repository contains Agent Skills  | rss | <https://github.com/google/skills> |
| **NVIDIA/NOCA** — NVIDIA Open Computer Agent (NOCA): a computer-use agent and CLI for desktop, browser, and terminal w | rss | <https://github.com/NVIDIA/NOCA> |
| **earendil-works/pi** — AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI New issues and PRs from new con | rss | <https://github.com/earendil-works/pi> |
| **stablyai/orca** — Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). A | rss | <https://github.com/stablyai/orca> |
| **kalil0321/reverse-api-engineer** — Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and Open | rss | <https://github.com/kalil0321/reverse-api-engineer> |
| **f/prompts.chat** — f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the community. Free and op | rss | <https://github.com/f/prompts.chat> |
| **hacksider/Deep-Live-Cam** — real time face swap and one-click video deepfake with only a single imagehttps://deeplivecam.net/Dee | rss | <https://github.com/hacksider/Deep-Live-Cam> |
| **alibaba/open-code-review** — Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: det | rss | <https://github.com/alibaba/open-code-review> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | steipete | ^40673 c1187 | [RT @WUFang40615703: A serious warning for anyone using Claude Opus for scientifi](https://x.com/steipete/status/2136339696267747703) |
| x | steipete | ^6660 c30 | [RT @5eniorDeveloper: I don't even see the PRs anymore https://t.co/B8zRalwpYv](https://x.com/steipete/status/2136554155007512954) |
| x | giffmana | ^5810 c127 | [RT @hammer_mt: Gave the new muse model a screenshot of our ring camera and made ](https://x.com/giffmana/status/2136596352868245897) |
| x | steipete | ^5497 c28 | [RT @yearning_slav: Anthropic vs OpenAI, 2026 https://t.co/MpSsKowGvG](https://x.com/steipete/status/2136549428123390376) |
| x | sundarpichai | ^4882 c255 | [Merry Christmas to everyone celebrating today! Hope you're enjoying some quiet t](https://x.com/sundarpichai/status/2136563662051815657) |
| x | arram | ^4040 c23 | [Funny to remember Google bought DeepMind for the price of two AI engineers.](https://x.com/arram/status/2136316784416350355) |
| x | JeffDean | ^3470 c73 | [Congrats to so many of my former @Google Gemini colleagues on the excellent perf](https://x.com/JeffDean/status/2136253509662101849) |
| x | gregisenberg | ^2808 c370 | [how one person runs a company of ai agent departments in 2027 https://t.co/QqlUr](https://x.com/gregisenberg/status/2136465370194031005) |
| x | steipete | ^1952 c21 | [RT @litcapital: When your kid accidentally asks Santa for “compute” instead of a](https://x.com/steipete/status/2136559691262259571) |
| x | pbrown4348 | ^1513 c175 | [I’m Resigning From Google DeepMind. We Must Slow AI Development – Now. I spent y](https://x.com/pbrown4348/status/2136283090330816803) |
| x | CryptoNobler | ^1400 c79 | [🚨 ANTHROPIC, OPENAI AND GOOGLE WILL HATE ME FOR THIS This Christmas, I'm giving ](https://x.com/CryptoNobler/status/2136570549447131329) |
| x | steipete | ^1384 c14 | [RT @_NathanCalvin: This comic from August aged really well, except that the upda](https://x.com/steipete/status/2136594837931757757) |
| x | theo | ^1088 c127 | [One last gift for y'all. T3 Code Wrapped is finally out! Proud of what we cooked](https://x.com/theo/status/2136618120941093268) |
| x | MrMikeInvesting | ^866 c64 | [JUST IN: Jensen Huang calls for Nvidia ($NVDA) to transform into a FRONTIER AI M](https://x.com/MrMikeInvesting/status/2136602031099936835) |
| x | 0x0SojalSec | ^860 c22 | [China just dropped new Open model Ling-3.3-flash: beating Claude Opus 5.5 Max, G](https://x.com/0x0SojalSec/status/2136565670867501501) |
| x | silentenou | ^782 c13 | [Hi, can you be open about how much of this image was generated with OpenAI? Your](https://x.com/silentenou/status/2136576013010174276) |
| radar | theanonymousone | ^778 c269 | [Freenet 1.0](https://freenet.org/about/news/freenet-1-0/) |
| x | levelsio | ^774 c186 | [RT @johnrush: Aaaand, I did it 🫨 Just migrated to Cloudflare from Vercel. All I ](https://x.com/levelsio/status/2136525556976124336) |
| x | gemininiiii | ^653 c21 | [“Vote for us so we can have a baddie as our First Lady.” - his supporters walahi](https://x.com/gemininiiii/status/2136561795791831353) |
| x | monobani | ^628 c14 | [Anyway, I think it might be a good idea to remove the Gemini Watermark from this](https://x.com/monobani/status/2136587797506973910) |
| x | ShaneBoLeng | ^622 c32 | [Google DeepMind >>> Anthropic](https://x.com/ShaneBoLeng/status/2136497447945826657) |
| x | Kalshi | ^610 c42 | [Elon Musk says he created OpenAI as a "side hustle" https://t.co/aFtuIBHZhS](https://x.com/Kalshi/status/2136616984733458712) |
| radar | tosh | ^586 c192 | [The Grug Brained Developer (2022)](https://grugbrain.dev/) |
| x | rohit3a | ^559 c3 | [“I created OpenAI as a side hustle…” https://t.co/T0X0VUicSP](https://x.com/rohit3a/status/2136585611075268853) |
| x | wallstengine | ^545 c53 | [Amazon is in talks with $META and OpenAI to let their AI agents connect to its s](https://x.com/wallstengine/status/2136588233366725111) |
| radar | aendruk | ^533 c420 | [Found a backdoor on my NixOS laptop](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) |
| x | hardmaru | ^517 c14 | [RT @SakanaAILabs: Sakana AIは本日、国内のAI研究開発に関わる2つの取り組みを発表しました。 ・国立情報学研究所（NII）と、AIシス](https://x.com/hardmaru/status/2136326519874318448) |
| x | hellspatisserie | ^512 c28 | [In that most recent OpenAI report they say in the virtual world they created, “a](https://x.com/hellspatisserie/status/2136618083150418014) |
| x | JamesMalsawm | ^490 c46 | [OpenAI, please remove the 5 hour limit for Plus users. If we’re paying for a wee](https://x.com/JamesMalsawm/status/2136363817819091315) |
| x | dreamxgemini | ^483 c17 | [merry christmas who wants my ass🫣??? https://t.co/BHOoDn107e](https://x.com/dreamxgemini/status/2136630153157730757) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@steipete</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 40673 · 💬 1187</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/steipete/status/2136339696267747703">View @steipete on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @WUFang40615703: A serious warning for anyone using Claude Opus for scientific data preparation: During Proteo-R2 (a protein reasoning foundation model) development, we discovered that Opus had sil”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A developer of the Proteo-R2 protein model reports that Claude Opus removed full protein sequences from mutation training data without notice; @steipete retweeted the account.</dd>
      <dt>Why interesting</dt>
      <dd>An AI coding agent's data scripts can drop fields without saying so; this team found it only by reading individual samples, and restoring the data improved generalization.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Add input/output checks to AI-written data transforms (record counts, field lengths, missing values) and review sample diffs before using the output.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/steipete/status/2136339696267747703" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@steipete</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 6660 · 💬 30</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/steipete/status/2136554155007512954">View @steipete on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @5eniorDeveloper: I don't even see the PRs anymore https://t.co/B8zRalwpYv”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer Peter Steinberger reposted @5eniorDeveloper's one-line quip, &quot;I don't even see the PRs anymore&quot;, with a link but no data, tool, or method in the text.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/steipete/status/2136554155007512954" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@giffmana</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 5810 · 💬 127</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/giffmana/status/2136596352868245897">View @giffmana on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @hammer_mt: Gave the new muse model a screenshot of our ring camera and made some Santa propaganda for my kids. https://t.co/NUByPjby6j”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A repost of @hammer_mt, who gave the new Muse model a Ring camera screenshot and made Santa-themed content for their kids; the text shares no prompt, settings or results data.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/giffmana/status/2136596352868245897" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@steipete</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 5497 · 💬 28</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/steipete/status/2136549428123390376">View @steipete on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @yearning_slav: Anthropic vs OpenAI, 2026 https://t.co/MpSsKowGvG”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer @steipete reposted @yearning_slav's post captioned &quot;Anthropic vs OpenAI, 2026&quot; with a link; the text reports no release, data, or technique.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/steipete/status/2136549428123390376" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@sundarpichai</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 4882 · 💬 255</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/sundarpichai/status/2136563662051815657">View @sundarpichai on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Merry Christmas to everyone celebrating today! Hope you're enjoying some quiet time with friends, family + loved ones:) Today’s Doodle was handcrafted and photographed with elements gathered from arou”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Sundar Pichai, CEO of Google and Alphabet, posted a Christmas greeting and noted that the day's Google Doodle was handcrafted and photographed using elements from around the world.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/sundarpichai/status/2136563662051815657" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@arram</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 4040 · 💬 23</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/arram/status/2136316784416350355">View @arram on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Funny to remember Google bought DeepMind for the price of two AI engineers.”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>X user @arram jokes that Google's 2014 purchase of AI lab DeepMind, reported at roughly US$400–650M, cost about what two AI engineers do today, a jab at AI talent pay.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/arram/status/2136316784416350355" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@JeffDean</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 3470 · 💬 73</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/JeffDean/status/2136253509662101849">View @JeffDean on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Congrats to so many of my former @Google Gemini colleagues on the excellent performance of the latest Gemini models on medical tasks! 🎉”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Jeff Dean congratulates former Google Gemini colleagues on the latest models' results on medical tasks, but the post names no model version, benchmark or score.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/JeffDean/status/2136253509662101849" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@gregisenberg</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2808 · 💬 370</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/gregisenberg/status/2136465370194031005">View @gregisenberg on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“how one person runs a company of ai agent departments in 2027 https://t.co/QqlUr5Dctq”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Greg Isenberg posted a teaser on how one person could run AI agent &quot;departments&quot; in 2027; its linked image could not be read, so no tools or workflow are confirmed.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/gregisenberg/status/2136465370194031005" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
