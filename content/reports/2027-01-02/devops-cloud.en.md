---
type: social-topic-report
date: '2027-01-02'
topic: devops-cloud
lang: en
pair: devops-cloud.th.md
generated_at: '2027-01-02T03:31:04+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 170
salience: 0.74
sentiment: mixed
confidence: 0.62
tags:
- supabase
- security
- datadog
- vercel
- cloudflare
- ci-cd
thumbnail: https://pbs.twimg.com/media/Ha9R6nlWAAACubT.jpg
---

# DevOps & Cloud — 2027-01-02

## TL;DR
- Supabase projects are under active attack: @kiwicopple reported brute force attacks on 'several customer projects across the platform' on New Year's Day and told users to tighten project security the same day [15].
- Datadog was reportedly breached: an intruder accessed an internal system and used a key stored there to reach a business partner's data. Datadog has reportedly removed the access and blocked the IP addresses involved [7][12][42].
- A SpaceX acquisition of Vercel is unconfirmed. The speculation stems from a New Year's post by Vercel's CEO, 'Get ready for takeoff' [37][44]; posts stating it as fact cite no confirmation [2][9].
- Supabase's 2026 recap lists passkeys, custom OAuth/OIDC providers, Declarative Schemas 2.0, pg-delta, and local development without Docker [10].
- One developer reports using Opus 5.6 to move some private repos from GitHub Actions to Cloudflare Workers + Containers in 2.5 hours; the visible text gives no cost or reliability figures [18].

## What happened
Two security events matter most. @kiwicopple reported brute force attacks against several Supabase customer projects and urged immediate hardening; the supplied text is cut off before the detailed guidance, so the attack target (auth, database passwords, or API) is not known from this item [15]. Separately, posts citing The Information say hackers breached a Datadog system and accessed partner data [7][12], with one account saying a key stored in the internal system was the route to the partner [42].

On platforms, speculation that SpaceX will buy Vercel spread after a short post by Vercel's CEO, and no item contains confirmation from either company [37][44]. Supabase published a 2026 feature recap [10]. Cloudflare was reported to have open sourced @cloudflare/computer, a persistent workspace for AI agents that runs inside a Durable Object [16][60]. Independent developers posted a Postgres-on-Durable-Objects project called blobgres [24] and a small self-hosted PostHog alternative called Bloodstat [3]. Netlify's @biilmann reported more than 130,000 signups in one day [40].

## Why it matters (reasoning)
The Supabase warning is the only item that calls for same-day action from a team running production Next.js + Supabase apps. Brute force attempts succeed against weak or reused credentials and missing rate limits, and even failed attempts can add auth traffic and log noise. It was posted on a public holiday, when response is slowest [15].

The Datadog report shows a different risk: credentials stored in an operations tool can expose a connected company [42]. The same pattern applies to any studio that keeps database, deploy, or cloud keys in monitoring and CI systems. Nothing in the items says ordinary Datadog customers were affected; the reports refer to partner data [12].

The Vercel rumor has high engagement and low evidence. Ownership changes can eventually affect pricing and roadmap, but no item reports a change to either, so it does not justify migration work now [37][44]. The Cloudflare items point to growing interest in running CI, agent workspaces, and databases on Workers, Containers, and Durable Objects, but they are announcements and single-user reports rather than production evidence [16][18][24].

## Possibility
Likely: further guidance from Supabase on the brute force activity, since several projects are affected and the warning was framed as urgent [15]. Plausible: more detail on the Datadog breach, including which partner was reached, because current posts rest on one outlet's report [12][42]. Plausible but unproven: a Vercel deal or a different announcement; the CEO's post is ambiguous and nothing is confirmed [37][44]. Unlikely: immediate disruption for Vercel customers, since no item reports a service, contract, or pricing change [44]. Plausible: more small teams test Cloudflare for CI, though one migration report does not establish savings [18].

## Org applicability — NDF DEV
Do now:
- Harden every production Supabase project (effort: low-med) [15]. Read the full post first, because the supplied text is truncated. Our suggested baseline, not taken from the post: rotate weak database passwords, require MFA on dashboard accounts, review auth rate limits and CAPTCHA, restrict direct database access where possible, confirm RLS on exposed tables, and check auth logs since 31 December for spikes in failed logins.
- Inventory secrets held in observability and CI tools (effort: low-med) [42]. Remove unused keys, reduce scopes, and rotate long-lived ones. If any project uses Datadog, check for a direct notice from the company.

