---
type: social-topic-report
date: '2026-12-30'
topic: ai-devtools
lang: th
pair: ai-devtools.en.md
generated_at: '2026-12-30T03:04:02+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- bluesky
- hackernews
- lobsters
- radar
- x
regions:
- global
post_count: 135
salience: 0.62
sentiment: mixed
confidence: 0.5
tags:
- coding-agents
- agent-orchestration
- security
- local-models
- game-assets
- agent-governance
thumbnail: https://pbs.twimg.com/media/Hav9svjbsAAyGSy.jpg
translated_by: claude-sonnet-4-6
---

# AI Devtools — 2026-12-30

## TL;DR
- Google เผยแพร่ประกาศชื่อ 'Unauthorized exfiltration from a testing environment' โดย URL ของ Guardian ที่ลิงก์ไว้ระบุว่าแฮกเกอร์ขโมยโค้ดที่เกี่ยวข้องกับ Gemini ไป เป็นรายการบน Hacker News ที่ถูกพูดถึงมากที่สุดในชุดนี้ (1,561 points, 781 comments) [15]
- ผู้สร้าง T3 Code ระบุว่า ณ วันที่ 23 ธันวาคม prompt ส่วนใหญ่ในเครื่องมือมาจาก agent ไม่ใช่คน [22] และเดือนธันวาคมนี้ประมวลผลไปแล้วกว่า 1.5 quadrillion tokens [33] ตัวเลขทั้งสองเป็นการรายงานของผู้สร้างเอง
- control layer สามตัวสำหรับ coding agent ที่มีอยู่แล้วติดอันดับสูงใน radar feed ได้แก่ Orca (9,260) [3], dsh-Go (8,763) [4] และ T3 Code (1,526) [16] ทั้งสามชูจุดขายว่าใช้งานผ่านโทรศัพท์ได้
- Marlin-4B โมเดลขนาด 2.6 GB อ้างว่าชนะ Mistral 24B และ Gemma 12B ที่ความเร็ว 115 tokens/s แต่ต้นทางไม่ได้ระบุ benchmark หรือฮาร์ดแวร์ [32]
- ช่องโหว่ Linux สองรายการกระทบเครื่องที่โฮสต์ agent หรือ CI: บั๊ก glibc อายุ 26 ปีที่ให้สิทธิ์ root โดยไม่ต้องใช้รหัสผ่าน [21] และ ConfusedTCP ซึ่งทำให้เกิด kernel memory corruption จากระยะไกลบน default configuration [46]

## เกิดอะไรขึ้น
Google เปิดเผยเหตุข้อมูลถูกนำออกจาก testing environment โดยไม่ได้รับอนุญาต ซึ่งสื่อรายงานว่าเกี่ยวข้องกับโค้ดของ Gemini [15] มีการเผยแพร่ช่องโหว่ Linux สองรายการ: glibc local privilege escalation [21] และ remote kernel memory corruption ชื่อ ConfusedTCP [46] ด้านโมเดล Marlin-4B เปิดตัวพร้อมผลที่รายงานเองว่าชนะโมเดลใหญ่กว่า [32] และ Lee Robinson ระบุว่า Grok 4.8 อยู่ระหว่างทดสอบภายใน โดยไม่มีกำหนดวันหรือ benchmark [12]

ความเคลื่อนไหวด้านเครื่องมือเน้นการรัน coding agent หลายตัวจาก interface เดียว: Orca [3], dsh-Go [4] และ T3 Code [16] ผู้สร้าง T3 Code โพสต์ตัวเลขการใช้งาน [22][33] และวิจารณ์อาการ key delay ของ Claude Code เมื่อใช้ผ่าน SSH [48] repo อื่นที่เกี่ยวข้องกับสตูดิโอมีทั้ง agent skill สำหรับทำ 2D game art [10], โมเดลศีรษะมนุษย์แบบ parametric ของ Google [2], skill ออกแบบ UI/UX [6], โทรศัพท์จริงบน cloud สำหรับ agent [25] และ agent ทดสอบความปลอดภัยแบบอัตโนมัติสองตัว [8][14]

