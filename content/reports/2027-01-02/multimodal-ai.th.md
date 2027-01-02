---
type: social-topic-report
date: '2027-01-02'
topic: multimodal-ai
lang: th
pair: multimodal-ai.en.md
generated_at: '2027-01-02T03:34:27+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 163
salience: 0.6
sentiment: positive
confidence: 0.5
tags:
- video-generation
- kling
- comfyui
- 3d-rendering
- open-models
- game-assets
thumbnail: https://pbs.twimg.com/amplify_video_thumb/2138990032341934080/img/D8tUCWHu7E7Xpaqn.jpg
translated_by: claude-sonnet-4-6
---

# Multimodal AI — 2027-01-02

## TL;DR
- Kling 4.5 Preview ครองฟีด: ประมาณ 25 จาก 60 รายการเป็นคลิปหรือโปรโมชันของ Kling โดยโพสต์นำได้คะแนน 13,005 และ 12,262 [1][2]
- Kling AI จัดข้อเสนอปีใหม่แบบจำกัดเวลาสำหรับ 4.5 Preview ที่ 1080p ผู้ใช้ใหม่เริ่มต้นที่ $0.043/sec บน web และ app โดยโพสต์ไม่ได้ระบุราคา API [12]
- ComfyUI-Code2Video ได้อัปเกรด 3D เพิ่ม path-traced rendering ด้วย Blender Cycles และ PBR materials เป็น open tool ที่เกี่ยวกับงาน production มากที่สุดในชุดวันนี้ [59]
- นักพัฒนารายหนึ่งวางแผนส่งผลงาน game jam ที่เนื้อเรื่อง artwork วิดีโอ และดนตรีสร้างด้วย open-source AI บน GPU ในเครื่องทั้งหมด ยังเป็นเพียงแผน ไม่ใช่ผลงานที่เสร็จแล้ว [11]
- ไม่มีรายการใดให้ benchmark เงื่อนไข licence หรืออัตราความล้มเหลวของ model ภาพ วิดีโอ หรือ 3D และไม่พบการปล่อย open-weight model ใหม่ด้านวิดีโอหรือ 3D

## เกิดอะไรขึ้น
คลิปจาก Kling 4.5 Preview เต็มหัวข้อนี้ ส่วนใหญ่เป็นอนิเมะและฉากต่อสู้ [1][8][10][18][26][29] ครีเอเตอร์หลายรายใช้คู่กับภาพนิ่งจาก Midjourney [2][7][13] หรือรันผ่านแพลตฟอร์มภายนอกอย่าง Higgsfield [7] และ Topview AI [9] Kling AI ประกาศโปรโมชันปีใหม่แบบจำกัดเวลาสำหรับ 4.5 Preview ที่ 1080p เริ่มต้น $0.043/sec สำหรับผู้ใช้ใหม่ [12] โพสต์ชม model หลายรายการยังพูดถึงโปรโมชันหรือข้อเสนอสำหรับสมาชิกด้วย [30][39][41]

ฝั่ง open และ local: node pack ComfyUI-Code2Video เพิ่มการเรนเดอร์ด้วย Blender Cycles และ PBR materials [59], LoRA สไตล์อนิเมะขนาด 91.9MB สำหรับ Anima Base ถูกแชร์เพื่อใช้กับ ComfyUI ในเครื่อง (ติดป้าย NSFW) [32][38] และนักพัฒนารายหนึ่งประกาศโปรเจกต์ game jam ที่สร้างด้วย open-source model ในเครื่อง [11] Ideogram อ้างในโพสต์ส่งท้ายปีว่าตนเป็นผู้นำด้าน open image model [55] หลายบัญชีโพสต์รายชื่อ GitHub repo 20 รายการที่แทบเหมือนกัน สำหรับสร้าง pipeline งานอนิเมะ VFX หรือ visual novel ด้วย coding agent [6][22][33][34][53]

