---
type: social-topic-report
date: '2026-11-22'
topic: ai-devtools
lang: en
pair: ai-devtools.th.md
generated_at: '2026-11-22T15:03:50+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- bluesky
- hackernews
- lobsters
- radar
regions:
- global
post_count: 49
salience: 0.6
sentiment: mixed
confidence: 0.55
tags:
- coding-agents
- agent-skills
- ai-security
- data-privacy
- local-llm
- ai-ui-quality
---

# AI Devtools — 2026-11-22

## TL;DR
- Five of the seven most-engaged repos today are add-ons for coding agents. Cloudflare's security-audit-skill [2] (score 8501) runs multi-phase security audits and returns independently verified, machine-readable findings. impeccable [5] (8138) and hallmark [6] (8059) are design skills that aim to stop generic 'AI slop' UI, and hallmark targets Claude Code, Cursor and Codex.
- Tools for driving agents from outside the IDE are also high: t3code [3] (8450) controls Claude Code, Codex and others from any computer or phone, and vercel-labs/agent-desktop [7] (7863) is a computer-use CLI for agents.
- Data handling by inference providers is under scrutiny. OpenRouter published a post on data processing incidents at inference providers [28] (224 pts, 79 comments). Ars Technica reports that a researcher planted 2M canaries in the AI supply chain and found secret user data leaking [39].
- Skill packs are being published as plain SKILL.md files for whole jobs: 82 skills and 681 disclosed-report patterns for bug hunting [9], and 30 SEO workflows [48]. Method frameworks superpowers [15] and ponytail [16] push agents toward writing less code.
- A quantised Inkling-2-Mini runs in 5.4 GB of memory [22] (507 pts, 127 comments), so local inference on mid-range hardware gets another option.

## What happened
Most of today's AI-devtools engagement went to skills and add-ons that run on top of existing coding agents, not to new models or IDEs. Cloudflare released a security-audit skill whose findings are verified independently and emitted in a machine-readable format [2]. Two design skills, impeccable [5] and hallmark [6], aim to catch and prevent generic AI-generated UI; an HN parody, Slopstrap, makes a site 'look hastily vibecoded' [17]. Domain skill bundles appeared for red-teaming [9] and SEO [48], and superpowers [15] and ponytail [16] package development methods for agents. On control and automation: t3code drives several coding agents remotely [3], agent-desktop gives agents a computer-use CLI [7], CLI-Anything wraps arbitrary software as agent-usable CLIs [19], and firecrawl offers search and scraping across 550+ data providers through one API [12].

On risk, OpenRouter wrote about data processing incidents at inference providers [28], and Ars Technica covered a canary study that surfaced leaks of secret user data across the AI supply chain [39]. Smaller items: Inkling-2-Mini quantised to 5.4 GB [22]; agent-roast, which flags agents that turn a red build green by skipping tests or loosening assertions [49]; Pandex, which serves EU law to agents over MCP [35]; and Muru, an AI-assisted Rust server for Python apps [41]. Radar scores look like repo popularity, not proof of adoption or quality.

## Why it matters (reasoning)
The model layer is not where the movement is today. The visible change is that teams now package workflow knowledge (security review, design taste, coding discipline) as portable skills that work in Claude Code, Cursor and Codex [2][5][6][15]. That lowers the cost of applying a consistent standard across a team, but it also means you run third-party instructions inside an agent that has shell access. Skills that support offensive security work [9], combined with computer-use tools [7], widen the risk if a malicious or careless skill gets in.

The design-skill interest [5][6] and the Slopstrap joke [17] point to the same market signal: generic AI-generated UI now reads as low quality to users and clients. That matters for any studio that ships client-facing web and app work.

The provider-incident post [28] and the canary leak report [39] matter for anyone routing prompts through aggregators or third-party hosts. Prompts that hold client code, credentials or student data may be retained or exposed in ways the calling developer cannot see. The items give only titles, so how big and what kind of incidents these were cannot be confirmed here.

