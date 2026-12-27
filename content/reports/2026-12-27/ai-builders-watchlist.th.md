---
type: social-topic-report
date: '2026-12-27'
topic: ai-builders-watchlist
lang: th
pair: ai-builders-watchlist.en.md
generated_at: '2026-12-27T03:32:58+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 79
salience: 0.62
sentiment: mixed
confidence: 0.55
tags:
- ai-game-dev
- coding-agents
- threejs
- token-costs
- 3d-pipelines
- differentiation
thumbnail: https://pbs.twimg.com/amplify_video_thumb/2136450891377205248/img/NM5DXwQwWp1Oxm9r.jpg
translated_by: claude-sonnet-4-6
---

# AI Builders Watchlist — 2026-12-27

## TL;DR
- MengTo รายงานว่าสร้าง isometric ARPG ที่ได้แรงบันดาลใจจาก Bloodborne ด้วย Opus 5.6 ใน 3 วัน ใช้ 5 พันล้าน token [1] จากนั้นสร้างเกม turn-based แนว Fallout ใน 4 วัน ใช้ 9 พันล้าน token โดยมี cache 99% [4]
- ตัวเลขค่าใช้จ่ายที่ให้ไว้มีเพียงค่า token $2,840 โดยมี cache 95% ซึ่งอยู่ใน reply ที่ไม่ได้ระบุว่าเป็น build ไหน [23]
- AmirMushich เปลี่ยนภาพโต๊ะของตัวเองที่ถ่ายด้วย iPhone เป็นด่าน tactical shooter ด้วย GPT Astra 6.3 ใน Codex โดยใช้ 6 prompt, Three.js และ engine ที่เขียนเอง [9]
- levelsio แย้งว่าการจ่าย $1,000 เพื่อสั่ง 'make this thing' แทบไม่เหลือความแตกต่างหรือไม่เหลือเลย โพสต์นี้มี 130 comment ต่อคะแนน 417 ซึ่งเป็นสัดส่วน reply ที่สูงในชุดนี้ [6]
- เกมของ MengTo ยังไม่ปล่อย เจ้าตัวบอกว่ากำลังพัฒนาอยู่และจะ ship เร็วๆ นี้ [18]

## เกิดอะไรขึ้น
MengTo โพสต์รายงานการ build ที่ละเอียดที่สุดสองชิ้น ชิ้นแรกคือ isometric ARPG ที่ทำด้วย Opus 5.6 และใช้ Seedream 5.0 Pro ทำ concept [1] ชิ้นที่สองคือเกม turn-based ที่ใช้ Tripo3D ทำ model และ Muse Video 2 ทำ VFX [4] ใน reply เขาบอกว่างานแนว ARPG ต้องกำกับ art อย่างจริงจัง รวมถึงสั่งเรื่องอาการชะงักเมื่อโดนปืน (gun stagger) และพฤติกรรมของโล่ และผลลัพธ์ช่วงแรกดูเป็นพลาสติกเกินไป [27] เขายังเล่าว่า prompt ให้ model สร้างคลิปด้วย Muse Video 2 เพื่อใช้เป็นเป้าหมายของ animation [25] และบอกว่า model ที่สร้างด้วยโค้ดจะเริ่มต้นได้แย่มากในส่วนใบหน้าและมือ [59] เขามองว่า Astra 'ใจป้ำกว่าแต่ขี้เกียจกว่า' ส่วน Opus 5.6 เก่งกว่าด้าน motion design, gameplay และ world building [30]

AmirMushich โชว์การทดลอง Three.js ขนาดเล็กกว่าด้วย Astra 6.3 และ Codex ได้แก่ โต๊ะที่กลายเป็นด่าน shooter [9] ไฟฉายจริงที่ควบคุมแสงในฉาก 3D [10][39] และ physics แบบง่าย [16] levelsio เพิ่มโหมดแนว SkiFree และ ragdoll physics ให้โปรเจกต์ของตัวเอง [22][29] ขณะเดียวกันก็แย้งว่างานที่ generate ออกมากำลังกลายเป็น 'token economics' [46] และสูญเสียความภูมิใจที่เคยทำให้คนอยากแชร์งานทำมือ [50] ส่วนที่อื่น EXM7777 รายงานว่าวิดีโอเดียวกันได้เกือบ 1.5M view บน X แต่ได้ 36k บน YouTube [14] และ rileybrown ถามหาผู้เชี่ยวชาญด้านธุรกิจขาย agent trace และ codebase [31]

