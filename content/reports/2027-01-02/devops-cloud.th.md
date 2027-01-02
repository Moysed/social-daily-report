---
type: social-topic-report
date: '2027-01-02'
topic: devops-cloud
lang: th
pair: devops-cloud.en.md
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
translated_by: claude-sonnet-4-6
---

# DevOps & Cloud — 2027-01-02

## TL;DR
- project บน Supabase กำลังถูกโจมตี: @kiwicopple รายงานในวันปีใหม่ว่าพบ brute force attacks ต่อ 'several customer projects across the platform' และแจ้งให้ผู้ใช้เพิ่มความปลอดภัยของ project ในวันเดียวกัน [15]
- มีรายงานว่า Datadog ถูกเจาะ: ผู้บุกรุกเข้าถึงระบบภายในและใช้ key ที่เก็บไว้ในนั้นเข้าถึงข้อมูลของ business partner โดยมีรายงานว่า Datadog ตัดสิทธิ์การเข้าถึงและ block IP addresses ที่เกี่ยวข้องแล้ว [7][12][42]
- ข่าว SpaceX เข้าซื้อ Vercel ยังไม่มีการยืนยัน การคาดเดามีที่มาจากโพสต์วันปีใหม่ของ CEO ของ Vercel ว่า 'Get ready for takeoff' [37][44] ส่วนโพสต์ที่ระบุว่าเป็นข้อเท็จจริงไม่ได้อ้างการยืนยันใด [2][9]
- สรุปปี 2026 ของ Supabase ระบุ passkeys, custom OAuth/OIDC providers, Declarative Schemas 2.0, pg-delta และ local development ที่ไม่ต้องใช้ Docker [10]
- developer รายหนึ่งรายงานว่าใช้ Opus 5.6 ย้าย private repos บางส่วนจาก GitHub Actions ไป Cloudflare Workers + Containers ใน 2.5 ชั่วโมง ข้อความส่วนที่เห็นไม่มีตัวเลขค่าใช้จ่ายหรือความเสถียร [18]

## สิ่งที่เกิดขึ้น
เหตุการณ์ด้าน security สองเรื่องสำคัญที่สุด @kiwicopple รายงาน brute force attacks ต่อ project ของลูกค้า Supabase หลายราย และเรียกร้องให้ harden ทันที ข้อความที่ได้มาถูกตัดก่อนถึงคำแนะนำโดยละเอียด จึงไม่ทราบจากรายการนี้ว่าเป้าหมายการโจมตีคืออะไร (auth, database passwords หรือ API) [15] อีกเรื่องหนึ่ง โพสต์ที่อ้าง The Information ระบุว่า hackers เจาะระบบของ Datadog และเข้าถึงข้อมูลของ partner [7][12] โดยมีโพสต์หนึ่งระบุว่า key ที่เก็บในระบบภายในคือเส้นทางไปสู่ partner [42]

ด้าน platforms มีการคาดเดาแพร่กระจายว่า SpaceX จะซื้อ Vercel หลังโพสต์สั้น ๆ ของ CEO ของ Vercel และไม่มีรายการใดมีการยืนยันจากทั้งสองบริษัท [37][44] Supabase เผยแพร่สรุป features ปี 2026 [10] มีรายงานว่า Cloudflare เปิด source @cloudflare/computer ซึ่งเป็น persistent workspace สำหรับ AI agents ที่รันภายใน Durable Object [16][60] developers อิสระโพสต์ project Postgres-on-Durable-Objects ชื่อ blobgres [24] และทางเลือกแทน PostHog ขนาดเล็กแบบ self-hosted ชื่อ Bloodstat [3] ส่วน @biilmann ของ Netlify รายงานยอดสมัครกว่า 130,000 รายในวันเดียว [40]

## ทำไมจึงสำคัญ (การวิเคราะห์)
คำเตือนของ Supabase เป็นรายการเดียวที่ทีมซึ่งรัน production apps ด้วย Next.js + Supabase ต้องลงมือในวันเดียวกัน brute force จะสำเร็จเมื่อ credentials อ่อนแอหรือถูกใช้ซ้ำและไม่มี rate limits และแม้การโจมตีไม่สำเร็จก็อาจเพิ่ม auth traffic และ log noise คำเตือนนี้โพสต์ในวันหยุดนักขัตฤกษ์ ซึ่งการตอบสนองช้าที่สุด [15]