## ทำไมถึงสำคัญ (การวิเคราะห์)
ปริมาณโพสต์ Kling เกิดพร้อมกับโปรโมชันเสียเงิน และบางโพสต์อ่านเหมือนข้อความแคมเปญ [12][30][39][41] ยอด engagement จึงเป็นหลักฐานด้านคุณภาพระดับ production ได้น้อย คลิปเหล่านี้คือผลลัพธ์ที่คัดมาแล้ว ไม่มีคลิปใดบอกว่าต้องลองกี่ครั้ง หรือตัวละครคงที่ข้ามช็อตได้ดีแค่ไหน ข้อมูลที่ใช้ได้จริงคือราคา: ที่ $0.043/sec ฟุตเทจ 30 วินาทีมีต้นทุนราว $1.29 ก่อนนับการลองซ้ำ การทดสอบ trailer สั้นและคลิปบทเรียนจึงถูก [12] แต่เป็นราคาโปรโมชันเฉพาะผู้ใช้ใหม่ ไม่ควรใช้เสนอราคาลูกค้า

สำหรับสตูดิโอ Unity และ XR ผลลัพธ์แบบวิดีโอใช้ตรง ๆ ได้จำกัด เพราะไม่ได้ mesh, rig หรือฉากที่แก้ไขได้ เครื่องมือที่เชื่อมการ generate เข้ากับ Blender และ PBR materials ใกล้กับ asset workflow ที่มีอยู่มากกว่า [59] โพสต์ 20 repo ที่ซ้ำกันสะท้อนความสนใจใน pipeline แบบใช้ agent ที่รวมเครื่องมือหลายตัว แต่ข้อความที่แทบเหมือนกันชี้ว่าเป็นการปั่น engagement มากกว่าการยืนยันจากแหล่งอิสระ [6][22][53]

## ความเป็นไปได้
น่าจะเกิด: คอนเทนต์ Kling 4.5 ยังเด่นตลอดช่วงโปรโมชันแล้วลดลง เพราะปริมาณตอนนี้ส่วนหนึ่งผูกกับข้อเสนอ [12][30][41] เป็นไปได้: เครื่องมือสร้างฉากด้วยโค้ดอย่าง ComfyUI-Code2Video จะใช้ได้จริงกับภาพประกอบคำอธิบายที่ต้องทำซ้ำ เพราะฉากที่เรนเดอร์แก้และรันใหม่ได้ผลคาดเดาได้กว่าวิดีโอที่ generate [59] เป็นไปได้: โปรเจกต์ game jam แบบ local ล้วนจะให้บันทึกสาธารณะที่มีประโยชน์ว่า open model พลาดตรงไหนกับ game asset หากนักพัฒนาเผยแพร่ผล [11] ไม่น่าเกิดเมื่อดูจากหลักฐานชุดนี้: text-to-video จะแทน cinematics ใน engine หรืองาน 3D asset ในเร็ว ๆ นี้ เพราะไม่มีรายการใดแสดงการ export ไปยัง game engine ความต่อเนื่องของผู้ให้บริการก็เป็นความเสี่ยง ผู้แสดงความเห็นรายหนึ่งอ้างว่า OpenAI ปิด Sora แต่เป็นการตอบกลับที่ไม่มีแหล่งอ้างอิง [19]

## การนำไปใช้ในองค์กร — NDF DEV
1. ทดสอบ ComfyUI-Code2Video กับ explainer ด้าน edutech หรือ product render หนึ่งชิ้น ตรวจคุณภาพผลลัพธ์จาก Blender Cycles เวลาเรนเดอร์ และ licence (แรง: กลาง) [59]
2. ทดลอง Kling 4.5 Preview แบบจำกัดงบ กับช็อต trailer เกมหนึ่งช็อตและคลิปบทเรียนหนึ่งคลิป บันทึกจำนวนครั้งต่อคลิปที่ใช้ได้ ต้นทุนรวม และเงื่อนไขการใช้เชิงพาณิชย์ (แรง: ต่ำ) [12]
3. หากผ่านการทดลอง ใช้ workflow แบบเริ่มจากภาพนิ่ง อนุมัติ key frame ก่อนค่อยทำ animation เหมือนที่ครีเอเตอร์ทำกับ Midjourney และ Kling (แรง: ต่ำ) [2][13]
4. ติดตามโปรเจกต์ game jam แบบ open-source ในเครื่อง และบันทึกว่า asset ประเภทใดใช้ได้ ก่อนลงทุนกับการ generate ในเครื่อง (แรง: ต่ำ) [11]
5. ตรวจ licence และสเปก hardware ของ open image model จาก Ideogram ก่อนพิจารณาใช้กับ UI art หรือภาพประกอบบทเรียน คำอ้างว่าเป็นผู้นำมาจากผู้ให้บริการเอง (แรง: ต่ำ) [55]

