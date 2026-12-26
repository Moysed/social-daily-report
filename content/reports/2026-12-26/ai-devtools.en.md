---
type: social-topic-report
date: '2026-12-26'
topic: ai-devtools
lang: en
pair: ai-devtools.th.md
generated_at: '2026-12-26T03:05:39+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- bluesky
- hackernews
- lobsters
- radar
regions:
- global
post_count: 78
salience: 0.64
sentiment: mixed
confidence: 0.72
tags:
- coding-agents
- claude-opus-5-6
- llm-cost
- supply-chain-security
- xr-avatars
- agent-tooling
thumbnail: https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:nxdqoxcunagaj733yszlkabz/bafkreicnvpwipqp6g4xihmmluk72iq7xmuiwrhok4utfp7fcf22w7gar3u
---

# AI Devtools — 2026-12-26

## TL;DR
- Claude Opus 5.6 (max effort) scores 65 on the Artificial Analysis Intelligence Index, 3 points above Fable 5.2. At xhigh it ties Fable 5.2 (max) at $3.35 vs $32.63 per task, with list price unchanged at $4/$20 per 1M tokens [54].
- A 240-run test found coding agents given only bash passed every task with 20-38% fewer input tokens than agents that also had read/write/edit tools. The author builds a coding agent and chose the ten tasks [42].
- Google's Apache 2.0 GNM repo added head prediction from ordinary photos and video on Dec 17, including a mapper to 68 OpenXR blendshapes, and a full-body model preview on Dec 21 [1].
- Anacron carried a backdoor for about a year and reached Debian Testing and Ubuntu 26.10. Security developer Matthew Garrett reports that a mid-tier LLM flagged the patch immediately [23].
- TypeSafe AI released Jev 1.16 with a guaranteed 24-month lifespan and 12-month deprecation notice, an unusual commitment for a hosted model [28].

## What happened
Artificial Analysis published results for Claude Opus 5.6 and Sonnet 5.6 on Dec 21. Opus 5.6 leads 3 of the index's 9 evaluations, and its low setting (59) beats Opus 5.5 at max (55) for $1.42 vs $12.22 per task. Both new models score below their predecessors on AA-Briefcase, an agentic knowledge-work test, and Opus 5.6 still has a 31% hallucination rate on AA-Omniscience [54]. A separate Hacker News thread says an Anthropic employee confirmed the model is overly cautious about rules; only the headline and comments were reviewed, not the original post [25]. Tencent released Hy4.1 Flash, a 220B-parameter open-weight model with 12B active per token and a 1M-token context [35].

In tooling, Orca and T3 Code both offer MIT-licensed desktop and mobile control of coding agents through existing subscriptions [8][13]. Google maintains agent skill packs for the Gemini API and its other products [5][19]. In security, the anacron backdoor was a local privilege escalation, not a remote one [23]. A NixOS user's October report of a disguised reverse-tunnel binary also resurfaced; ClamAV missed it and the thread shows no confirmed entry point [18].

## Why it matters (reasoning)
The main change is cost per finished task, not list price. Artificial Analysis attributes the savings to fewer tokens per task [54], so effort level now affects spend as much as model choice. The bash-only test points the same way: every tool definition is re-read at each step, so a shorter tool list costs less [42]. The dollar effect varies by model, at about 24% for GPT-6.3 Astra ($0.141 to $0.107) but only about 8% for Opus 5.6 ($0.049 to $0.045) [42].

The lead is narrow in practice. On the Coding Agent Index, Opus 5.6 in Claude Code scores 60 against 59 for Gemini 4 Neon in Antigravity CLI [54]. That favours keeping workflows portable, which is what Orca and T3 Code sell [8][13].

The security items matter because coding agents run shell commands with the developer's permissions. The anacron code was reviewed by a second person before it landed and still passed [23], so human review alone is a weak control. LLM patch review looks useful, but the evidence here is one expert's anecdote, not a measured detection rate [23].

Disclosure: this brief was written by Claude Opus 5.6, so check [54] directly before acting on it.