## ทำไมถึงสำคัญ (บทวิเคราะห์)
สัญญาณที่มีประโยชน์คือ workflow ไม่ใช่คำกล่าวอ้างว่า model สร้างเกมได้ กระบวนการของ MengTo ต่อเครื่องมือเฉพาะทางเข้าด้วยกัน ได้แก่ image generation สำหรับ concept [1] video model สำหรับ motion reference [25] 3D generator สำหรับ model [4] และ coding model สำหรับประกอบทุกอย่าง reply ของเขาชี้ว่างานของคนอยู่ที่ art direction และการแก้งาน [27][59] ทักษะที่ต้องการจึงเป็นการกำกับและตัดสินคุณภาพผลลัพธ์

ค่าใช้จ่ายกลายเป็นตัวแปรหนึ่งของ production แล้ว การใช้ token หลายพันล้านในไม่กี่วันจ่ายไหวเพราะส่วนใหญ่เป็น cache [4][23][47] ถ้าตัวเลข $2,840 หมายถึง build ที่ใช้ 5 พันล้าน token อัตราเฉลี่ยรวมจะอยู่ราว $0.57 ต่อหนึ่งล้าน token การเชื่อมโยงนี้เป็นการอนุมาน และถ้าอัตรา cache ต่ำกว่านี้ ค่าใช้จ่ายจะสูงขึ้น

ข้อโต้แย้งของ levelsio คือน้ำหนักถ่วงหลัก ถ้าใครก็แปลง token ที่จ่ายเงินซื้อให้เป็น model และเกมได้ ผลงานเพียงอย่างเดียวก็ไม่ทำให้ studio โดดเด่น [6][37] สำหรับ studio ที่รับงานลูกค้า นี่บ่งชี้ว่าคุณค่าจะย้ายไปอยู่ที่วิจารณญาณด้าน design ความรู้เฉพาะ domain และการส่งมอบงานที่เสร็จสมบูรณ์ หลักฐานยังบาง: คำกล่าวอ้างที่ใหญ่ที่สุดมาจากคนเดียว เกมยังไม่ปล่อย [18] และไม่มีรายการไหนรายงาน frame rate, คุณภาพโค้ด หรือแรงที่ต้องใช้ maintain

## ความเป็นไปได้
น่าจะเกิด: game prototype รอบสั้นจากกลุ่มนี้จะมีมากขึ้น เพราะ MengTo บอกว่า cycle เร็วขึ้นตาม model ที่ดีขึ้น [18] และ AmirMushich กำลังทดลองแปลงโลกจริงเป็น 3D อยู่หลายชิ้น [41] เป็นไปได้: pipeline หลายเครื่องมือที่ใช้วิดีโอ generate เป็น animation reference จะแพร่หลายในทีมเล็ก เพราะวิธีนี้ลอกตามได้ง่าย [25] แม้ในชุดนี้มีผู้ใช้จริงรายงานเพียงคนเดียว เป็นไปได้: กระแสต่อต้านเกมที่ AI สร้างแบบไร้ความแตกต่างจะโตขึ้น ดูจากปริมาณ reply ในโพสต์ของ levelsio [6] ไม่น่าเกิดในระยะใกล้: workflow เหล่านี้จะมาแทนงาน production ของเกมที่ ship จริง เพราะเกมที่นำมาโชว์ยังไม่ปล่อย [18] และยังต้องกำกับอย่างหนัก [27][59]

## การนำไปใช้ในองค์กร — NDF DEV
ควรทำ:
- (med) ทำ prototype เกมเล็กหรือ interaction สำหรับ e-learning ใน Three.js ด้วย coding agent หนึ่งชิ้นแบบจำกัดเวลา ตามตัวอย่างเปลี่ยนโต๊ะเป็นด่าน [9] บันทึก prompt, จำนวนชั่วโมง, ค่า token และ defect ใช้เป็นเครื่องมือ pitch หรือ previsualisation เพราะไม่มีรายการไหนแสดง output บน Unity
- (low) กำหนดเพดานค่าใช้จ่ายและ log อัตรา cache hit ก่อนรัน agent งานยาวทุกครั้ง ตัวเลข $2,840 ที่รายงานไว้ขึ้นอยู่กับ cache 95% [23][47]
- (low) ทดสอบ animation reference จากวิดีโอ generate กับตัวละครหนึ่งตัว: สร้างคลิปจาก design ปัจจุบัน แล้วให้ coding model ทำให้ตรงกับคลิป [25]
- (med) เปรียบเทียบ mesh ที่ generate กับ model ที่สร้างด้วยโค้ดบน asset หนึ่งชิ้น ตรวจใบหน้าและมือก่อน ซึ่ง MengTo รายงานว่าเป็นจุดที่โค้ดอ่อนที่สุด [59] ตรวจ topology และการ import เข้า Unity เอง เพราะรายการเหล่านี้ไม่ได้ครอบคลุมทั้งสองเรื่อง
- (low) ให้ Opus 5.6 และ Astra 6.3 ทำงาน in-house ชิ้นเดียวกันก่อนเลือกตัว default การเปรียบเทียบใน [30] เป็นความเห็นของคนเดียว
- (med) สำหรับ concept งาน XR ให้ทำ prototype ที่ใช้วัตถุจริงเป็นตัวควบคุมฉาก โดยอิงจาก demo ไฟฉาย [10][39]
- (low) ใน proposal ลูกค้า ให้เน้นการตัดสินใจด้าน design ความเชี่ยวชาญในเนื้อหา และการ support มากกว่าความเร็วในการ build ตามข้อโต้แย้งเรื่องความแตกต่าง [6][37]

