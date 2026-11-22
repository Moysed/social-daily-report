---
type: social-topic-report
date: '2026-11-22'
topic: ai-builders-watchlist
lang: en
pair: ai-builders-watchlist.th.md
generated_at: '2026-11-22T15:28:09+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 39
salience: 0.35
sentiment: mixed
confidence: 0.55
tags:
- ai-reply-spam
- claude-code
- ffmpeg
- gpu-rental
- youth-social
- indie-builders
thumbnail: https://pbs.twimg.com/media/HXrIvw4WwAAxcxE.png
---

# AI Builders Watchlist — 2026-11-22

## TL;DR
- levelsio is running an AI-reply-spam blocklist of about 4,000 accounts. He reports 3 false positives (under 0.1%), one false negative, manual review with an appeal path, and says X is using his blocklist data in its own anti-spam work [23][26][37].
- Greg Isenberg's top post (score 2,701) says there is a big opportunity in safe, unstructured hangouts for tweens and teens. His reasoning is that kids no longer roam neighborhoods, so they spend that time on TikTok and Roblox [1].
- A tip that got 1,064 engagement: ask Claude to speed up ffmpeg generation of AI videos by using Apple's VideoToolbox hardware encoder [3].
- Riley Brown says he has spent about a month having Claude Code rent GPUs to run Blender and fine-tune AI models. He has not shared a write-up yet [6].
- jackfriks changed his $100k hackathon prize pool so it pays several winners instead of one. Placements stay provisional until reported profit is verified [11][17].

## What happened
Most of the conversation was levelsio's campaign against AI-generated reply spam on X. He compared it to graffiti on other people's posts [10], called out a product (ClimbX) that writes replies in the user's own voice [19], and shared his blocklist numbers: about 4,000 accounts, 3 false positives, 1 false negative, with manual checks and appeals [26][37]. He says X is working on the problem using his blocklist data [23], and he is coordinating with a third-party detector, AIReplyCheck [29][30].

The rest were standalone posts. Greg Isenberg described offline and online spaces for teens as an opportunity [1]. A practitioner shared a one-line Claude prompt for hardware-accelerated ffmpeg on Macs [3]. Riley Brown showed Claude Code renting GPUs for Blender and model fine-tuning [6], and posted a podcast clip where Suhail tells engineers to 'scale up your ambition' as software engineering feels threatened [8]. jackfriks posted hackathon logistics and a Black Friday sale for his scheduling tool postbridge [11][14][17]. Several high-scoring levelsio posts react to an unnamed speaker and carry no usable content [2][4][18].

## Why it matters (reasoning)
The reply-spam fight shows that AI-generated engagement is now treated as a cost to a platform, not as growth. Well-known builders are maintaining blocklists, and levelsio says X uses his data [23]. Accounts that post AI-drafted replies or comments face reputational damage and a real chance of being blocked [19][24]. That matters for any studio that uses AI tools to run its social presence.

The Claude Code examples [3][6] continue a pattern of coding agents running infrastructure and media pipelines, not just writing code. Renting GPUs is the riskier case, because an agent that can start paid machines can also leave them running. [6] is a demo with no details on cost, safeguards or failures.

Greg Isenberg's teen-hangout claim [1] is an opinion, not data. It does match a known pattern: Roblox-style shared spaces stand in for physical hangouts. That is directly relevant to studios building games, XR and learning products for young users.

## Possibility
Likely: X ships or expands automated filtering of AI replies. levelsio says X is already working on it with his blocklist data [23], and outside tools like AIReplyCheck exist [29]. Plausible: agents renting GPUs becomes a common workflow for 3D and fine-tuning jobs, with Riley Brown's longer video due soon [6]; the cost and safety story is still unproven. Plausible but speculative: more builders chase youth-focused social or maker spaces [1]; the post gives no market evidence. Unlikely to matter: the 'AI videos are finally cracked' post [7], which comes with no supporting detail.