ข้าม: ชุดรายชื่อ 'studio' 20 repo แบบยกชุด เว้นแต่ตรวจ licence และการดูแลรักษาราย repo แล้ว [6][22][33][34]; LoRA อนิเมะ NSFW ซึ่งไม่เหมาะกับงาน edutech และงานลูกค้า [32][38]; คลิปแฟนเมดที่ใช้ตัวละครที่มีอยู่แล้วเป็นแม่แบบงานเชิงพาณิชย์ เพราะเสี่ยงด้าน IP [1][8][29]; และการคาดเดาเรื่องแพลตฟอร์มเกมของ Grok ซึ่งยังไม่มีผลิตภัณฑ์ให้ใช้ [25]

## สัญญาณที่ต้องจับตา
- ราคา Kling 4.5 หลังโปรโมชันปีใหม่จบ และการเปิดเผยราคา API [12]
- อัปเดต 3D ต่อไปของ ComfyUI-Code2Video โดยเฉพาะการ export mesh หรือฉากที่ใช้ใน Unity ได้ [59]
- ผลจากผลงาน game jam แบบ open-source ในเครื่อง รวมถึง hardware ที่ใช้และ asset ที่ถูกคัดทิ้ง [11]
- CEO ของ Runway ส่งสัญญาณว่าปี 2027 จะแข็งแกร่ง พร้อมหลักฐานเป็นวิดีโอ ยังไม่ให้รายละเอียดผลิตภัณฑ์ [51]