ข้ามได้:
- โพสต์ agent ใน 30 นาที [2] และโพสต์ agent แบบ 'steal this' [49]: ข้อความที่เห็นไม่มีวิธีการให้ประเมิน
- การ reset quota ของ Gemini ใน Antigravity [57] เว้นแต่ทีมใช้อยู่แล้ว
- การขาย agent trace หรือ codebase [31]: ยังเป็นเพียงคำถามเปิด และโค้ดของลูกค้าจะมีประเด็นเรื่องความเป็นเจ้าของและการรักษาความลับ

## สัญญาณที่ต้องจับตา
- MengTo จะปล่อย build ที่เล่นได้หรือไม่ ซึ่งจะทำให้ตรวจ performance และความลึกของเกมได้มากกว่าดูจากคลิปวิดีโอ [18]
- ค่าใช้จ่ายต่อ prototype ที่เสร็จหนึ่งชิ้น พร้อมระบุอัตรา cache ตัวเลขปัจจุบันยังไม่ครบและเป็นการรายงานเอง [4][23]
- จะเกิดตลาดซื้อขาย agent trace และ codebase จริงหรือไม่ และด้วยเงื่อนไขใด [31]
- ช่องว่างระหว่าง X กับ YouTube (เกือบ 1.5M ต่อ 36k view) จะเกิดซ้ำกับ creator รายอื่นหรือไม่ ตอนนี้มีเพียงวิดีโอเดียว [14]