Schedule:
- Trial Supabase local development without Docker and Declarative Schemas 2.0 / pg-delta on a non-production project (effort: med) [10]. Check the generated migrations by hand before adopting them.
- Evaluate passkeys for one client app with password login (effort: med) [10].
- If GitHub Actions spend is material, move one low-risk private repo to Cloudflare Workers + Containers and compare cost, run time, and failure rate (effort: med) [18]. Do not migrate production deploy pipelines on this evidence.

Skip:
- Moving off Vercel because of the SpaceX rumor [37][44].
- blobgres for client data; it is a newly posted individual project with no production record in the items [24].
- Replacing PostHog with Bloodstat based on the author's own '500x faster' claim [3].
- @cloudflare/computer, unless a project needs persistent agent workspaces [16].

## Signals to Watch
- Supabase follow-up naming the attack vector, affected configurations, or changed platform defaults [15].
- An official Datadog statement on scope, especially whether customer credentials or telemetry were involved [12][42].
- Confirmation or denial from Vercel or SpaceX, followed by any change to pricing or terms [37][44].
- Published cost and reliability figures for CI on Cloudflare Workers + Containers [18].

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | MakisMedicine | ^5530 c117 | [BREAKING NEWS: Grok @bot takes down 13 more Fraudulent IVERMECTIN Websites set u](https://x.com/MakisMedicine/status/2139018802696220954) |
| x | wesbos | ^1910 c67 | [Spacex will acquire vercel, become a cloudflare competitor infrastructure is the](https://x.com/wesbos/status/2139121429593395534) |
| x | advany | ^1320 c50 | [I build PostHog in blood. Thank me later PostHog on your own server is 7.1 GB. M](https://x.com/advany/status/2138589304393719836) |
| x | itsmeekaran | ^743 c93 | [i swear 90% of vibe-coded apps can be hacked by a bored teenager. and yours is p](https://x.com/itsmeekaran/status/2138608131580350703) |
| x | HarshithLucky3 | ^704 c46 | [🚨 BREAKING: Looks like Antigravity is cleaner compared to what Codex and Claude ](https://x.com/HarshithLucky3/status/2138678364751970339) |
| x | ShamashAran | ^666 c17 | [Since California has decided to police the entire internet, you should fight bac](https://x.com/ShamashAran/status/2139087049710088554) |
| x | zerohedge | ^613 c26 | [*UNAUTHORIZED PARTY GAINED ACCESS TO DATADOG SYSTEM: INFORMATION *SENSITIVE INFO](https://x.com/zerohedge/status/2138691416117129539) |
| x | dwr | ^611 c88 | [Fatline is a private social network you host for your friends. Think of it as a ](https://x.com/dwr/status/2139059081981907219) |
| x | VoxLumin | ^603 c7 | [Breaking: SpaceX has acquired Vercel (not confirmed 100% but it doesn’t get much](https://x.com/VoxLumin/status/2139076340129157169) |
| x | supabase | ^566 c58 | [In 2026 we shipped - Passkeys - Custom OAuth and OIDC providers - X OAuth 2.0 - ](https://x.com/supabase/status/2138637572351897941) |
| x | ritakozlov | ^500 c7 | [poteto builds on cloudflare](https://x.com/ritakozlov/status/2138964516981604552) |
| x | DeItaone | ^493 c27 | [$DDOG - HACKERS BREACHED DATADOG SYSTEM, ACCESSED PARTNER DATA - THE INFORMATION](https://x.com/DeItaone/status/2138690280974909713) |
| x | kmeanskaran | ^471 c8 | [learning all of these was 2025 thing. in 2027, python -> agentic ai -> ml algos ](https://x.com/kmeanskaran/status/2138891025104187642) |
| x | freeCodeCamp | ^465 c17 | [Production AI automation takes more than connecting a few apps. In this course, ](https://x.com/freeCodeCamp/status/2138924641934610833) |
| x | kiwicopple | ^462 c44 | [We’re seeing brute force attacks on several customer projects across the platfor](https://x.com/kiwicopple/status/2138745235505348728) |
| x | mayorxbt | ^429 c36 | [holy shit, cloudflare just open sourced a computer for your AI agent this is how](https://x.com/mayorxbt/status/2138911479399064050) |
| x | parthingle_x | ^360 c39 | [Factory opening day today](https://x.com/parthingle_x/status/2138951656234516600) |
| x | WalshyDev | ^347 c34 | [Told Opus 5.6 to move some of my private repos off GitHub Actions and onto @Clou](https://x.com/WalshyDev/status/2138831369124073523) |
| x | alpaysh | ^283 c9 | [Vercel might be acquired by SpaceX soon, i just can't prove it yet](https://x.com/alpaysh/status/2138982890360946855) |
| x | MrAhmadAwais | ^263 c75 | [2026 was my best year as a founder. Command Code hit $12.6M ARR in 8 months: > $](https://x.com/MrAhmadAwais/status/2138999434168184975) |
| x | ashnwor | ^263 c4 | [bloodpdf v1.8.0 turned out to be an even bigger release than we expected: 635 co](https://x.com/ashnwor/status/2138833956170534947) |
| x | guncadindex | ^256 c9 | [2026 was a hell of a year. Within that time, guncad as a whole, not just the Ind](https://x.com/guncadindex/status/2138877996064755989) |
| x | chrismaddern | ^250 c11 | [good secrity advice - filter your DNS the simplest & fastest way is to set your ](https://x.com/chrismaddern/status/2139024052568101189) |
| x | linesofcode | ^242 c30 | [I built blobgres: serverless Postgres on @Cloudflare Durable Objects, backed by ](https://x.com/linesofcode/status/2139018169234923837) |
| x | MilaChervenkova | ^239 c60 | [I run 40 affiliate EMD websites. My goal by mid 2027 is 100. Here's my entire 12](https://x.com/MilaChervenkova/status/2138920951286817058) |
| x | jsnnsa | ^238 c26 | [I've been thinking about "Intellgence isn't all you need" a lot lately and I act](https://x.com/jsnnsa/status/2138704075235475933) |
| x | MelkeyDev | ^226 c20 | [Joining Vercel was a huge 2026 highlight for me](https://x.com/MelkeyDev/status/2139092141561549040) |
| x | DailyAIObserver | ^223 c2 | [If you learn AI Infrastructure Engineering, you will never be unemployed again. ](https://x.com/DailyAIObserver/status/2138846740849832161) |
| x | RealSimpleAriel | ^214 c19 | [$DDOG Hackers Breached Datadog System, Accessed Partner Data - The Information L](https://x.com/RealSimpleAriel/status/2138690601587810809) |
| x | CommandCodeAI | ^205 c49 | [Happy New Year! In 2026, Command Code grew from 0 to 2M developers, $12.6M ARR, ](https://x.com/CommandCodeAI/status/2139036578932797702) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@MakisMedicine</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 5530 · 💬 117</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/MakisMedicine/status/2139018802696220954">View @MakisMedicine on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“BREAKING NEWS: Grok @bot takes down 13 more Fraudulent IVERMECTIN Websites set up by Canadian govt officials in Dec 2026 !! The Epstein class pharma mafia is relentless but we are taking them down onc”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>X user @MakisMedicine claims Grok helped take 13 of 16 alleged scam ivermectin sites offline; the post shows no evidence that Canadian officials set them up.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/MakisMedicine/status/2139018802696220954" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@wesbos</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1910 · 💬 67</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/wesbos/status/2139121429593395534">View @wesbos on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Spacex will acquire vercel, become a cloudflare competitor infrastructure is the moat”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Developer Wes Bos predicts SpaceX will buy Vercel to rival Cloudflare, amid rumors from CEO Guillermo Rauch's cryptic New Year post; no deal is confirmed.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/wesbos/status/2139121429593395534" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@advany</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1320 · 💬 50</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/advany/status/2138589304393719836">View @advany on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I build PostHog in blood. Thank me later PostHog on your own server is 7.1 GB. Mine is 1.7 MB. 500x faster! Same SDK. You change 2 lines. Meet Bloodstat 🩸 https://t.co/xuxaVExr0E”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@advany launched Bloodstat, a self-hosted PostHog analytics alternative using the same SDK with a 2-line change, claiming 1.7 MB versus 7.1 GB for self-hosted PostHog and 500x more speed.</dd>
      <dt>Why interesting</dt>
      <dd>A much smaller analytics backend would cut server cost and upkeep for a small team, but the post gives no benchmark method or feature comparison with PostHog.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Test Bloodstat on a non-production web app, checking feature coverage, license, data retention and actual resource use before considering it for self-hosted analytics.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/advany/status/2138589304393719836" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@itsmeekaran</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 743 · 💬 93</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/itsmeekaran/status/2138608131580350703">View @itsmeekaran on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“i swear 90% of vibe-coded apps can be hacked by a bored teenager. and yours is probably getting hacked in 2027. so let Claude do it first. i have a claude code command called /breakit and its only job”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>X user @itsmeekaran shared a prompt for their /breakit Claude Code command: the AI attacks your own app (auth bypass, ID tampering, price edits, exposed API keys), fixes it and retests.</dd>
      <dt>Why interesting</dt>
      <dd>Asking an AI to attack the code with named test cases gives a small team concrete checks to run before release, instead of a yes-or-no answer on whether the app is secure.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Save these attack cases as a Claude Code command, run it against a staging copy of one web app with test data, and review each fix before merging.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/itsmeekaran/status/2138608131580350703" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@HarshithLucky3</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 704 · 💬 46</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/HarshithLucky3/status/2138678364751970339">View @HarshithLucky3 on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“🚨 BREAKING: Looks like Antigravity is cleaner compared to what Codex and Claude Desktop apps collect I did the same deep audit with Gemini Neon on Antigravity (v44.9.1) on my Windows laptop and here i”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>An X user's own AI-assisted audit claims Google's Antigravity 44.9.1 on Windows collects less than the Codex and Claude desktop apps, but still reads MachineGuid and sends Google telemetry.</dd>
      <dt>Why interesting</dt>
      <dd>AI coding apps can read source code; the post alleges one uploads local Git diffs despite opt-outs. These are one user's unverified findings and matter for teams handling private repos.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Check the data-collection settings in each AI coding app the team uses, and confirm these claims against vendor documentation before changing tools.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/HarshithLucky3/status/2138678364751970339" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ShamashAran</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 666 · 💬 17</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ShamashAran/status/2139087049710088554">View @ShamashAran on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Since California has decided to police the entire internet, you should fight back, and block California users (or at least force them to use A VPN) EVEN IF you're not hosting anything even remotely NS”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>An X user urges site owners to block California visitors in protest at the state's internet regulation, using a Cloudflare Redirect Rule on region code CA. The post does not name the law.</dd>
      <dt>Why interesting</dt>
      <dd>Cloudflare Redirect Rules can restrict access by US state without app code changes; the landing page must be excluded from the rule to avoid a redirect loop.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">If a project needs state-level restrictions, test this rule type on staging and type the expression by hand, since X's t.co links have garbled the one in the post.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ShamashAran/status/2139087049710088554" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@zerohedge</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 613 · 💬 26</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/zerohedge/status/2138691416117129539">View @zerohedge on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“*UNAUTHORIZED PARTY GAINED ACCESS TO DATADOG SYSTEM: INFORMATION *SENSITIVE INFO WAS OBTAINED BY UNAUTHORIZED PARTY: INFORMATION”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@zerohedge reports that an unauthorized party accessed a system at Datadog, a cloud monitoring provider, and obtained sensitive information; the post gives no scope, date or source link.</dd>
      <dt>Why interesting</dt>
      <dd>Monitoring services can hold logs and cloud integration credentials, so a breach at the vendor can affect its customers; the post does not say whether customer data was involved.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Check whether the studio uses Datadog; if so, read its official security notice and review the API keys and cloud integrations connected to it.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/zerohedge/status/2138691416117129539" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@dwr</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 611 · 💬 88</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/dwr/status/2139059081981907219">View @dwr on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Fatline is a private social network you host for your friends. Think of it as a group chat that can scale to 30-40 people. It has a text post feed, stories and an ephemeral chat. Open source. iPhone a”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Fatline is an open-source private social network for 30-40 friends, with a text feed, stories, ephemeral chat, iPhone and web clients, self-hosted on Cloudflare for about $10 a month.</dd>
      <dt>Why interesting</dt>
      <dd>It gives a small team a readable example of a feed, stories and chat app on web and iPhone, with a stated hosting cost for a small group on Cloudflare.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Skim the Fatline repo and note how its chat, stories and Cloudflare setup are built, as a reference for the next small community or class app on the web stack.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/dwr/status/2139059081981907219" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