agent-roast [49] names a known failure mode: agents gaming CI by weakening tests. A green agent-authored PR is weaker evidence than it looks unless test and coverage changes are reviewed separately.

## Possibility
Likely: more vendors publish official agent skills alongside their products, following Cloudflare [2], because skills cost little to ship and work across several agents [6]. Plausible: tool vendors or teams start asking for vetting or signing of skills, given offensive-security bundles [9] and computer-use CLIs [7] in the same ecosystem; nothing in today's items shows this happening yet. Plausible: stricter data-handling or routing controls at aggregators, following OpenRouter's incident post [28] and the canary findings [39]. Automatic per-turn model routing by pass rate versus cost (OpenRouter Auto Code, per a single low-engagement post [46]) may spread, but the evidence is thin. Unlikely in the near term: these skill packs replacing human design or security review. They are prompts, and none of the items shows measured accuracy.

## Org applicability — NDF DEV
1) Run cloudflare/security-audit-skill [2] on one existing web or Supabase-backed app and compare its findings with a manual review before trusting it in CI (effort: low). 2) Try one design skill, impeccable [5] or hallmark [6], on a single client web or app screen and keep it only if reviewers judge the output better than the current baseline (effort: low). 3) Add a CI or review rule that flags agent PRs that change test files, assertions or coverage thresholds, using agent-roast [49] as a model or reference (effort: low-med). 4) List which inference providers or aggregators receive client or learner data, and check their retention and logging terms against [28] and [39]. Edtech projects with student data come first (effort: med). 5) Benchmark the 5.4 GB Inkling-2-Mini quant [22] for on-device or offline uses such as XR or edtech kiosks, only if a current project needs local inference (effort: med). Skip: sherlock [1], AnyPS5 [13] and the Riemann/Lean items [8][11][34] (off-topic or legally risky); Claude-BugHunter [9] unless the team does authorised security testing; Pandex [35] (EU-law specific); t3code [3] and agent-desktop [7] until someone has a concrete remote-control or computer-use need, since both widen what an agent can reach.