## Org applicability — NDF DEV
1) Studio social accounts: don't use AI auto-reply or 'voice-cloned' reply tools for marketing NDF DEV games or edutech. Write replies by hand. Effort: low [10][19][26]. 2) Video pipelines on Mac: if anyone renders trailers or edutech clips with ffmpeg on Apple hardware, test the VideoToolbox encoders (h264_videotoolbox / hevc_videotoolbox) against the current software encoding and measure speed and quality before switching. Effort: low [3]. 3) Agent-run GPU jobs: if you try letting Claude Code rent GPUs for Blender renders or fine-tuning, put a hard spending cap and an automatic shutdown in place before the agent can start anything. Wait for Riley Brown's longer write-up before relying on it. Effort: med [6]. 4) Product discovery: for XR, Unity or edutech pitches, look at a moderated, safety-first space for tweens to hang out or make things. Treat it as a hypothesis to test with schools and parents, not a proven market. Effort: med [1]. Skip: the hackathon leaderboard and the postbridge sale [11][14][17], the speaker reactions [2][4][18], the 'cracked' AI video claim [7], and the general cheering for model competition [5].

## Signals to Watch
- Whether X announces built-in detection or filtering of AI replies, building on levelsio's blocklist work [23]
- Riley Brown's promised longer video on Claude Code renting GPUs: look for cost numbers and safeguards [6]
- Whether AIReplyCheck starts publishing its evidence or merges into levelsio's list [28][29]
- Follow-up threads from Greg Isenberg on youth hangouts or maker spaces with actual data [1]

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | gregisenberg | ^2701 c137 | [More REALLY big opportunities right now: 1. build for safe, unstructured hangout](https://x.com/gregisenberg/status/2124292261479321960) |
| x | levelsio | ^2666 c47 | [He's such an excellent speaker](https://x.com/levelsio/status/2124243178870255864) |
| x | 0xROAS | ^1064 c28 | [if you're using ffmpeg for ai videos say to claude: optimize ffmpeg generation s](https://x.com/0xROAS/status/2124231046249984048) |
| x | levelsio | ^893 c55 | [He literally just sounds like my group chats with my best friends](https://x.com/levelsio/status/2124419241252446690) |
| x | rileybrown | ^418 c52 | [I'm rooting for Google, OpenAI, Anthropic, SpaceX and Meta. Competition at the f](https://x.com/rileybrown/status/2124231393903559075) |
| x | rileybrown | ^154 c47 | [Let Claude Code rent GPU's I've been experimenting with this for the past month ](https://x.com/rileybrown/status/2124494355901640961) |
| x | 0xROAS | ^140 c2 | [ai videos are finally cracked 100% https://t.co/uklFanLOUj](https://x.com/0xROAS/status/2124271679555649728) |
| x | rileybrown | ^116 c19 | [Is Software Engineering Dead? Maybe. What should you do about it? "Scale up your](https://x.com/rileybrown/status/2124236237808558516) |
| x | levelsio | ^90 c55 | [Usually it's a rehash of the exact post they reply to with nothing added, often ](https://x.com/levelsio/status/2124495591715582103) |
| x | levelsio | ^72 c17 | [I think "graffiti all over other people's stuff" is a great metaphor for AI repl](https://x.com/levelsio/status/2124513170228146241) |
| x | jackfriks | ^60 c24 | [leaderboard update since we made an update yesterday to how the $100k prize pool](https://x.com/jackfriks/status/2124225138598297990) |
| x | levelsio | ^44 c6 | [@Gonzohall Even if approved in EU, it will take another 6 years of bureaucracy h](https://x.com/levelsio/status/2124268202901553407) |
| x | gregisenberg | ^32 c5 | [For more ideas/trends, you can go to https://t.co/ftvTrArPWm where I drop them. ](https://x.com/gregisenberg/status/2124293076776538124) |
| x | jackfriks | ^30 c12 | [black friday sale is live on @postbridge_ GLHF! if you are a monthly sub and wan](https://x.com/jackfriks/status/2124268897008488836) |
| x | levelsio | ^28 c10 | [@JustinasRoland0 Removed you now!](https://x.com/levelsio/status/2124220422182879354) |
| x | levelsio | ^27 c3 | [@Abdiraimov_ Asking for engagement isn't going to get you engagement Write a per](https://x.com/levelsio/status/2124462010335191410) |
| x | jackfriks | ^24 c16 | [please remember all leaderboard placements are not final until AFTER the hackath](https://x.com/jackfriks/status/2124498195044532436) |
| x | levelsio | ^23 c4 | [@kenwheeler His voice sounds so low energy and depressed, I can't identify with ](https://x.com/levelsio/status/2124477433168670828) |
| x | levelsio | ^19 c5 | [@DanielSmidstrup Also holy shit dude, your entire business is literally AI reply](https://x.com/levelsio/status/2124274700301869404) |
| x | levelsio | ^17 c7 | [@ThomasBurkhartB Nah it's not like that, it's if you use AI to reply spam](https://x.com/levelsio/status/2124270522959561213) |
| x | levelsio | ^16 c3 | [@eliana_jordan Same algo is a bit shit now](https://x.com/levelsio/status/2124480261094060353) |
| x | levelsio | ^16 c5 | [@pggalaviz @X Removed you now!](https://x.com/levelsio/status/2124251460997386687) |
| x | levelsio | ^14 c2 | [@JackEllis No they're working hard on it and using our data sets of blocklists!](https://x.com/levelsio/status/2124219241935299066) |
| x | levelsio | ^12 c1 | [@DanielSmidstrup Literally most of your replies are AI reply spam or general sho](https://x.com/levelsio/status/2124274508534022429) |
| x | levelsio | ^12 c1 | [@weswinder Doing nothing is "heavy handed" It destroys a social network](https://x.com/levelsio/status/2124219121063874821) |
| x | levelsio | ^10 c2 | [@shantanugoel We do manually check and review and people can appeal The false po](https://x.com/levelsio/status/2124515076954870024) |
| x | gregisenberg | ^10 c2 | [@aedanmcdermott i might only tweet 1x/day but i hope it's a valuable one](https://x.com/gregisenberg/status/2124299244639002704) |
| x | levelsio | ^8 c1 | [@axhoff @AIReplyCheck Ohhhhh the evidence? Good point, but without them it looks](https://x.com/levelsio/status/2124479205027217416) |
| x | levelsio | ^8 c1 | [@axhoff @AIReplyCheck Awesome work man, do you submit them to my list?](https://x.com/levelsio/status/2124476207060128240) |
| x | levelsio | ^7 c1 | [@axhoff @AIReplyCheck Awesome work man thanks! What do you mean positive example](https://x.com/levelsio/status/2124479002207244385) |


## Top Posts

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@gregisenberg</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2701 · 💬 137</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/gregisenberg/status/2124292261479321960">View @gregisenberg on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“More REALLY big opportunities right now: 1. build for safe, unstructured hangouts for tweens and teens. Kids don't roam neighborhoods anymore, so they live on TikTok and Roblox. Physical maker spaces,”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Greg Isenberg lists startup opportunities, including 'private, on-premise AI for hospitals, law firms and defense contractors that cannot send client data to cloud chatbots', plus teen offline spaces and pet health.</dd>
      <dt>Why interesting</dt>
      <dd>Only item 4 is dev-relevant: regulated sectors want AI but block cloud use, which points to a demand for self-hosted LLM deployments; the rest is general opinion.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/gregisenberg/status/2124292261479321960" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2666 · 💬 47</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2124243178870255864">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“He's such an excellent speaker”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@levelsio posts a one-line compliment calling an unnamed person 'such an excellent speaker'. The post names no talk, tool, release or lesson.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2124243178870255864" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@0xROAS</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1064 · 💬 28</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/0xROAS/status/2124231046249984048">View @0xROAS on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“if you're using ffmpeg for ai videos say to claude: optimize ffmpeg generation speed using Apple’s hardware encoder (VideoToolbox) https://t.co/O5DvY2wLuh”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>An X post advises prompting Claude to speed up ffmpeg AI-video generation by switching to Apple's VideoToolbox hardware encoder, which offloads encoding to the Mac's media engine.</dd>
      <dt>Why interesting</dt>
      <dd>Software encoders like libx264 run on the CPU; on Mac hardware, VideoToolbox is usually much faster for rendering and exporting video, though the post gives no benchmark numbers.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">On Mac build or render machines, test swapping `-c:v libx264` for `-c:v h264_videotoolbox` in the studio's ffmpeg scripts and compare encode time and output quality.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/0xROAS/status/2124231046249984048" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 893 · 💬 55</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2124419241252446690">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“He literally just sounds like my group chats with my best friends”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>@levelsio, a well-known indie builder, replied to a video of someone with the remark that the person sounds like his group chats with his best friends; the post names no tool or release.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2124419241252446690" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@rileybrown</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 418 · 💬 52</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/rileybrown/status/2124231393903559075">View @rileybrown on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I'm rooting for Google, OpenAI, Anthropic, SpaceX and Meta. Competition at the frontier model level is so good for everyone involved.”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Founder Riley Brown says he backs Google, OpenAI, Anthropic, SpaceX and Meta, arguing that competition among frontier model labs benefits everyone.</dd>
      <dt>Why interesting</dt>
      <dd>It is an opinion with no release, data, or technique; the only point is that multiple competing model vendors keep options open for teams.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rileybrown/status/2124231393903559075" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@rileybrown</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 154 · 💬 47</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/rileybrown/status/2124494355901640961">View @rileybrown on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Let Claude Code rent GPU's I've been experimenting with this for the past month to use blender and even fine tuning ai models It's been very fun. Longer video on this soon. https://t.co/WUt3vfeLIK”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Riley Brown says he has spent a month letting Claude Code rent GPUs on demand, using them for Blender work and for fine-tuning AI models, and a longer video is coming.</dd>
      <dt>Why interesting</dt>
      <dd>An agent that provisions its own cloud GPUs lets a small team run rendering and fine-tuning jobs without managing GPU boxes by hand.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Wait for the longer video to see which GPU provider and setup he uses, then test it on one Blender render job.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rileybrown/status/2124494355901640961" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@0xROAS</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 140 · 💬 2</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/0xROAS/status/2124271679555649728">View @0xROAS on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“ai videos are finally cracked 100% https://t.co/uklFanLOUj”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>The author claims AI-generated video quality is now fully solved, with no demo, tool name, or technical detail in the text; only a short link is attached.</dd>
      <dt>Why interesting</dt>
      <dd>Not relevant.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">No action.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/0xROAS/status/2124271679555649728" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@rileybrown</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 116 · 💬 19</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/rileybrown/status/2124236237808558516">View @rileybrown on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Is Software Engineering Dead? Maybe. What should you do about it? &quot;Scale up your ambition&quot; according to @Suhail In this conversation we talked about why roboticists are quietly having an existential c”</p>
    <dl class="ndf-fields">
      <dt>What it says</dt>
      <dd>Riley Brown shares a podcast with Suhail on whether software engineering is dying, covering AI pricing and subsidies, when to switch to cheaper open models, and how to build your own evals for non-coding work.</dd>
      <dt>Why interesting</dt>
      <dd>It covers cost-driven model switching and custom evals for real work, two decisions a small team faces when picking AI tools, though the post gives only chapter titles, not conclusions.</dd>
      <dt class="ndf-adapt-label">How NDF DEV adapts</dt>
      <dd class="ndf-adapt">Watch the 'Building your own evals' (30:07) and 'When to switch to cheaper open models' (27:10) segments, then draft a small eval set from the studio's own recurring tasks.</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rileybrown/status/2124236237808558516" target="_blank" rel="noopener">View on x →</a>
  </div>
</article>
</div>