## แหล่งข้อมูลดิบ
| แพลตฟอร์ม | ผู้เขียน | engagement | url |
|---|---|---|---|
| x | MengTo | ^5827 c422 | [I spent 3 days and 5 billion tokens on this Bloodborne-inspired isometric ARPG w](https://x.com/MengTo/status/2136478194568188283) |
| x | gregisenberg | ^2601 c229 | [how i build extraordinary ai agents in about 30 minutes: https://t.co/yO47d0jx2K](https://x.com/gregisenberg/status/2136834481025925190) |
| x | egeberkina | ^1214 c10 | [Marvel: Christmas Edition https://t.co/2z6uueQYHl](https://x.com/egeberkina/status/2136528331487191111) |
| x | MengTo | ^592 c57 | [Seriously, Opus 5.6 is a game designer's dream. This Fallout-inspired turn-based](https://x.com/MengTo/status/2136863849504788721) |
| x | levelsio | ^556 c59 | [Ah yes Trustpilot https://t.co/qjpEScN2LP](https://x.com/levelsio/status/2136854202232312271) |
| x | levelsio | ^417 c130 | [I think 50% of people don't get it When you spend months of something it's super](https://x.com/levelsio/status/2136884325358686636) |
| x | levelsio | ^411 c44 | [> the baseline position of trying to remove as many middlemen as possible would ](https://x.com/levelsio/status/2136859872591569346) |
| x | steipete | ^394 c9 | [@christiannonis unfortunate name choice. taken.](https://x.com/steipete/status/2136604466384355763) |
| x | AmirMushich | ^282 c30 | [Turned my table into a tactical shooter game level Shoot on iPhone, built with G](https://x.com/AmirMushich/status/2136932909579923839) |
| x | AmirMushich | ^277 c16 | [Used my $10 pocket flashlight to control 3D light on this scene with Astra 6.3 h](https://x.com/AmirMushich/status/2136602431362576801) |
| x | egeberkina | ^270 c2 | [Adrenaline https://t.co/IKc2v0pDxK](https://x.com/egeberkina/status/2136798818356097445) |
| x | eptwts | ^229 c8 | [hard to be pessimistic right now... yes the world is changing, but that's the go](https://x.com/eptwts/status/2136910167312638461) |
| x | levelsio | ^200 c58 | [Anyone coming from Europe to Bangkok and want to bring some Brazil coffee beans ](https://x.com/levelsio/status/2136843330562707460) |
| x | EXM7777 | ^188 c21 | [this got nearly 1.5M views on X the exact same video got 36k views on youtube](https://x.com/EXM7777/status/2136498220339761478) |
| x | eptwts | ^161 c14 | [claude is the european union of AI models](https://x.com/eptwts/status/2136942337406439874) |
| x | AmirMushich | ^144 c10 | [Astra 6.3 is cooking with simple physics https://t.co/r04sRBGofr](https://x.com/AmirMushich/status/2136556567994458260) |
| x | egeberkina | ^116 c1 | [Posthuman https://t.co/ZAzvn7ALUZ](https://x.com/egeberkina/status/2136918480259604759) |
| x | MengTo | ^116 c11 | [whoa, this blew up. i want to clarify that the games i shared are in active dev ](https://x.com/MengTo/status/2136516455328096272) |
| x | levelsio | ^107 c0 | [@Jorgey_x Nope it's a complete LARP :D But funny](https://x.com/levelsio/status/2136884106499953125) |
| x | eptwts | ^86 c8 | [the biggest advantage lean teams have over massive corps is not getting stuck in](https://x.com/eptwts/status/2136951481098293544) |
| x | 0xROAS | ^76 c9 | [if you want to be relatable in 2027, start learning agentic video. this is proba](https://x.com/0xROAS/status/2136855993204048322) |
| x | levelsio | ^68 c34 | [Added skifree.exe to https://t.co/dtJMEt5njn but with a machine gun ⛷️💨🌲🌲🐾👹💨 Eve](https://x.com/levelsio/status/2136856156303917226) |
| x | MengTo | ^62 c13 | [@reggiescold $2,840 in token usage considering that 95% is cache.](https://x.com/MengTo/status/2136487708373700713) |
| x | levelsio | ^59 c1 | [@CrookedDe_light I mean 2x as good as OpenAI and Anthropic!](https://x.com/levelsio/status/2136855284362686501) |
| x | MengTo | ^56 c3 | [@NickDoesDesign You can prompt to “use Muse Video 2 for animation refs”. It gene](https://x.com/MengTo/status/2136483730663588270) |
| x | levelsio | ^55 c2 | [@frederickjames Thailand my brother Come to Thailand](https://x.com/levelsio/status/2136836717302673542) |
| x | MengTo | ^46 c1 | [@giacomomasseron this one required quite a bit of art direction. for example, i ](https://x.com/MengTo/status/2136482079135383818) |
| x | jackfriks | ^37 c13 | [i think world of warcraft cured my phone and social media addiction but uhhhhhhh](https://x.com/jackfriks/status/2136976901025796298) |
| x | levelsio | ^37 c25 | [🧍Added ragdoll phyics!! @ https://t.co/dtJMEt5njn https://t.co/OyOfsbRlG2](https://x.com/levelsio/status/2136905280894185643) |
| x | MengTo | ^36 c0 | [@likeuilab They seem to have distinct styles for 3d and design. Astra is more ge](https://x.com/MengTo/status/2136481174675685725) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@MengTo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 5827 · 💬 422</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/MengTo/status/2136478194568188283">View @MengTo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I spent 3 days and 5 billion tokens on this Bloodborne-inspired isometric ARPG with Opus 5.6. It's incredible at character animations, gameplay and motion design. I used Seedream 5.0 Pro for concepts,”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Meng To นักออกแบบ เล่าว่าสร้าง isometric ARPG แนว Bloodborne ด้วย Opus 5.6 ใน 3 วัน ใช้ 5 billion tokens และใช้ AI ตัวอื่นทำ concept art, animation reference และ 3D model</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เห็น pipeline ทำเกมที่แยก AI ตามงาน และมีตัวเลข token ไว้ประเมินต้นทุน ส่วนเรื่องคุณภาพเป็นความเห็นของผู้โพสต์เอง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ให้ทีม Unity ลองแบ่งเครื่องมือแบบนี้กับตัวละครที่มี animation หนึ่งตัว โดยกำหนดงบ token ไว้ แล้วตรวจผลใน Unity</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/MengTo/status/2136478194568188283" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@gregisenberg</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2601 · 💬 229</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/gregisenberg/status/2136834481025925190">View @gregisenberg on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“how i build extraordinary ai agents in about 30 minutes: https://t.co/yO47d0jx2K”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Greg Isenberg แชร์ลิงก์ที่ระบุว่าเป็นวิธีสร้าง AI agent ของเขาในเวลาราว 30 นาที แต่ตัวโพสต์ไม่ได้บอก tool ขั้นตอน หรือผลลัพธ์ใดเลย</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/gregisenberg/status/2136834481025925190" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@egeberkina</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1214 · 💬 10</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/egeberkina/status/2136528331487191111">View @egeberkina on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Marvel: Christmas Edition https://t.co/2z6uueQYHl”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@egeberkina แชร์ลิงก์ชื่อ &quot;Marvel: Christmas Edition&quot; ซึ่งได้ 1,214 likes โดยข้อความในโพสต์ไม่ระบุ tool, prompt หรือวิธีทำ</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/egeberkina/status/2136528331487191111" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@MengTo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 592 · 💬 57</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/MengTo/status/2136863849504788721">View @MengTo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Seriously, Opus 5.6 is a game designer's dream. This Fallout-inspired turn-based game was made after 4 days and 9 billion tokens. 99% cache. Tripo3D for models, Muse Video 2 for vfx. https://t.co/IoA3”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Meng To ซึ่งเป็น designer เล่าว่าใช้ Opus 5.6 สร้างเกม turn-based สไตล์ Fallout ใน 4 วัน ใช้ 9 billion tokens (cache 99%) โดยใช้ Tripo3D ทำ 3D model และ Muse Video 2 ทำ VFX</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมเกมได้ตัวอย่างจริงเรื่องเวลา ปริมาณ token และชุด tool ในการทำ prototype ด้วย AI แต่โพสต์ไม่ได้บอกค่าใช้จ่ายหรือวิธีทำ</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ให้ทีม Unity ลองทำ prototype เกม turn-based ขนาดเล็กแบบจำกัดเวลา ด้วย AI coding agent และ model จาก Tripo3D พร้อมบันทึกชั่วโมง, token, cache rate และค่าใช้จ่าย</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/MengTo/status/2136863849504788721" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 556 · 💬 59</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2136854202232312271">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Ah yes Trustpilot https://t.co/qjpEScN2LP”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@levelsio ซึ่งเป็น indie maker โพสต์ประชด Trustpilot ซึ่งเป็นเว็บรีวิว พร้อมแนบลิงก์ แต่ไม่มีเนื้อหาในลิงก์ให้ดู จึงยืนยันเหตุการณ์หรือข้อกล่าวอ้างไม่ได้</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2136854202232312271" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 417 · 💬 130</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2136884325358686636">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I think 50% of people don't get it When you spend months of something it's super fun and you learn a lot When you spend $1000 &quot;make this thing&quot; there is little to no differentiation with the other guy”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@levelsio นักพัฒนาสาย indie มองว่าการลงมือสร้างเองหลายเดือนได้เรียนรู้มาก แต่การจ่ายค่า AI token $1000 สั่งให้ &quot;ทำสิ่งนี้&quot; แทบไม่ต่างจากคนอื่นที่จ่ายเท่ากัน</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>งานที่ใครก็ซื้อได้ด้วยงบ token เท่ากันถูกทำตามได้ง่าย ทีมเล็กจึงต้องสร้างความต่างจากความรู้ รสนิยม และเวลาที่ลงกับปัญหานั้นเอง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ตอนเริ่มโปรเจกต์ ให้ระบุส่วนที่ทำให้ผลงานต่างจากคนอื่น แล้วให้ทีมลงมือส่วนนั้นเอง โดยใช้ AI generation กับงาน routine เป็นหลัก</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2136884325358686636" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 411 · 💬 44</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2136859872591569346">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“&gt; the baseline position of trying to remove as many middlemen as possible would result in millions of families, parents, being put out of work. It's always been like that through out history: In 1498,”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>โพสต์ของ indie maker @levelsio มองว่าการตัดคนกลางจนคนตกงานเกิดซ้ำมาตลอดประวัติศาสตร์ โดยยกกรณี Vasco da Gama เปิดเส้นทางเรือไปอินเดียปี 1498 และอ้างว่าได้เครื่องเทศถูกลง 25 เท่า</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2136859872591569346" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@steipete</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 394 · 💬 9</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/steipete/status/2136604466384355763">View @steipete on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“@christiannonis unfortunate name choice. taken.”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Peter Steinberger (@steipete) นักพัฒนา ตอบ @christiannonis ว่าชื่อที่เลือกมีคนใช้แล้ว โดยโพสต์ไม่ได้บอกว่าเป็นชื่ออะไรหรือของ product ใด</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/steipete/status/2136604466384355763" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