รายงานเรื่อง Datadog แสดงความเสี่ยงอีกแบบ: credentials ที่เก็บไว้ในเครื่องมือ operations อาจทำให้บริษัทที่เชื่อมต่ออยู่ถูกเข้าถึงได้ [42] รูปแบบเดียวกันใช้ได้กับ studio ใดก็ตามที่เก็บ database, deploy หรือ cloud keys ไว้ในระบบ monitoring และ CI ไม่มีรายการใดระบุว่าลูกค้า Datadog ทั่วไปได้รับผลกระทบ รายงานกล่าวถึงข้อมูลของ partner [12]

ข่าวลือ Vercel มี engagement สูงแต่หลักฐานน้อย การเปลี่ยนเจ้าของอาจกระทบ pricing และ roadmap ในที่สุด แต่ไม่มีรายการใดรายงานการเปลี่ยนแปลงทั้งสองด้าน จึงยังไม่มีเหตุผลให้ทำงาน migration ตอนนี้ [37][44] รายการเกี่ยวกับ Cloudflare ชี้ว่าความสนใจในการรัน CI, agent workspaces และ databases บน Workers, Containers และ Durable Objects กำลังเพิ่มขึ้น แต่เป็นเพียงประกาศและรายงานจากผู้ใช้รายเดียว ไม่ใช่หลักฐานจาก production [16][18][24]

## ความเป็นไปได้
น่าจะเกิด: Supabase ให้คำแนะนำเพิ่มเติมเรื่อง brute force เพราะมีหลาย project ได้รับผลกระทบและคำเตือนระบุว่าเร่งด่วน [15] เป็นไปได้: มีรายละเอียดเพิ่มเรื่อง Datadog ถูกเจาะ รวมถึง partner รายใดถูกเข้าถึง เพราะโพสต์ปัจจุบันอาศัยรายงานจากสื่อแห่งเดียว [12][42] เป็นไปได้แต่ยังไม่มีข้อพิสูจน์: ดีล Vercel หรือประกาศเรื่องอื่น โพสต์ของ CEO คลุมเครือและยังไม่มีอะไรยืนยัน [37][44] ไม่น่าเกิด: ลูกค้า Vercel ได้รับผลกระทบทันที เพราะไม่มีรายการใดรายงานการเปลี่ยนแปลงด้าน service, contract หรือ pricing [44] เป็นไปได้: ทีมเล็กจำนวนมากขึ้นทดลองใช้ Cloudflare สำหรับ CI แต่รายงาน migration รายเดียวยังไม่พิสูจน์ว่าประหยัดได้ [18]

## การนำไปใช้ในองค์กร — NDF DEV
ทำทันที:
- harden ทุก production Supabase project (effort: low-med) [15] อ่านโพสต์ฉบับเต็มก่อน เพราะข้อความที่ได้มาถูกตัด baseline ที่เราแนะนำ ซึ่งไม่ได้มาจากโพสต์: rotate database passwords ที่อ่อนแอ, บังคับ MFA กับ dashboard accounts, ตรวจ auth rate limits และ CAPTCHA, จำกัด direct database access เท่าที่ทำได้, ยืนยันว่าเปิด RLS บน tables ที่ expose อยู่ และตรวจ auth logs ตั้งแต่ 31 ธันวาคมว่ามี failed logins พุ่งผิดปกติหรือไม่
- สำรวจ secrets ที่เก็บในเครื่องมือ observability และ CI (effort: low-med) [42] ลบ keys ที่ไม่ใช้ ลด scopes และ rotate keys อายุยาว หาก project ใดใช้ Datadog ให้ตรวจว่ามีแจ้งเตือนจากบริษัทโดยตรงหรือไม่