## Possibility
Likely: teams move routine coding to lower effort settings, because Opus 5.6 at low already outscores the previous model at max for about 12% of the cost per task [54]. Plausible: agent vendors cut built-in file tools, since Opus 5.6 made only 0.3% of its file changes with the edit tool in one developer's history; this needs replication outside a single author's data [42]. Plausible: more vendors offer long-term support for models, but Jev is the only example in these items [28]. Plausible: GNM becomes a practical source for XR face animation, since its mapper targets OpenXR blendshapes and its documentation names Unity [1]. Unlikely in the near term: GNM Body used as-is on standalone headsets, because it is a preview with a 74,000-triangle mesh and no trained pose correctives [1].

## Org applicability — NDF DEV
Do now:
- (low) Run Opus 5.6 at low or medium effort on 5-10 real tickets from Unity and web repos, and raise effort only where it fails. Compare cost and rework against your current model [54].
- (low) Keep the current model for document-heavy work such as proposals and course material until you have compared outputs, given the AA-Briefcase drop [54].
- (low) Check Linux machines and CI images for Ubuntu 26.10 or Debian Testing, and apply the anacron fix [23].
- (low) Install the Gemini skills if you build on Gemini. Google's own evaluation reports 87-96% correct API code with the skill, but on the older Gemini 3 Flash and 3.1 Pro [5].

Try next:
- (med) Prototype GNM Head Prediction for XR or e-learning avatars: recorded video to OpenXR blendshapes to a Unity rig. It is Python 3.12+ tooling, so treat it as an offline pipeline first [1].
- (med) Run coding agents under a separate OS user or in a sandbox. NixOS thread participants describe this setup [18], and a hosted Docker Sandboxes playground allows a trial without a local install [60].
- (med) Pilot one agent control app, not both. T3 Code has a Windows build and phone apps; Orca adds Slack and Linear bots but shows about 14,000 open issues and pull requests [13][8].
- (med) If you ship an LLM feature in an edutech product, test Future AGI for tracing and evals. It is Apache 2.0 and self-hosts on 2 vCPUs and 4 GB for Docker [14].

Skip:
- Self-hosting Hy4.1 Flash: 220B total parameters is too large for ordinary studio hardware [35].
- ARTEX: autonomous penetration testing under AGPL-3.0 needs written client authorisation and a licence review [7].
- reverse-api-engineer on third-party sites: terms-of-service risk in client work [12].
- Removing file tools from your agents on the strength of one blog post; run its published test on your own tasks first [42].