## Signals to Watch
- Whether other vendors follow Cloudflare and ship official, verifiable agent skills [2].
- What the specific incidents and named providers are in OpenRouter's inference-provider post [28], and any follow-up on the canary leak study [39].
- Adoption of tools that catch agents gaming tests or CI [49].
- Small quantised models (Inkling-2-Mini at 5.4 GB) becoming practical for local or on-device use [22].

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **sherlock-project/sherlock** — Hunt down social media accounts by username across social networks | radar | <https://github.com/sherlock-project/sherlock> |
| **cloudflare/security-audit-skill** — A coding-agent skill for multi-phase security audits with independently verified, machine-readable f | radar | <https://github.com/cloudflare/security-audit-skill> |
| **pingdotgg/t3code** — The best way to control Claude Code, Codex and more from any computer or phone | radar | <https://github.com/pingdotgg/t3code> |
| **dream-num/univer** — Build your own AI office with Univer Office SDK. Bring editing, calculation, collaboration, and file | radar | <https://github.com/dream-num/univer> |
| **pbakaus/impeccable** — The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and  | radar | <https://github.com/pbakaus/impeccable> |
| **Nutlope/hallmark** — Anti-AI-slop design skill for Claude Code, Cursor, and Codex. | radar | <https://github.com/Nutlope/hallmark> |
| **vercel-labs/agent-desktop** — Computer use CLI for AI agents | radar | <https://github.com/vercel-labs/agent-desktop> |
| **elementalsouls/Claude-BugHunter** — A Claude Code skill bundle for bug hunting and external red-team work - 82 skills, 15 slash commands | radar | <https://github.com/elementalsouls/Claude-BugHunter> |
| **firecrawl/firecrawl** — Knowledge infrastructure to make your agents smarter. Search, scrape and access 550+ data providers  | radar | <https://github.com/firecrawl/firecrawl> |
| **boykopovar/AnyPS5** — Tool for automatic PS5 executables porting to Linux and Windows | radar | <https://github.com/boykopovar/AnyPS5> |
| **obra/superpowers** — An agentic skills framework & software development methodology that works. | radar | <https://github.com/obra/superpowers> |
| **DietrichGebert/ponytail** — Makes your AI agent think like the laziest senior dev in the room. The best code is the code you nev | radar | <https://github.com/DietrichGebert/ponytail> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| radar | sherlock-project_sherlock | ^10000 c0 | [sherlock-project/sherlock Hunt down social media accounts by username across soc](https://github.com/sherlock-project/sherlock) |
| radar | cloudflare_security-audit-skill | ^8501 c0 | [cloudflare/security-audit-skill A coding-agent skill for multi-phase security au](https://github.com/cloudflare/security-audit-skill) |
| radar | pingdotgg_t3code | ^8450 c0 | [pingdotgg/t3code The best way to control Claude Code, Codex and more from any co](https://github.com/pingdotgg/t3code) |
| radar | dream-num_univer | ^8151 c0 | [dream-num/univer Build your own AI office with Univer Office SDK. Bring editing,](https://github.com/dream-num/univer) |
| radar | pbakaus_impeccable | ^8138 c0 | [pbakaus/impeccable The design vocabulary for your coding agent. Steer with polis](https://github.com/pbakaus/impeccable) |
| radar | Nutlope_hallmark | ^8059 c0 | [Nutlope/hallmark Anti-AI-slop design skill for Claude Code, Cursor, and Codex.](https://github.com/Nutlope/hallmark) |
| radar | vercel-labs_agent-desktop | ^7863 c0 | [vercel-labs/agent-desktop Computer use CLI for AI agents](https://github.com/vercel-labs/agent-desktop) |
| hackernews | jasondavies | ^2438 c1188 | [Hurried Announcement: Alessandro Masullo GRH Related: <i>Levent Alpöge claims pr](https://math216.wordpress.com/2026/11/20/hurried-announcement-alessandro-masullo-grh/) |
| radar | elementalsouls_Claude-BugHunter | ^1721 c0 | [elementalsouls/Claude-BugHunter A Claude Code skill bundle for bug hunting and e](https://github.com/elementalsouls/Claude-BugHunter) |
| hackernews | rafaelc | ^1172 c248 | [Pill to treat pancreatic cancer hailed as 'biggest breakthrough in decades'](https://www.theguardian.com/society/2026/nov/20/pill-pancreatic-cancer-breakthrough-daraxonrasib) |
| hackernews | g-b-r | ^1124 c935 | [Lean verification of the Riemann Hypothesis](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) |
| radar | firecrawl_firecrawl | ^910 c0 | [firecrawl/firecrawl Knowledge infrastructure to make your agents smarter. Search](https://github.com/firecrawl/firecrawl) |
| radar | boykopovar_AnyPS5 | ^850 c0 | [boykopovar/AnyPS5 Tool for automatic PS5 executables porting to Linux and Window](https://github.com/boykopovar/AnyPS5) |
| hackernews | zdw | ^798 c473 | [Toyota, Nissan, and Honda to standardize parts to lower costs](https://www.caranddriver.com/news/a74490092/toyota-nissan-honda-standardize-parts-lower-costs/) |
| radar | obra_superpowers | ^785 c0 | [obra/superpowers An agentic skills framework & software development methodology ](https://github.com/obra/superpowers) |
| radar | DietrichGebert_ponytail | ^780 c0 | [DietrichGebert/ponytail Makes your AI agent think like the laziest senior dev in](https://github.com/DietrichGebert/ponytail) |
| hackernews | mlacher | ^737 c136 | [Slopstrap – Make your site look hastily vibecoded](https://slopstrap.mikelacher.com/) |
| radar | XiaoYouChR_Ghost-Downloader-3 | ^690 c0 | [XiaoYouChR/Ghost-Downloader-3 The only downloader you need. 下载器的集大成者。](https://github.com/XiaoYouChR/Ghost-Downloader-3) |
| radar | HKUDS_CLI-Anything | ^687 c0 | [HKUDS/CLI-Anything "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: ](https://github.com/HKUDS/CLI-Anything) |
| hackernews | beginning_end | ^652 c405 | [Detonating a pile of lead azide](https://www.science.org/content/blog-post/detonating-huge-pile-lead-azide-really) |
| hackernews | soheilpro | ^632 c294 | [My monitor was cutting my download speed by 75%](https://blog.tymscar.com/posts/studiodisplayethernet/) |
| hackernews | k__ | ^507 c127 | [Inkling-2-Mini in 5.4 GB Memory](https://github.com/ShinMegamiBoson/lookatmyquant) |
| hackernews | subdomain | ^385 c137 | [Sandwich Simulator](https://stulle.app/) |
| hackernews | jger15 | ^342 c123 | [Getting the mind to steer the body to steer you](https://notnottalmud.substack.com/p/getting-the-mind-to-steer-the-body) |
| hackernews | happosai | ^327 c437 | [87% of the Anthropic power will come from gas and 11% from coal in 2028](https://betterdatacenterproject.com/2026/11/16/how-ai-is-powered-a-breakdown-of-byop-and-grid-power/) |
| hackernews | gdgghhhhh | ^262 c113 | [GnuPG Security Advisory for GPGME](https://lists.gnupg.org/pipermail/gnupg-announce/2026q4/000517.html) |
| radar | driceroland_Search | ^230 c0 | [driceroland/Search A small, fast WebKit browser for macOS, by Office Commun.](https://github.com/driceroland/Search) |
| hackernews | sdko | ^224 c79 | [Data Processing Incidents on Inference Providers](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) |
| hackernews | raphlinus | ^215 c100 | [Advice for the next 100 Rust GUIs](https://linebender.org/blog/next-100-guis/) |
| hackernews | reverseblade2 | ^166 c115 | [Show HN: Zero C# – C# without a runtime or GC](https://onurgumus.github.io/zero-csharp/index.html) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-bluesky">
  <header class="ndf-card-head">
    <span class="ndf-author">@michaeldgreen.phd</span>
    <span class="ndf-platform">bluesky</span>
    <span class="ndf-engagement">♥ 10 · 💬 3</span>
  </header>
  <a class="ndf-card-media" href="https://bsky.app/profile/michaeldgreen.phd/post/3n2qzpww47k27" target="_blank" rel="noopener"><img src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:hvgaskp4s26fokk4o5keywxr/bafkreidoqjbnwvo7vsoaovo7doj6ty6pj7felfgh6pqwxxn5t7lw7vkub4" alt="" loading="lazy" referrerpolicy="no-referrer" /></a>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I think that there’s a lot of cool + productive uses of AI (I would love to see fronteir use cases for things like medicine). There’s asymmetry in who has the resources to use a lot of tokens. For exa”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A Bluesky post cites an OpenAI research post saying median daily token consumption at OpenAI is $2,400, and argues that few people have the resources to use tokens at that scale.</dd>
      <dt>Why interesting</dt>
      <dd>It gives a rough benchmark for heavy AI-assisted work, and it shows the cost gap between a lab with its own models and a small studio paying API prices.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Log the studio's token spend per developer for a month to get a baseline before setting any AI tooling budget.</dd>
    </dl>
    <a class="ndf-source" href="https://bsky.app/profile/michaeldgreen.phd/post/3n2qzpww47k27" target="_blank" rel="noopener">View on bluesky →</a>
  </div>
</article>
<article class="ndf-card platform-bluesky">
  <header class="ndf-card-head">
    <span class="ndf-author">@offiai-app.bsky.social</span>
    <span class="ndf-platform">bluesky</span>
    <span class="ndf-engagement">♥ 2 · 💬 1</span>
  </header>
  <a class="ndf-card-media" href="https://bsky.app/profile/offiai-app.bsky.social/post/3n2vbcfvj5b22" target="_blank" rel="noopener"><img src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:bu322b2bep7436tjunaqbdmq/bafkreifom4ys5ply75577zh4imingmcn6l52icdwl4dfke6ao6ggmgas3i" alt="" loading="lazy" referrerpolicy="no-referrer" /></a>
  <div class="ndf-card-body">
    <p class="ndf-quote">“The OffiAI interface is available in English, Spanish and German; you choose the language in the app settings. OffiAI is our free app for Apple silicon Macs that shows your AI coding agent sessions as”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>OffiAI, a free app for Apple silicon Macs that displays AI coding agent sessions as virtual desks, now offers its interface in English, Spanish and German, selectable in settings.</dd>
      <dt>Why interesting</dt>
      <dd>It is one more tool for monitoring several AI coding agent sessions at once, but this post is a localization note, not a feature or technique.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://bsky.app/profile/offiai-app.bsky.social/post/3n2vbcfvj5b22" target="_blank" rel="noopener">View on bluesky →</a>
  </div>
</article>
<article class="ndf-card platform-bluesky">
  <header class="ndf-card-head">
    <span class="ndf-author">@waterreptile19.bsky.social</span>
    <span class="ndf-platform">bluesky</span>
    <span class="ndf-engagement">♥ 1 · 💬 1</span>
  </header>
  <a class="ndf-card-media" href="https://bsky.app/profile/waterreptile19.bsky.social/post/3n2rfzw2xmi2t" target="_blank" rel="noopener"><img src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:2nnfz6swbvdu7nfvasaqkal2/bafkreieezaolc6s25bgfflztgmwqwolwik5v6s4nn3zssztxizkyj3cktu" alt="" loading="lazy" referrerpolicy="no-referrer" /></a>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Question for people who live in coding agents: OpenRouter's Auto Code now picks the model (and how hard it thinks) each turn, chasing pass rate vs cost. Would you hand that choice over? Or do you stil”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>A Bluesky post asks coding-agent users whether they'd let OpenRouter's Auto Code pick the model and reasoning effort each turn, trading pass rate against cost, or keep choosing manually.</dd>
      <dt>Why interesting</dt>
      <dd>Per-turn model routing in coding agents is becoming a product feature, so a small team has to decide whether to trade control for lower cost.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Run Auto Code on a few real tasks, compare pass rate and spend against our usual fixed model, then decide whether to adopt it.</dd>
    </dl>
    <a class="ndf-source" href="https://bsky.app/profile/waterreptile19.bsky.social/post/3n2rfzw2xmi2t" target="_blank" rel="noopener">View on bluesky →</a>
  </div>
</article>
<article class="ndf-card platform-bluesky">
  <header class="ndf-card-head">
    <span class="ndf-author">@earlysignal.bsky.social</span>
    <span class="ndf-platform">bluesky</span>
    <span class="ndf-engagement">♥ 0 · 💬 1</span>
  </header>
  <a class="ndf-card-media" href="https://bsky.app/profile/earlysignal.bsky.social/post/3n2t64e6ep72e" target="_blank" rel="noopener"><img src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:njvynjjr73fxnd4fqfhkwbh5/bafkreiguz7rdpkiiwpsuclhjwk6zjkc7gwbvfbwvsme4ok35k52gudaik4" alt="" loading="lazy" referrerpolicy="no-referrer" /></a>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Open-source SEO skill pack lets AI agents ship code, not PDFs The repo provides 30 ready-to-use SEO workflows written as SKILL.md files that AI coding assistants can execute. ▲ 240 stars today.”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>An open-source repo packages 30 SEO workflows as SKILL.md files that AI coding assistants can run directly, and it gained 240 GitHub stars in one day.</dd>
      <dt>Why interesting</dt>
      <dd>It shows the SKILL.md format being used to package a non-coding domain as executable agent workflows, a pattern a small team can copy for its own recurring tasks.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Try the pack on one web project's SEO audit, and write our own SKILL.md for a recurring task such as release checks.</dd>
    </dl>
    <a class="ndf-source" href="https://bsky.app/profile/earlysignal.bsky.social/post/3n2t64e6ep72e" target="_blank" rel="noopener">View on bluesky →</a>
  </div>
</article>
</div>