## ทำไมจึงสำคัญ (บทวิเคราะห์)
control layer กำลังแยกตัวออกจาก agent Orca ทำงานบน subscription ของผู้ใช้เอง [3] และ T3 Code สั่งงาน Claude Code, Codex และตัวอื่นได้ [16] ทีมจึงเปลี่ยน interface ได้โดยไม่ต้องเปลี่ยนเจ้าของโมเดล หากตอนนี้ agent เป็นผู้ส่ง prompt ส่วนใหญ่ในเครื่องมือประเภทนี้ [22] ปริมาณการใช้ token จะขึ้นกับจำนวนคนน้อยลง และขึ้นกับจำนวน loop ที่ปล่อยรันค้างไว้มากขึ้น เพดานค่าใช้จ่ายและ log จึงสำคัญกว่าจำนวน seat Harrison Chase จาก LangChain เรียกปี 2027 ว่า 'the year of agent governance' [44] ซึ่งสอดคล้องกับรูปแบบนี้ แม้เขาจะขายสินค้าในตลาดดังกล่าวเอง

ความปลอดภัยเป็นประเด็นที่จับต้องได้กว่า agent ที่มีสิทธิ์ใช้ shell จะรันโค้ดในฐานะ local user ซึ่งเป็นจุดเริ่มต้นที่บั๊ก local root ต้องการพอดี [21] การควบคุมผ่านโทรศัพท์จากระยะไกลเพิ่มอีกช่องทางเข้าสู่เครื่องของ developer [3][4][16] เหตุการณ์ของ Google เกิดใน testing environment [15] เป็นเครื่องเตือนว่าระบบที่ไม่ใช่ production ก็อาจเก็บโค้ดมีค่าไว้

หลักฐานยังบาง รายการส่วนใหญ่มีแค่หัวข้อหรือโพสต์เดียว รายการจาก radar ไม่มี comment เลย และตัวเลขการใช้งานกับ benchmark มาจากผู้สร้างโปรเจกต์เอง [22][32][33]

## ความเป็นไปได้
น่าจะเกิด: เครื่องมือควบคุมหลาย agent จะทับซ้อนกันมากขึ้น เพราะมีอย่างน้อยสามโปรเจกต์ที่ให้การควบคุมแบบ desktop บวกโทรศัพท์คล้ายกันแล้ว [3][4][16] บางตัวคงถูกทิ้ง จึงควรคุมต้นทุนการย้ายเครื่องมือให้ต่ำ เป็นไปได้: โมเดลเล็กแบบ local จะดีพอสำหรับงาน offline ขอบเขตแคบในเกมหรือ e-learning เมื่อดูจากขนาด 2.6 GB ของ Marlin-4B แต่ต้องมีผลทดสอบอิสระรองรับคำกล่าวอ้าง [32] เป็นไปได้: สิทธิ์ของ agent, audit log และ budget จะกลายเป็น feature มาตรฐานในปี 2027 อิงจากคำกล่าวของ Chase [44] และสัดส่วน prompt ที่ agent สร้าง [22] เป็นไปได้: Grok 4.8 จะออกเร็ว ๆ นี้ เพราะทีมงานเริ่มพูดถึงต่อสาธารณะแล้ว แต่ยังไม่มีกำหนดวัน [12] ไม่น่าเกิด: 2D art ที่ agent สร้างจะแทนที่ art pipeline ในระยะใกล้ โปรเจกต์ sprite ระบุผลลัพธ์เป็นตัวละคร แผนที่ และ browser game โดยไม่มีหลักฐานในชุดนี้ว่าใช้ใน production จริง [10]

## การนำไปใช้ในองค์กร — NDF DEV
ทำทันที:
- ตรวจ Linux server, CI runner และเครื่องโฮสต์ agent เทียบกับ advisory ของ glibc และ ConfusedTCP แล้ว patch เครื่องที่ได้รับผลกระทบ Effort: low-med [21][46]
- ทบทวนว่าใน test และ staging environment มีโค้ด, key และข้อมูลลูกค้าอะไรอยู่ แล้วลบหรือ rotate สิ่งที่ไม่จำเป็น Effort: med [15]
- กำหนด token budget รายผู้ใช้และเก็บ log ของ agent loop ที่รันโดยไม่มีคนดูแล Effort: low [22][44]