วางแผนทำ:
- ทดลอง Supabase local development แบบไม่ใช้ Docker และ Declarative Schemas 2.0 / pg-delta บน project ที่ไม่ใช่ production (effort: med) [10] ตรวจ migrations ที่ generate ด้วยตนเองก่อนนำมาใช้
- ประเมิน passkeys สำหรับ client app หนึ่งตัวที่ใช้ password login (effort: med) [10]
- หากค่าใช้จ่าย GitHub Actions มีนัยสำคัญ ให้ย้าย private repo ความเสี่ยงต่ำหนึ่งตัวไป Cloudflare Workers + Containers แล้วเทียบค่าใช้จ่าย เวลา run และอัตราการล้มเหลว (effort: med) [18] อย่าย้าย production deploy pipelines โดยอาศัยหลักฐานเพียงเท่านี้

ข้าม:
- การย้ายออกจาก Vercel เพราะข่าวลือ SpaceX [37][44]
- การใช้ blobgres กับข้อมูลลูกค้า เพราะเป็น project ของบุคคลที่เพิ่งโพสต์ และรายการที่มีไม่แสดงประวัติการใช้ใน production [24]
- การแทน PostHog ด้วย Bloodstat จากคำอ้าง '500x faster' ของผู้สร้างเอง [3]
- @cloudflare/computer เว้นแต่มี project ที่ต้องใช้ persistent agent workspaces [16]

## สัญญาณที่ต้องจับตา
- ข้อมูลติดตามผลจาก Supabase ที่ระบุ attack vector, configurations ที่ได้รับผลกระทบ หรือการเปลี่ยน platform defaults [15]
- แถลงการณ์ทางการจาก Datadog เรื่องขอบเขต โดยเฉพาะว่าเกี่ยวข้องกับ credentials หรือ telemetry ของลูกค้าหรือไม่ [12][42]
- การยืนยันหรือปฏิเสธจาก Vercel หรือ SpaceX และการเปลี่ยน pricing หรือ terms ที่ตามมา [37][44]
- ตัวเลขค่าใช้จ่ายและความเสถียรของ CI บน Cloudflare Workers + Containers ที่มีการเผยแพร่ [18]

## แหล่งข้อมูลดิบ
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