## แหล่งข้อมูลดิบ
| platform | author | engagement | url |
|---|---|---|---|
| x | xmliisu | ^13005 c122 | [Dragon Ball Super goku, Vegeta taking battle to another level🔥 Gogeta Ultra Inst](https://x.com/xmliisu/status/2138990518726250500) |
| x | TechieBySA | ^12262 c178 | [Navy SEAL fights Napoleon & his army 🔫👑 Animated with Kling 4.5 model & Midjourn](https://x.com/TechieBySA/status/2139050245073838500) |
| x | EMostaque | ^1096 c33 | [Grok 5 is likely a 70-80b active parameter, 1.8tr total looped transformer model](https://x.com/EMostaque/status/2138774308042297786) |
| x | Wigglenator | ^868 c52 | [Hello everyone! I want to present to you a choreography that I spent nearly 3 da](https://x.com/Wigglenator/status/2138733626837635570) |
| x | EMostaque | ^835 c45 | [The volume of math (and now physics!) proofs coming out makes it obvious that al](https://x.com/EMostaque/status/2138813416449949923) |
| x | 0xMovez | ^805 c35 | [set up this whole Astra 6.3 anime studio today if you really want to become a pr](https://x.com/0xMovez/status/2138802003899785663) |
| x | varin_works | ^709 c26 | [EP 4: The Boss Fight 💩⚔️🪳 Will he find a clue? Made with @midjourney + @Kling_ai](https://x.com/varin_works/status/2139122201001623746) |
| x | xEmiliayy | ^669 c25 | [This AI animation is so emotional 🥹 Superman saving a girl on a rooftop without ](https://x.com/xEmiliayy/status/2139008389434708428) |
| x | JSFILMZ0412 | ^605 c41 | [100K views in less than 12 hours! 🔥 Halo But Brutal Part 3B: The Brute. The most](https://x.com/JSFILMZ0412/status/2138999425150161147) |
| x | saizarkzs | ^463 c7 | [This AI animation is absolutely masterpiece 🔥 Reze fighting her childhood friend](https://x.com/saizarkzs/status/2139009763270685001) |
| x | AI_EmeraldApple | ^455 c34 | [I'll be making a game for the Asmongold Initiative Game Jam... mostly to test th](https://x.com/AI_EmeraldApple/status/2138711295033766398) |
| x | Kling_ai | ^447 c33 | [Enjoy our limited-time New Year offer on Kling 4.5 Preview 1080p, available acro](https://x.com/Kling_ai/status/2139013781112193156) |
| x | TechieBySA | ^441 c17 | [WW1 Scottish Highlander takes back the village 🏴󠁧󠁢󠁳󠁣󠁴󠁿🪖 Generated using Kling 4.](https://x.com/TechieBySA/status/2139009389545566255) |
| x | TanguyGeorges | ^419 c13 | [I remade my Emperor vs Horus fight from Warhammer 40K. Same duel, but the 90s an](https://x.com/TanguyGeorges/status/2139000649358643565) |
| x | singularity_bly | ^416 c17 | [A Grand Unified Theory of Physics as well?? Right after we got a Grand Unified T](https://x.com/singularity_bly/status/2138758646808867032) |
| x | underwoodxie96 | ^410 c7 | [Midjourney Style Guide, Vol. 1 5 SREF codes, 5 very different looks: 01 Painted ](https://x.com/underwoodxie96/status/2138524636983767382) |
| x | jayair | ^378 c29 | [The last few years of AI have been a period of uncertainty and pessimism I think](https://x.com/jayair/status/2138765672549089544) |
| x | lexx_aura | ^378 c11 | [This AI animation is amazing 🔥 Enel Vs Kizaru intense fight ⚡️ Kling 4.5 Preview](https://x.com/lexx_aura/status/2139075803971494213) |
| x | MommyofSwine | ^368 c2 | [@kevinace What revenue? AI companies are bleeding money. If GenAI was profitable](https://x.com/MommyofSwine/status/2139033021369942285) |
| x | jon_stokes | ^366 c33 | [If you're using AI to do only coding or math, you have a very limited grasp of w](https://x.com/jon_stokes/status/2138719181306740801) |
| x | KJKvisuals1 | ^331 c14 | [Happy New Year! I am very thankful for this community and wish you all the best ](https://x.com/KJKvisuals1/status/2138984743857217866) |
| x | 0xSatoshiv | ^327 c7 | [THIS IS AN ACTUAL F*CKING GOLDMINE Stop using GPT-6.3 Astra for random 5-second ](https://x.com/0xSatoshiv/status/2139057194637168694) |
| x | RoundtableSpace | ^323 c7 | [Starting a YouTube channel in 2027? These 20 free GitHub repos and Claude can be](https://x.com/RoundtableSpace/status/2138519269994606893) |
| x | ivy0xbt | ^317 c8 | [These 20 free GitHub repos turn Opus 5.6 into a YouTube studio this is pure f*ck](https://x.com/ivy0xbt/status/2138971174184858101) |
| x | EMostaque | ^312 c14 | [Grok could end up the best game dev platform because @elonmusk's focus is to rem](https://x.com/EMostaque/status/2138817681297903923) |
| x | divahere_ngl | ^305 c12 | [THIS AI OPM, FIGHT IS INSANE🔥 Tatsumaki and Saitama vs Mysterious Shadow🤯 The Po](https://x.com/divahere_ngl/status/2139039781070028996) |
| x | EMostaque | ^294 c8 | [What a treat for new year, probably the best thing is that from a cursory read t](https://x.com/EMostaque/status/2138812551744155876) |
| x | bigoma_x | ^279 c148 | [i just subscribed to midjourney. heard it’s one of the best ai tools for generat](https://x.com/bigoma_x/status/2138879226052796864) |
| x | Sofey_AI | ^261 c4 | [This AI animation fight is absolutely amazing 🔥 Kratos vs Medusa in an insane an](https://x.com/Sofey_AI/status/2139091244378980788) |
| x | iam_mian7 | ^260 c21 | [Epic battles, high-speed chases, and spectacular camera movements. Kling 4.5 Pre](https://x.com/iam_mian7/status/2139015831464137213) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@xmliisu</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 13005 · 💬 122</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/xmliisu/status/2138990518726250500">View @xmliisu on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Dragon Ball Super goku, Vegeta taking battle to another level🔥 Gogeta Ultra Instinct vs all god of destructions 🤯 Kling 4.5 Preview”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ผู้ใช้ X @xmliisu โพสต์คลิปต่อสู้ Dragon Ball แบบ fan-made (Gogeta ปะทะเหล่า God of Destruction) โดยระบุว่าสร้างด้วย AI video model Kling 4.5 Preview ได้ราว 13,000 likes</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เป็นตัวอย่างงานฉาก action สไตล์ anime จาก Kling 4.5 Preview ซึ่งเกี่ยวกับงาน cutscene หรือ trailer แต่คลิปเดียวที่ไม่มี prompt หรือ setting ยังบอกความเสถียรของ model ไม่ได้</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/xmliisu/status/2138990518726250500" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@TechieBySA</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 12262 · 💬 178</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/TechieBySA/status/2139050245073838500">View @TechieBySA on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Navy SEAL fights Napoleon &amp; his army 🔫👑 Animated with Kling 4.5 model &amp; Midjourney Sharing the prompt👇🏻”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ครีเอเตอร์บน X แชร์ prompt ของคลิป animation จาก AI ที่ Navy SEAL สู้กับกองทัพ Napoleon โดยสร้างด้วย Midjourney และ video model Kling 4.5</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เป็นตัวอย่าง pipeline แบบ image-to-video (Midjourney + Kling 4.5) กับฉาก action ที่มีตัวละครจำนวนมาก ใช้อ้างอิงงาน previs ของ trailer หรือ e-learning ได้</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เปิดดู prompt ที่แชร์ในโพสต์ แล้วลองสร้างฉากสั้น 1 ฉากด้วย video tool ของสตูดิโอ เพื่อประเมินความคงที่ของตัวละครและคุณภาพการเคลื่อนไหว</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/TechieBySA/status/2139050245073838500" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@EMostaque</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1096 · 💬 33</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/EMostaque/status/2138774308042297786">View @EMostaque on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Grok 5 is likely a 70-80b active parameter, 1.8tr total looped transformer model, ie closer to DeepSeek V4 Pro vs Kimi 3.1 Pro With 130tr tokens in training like the 3.6tr model coming, it likely took”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Emad Mostaque ประเมินว่า Grok 5 ของ xAI มี 1.8T parameters (active 70-80B) ใช้ค่า training ราว $100M และกล่าวถึง agents กว่า 29k ตัวที่ทำงานประสานกันพร้อมกัน</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>สะท้อนทิศทางของ AI tools ที่ให้ agents จำนวนมากทำงานร่วมกัน แต่ตัวเลขของ model เป็นการประเมินของผู้โพสต์เอง และไม่มีวิธีที่ทีมเล็กนำไปทำซ้ำได้</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/EMostaque/status/2138774308042297786" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@Wigglenator</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 868 · 💬 52</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/Wigglenator/status/2138733626837635570">View @Wigglenator on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Hello everyone! I want to present to you a choreography that I spent nearly 3 days on designing. I am still trying to learn directing, composition, and other various aspects of film to try and bring a”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ครีเอเตอร์ทำงาน AI choreography บน beancat (ยกเว้นภาพตั้งต้นจาก Midjourney) ใช้ credits ฟรีบวกเงินอีก $50 มองว่าเหมาะกับมือใหม่ แต่ตัวเองยังขอใช้ GPT และ Claude ที่สมัครไว้</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>รวม generate, แก้เฟรมด้วย Seedream, upscale ด้วย Topaz, ตัดต่อ และจัดการโปรเจกต์ไว้ที่เดียว โดยผู้ใช้รายนี้ต้องเติม credits เพิ่มจากที่ได้ฟรีจึงทำงานชิ้นเดียวจนเสร็จ</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ถ้า studio ต้องทำวิดีโอ AI สั้น ๆ ให้ลอง beancat กับหนึ่งฉาก แล้วจดค่า credits ไว้ก่อนเทียบกับ workflow ปัจจุบัน</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/Wigglenator/status/2138733626837635570" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@EMostaque</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 835 · 💬 45</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/EMostaque/status/2138813416449949923">View @EMostaque on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“The volume of math (and now physics!) proofs coming out makes it obvious that all the labs are in RSI loops. With tens of thousands of agents of great competence working on and trying every angle of e”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Emad Mostaque อดีต CEO ของ Stability AI มองว่าจำนวน proof ด้าน math และ physics จาก AI แสดงว่าทุก lab อยู่ใน RSI (recursive self-improvement) loop แล้ว แต่โพสต์ไม่ได้ให้หลักฐาน</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/EMostaque/status/2138813416449949923" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@0xMovez</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 805 · 💬 35</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/0xMovez/status/2138802003899785663">View @0xMovez on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“set up this whole Astra 6.3 anime studio today if you really want to become a premier anime creator in 2027 these 20 GitHub repos cover every stage: direct, cast, draw, move, voice, finish. paste this”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ผู้ใช้ X @0xMovez รวม 20 GitHub repos สำหรับทำ anime ด้วย Astra 6.3 ผ่าน Codex CLI ตั้งแต่วางแผนจนถึงเก็บงาน โดยข้อความที่เห็นถูกตัดที่ข้อ 9</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เครื่องมืออย่าง MCP for Blender, Krita AI Diffusion และ MangaNinja ตรงกับงาน 3D scene, concept art และลงสี line art ในการผลิตเกมและ e-learning</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ให้ artist หรือ Unity developer หนึ่งคนลอง MCP for Blender กับ scene ทดสอบเล็ก ๆ หลังตรวจ repo และ license แล้ว</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/0xMovez/status/2138802003899785663" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@varin_works</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 709 · 💬 26</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/varin_works/status/2139122201001623746">View @varin_works on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“EP 4: The Boss Fight 💩⚔️🪳 Will he find a clue? Made with @midjourney + @Kling_ai 4.5 on @higgsfield #ai #anime #shortfilm”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ครีเอเตอร์ @varin_works ปล่อย EP 4 ของซีรีส์อนิเมะสั้นที่สร้างด้วย AI โดยใช้ Midjourney และโมเดลวิดีโอ Kling 4.5 บนแพลตฟอร์ม Higgsfield</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เป็นตัวอย่างการใช้ Midjourney ร่วมกับ Kling 4.5 ทำอนิเมชันแบบต่อตอน เกี่ยวกับงาน cutscene หรือวิดีโอ e-learning แต่โพสต์ไม่บอก prompt ต้นทุน หรือเวลาที่ใช้ผลิต</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/varin_works/status/2139122201001623746" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@xEmiliayy</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 669 · 💬 25</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/xEmiliayy/status/2139008389434708428">View @xEmiliayy on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“This AI animation is so emotional 🥹 Superman saving a girl on a rooftop without using a single superpower ❤️ Kling 4.5 Preview”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ผู้ใช้ X แชร์คลิป AI ที่ระบุว่าทำด้วย Kling 4.5 Preview (video model ของ Kuaishou) เป็นฉาก Superman ช่วยเด็กหญิงบนดาดฟ้าโดยไม่ใช้พลัง ไม่ได้บอก prompt หรือ workflow</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เดโมเน้นการแสดงอารมณ์ของตัวละครมากกว่า effect แอ็กชัน ซึ่งเกี่ยวกับ cutscene และสถานการณ์จำลองใน e-learning แต่เป็นคลิปเดียว ไม่ใช่ benchmark</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เมื่อทีมเข้าใช้ Kling 4.5 ได้ ให้ลองทำฉากอารมณ์สั้น ๆ ไม่มีบทพูดจาก storyboard หนึ่งฉาก แล้วเช็กความคงที่ของตัวละครและการแสดงก่อนใช้ทำ previs</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/xEmiliayy/status/2139008389434708428" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