ทดลองใน sandbox:
- ทดสอบ multi-agent controller หนึ่งตัว คือ T3 Code หรือ Orca บน repo ที่ไม่ใช่ของลูกค้า ปิด remote และการเข้าถึงผ่านโทรศัพท์ไว้จนกว่าจะตรวจระบบ authentication แล้ว Effort: low [3][16]
- ลอง agent-sprite-forge ทำ art สำหรับ 2D prototype และ placeholder ใน game jam โดยตรวจความสม่ำเสมอของ style, สิทธิ์ในผลงาน และการ import เข้า Unity Effort: low [10]
- Benchmark Marlin-4B กับงานของเราเอง รวมถึงข้อความภาษาไทย ก่อนพิจารณาใช้ใน offline e-learning หรือในเกม Effort: med [32]
- ประเมิน Google GNM Head สำหรับ XR avatar หรืองานใบหน้า โดยยืนยัน licence และวิธี export เข้า Unity ก่อน เพราะต้นทางไม่ได้ระบุทั้งสองอย่าง Effort: med [2]
- พิจารณา Lusor หาก QA บนอุปกรณ์มือถือจริงเป็นคอขวด ไม่มีข้อมูลราคา Effort: med [25]

ข้าม:
- Agent-Reach สำหรับงานลูกค้า: สัญญาว่าเข้าถึง social platform ได้โดย 'zero API fees' ซึ่งชวนตั้งคำถามเรื่อง terms of service [13]
- penetration agent อัตโนมัติบนระบบของลูกค้าที่ไม่มีหนังสืออนุญาต และ ARTEX ยังเป็น AGPL-3.0 จึงต้องตรวจข้อผูกพันก่อนแก้ไขหรือโฮสต์ [8][14]
- การวางแผนโดยอิง Grok 4.8 หรือ lineup ปี 2027 ของ Vercel จนกว่าจะมีของออกจริง [12][23]

## สัญญาณที่ต้องจับตา
- รอข้อมูลเพิ่มจาก Google ว่าอะไรถูกเอาไป และลูกค้า Gemini API ต้องดำเนินการอะไรหรือไม่ ต้นทางไม่ได้ระบุ [15]
- รอ benchmark อิสระของ Marlin-4B ที่ระบุฮาร์ดแวร์และ test suite [32]
- จับตา patch จาก distro และ exploit code สาธารณะของช่องโหว่ glibc และ ConfusedTCP [21][46]
- ดูว่า T3 Code จะเผยแพร่วิธีคำนวณตัวเลข prompt จาก agent และจำนวน token หรือไม่ [22][33]