## โพสต์เด่น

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
      <dt>เนื้อหา</dt>
      <dd>ผู้ใช้ X @MakisMedicine อ้างว่า Grok ช่วยทำให้เว็บขาย ivermectin ที่ถูกกล่าวหาว่าหลอกลวงล่ม 13 จาก 16 เว็บ แต่โพสต์ไม่มีหลักฐานว่าเจ้าหน้าที่รัฐแคนาดาเป็นคนสร้าง</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/MakisMedicine/status/2139018802696220954" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>Wes Bos ซึ่งเป็น developer คาดว่า SpaceX จะซื้อ Vercel มาแข่งกับ Cloudflare ท่ามกลางข่าวลือจากโพสต์ปีใหม่ที่กำกวมของ CEO Guillermo Rauch โดยยังไม่มีการยืนยันดีล</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/wesbos/status/2139121429593395534" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>@advany เปิดตัว Bloodstat ทางเลือกแบบ self-host แทน PostHog ใช้ SDK เดิมโดยแก้ 2 บรรทัด และอ้างว่ามีขนาด 1.7 MB เทียบกับ PostHog 7.1 GB พร้อมเร็วกว่า 500 เท่า</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>analytics backend ที่เล็กลงมากช่วยลดค่า server และงานดูแลของทีมเล็ก แต่โพสต์ไม่ได้บอกวิธี benchmark หรือเทียบ feature กับ PostHog</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลอง Bloodstat กับ web app ที่ไม่ใช่ production แล้วเช็ก feature, license, data retention และการใช้ resource จริง ก่อนพิจารณาใช้เป็น analytics แบบ self-host</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/advany/status/2138589304393719836" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>@itsmeekaran ผู้ใช้ X แชร์ prompt ของคำสั่ง /breakit ใน Claude Code ให้ AI โจมตีแอปตัวเอง (ข้าม login, แก้ ID, แก้ราคา, หา API key ที่หลุด) แล้วแก้และทดสอบซ้ำ</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>การสั่ง AI ให้โจมตีโค้ดตาม test case ที่ระบุชัด ช่วยให้ทีมเล็กมีรายการตรวจก่อน release แทนการถามแค่ว่าแอปปลอดภัยหรือไม่</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">บันทึก test case เหล่านี้เป็นคำสั่งใน Claude Code รันกับ staging ของ web app หนึ่งตัวโดยใช้ข้อมูลทดสอบ และ review ทุก fix ก่อน merge</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/itsmeekaran/status/2138608131580350703" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>ผู้ใช้ X ตรวจเองโดยใช้ AI ช่วย และระบุว่า Antigravity 44.9.1 ของ Google บน Windows เก็บข้อมูลน้อยกว่าแอป Codex และ Claude desktop แต่ยังอ่าน MachineGuid และส่ง telemetry ให้ Google</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>แอป AI coding เข้าถึง source code ได้ และโพสต์อ้างว่ามีแอปที่อัปโหลด Git diff ในเครื่องแม้ opt-out แล้ว เป็นผลตรวจของผู้ใช้รายเดียวที่ยังไม่ได้ยืนยัน แต่สำคัญกับทีมที่ดูแล private repo</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ตรวจการตั้งค่าเก็บข้อมูลของแอป AI coding ทุกตัวที่ทีมใช้ และเทียบข้ออ้างเหล่านี้กับเอกสารของผู้ให้บริการก่อนตัดสินใจเปลี่ยนเครื่องมือ</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/HarshithLucky3/status/2138678364751970339" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>ผู้ใช้ X ชวนเจ้าของเว็บ block ผู้ใช้จาก California เพื่อประท้วงการกำกับอินเทอร์เน็ตของรัฐ โดยใช้ Cloudflare Redirect Rule กับ region code CA แต่โพสต์ไม่ได้ระบุชื่อกฎหมาย</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>Cloudflare Redirect Rules จำกัดการเข้าถึงตามรัฐในสหรัฐฯ ได้โดยไม่ต้องแก้ code ของแอป แต่ต้องยกเว้นหน้าปลายทางออกจาก rule เพื่อกัน redirect loop</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ถ้าโปรเจกต์ต้องจำกัดการเข้าถึงระดับรัฐ ให้ทดสอบ rule แบบนี้บน staging และพิมพ์ expression เอง เพราะ t.co link ของ X ทำให้ข้อความในโพสต์เพี้ยน</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ShamashAran/status/2139087049710088554" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>@zerohedge รายงานว่ามีผู้ไม่ได้รับอนุญาตเข้าถึงระบบของ Datadog ผู้ให้บริการ cloud monitoring และได้ข้อมูลสำคัญไป โดยโพสต์ไม่ระบุขอบเขต วันที่ หรือลิงก์ต้นทาง</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>บริการ monitoring อาจเก็บ logs และ credentials สำหรับเชื่อมต่อ cloud ถ้าผู้ให้บริการถูกเจาะ ลูกค้าอาจได้รับผลกระทบ แต่โพสต์ไม่ได้บอกว่ามีข้อมูลลูกค้าเกี่ยวข้องหรือไม่</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เช็กว่า studio ใช้ Datadog อยู่ไหม ถ้าใช้ ให้อ่านประกาศ security อย่างเป็นทางการ แล้วตรวจ API keys และ cloud integrations ที่เชื่อมต่อไว้</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/zerohedge/status/2138691416117129539" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>Fatline เป็น private social network แบบ open source สำหรับเพื่อน 30-40 คน มี text feed, stories, ephemeral chat และ client บน iPhone กับ web โดย host เองบน Cloudflare ราว $10 ต่อเดือน</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมเล็กได้ตัวอย่าง app ที่มี feed, stories และ chat ทั้งบน web และ iPhone ให้ศึกษาโค้ด พร้อมตัวเลขค่า hosting บน Cloudflare สำหรับกลุ่มขนาดเล็ก</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลองเปิดดู repo ของ Fatline ว่าทำ chat, stories และ setup บน Cloudflare อย่างไร เพื่อเป็น reference ให้ app สำหรับ community หรือห้องเรียนขนาดเล็กงานต่อไปบน web stack</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/dwr/status/2139059081981907219" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