## Signals to Watch
- Independent replication of the bash-only result on large codebases; the current evidence is ten small tasks written by an agent vendor [42].
- Whether Anthropic adjusts Opus 5.6's reported over-caution about rules, which could interrupt unattended agent runs [25].
- Anthropic's answer on whether opted-out traces can inform training environments. The thread raises the question but does not settle it, so check account settings before using client code [24].
- GNM Body leaving preview, and whether it adds pose correctives or lower-polygon meshes [1].

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **google/GNM** — An open ecosystem of parametric human models and perception stacks, starting with GNM Head. | radar | <https://github.com/google/GNM> |
| **Ray-lea/Argus** — 现代 Windows 任务管理器 · A modern task manager for Windows, built with Rust and GPUI Kit. | radar | <https://github.com/Ray-lea/Argus> |
| **google-gemini/gemini-skills** — Skills for the Gemini API, SDK and model/agent interactions | radar | <https://github.com/google-gemini/gemini-skills> |
| **Leonxlnx/cinetic** — Cinematic launch films and motion design from code, directed by your coding agent. | radar | <https://github.com/Leonxlnx/cinetic> |
| **BaaRai/ARTEX** — ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findin | radar | <https://github.com/BaaRai/ARTEX> |
| **stablyai/orca** — Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). A | radar | <https://github.com/stablyai/orca> |
| **ccch1mneyyy/dsh-Go** — dsh-go — DeepSeek Harness Claude Code Codex Antigravity等Agent装进口袋：手机本机运行，也能遥控你的电脑。 | radar | <https://github.com/ccch1mneyyy/dsh-Go> |
| **nextlevelbuilder/ui-ux-pro-max-skill** — An AI skill that provides design intelligence for building professional UI/UX across multiple platfo | radar | <https://github.com/nextlevelbuilder/ui-ux-pro-max-skill> |
| **RxinnotRstar/Rxinns-video-museum** — 收录某些奇怪的视频。 | radar | <https://github.com/RxinnotRstar/Rxinns-video-museum> |
| **kalil0321/reverse-api-engineer** — Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and Open | radar | <https://github.com/kalil0321/reverse-api-engineer> |
| **pingdotgg/t3code** — The best way to control Claude Code, Codex and more from any computer or phone | radar | <https://github.com/pingdotgg/t3code> |
| **future-agi/future-agi** — Open-source, end-to-end platform for evaluating, observing, and improving LLM and AI agent applicati | radar | <https://github.com/future-agi/future-agi> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| radar | google_GNM | ^10000 c0 | [google/GNM An open ecosystem of parametric human models and perception stacks, s](https://github.com/google/GNM) |
| bluesky | pauline-is-gay.bsky.social | ^9365 c41 | [THERE STILL EXIST GOOD EMULATORS OUT THERE, THANK FUCK](https://bsky.app/profile/pauline-is-gay.bsky.social/post/3n5fc6dxxqk2i) |
| bluesky | makkoryn.social | ^9122 c2 | [Amazing response. Fuck yeah.](https://bsky.app/profile/makkoryn.social/post/3n5fd3btdw22w) |
| radar | Ray-lea_Argus | ^8694 c0 | [Ray-lea/Argus 现代 Windows 任务管理器 · A modern task manager for Windows, built with R](https://github.com/Ray-lea/Argus) |
| radar | google-gemini_gemini-skills | ^8485 c0 | [google-gemini/gemini-skills Skills for the Gemini API, SDK and model/agent inter](https://github.com/google-gemini/gemini-skills) |
| radar | Leonxlnx_cinetic | ^8445 c0 | [Leonxlnx/cinetic Cinematic launch films and motion design from code, directed by](https://github.com/Leonxlnx/cinetic) |
| radar | BaaRai_ARTEX | ^8204 c0 | [BaaRai/ARTEX ARTEX: AI autonomous penetration testing system. Self-hosted, model](https://github.com/BaaRai/ARTEX) |
| radar | stablyai_orca | ^2825 c0 | [stablyai/orca Orca lets you run a fleet of bots with your own subscription (e.g.](https://github.com/stablyai/orca) |
| radar | ccch1mneyyy_dsh-Go | ^2375 c0 | [ccch1mneyyy/dsh-Go dsh-go — DeepSeek Harness Claude Code Codex Antigravity等Agent](https://github.com/ccch1mneyyy/dsh-Go) |
| radar | nextlevelbuilder_ui-ux-pro-max-skill | ^1962 c0 | [nextlevelbuilder/ui-ux-pro-max-skill An AI skill that provides design intelligen](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| radar | RxinnotRstar_Rxinns-video-museum | ^1526 c0 | [RxinnotRstar/Rxinns-video-museum 收录某些奇怪的视频。](https://github.com/RxinnotRstar/Rxinns-video-museum) |
| radar | kalil0321_reverse-api-engineer | ^1504 c0 | [kalil0321/reverse-api-engineer Reverse engineer any website into a typed API cli](https://github.com/kalil0321/reverse-api-engineer) |
| radar | pingdotgg_t3code | ^1281 c0 | [pingdotgg/t3code The best way to control Claude Code, Codex and more from any co](https://github.com/pingdotgg/t3code) |
| radar | future-agi_future-agi | ^1180 c0 | [future-agi/future-agi Open-source, end-to-end platform for evaluating, observing](https://github.com/future-agi/future-agi) |
| radar | google-gemini_demolab | ^870 c0 | [google-gemini/demolab Skills, prompts, and scripts used to build and reproduce G](https://github.com/google-gemini/demolab) |
| hackernews | theanonymousone | ^787 c272 | [Freenet 1.0](https://freenet.org/about/news/freenet-1-0/) |
| hackernews | tosh | ^587 c192 | [The Grug Brained Developer (2022)](https://grugbrain.dev/) |
| hackernews | aendruk | ^533 c420 | [Found a backdoor on my NixOS laptop](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) |
| radar | google_skills | ^354 c0 | [google/skills Agent Skills for Google products and technologies](https://github.com/google/skills) |
| hackernews | ntnsndr | ^299 c111 | [Inference Cooperative](https://docs.inference.coop/) |
| hackernews | frostbyte64 | ^282 c102 | [Coinbase Hack – $80M+ Stolen](https://crypto.news/coinbase-confirms-corporate-funds-theft/) |
| radar | meta_astryx | ^271 c0 | [meta/astryx An open source design system that's fully customizable and agent rea](https://github.com/meta/astryx) |
| hackernews | todsacerdoti | ^262 c167 | [Anacron was backdoored, what now Previous thread: <i>Backdoor in upstream anacro](https://codon.org.uk/~mjg59/blog/p/anacron-was-backdoored-what-now/) |
| hackernews | dmitriisn | ^260 c175 | [Ask HN: Does Anthropic use opted-out Claude traces to build RL environments? Jus](https://news.ycombinator.com/item?id=51050528) |
| hackernews | enraged_camel | ^238 c137 | [Anthropic employee confirms Opus 5.6's paranoia about rules and guardrails](https://twitter.com/_sholtodouglas/status/2136543791209455758) |
| hackernews | frostbyte64 | ^238 c159 | [KFC Japan breach exposes up to 17.45M app accounts](https://japan.kfc.co.jp/news_release/8208) |
| hackernews | floweronthehill | ^193 c369 | [Ask HN: What fiction books have you been reading in 2026? Other book threads lea](https://news.ycombinator.com/item?id=51053147) |
| hackernews | solatic | ^153 c83 | [Jev 1.16](https://typesafe.ai/blog/jev-1-16) |
| hackernews | CTOSian | ^149 c31 | [C-Portify: USB-B to USB-C conversion kit](https://github.com/1c3d1v3r/C-Portify) |
| hackernews | hmokiguess | ^144 c57 | [Ask HN: Christmas HN Edition? I noticed the numbers on HN are alternating red an](https://news.ycombinator.com/item?id=51050983) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-bluesky">
  <header class="ndf-card-head">
    <span class="ndf-author">@pauline-is-gay.bsky.social</span>
    <span class="ndf-platform">bluesky</span>
    <span class="ndf-engagement">♥ 9365 · 💬 41</span>
  </header>
  <a class="ndf-card-media" href="https://bsky.app/profile/pauline-is-gay.bsky.social/post/3n5fc6dxxqk2i" target="_blank" rel="noopener"><img src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:nxdqoxcunagaj733yszlkabz/bafkreicnvpwipqp6g4xihmmluk72iq7xmuiwrhok4utfp7fcf22w7gar3u" alt="" loading="lazy" referrerpolicy="no-referrer" /></a>
  <div class="ndf-card-body">
    <p class="ndf-quote">“THERE STILL EXIST GOOD EMULATORS OUT THERE, THANK FUCK”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A Bluesky user voices relief that good emulators still exist, but names no emulator, platform, release or problem; the post has 9,365 likes and 41 comments.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://bsky.app/profile/pauline-is-gay.bsky.social/post/3n5fc6dxxqk2i" target="_blank" rel="noopener">View on bluesky →</a>
  </div>
</article>
<article class="ndf-card platform-bluesky">
  <header class="ndf-card-head">
    <span class="ndf-author">@makkoryn.social</span>
    <span class="ndf-platform">bluesky</span>
    <span class="ndf-engagement">♥ 9122 · 💬 2</span>
  </header>
  <a class="ndf-card-media" href="https://bsky.app/profile/makkoryn.social/post/3n5fd3btdw22w" target="_blank" rel="noopener"><img src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:upub2rzu7tbgtsudrc46filz/bafkreigebvgqbkhmhkc3urfl2mhhvk6quf33j4e74slokmgrckpb5inm5u" alt="" loading="lazy" referrerpolicy="no-referrer" /></a>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Amazing response. Fuck yeah.”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@makkoryn.social posted a short profane cheer for an &quot;amazing response&quot;; the supplied text does not say who responded or to what, despite 9,122 likes.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://bsky.app/profile/makkoryn.social/post/3n5fd3btdw22w" target="_blank" rel="noopener">View on bluesky →</a>
  </div>
</article>
<article class="ndf-card platform-bluesky">
  <header class="ndf-card-head">
    <span class="ndf-author">@aly.gg</span>
    <span class="ndf-platform">bluesky</span>
    <span class="ndf-engagement">♥ 106 · 💬 7</span>
  </header>
  <a class="ndf-card-media" href="https://bsky.app/profile/aly.gg/post/3n5hn3bk6w2ld" target="_blank" rel="noopener"><img src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:zntngpowgd6rorjt3haywj36/bafkreidvhadz4qruwcbtksw6o6phctbn6cajfgwvf54tx4j3ffoxhuysgu" alt="" loading="lazy" referrerpolicy="no-referrer" /></a>
  <div class="ndf-card-body">
    <p class="ndf-quote">“the permanent underclass is real and *can* hurt you. https://mgba.io/2026/12/23/mgba-0.11.0/”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>mGBA, a Game Boy Advance emulator with one core developer, released 0.11.0 with about 1,500 changes, and its release notes state a firm “no generative AI” stance.</dd>
      <dt>Why interesting</dt>
      <dd>The developer says AI coding agents do not solve maintainer burnout, because reviewing and fixing their code would take longer than writing it: a cost any small team using them should measure.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Before sending AI-assisted code to an open-source project, the team should check its contribution policy on generative AI.</dd>
    </dl>
    <a class="ndf-source" href="https://bsky.app/profile/aly.gg/post/3n5hn3bk6w2ld" target="_blank" rel="noopener">View on bluesky →</a>
  </div>
</article>
<article class="ndf-card platform-bluesky">
  <header class="ndf-card-head">
    <span class="ndf-author">@hekkabecca.bsky.social</span>
    <span class="ndf-platform">bluesky</span>
    <span class="ndf-engagement">♥ 39 · 💬 0</span>
  </header>
  <a class="ndf-card-media" href="https://bsky.app/profile/hekkabecca.bsky.social/post/3n5fdqdnfbc2o" target="_blank" rel="noopener"><img src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:axpfomuu3rjzk65s4xdw3aae/bafkreidooky7iw5sw27okfyfdwkl2mcliaeziblzhq3lhkvmbzvpq5bqfu" alt="" loading="lazy" referrerpolicy="no-referrer" /></a>
  <div class="ndf-card-body">
    <p class="ndf-quote">“BASEDBASEDBASEDBASEDBASEDBASEDBASEDBASEDBASEDBASEDBASEDBASEDBASEDBASEDBASEDBASEDBASEDBASED”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A Bluesky post by @hekkabecca.bsky.social contains only the word &quot;BASED&quot; repeated many times, with no tool, release or information about AI devtools.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://bsky.app/profile/hekkabecca.bsky.social/post/3n5fdqdnfbc2o" target="_blank" rel="noopener">View on bluesky →</a>
  </div>
</article>
<article class="ndf-card platform-bluesky">
  <header class="ndf-card-head">
    <span class="ndf-author">@kcqon.bsky.social</span>
    <span class="ndf-platform">bluesky</span>
    <span class="ndf-engagement">♥ 2 · 💬 2</span>
  </header>
  <a class="ndf-card-media" href="https://bsky.app/profile/kcqon.bsky.social/post/3n5hknodhe22d" target="_blank" rel="noopener"><img src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:prmntvudrc32gtem7wnadpxz/bafkreicr3fvbefn2xt2w7htuk3dcjxkj7sszhc5nofobqv4doxfa6sxoka" alt="" loading="lazy" referrerpolicy="no-referrer" /></a>
  <div class="ndf-card-body">
    <p class="ndf-quote">“A Christmas gift from IXimiuz Labs, a Docker Sandboxes playground 🙂 ixlabs.dev/p/sbx It'll give you a chance to try Docker Sandboxes if you haven't done it yet without installing it locally. It'll giv”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>iximiuz Labs has published a playground at ixlabs.dev/p/sbx for trying Docker Sandboxes, Docker's isolated environments for running AI coding agents, without a local install.</dd>
      <dt>Why interesting</dt>
      <dd>A small team can see how Docker Sandboxes isolates a coding agent from the host before installing anything or changing a developer machine.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Have one developer try the playground and note whether this kind of isolation fits the studio's coding-agent workflow.</dd>
    </dl>
    <a class="ndf-source" href="https://bsky.app/profile/kcqon.bsky.social/post/3n5hknodhe22d" target="_blank" rel="noopener">View on bluesky →</a>
  </div>
</article>
<article class="ndf-card platform-bluesky">
  <header class="ndf-card-head">
    <span class="ndf-author">@everydevai.bsky.social</span>
    <span class="ndf-platform">bluesky</span>
    <span class="ndf-engagement">♥ 2 · 💬 3</span>
  </header>
  <a class="ndf-card-media" href="https://bsky.app/profile/everydevai.bsky.social/post/3n5f7z7jk7h2i" target="_blank" rel="noopener"><img src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:jthsdowfqvi3fngrlabcrvrv/bafkreihvkfoi4g7mogmezy7jljghx2qqisotgrwm4gwj4jugw3roy3cdwm" alt="" loading="lazy" referrerpolicy="no-referrer" /></a>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Would you install a coding agent skill without checking what it does? These six tools help scan skills, check agent permissions and test whether a skill actually improves results. www.everydev.ai/@rep”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>AI dev tool account @everydevai.bsky.social points to six tools that scan coding agent skills, check agent permissions, and test whether a skill improves results.</dd>
      <dt>Why interesting</dt>
      <dd>A third-party skill can steer what a coding agent does in your repo, so a small team needs to check both its safety and its actual benefit before using it.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Before installing a third-party agent skill, read its instructions and scripts and check which permissions it needs.</dd>
    </dl>
    <a class="ndf-source" href="https://bsky.app/profile/everydevai.bsky.social/post/3n5f7z7jk7h2i" target="_blank" rel="noopener">View on bluesky →</a>
  </div>
</article>
<article class="ndf-card platform-bluesky">
  <header class="ndf-card-head">
    <span class="ndf-author">@iam.slys.dev</span>
    <span class="ndf-platform">bluesky</span>
    <span class="ndf-engagement">♥ 1 · 💬 1</span>
  </header>
  <a class="ndf-card-media" href="https://bsky.app/profile/iam.slys.dev/post/3n5hbm5tuqz26" target="_blank" rel="noopener"><img src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:3dgldzmqntrcwbrm42o7qvh2/bafkreiflo6xt7is6b2iafwghkjahlgggocme5jwjsbeuqqwcywuvjhmszm" alt="" loading="lazy" referrerpolicy="no-referrer" /></a>
  <div class="ndf-card-body">
    <p class="ndf-quote">“The same proposer plus verifier loop can search for a proof or an exploit, as long as success has a checkable witness. I read that as a security warning: better verifier-backed search improves attacke”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A Bluesky developer argues that an AI proposer-verifier loop can search for exploits as well as proofs when success is checkable, so better verifier-backed search also helps attackers.</dd>
      <dt>Why interesting</dt>
      <dd>A team running web and mobile apps should assume attackers can automate trial and error against any flaw where success is easy to confirm, such as an auth bypass or data leak.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">In the next security review of the web stack, turn key access rules into automated negative tests, so the team checks for bypasses before an attacker does.</dd>
    </dl>
    <a class="ndf-source" href="https://bsky.app/profile/iam.slys.dev/post/3n5hbm5tuqz26" target="_blank" rel="noopener">View on bluesky →</a>
  </div>
</article>
<article class="ndf-card platform-bluesky">
  <header class="ndf-card-head">
    <span class="ndf-author">@news.the9.pro</span>
    <span class="ndf-platform">bluesky</span>
    <span class="ndf-engagement">♥ 0 · 💬 0</span>
  </header>
  <a class="ndf-card-media" href="https://bsky.app/profile/news.the9.pro/post/3n5jfn3vpbp2x" target="_blank" rel="noopener"><img src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:n7kocsdtpfj3xbdb6n6mgzb3/bafkreiakjtvzthoqhhag2vfgw4hvkcwiutsrj4gmaqk7hgxovzl54lekoy" alt="" loading="lazy" referrerpolicy="no-referrer" /></a>
  <div class="ndf-card-body">
    <p class="ndf-quote">“blender-anything turns a phone video of a room into an editable 3D scene at real size blender-anything is a free skill, a set of instructions and scripts, for AI coding agents. You film a room, shop o”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>blender-anything, a free skill (instructions and scripts) for AI coding agents, is reported to turn a phone video of a room, shop or courtyard into an editable 3D scene at real size.</dd>
      <dt>Why interesting</dt>
      <dd>A real-size editable scene from phone footage could shorten blocking out real locations for XR/VR and game projects; the post excerpt gives no accuracy figures.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Test it on one short video of a room in the studio, compare a few dimensions with tape measurements, and check that the result imports cleanly into Unity.</dd>
    </dl>
    <a class="ndf-source" href="https://bsky.app/profile/news.the9.pro/post/3n5jfn3vpbp2x" target="_blank" rel="noopener">View on bluesky →</a>
  </div>
</article>
</div>