## Repos & Tools ที่น่าลอง
| repo | source | url |
|---|---|---|
| **google-gemini/demolab** — Skills, prompts และ scripts ที่ใช้สร้างและ reproduce demo ของโมเดล Gemini | radar | <https://github.com/google-gemini/demolab> |
| **google/GNM** — ecosystem แบบเปิดของ parametric human models และ perception stacks เริ่มจาก GNM Head | radar | <https://github.com/google/GNM> |
| **stablyai/orca** — Orca ให้รัน bot เป็นฝูงด้วย subscription ของคุณเอง (เช่น Claude Code, Grok, Agy, Codex) A | radar | <https://github.com/stablyai/orca> |
| **ccch1mneyyy/dsh-Go** — dsh-go — DeepSeek Harness Claude Code Codex Antigravity等Agent装进口袋：手机本机运行，也能遥控你的电脑。 | radar | <https://github.com/ccch1mneyyy/dsh-Go> |
| **Ray-lea/Argus** — 现代 Windows 任务管理器 · task manager สมัยใหม่สำหรับ Windows สร้างด้วย Rust และ GPUI Kit | radar | <https://github.com/Ray-lea/Argus> |
| **nextlevelbuilder/ui-ux-pro-max-skill** — AI skill ที่เสริมความรู้ด้านการออกแบบสำหรับสร้าง UI/UX ระดับมืออาชีพบนหลาย platfo | radar | <https://github.com/nextlevelbuilder/ui-ux-pro-max-skill> |
| **BitterSecurity/Decepticon** — Hacking Agent อัตโนมัติสำหรับ Red Team | radar | <https://github.com/BitterSecurity/Decepticon> |
| **0x0funky/agent-sprite-forge** — Agent skills ที่เปลี่ยนคำขอเป็น 2D game art: ตัวละคร ท่าทาง แผนที่ และตอนนี้ทำได้ทั้งเกมที่คุณ  | radar | <https://github.com/0x0funky/agent-sprite-forge> |
| **thisnick/agent-wechat** — WeChat client ทางเลือกแบบ open source สำหรับ desktop, CLI, API & AI agents (OpenClaw) · 开源微信客户端 | radar | <https://github.com/thisnick/agent-wechat> |
| **Panniantong/Agent-Reach** — ให้ AI agent ของคุณมีตามองเห็นอินเทอร์เน็ตทั้งหมด อ่านและค้นหา Twitter, Reddit, YouTube, GitHub,  | radar | <https://github.com/Panniantong/Agent-Reach> |
| **BaaRai/ARTEX** — ARTEX: ระบบ penetration testing อัตโนมัติด้วย AI แบบ self-hosted, model-agnostic, findin ที่มีหลักฐานรองรับ | radar | <https://github.com/BaaRai/ARTEX> |
| **pingdotgg/t3code** — วิธีที่ดีที่สุดในการควบคุม Claude Code, Codex และอื่น ๆ จากคอมพิวเตอร์หรือโทรศัพท์เครื่องใดก็ได้ | radar | <https://github.com/pingdotgg/t3code> |

## แหล่งข้อมูลดิบ
| platform | author | engagement | url |
|---|---|---|---|
| radar | google-gemini_demolab | ^9528 c0 | [google-gemini/demolab Skills, prompts, and scripts used to build and reproduce G](https://github.com/google-gemini/demolab) |
| radar | google_GNM | ^9526 c0 | [google/GNM An open ecosystem of parametric human models and perception stacks, s](https://github.com/google/GNM) |
| radar | stablyai_orca | ^9260 c0 | [stablyai/orca Orca lets you run a fleet of bots with your own subscription (e.g.](https://github.com/stablyai/orca) |
| radar | ccch1mneyyy_dsh-Go | ^8763 c0 | [ccch1mneyyy/dsh-Go dsh-go — DeepSeek Harness Claude Code Codex Antigravity等Agent](https://github.com/ccch1mneyyy/dsh-Go) |
| radar | Ray-lea_Argus | ^8630 c0 | [Ray-lea/Argus 现代 Windows 任务管理器 · A modern task manager for Windows, built with R](https://github.com/Ray-lea/Argus) |
| radar | nextlevelbuilder_ui-ux-pro-max-skill | ^8396 c0 | [nextlevelbuilder/ui-ux-pro-max-skill An AI skill that provides design intelligen](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| x | amasad | ^4161 c485 | [If a Riemann Hypothesis is solved and no one is around to understand it, is it s](https://x.com/amasad/status/2137803751914405904) |
| radar | BitterSecurity_Decepticon | ^2508 c0 | [BitterSecurity/Decepticon Autonomous Hacking Agent for Red Team](https://github.com/BitterSecurity/Decepticon) |
| x | amasad | ^2390 c112 | [At least the last generation of Big Tech spied on you but gave you the product f](https://x.com/amasad/status/2137584473013453165) |
| radar | 0x0funky_agent-sprite-forge | ^2086 c0 | [0x0funky/agent-sprite-forge Agent skills that turn a request into 2D game art: c](https://github.com/0x0funky/agent-sprite-forge) |
| radar | thisnick_agent-wechat | ^1877 c0 | [thisnick/agent-wechat Open source WeChat client alternative for desktop, CLI, AP](https://github.com/thisnick/agent-wechat) |
| x | leerob | ^1765 c284 | [Extremely impressed with Grok 4.8 so far during internal testing. Can't wait to ](https://x.com/leerob/status/2138091427443749220) |
| radar | Panniantong_Agent-Reach | ^1676 c0 | [Panniantong/Agent-Reach Give your AI agent eyes to see the entire internet. Read](https://github.com/Panniantong/Agent-Reach) |
| radar | BaaRai_ARTEX | ^1666 c0 | [BaaRai/ARTEX ARTEX: AI autonomous penetration testing system. Self-hosted, model](https://github.com/BaaRai/ARTEX) |
| hackernews | acossta | ^1561 c781 | [Unauthorized exfiltration from a testing environment <a href="https:&#x2F;&#x2F;](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) |
| radar | pingdotgg_t3code | ^1526 c0 | [pingdotgg/t3code The best way to control Claude Code, Codex and more from any co](https://github.com/pingdotgg/t3code) |
| x | rauchg | ^1329 c1286 | [Show me your best ship of 2026](https://x.com/rauchg/status/2137739150040383817) |
| radar | Thysrael_Horizon | ^1197 c0 | [Thysrael/Horizon 📡 Your personal AI news radar. Less noise, more signal. / 用 AI ](https://github.com/Thysrael/Horizon) |
| x | theo | ^927 c29 | [RT @CristianRus4: wtf it has to do with T3 Code?](https://x.com/theo/status/2138045843026681953) |
| x | amasad | ^897 c27 | [AI alignment with theft and genocide.](https://x.com/amasad/status/2138072611011621004) |
| hackernews | MrFinch | ^792 c319 | [A 26-year-old glibc bug that gives you root without a password](https://wakefield.co/research/glibc-local-privilege-escalation) |
| x | theo | ^775 c102 | [As of December 23rd, the majority of prompts in T3 Code are sent by agents, not ](https://x.com/theo/status/2138081478995300518) |
| x | rauchg | ^701 c138 | [Vercel’s 2027 product lineup is mouth-watering. Some things you’ve been longing ](https://x.com/rauchg/status/2137429404385182045) |
| x | theo | ^682 c78 | [If you're not using your T3 Chat sub to boost your T3 Connect device limit on T3](https://x.com/theo/status/2138071439618298313) |
| radar | lusor-ai_lusor | ^662 c0 | [lusor-ai/lusor Bring agents to mobile. Deploy real iPhones and Android devices i](https://github.com/lusor-ai/lusor) |
| x | theo | ^660 c82 | [If I had a dollar for every sandbox company hitting me up about "partnering with](https://x.com/theo/status/2138068191066890534) |
| hackernews | plurby | ^608 c247 | [Europe's Electricity, Live](https://380kv.eu/) |
| x | theo | ^583 c58 | [My YouTube channel just hit 600,000 subscribers. Surreal. Thank you all 🫡 https:](https://x.com/theo/status/2138080080438153403) |
| x | rauchg | ^574 c166 | [I keep a mental list of the AI feats I’m really impressed with and take note of ](https://x.com/rauchg/status/2138007487752372594) |
| x | amasad | ^536 c93 | [3D slop era.](https://x.com/amasad/status/2138050687787221395) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@amasad</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 4161 · 💬 485</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/amasad/status/2137803751914405904">View @amasad on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“If a Riemann Hypothesis is solved and no one is around to understand it, is it still solved?”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Amjad Masad ซึ่งเป็น CEO ของ Replit ตั้งคำถามว่า ถ้าแก้ Riemann Hypothesis ได้แต่ไม่มีใครเข้าใจ จะยังนับว่าแก้ได้ไหม โดยโพสต์ไม่ได้ประกาศ proof, tool หรือ release ใด</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/amasad/status/2137803751914405904" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@amasad</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2390 · 💬 112</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/amasad/status/2137584473013453165">View @amasad on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“At least the last generation of Big Tech spied on you but gave you the product for free. This new Big Tech will spy on you AND make you pay for it. You’d have to have no self-respect to be okay with s”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Amjad Masad (@amasad) CEO ของ Replit วิจารณ์ว่า Big Tech ยุคใหม่ทั้งสอดส่องผู้ใช้และเก็บเงิน ต่างจากยุคก่อนที่ให้ใช้ฟรี โดยโพสต์ไม่ได้ระบุบริษัท ผลิตภัณฑ์ หรือเหตุการณ์ใด</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/amasad/status/2137584473013453165" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@leerob</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1765 · 💬 284</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/leerob/status/2138091427443749220">View @leerob on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Extremely impressed with Grok 4.8 so far during internal testing. Can't wait to get this model in your hands!”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@leerob บอกว่าประทับใจ Grok 4.8 จากการทดสอบภายในก่อนปล่อยจริง แต่โพสต์ไม่ได้ให้ benchmark, feature, ราคา หรือวันเปิดตัว</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/leerob/status/2138091427443749220" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@rauchg</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1329 · 💬 1286</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/rauchg/status/2137739150040383817">View @rauchg on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Show me your best ship of 2026”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Guillermo Rauch ซึ่งเป็น CEO ของ Vercel ชวนผู้ติดตามแชร์ผลงานที่ ship แล้วและดีที่สุดในปี 2026 โดยตัวโพสต์ไม่ได้พูดถึง tool, release หรือบทเรียนใด</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rauchg/status/2137739150040383817" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@theo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 927 · 💬 29</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/theo/status/2138045843026681953">View @theo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @CristianRus4: wtf it has to do with T3 Code?”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@theo ซึ่งทีมของเขาทำ T3 Code แอปสำหรับใช้งาน coding agent ได้ repost คำถามของ @CristianRus4 ว่าเรื่องที่ไม่ได้ระบุเกี่ยวอะไรกับ T3 Code โดยไม่มี release, การเปลี่ยนแปลง หรือตัวเลข</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/theo/status/2138045843026681953" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@amasad</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 897 · 💬 27</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/amasad/status/2138072611011621004">View @amasad on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“AI alignment with theft and genocide.”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Amjad Masad ซึ่งเป็น CEO ของ Replit โพสต์ข้อความบรรทัดเดียวที่โยง AI alignment เข้ากับการขโมยและการฆ่าล้างเผ่าพันธุ์ โดยไม่มีตัวอย่าง แหล่งอ้างอิง หรือบอกว่าตอบโต้เรื่องอะไร</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/amasad/status/2138072611011621004" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@theo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 775 · 💬 102</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/theo/status/2138081478995300518">View @theo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“As of December 23rd, the majority of prompts in T3 Code are sent by agents, not humans 🤯 https://t.co/VjGuSdWEZB”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Theo ผู้สร้าง T3 Code (GUI สำหรับ coding agent) รายงานว่าตั้งแต่ 23 ธันวาคม prompt ส่วนใหญ่ในแอปมาจาก agent ไม่ใช่คน โดยโพสต์ไม่ได้บอกสัดส่วนที่แน่ชัด</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>มี coding tool อย่างน้อยหนึ่งตัวที่ prompt ส่วนใหญ่เป็น agent สั่งงาน agent แล้ว ทีมเล็กจึงต้องคิดเรื่อง review และงบ token ของงานที่ agent ส่งต่อกันด้วย</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลองงานภายในเล็ก ๆ หนึ่งงานโดยให้ agent หลักส่งงานต่อให้ subagent แล้วเทียบค่า token และเวลา review กับการใช้ agent ตัวเดียว</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/theo/status/2138081478995300518" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@rauchg</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 701 · 💬 138</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/rauchg/status/2137429404385182045">View @rauchg on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Vercel’s 2027 product lineup is mouth-watering. Some things you’ve been longing for, some that will surprise you. Let’s ship ▲”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Guillermo Rauch ซึ่งเป็น CEO ของ Vercel เกริ่นถึง product lineup ปี 2027 ว่ามีทั้งสิ่งที่หลายคนรอและสิ่งที่คาดไม่ถึง แต่ไม่ระบุ product, feature หรือกำหนดเวลา</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rauchg/status/2137429404385182045" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
