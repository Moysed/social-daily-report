---
type: social-topic-report
date: '2026-12-30'
topic: game-dev
lang: th
pair: game-dev.en.md
generated_at: '2026-12-30T15:10:06+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- rss
- x
regions:
- global
post_count: 54
salience: 0.5
sentiment: mixed
confidence: 0.5
tags:
- game-dev
- unity
- ai-pipelines
- mcp
- threejs
- qa
thumbnail: https://pbs.twimg.com/amplify_video_thumb/2138094459162353664/img/-nUaFCAFr9ip36VT.jpg
translated_by: claude-sonnet-4-6
---

# Game Dev — 2026-12-30

## TL;DR
- มีรายงานจาก Game Developer ว่า Paradox Interactive แจ้งพนักงานว่าต้องใช้ generative AI ในการพัฒนาเกม [54] ในเนื้อหาที่ได้มา เรื่องนี้ยังเป็นเพียงรายงาน ไม่ใช่นโยบายบริษัทที่ได้รับการยืนยัน
- บทสรุปปี 2026 ของ Game Developer ระบุว่าการแพร่หลายของ AI เป็นหนึ่งในแรงที่ทำให้อุตสาหกรรมเจอ 'complicated year' [53]
- Unity 6.5 ขึ้นไปมี Raycast Receiver component ที่รับคลิกและแตะได้โดยไม่ต้อง draw อะไร ใช้แทนวิธีเลี่ยงด้วย Image โปร่งใส [37]
- มีอย่างน้อย 5 โพสต์ที่รวม GitHub repo หรือ MCP server สำหรับงานเกมแบบให้ agent ขับเคลื่อน ครอบคลุม Unity, Godot, Roblox และ Blender [16][23][27][33][46] แต่ excerpt ที่เห็นไม่มีโพสต์ใดแสดงเกมที่ ship แล้วหรือ benchmark
- รายการที่ engagement สูงสุด (คะแนน 7493) คือ FEM soft-tissue simulation แบบ offline ผู้เขียนหวังจะ fit เข้ากับ reduced-order model เพื่อใช้แบบ real-time ใน Unity จึงยังไม่ใช่ real-time [1]

## เกิดอะไรขึ้น
ข่าวอุตสาหกรรมมาจากสื่อในวงการ 2 ชิ้น คือมีรายงานว่า Paradox Interactive บังคับให้ใช้ generative AI ในการพัฒนา [54] และ Game Developer เผยแพร่ 5 เหตุการณ์กำหนดทิศทางปี 2026 โดยอ้างถึงการแพร่หลายของ AI [53] ฝั่ง X มีโพสต์เรื่อง AI pipeline จำนวนมาก ทั้งรายการ repo สำหรับ coding agent [4][16][23][27][33][46], MCP server ของ EffectMaker ที่สร้าง effect จาก prompt [26], วิธีทำ QA โดยใช้ AI ช่วย 3 แบบของ indie developer รายหนึ่ง [34] และคำอ้างว่าสร้าง build ที่เล่นได้ใน 1-2 ชั่วโมง [15][49]

ข่าวด้าน engine และงาน craft เป็นเรื่องย่อยกว่า นักพัฒนา Unity แชร์ทิป Raycast Receiver สำหรับ 6.5+ [37], เครื่องมือ Polypaint สำหรับ paint vertex colour และ normal ใน editor [10] และวิธีทำ wrist IK สำหรับแขน FPS ที่ปล่อยให้ไหล่ขยับเพื่อให้ข้อศอกงออย่างเป็นธรรมชาติ [5] Epic โปรโมตเครื่องมือ animation ของ UEFN ซึ่งรวม Control Rig และการ import MoCap [6] อีก thread ถามว่า Three.js แข่งกับ Unreal, Godot และ Unity ได้อย่างไร [9] โดยมีคำตอบหนึ่งชี้ถึง trade-off ของมาตรฐาน WebGL และ WebGPU ที่เป็นฐานของมัน [28] ข้อมูลชุดนี้ไม่มี engine release สำคัญ

## ทำไมถึงสำคัญ (การวิเคราะห์)
หากรายงานเรื่อง Paradox ถูกต้อง การใช้ AI กำลังขยับจากทางเลือกส่วนบุคคลไปเป็นนโยบายฝ่ายบริหารใน publisher ที่มั่นคงแล้ว [54] ผลต่อเนื่องที่น่าจะตามมาเป็นเรื่องปฏิบัติ คือสตูดิโอต้องมีกติกาว่าใช้ผลงานจาก AI ตรงไหนได้ ใครเป็นผู้ review และต้องแจ้งลูกค้าอย่างไร ข้อนี้เป็นการอนุมาน เพราะ excerpt ไม่ได้บอกขอบเขตของนโยบาย

โพสต์เรื่อง agent ชี้ว่าจุดเชื่อมต่อกำลังย้ายไปที่การควบคุม editor MCP server ทำให้ agent แก้ไข, playtest และอ่าน log ใน Roblox Studio ได้ [27], สั่งงาน Blender scene แบบ live [16] หรือเชื่อมกับ Unity และ Godot [33] ซึ่งมีประโยชน์กว่าการ generate code อย่างเดียว เพราะ agent ตรวจผลลัพธ์ได้ แต่หลักฐานยังอ่อน โพสต์ส่วนใหญ่เป็นรายการเชิงโปรโมต และคำอ้างเรื่อง build ใน 1 และ 2 ชั่วโมง [15][49] ไม่มีข้อความส่วนที่เห็นซึ่งพูดถึง performance, maintainability หรือความลึกของ content ข้อมูลที่น่าเชื่อถือกว่าคือโพสต์ QA ของ indie ที่ระบุว่าวิธีของตนยังไม่ดีเท่า QA ที่เป็นคน แต่มีประโยชน์เมื่อรันซ้ำหลายรอบ [34]

ชื่อเสียงเป็นความเสี่ยงอีกด้าน นักพัฒนารายหนึ่งระบุว่า 'AI slop' มาแทน 'asset flip' ในฐานะคำดูแคลนมาตรฐาน [17] ดังนั้น content จาก AI ที่มองออกอาจมีต้นทุน แม้ workflow จะดีก็ตาม

## ความเป็นไปได้
น่าจะเกิด: connector ระหว่าง agent กับ editor จะเพิ่มขึ้น เพราะชุดข้อมูลวันเดียวนี้มีทั้ง Unity, Godot, Roblox, Blender และเครื่องมือ VFX แล้ว [16][26][27][33] มีโอกาส: สตูดิโออื่นออกนโยบายการใช้ AI อย่างเป็นทางการ เมื่อดูจากรายงานเรื่อง Paradox [54] และกรอบสรุปสิ้นปี [53] แม้กรณีรายงานเดียวยังไม่ถือเป็นแนวโน้ม มีโอกาส: 3D บน browser ได้งาน interactive ขนาดเล็กมากขึ้น จากการถกเถียงเรื่อง Three.js [9] และเกมที่อ้างว่าเล่นบน browser ล้วน [49] ภายใต้ข้อจำกัดของมาตรฐาน web graphics [28] ไม่น่าเกิดในระยะใกล้: AI build แบบ 1-2 ชั่วโมงมาแทน production ปกติ เพราะโพสต์แสดงแค่ demo ไม่ใช่ product ที่ ship แล้ว [15][49] ส่วน soft tissue แบบ real-time ที่ได้จาก FEM ใน Unity เป็นไปได้แต่ยังไม่พิสูจน์ ผู้เขียนเองระบุว่าเป็นความหวัง [1]

## การนำไปใช้ในองค์กร — NDF DEV
- เปลี่ยนพื้นที่คลิกที่ใช้ Image โปร่งใสเป็น Raycast Receiver ในโปรเจกต์ที่อยู่บน Unity 6.5 ขึ้นไปแล้ว ไม่ควร upgrade โปรเจกต์ที่ใช้งานจริงเพื่อเรื่องนี้อย่างเดียว Effort: low [37]
- ทดลอง Unity MCP server หนึ่งตัวบน branch ชั่วคราวด้วยงานที่จำกัดขอบเขต เช่น ตั้งค่า scene หรือคัดกรอง log บันทึกงานที่ต้องแก้ซ้ำและ error และ review code กับ permission ของ repo ก่อน Effort: med [33]
- ทดลองรัน QA โดยใช้ AI ช่วยซ้ำหลายรอบกับ web หรือ Unity build หนึ่งตัว เพื่อเสริมการ test โดยคน อ่านโพสต์ฉบับเต็มก่อน เพราะ excerpt ตัดรายละเอียดวิธีการไป Effort: med [34]
- เขียนนโยบายการใช้ AI 1 หน้า ครอบคลุมการใช้งานที่อนุญาต การ review โดยคน และการเปิดเผยต่อลูกค้า Effort: low [54][17]
- ประเมิน Polypaint สำหรับงาน vertex colour บน asset แบบ stylised หรือ mobile/XR โดยเช็ก Unity version ที่รองรับและ licence Effort: low [10]
- สำหรับชิ้นงาน e-learning 3D ขนาดเบา ให้เทียบ prototype เล็ก ๆ ด้วย Three.js กับ Unity Web build ในเรื่อง load time และอุปกรณ์เป้าหมาย Effort: med [9][28]
- ข้าม: การติดตั้ง repo ยกชุดจากรายการ agent ที่มี 12-20 repo [16][23][46], การวาง schedule ตามคำอ้าง build ใน 1-2 ชั่วโมง [15][49], FEM soft tissue สำหรับ XR ระดับ production จนกว่าจะมีเวอร์ชัน real-time ให้เห็น [1] และเครื่องมือ UEFN เว้นแต่ลูกค้าขอทำงาน Fortnite [6]

## สัญญาณที่ต้องจับตา
- การยืนยัน ขอบเขต หรือปฏิกิริยาของพนักงานต่อข้อบังคับใช้ AI ของ Paradox ตามรายงาน [54]
- ผู้เขียน FEM soft-tissue จะแสดง reduced-order version ที่รันแบบ real-time ใน Unity พร้อม frame timing หรือไม่ [1]
- หลักฐานของเกมที่ ship แล้วหรือเวลาที่ประหยัดได้จริงจาก workflow MCP ของ Unity และ Godot ที่มากกว่ารายการ repo [33]
- การทดสอบอิสระต่อผลลัพธ์ MCP ของ EffectMaker ว่ามีคุณภาพและใช้งานใน engine ได้แค่ไหน [26]

## แหล่งข้อมูลดิบ
| แพลตฟอร์ม | ผู้เขียน | engagement | url |
|---|---|---|---|
| x | 1w7g0 | ^7493 c61 | [Testing out some FEM soft tissue sims for my characters. Offline for now but wil](https://x.com/1w7g0/status/2138094573557780555) |
| x | EUNO_OK | ^580 c8 | [🎉 20,000 Steam Wishlists! Hello, everyone! CODEXIUM has officially surpassed 20,](https://x.com/EUNO_OK/status/2138141474927878587) |
| x | JiltedValkyrie | ^320 c18 | [The following footage of Halo 2 was captured on a real 16MB Dreamcast. Already 3](https://x.com/JiltedValkyrie/status/2138165225765372381) |
| x | OchoaLabs | ^307 c9 | [The repos your AI agent needs to master to create the best video games. 🚨 1. htt](https://x.com/OchoaLabs/status/2137870672080626153) |
| x | lulucatlol | ^301 c5 | [The hardest part of animating FPS arms? Wrist IK. 😅 I let the shoulder move so t](https://x.com/lulucatlol/status/2137789109100052891) |
| x | UnrealEngine | ^260 c12 | [Animations and cinematics for UEFN use tools that you're familiar within in Unre](https://x.com/UnrealEngine/status/2137957380776501702) |
| x | eneshalici44 | ^257 c8 | [Water slash and impact effects for my Unity VFX pack 🌊 I tried giving the bigger](https://x.com/eneshalici44/status/2137741954633158735) |
| x | chhopsky | ^239 c9 | [one of the first things i did when i started learning unreal engine 4 was to mak](https://x.com/chhopsky/status/2138119243006910941) |
| x | joelnet | ^233 c65 | [Someone explain to me how is Three.js competing toe to toe with Unreal, Godot, a](https://x.com/joelnet/status/2138186021439512813) |
| x | jettelly | ^230 c1 | [Check out Sully’s POLYPAINT! 🎨 It lets you paint vertex colors and normals right](https://x.com/jettelly/status/2137926621084664044) |
| x | PigeonGoGaming | ^163 c11 | [🚨 NEWS: Digital Foundry has ranked Gears of War E-Day #2 on its 2026 Graphics of](https://x.com/PigeonGoGaming/status/2138106549868409174) |
| x | itchio | ^137 c0 | [Trouble Comes Twice: Play as twins Jace and Hazel in this queer romantic-comedy ](https://x.com/itchio/status/2137715228121186463) |
| x | sannytrades | ^130 c1 | [@PraiseTheFoo1 @Invinium true e33 doesn't look bad per se but it looks the same ](https://x.com/sannytrades/status/2138161396554801224) |
| x | Fizzyhex | ^117 c4 | [learnt that you can achieve custom vertex colours and a fullbright setup in robl](https://x.com/Fizzyhex/status/2138048349223731365) |
| x | 0xOla_web3 | ^109 c15 | [THIS IS F**KING INSANE 🤯 Someone just recreated the iconic Hill Climb Racing as ](https://x.com/0xOla_web3/status/2138154132813005062) |
| x | maestrooth | ^100 c9 | [You don't need Unity, Cinema 4D or After Effects anymore. You need Grok Bot and ](https://x.com/maestrooth/status/2138001208983880176) |
| x | whaledevstudios | ^98 c13 | [2016: "lol unity game" 2020: "lol asset flip" 2026: "lol ai slop" the tools keep](https://x.com/whaledevstudios/status/2138115447807451363) |
| x | WilliamAleixoo | ^95 c2 | [Just updated my 3D animal pack on @Patreon 100 Realistic animated models, game-r](https://x.com/WilliamAleixoo/status/2137939279112249805) |
| x | j_h_h_3 | ^94 c11 | [i've been having my agents rebuild san francisco as it was in april of 1906. tha](https://x.com/j_h_h_3/status/2138155410171240911) |
| x | inc_repairman | ^85 c0 | [@crierlon That's a "Unity asset pack + one youtube video" type demo. Real game d](https://x.com/inc_repairman/status/2138180199111852100) |
| x | ilatif | ^80 c7 | [JINNAH WAS FRAMED You @ShashiTharoor chose Jinnah's 150th birthday to tell the w](https://x.com/ilatif/status/2138028886201934222) |
| x | AiwithTabish | ^74 c1 | [THE LAST STANDING WARRIOR ⚔️ / One Hero vs An Entire Army 🤖 Made by Seedance 2.6](https://x.com/AiwithTabish/status/2138185043596148879) |
| x | 1920web1080 | ^70 c2 | [These 20 GitHub repos turn Claude Opus 5.6 into a $150k top-tier game studio: 1.](https://x.com/1920web1080/status/2137691382105940230) |
| x | FreyaHolmer | ^63 c4 | [@keenanisalive I'm curious! did you ever try running a repulsive surface solver ](https://x.com/FreyaHolmer/status/2137759934586449924) |
| x | ByteStix | ^59 c3 | [Here are the 13 best upcoming open-world Gacha games - similar to Wuthering Wave](https://x.com/ByteStix/status/2138255898543870198) |
| x | rm2kdev | ^57 c2 | [Give claude/chatgpt access to #EffectMaker's MCP and ask "make me a magical heal](https://x.com/rm2kdev/status/2138082848955597295) |
| x | yohakujpn | ^54 c26 | [14 free GitHub repos to build a full Roblox game with Claude Code: > Roblox Stud](https://x.com/yohakujpn/status/2137830767694917882) |
| x | vickihjl | ^52 c2 | [@joelnet thrre.js is based on WebGPU and WebGL, both of which are standards for ](https://x.com/vickihjl/status/2138189076658639352) |
| x | aras_p | ^51 c4 | [@thisgodisbored Why exactly are you tagging me with Unity?](https://x.com/aras_p/status/2137765042443485279) |
| x | UnrealEngine | ^50 c3 | [A world of colour and swaying extremes 🎼 Get a look behind the scenes of @SoWhen](https://x.com/UnrealEngine/status/2137594841421033794) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@1w7g0</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 7493 · 💬 61</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/1w7g0/status/2138094573557780555">View @1w7g0 on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Testing out some FEM soft tissue sims for my characters. Offline for now but will be fitting it to a reduced order model to hopefully use in realtime for Unity. #gamedev #indiedev #b3d #simulation”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>นักพัฒนา @1w7g0 กำลังทดลอง soft tissue sim แบบ FEM (finite element method) กับตัวละครแบบ offline และวางแผน fit เข้ากับ reduced order model โดยหวังให้รัน realtime ใน Unity ได้</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เป็นแนวทางทำให้ตัวละครยืดหยุ่นสมจริงขึ้น: sim แบบ offline แล้วประมาณด้วย model ที่เบากว่า แต่ขั้น realtime ใน Unity ยังเป็นแค่แผน และยังไม่มีตัวเลข performance</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ทีม Unity bookmark โพสต์ไว้ แล้วรอดู demo แบบ realtime ที่บอก frame cost ก่อนลองใช้วิธีนี้กับตัวละคร โดยเฉพาะงาน XR/VR</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/1w7g0/status/2138094573557780555" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@EUNO_OK</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 580 · 💬 8</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/EUNO_OK/status/2138141474927878587">View @EUNO_OK on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“🎉 20,000 Steam Wishlists! Hello, everyone! CODEXIUM has officially surpassed 20,000 wishlists on Steam! Honestly, I never imagined that so many people would take an interest in a game I've been develo”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@EUNO_OK นักพัฒนา indie ที่ทำเกมคนเดียว แจ้งว่าเกม CODEXIUM มียอด wishlist บน Steam เกิน 20,000 แล้ว พร้อมขอบคุณผู้สนับสนุน โดยไม่ได้บอกว่ายอดโตจากอะไร</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/EUNO_OK/status/2138141474927878587" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@JiltedValkyrie</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 320 · 💬 18</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/JiltedValkyrie/status/2138165225765372381">View @JiltedValkyrie on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“The following footage of Halo 2 was captured on a real 16MB Dreamcast. Already 30 to 60 FPS on REAL HARDWARE out the gate with the following features: - Full-World Physically Based Rendering System (P”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>The following footage of Halo 2 was captured on a real 16MB Dreamcast. Already 30 to 60 FPS on REAL HARDWARE out the gate with the following</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/JiltedValkyrie/status/2138165225765372381" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@OchoaLabs</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 307 · 💬 9</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/OchoaLabs/status/2137870672080626153">View @OchoaLabs on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“The repos your AI agent needs to master to create the best video games. 🚨 1. https://t.co/ERFZPAay8Y… (Director) 2. https://t.co/DxLj1dobem… (Game designer) 3. https://t.co/6sf1AXLQkF… (Unity dev) 4. ”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@OchoaLabs รวมลิงก์ repo 14 รายการสำหรับ AI agent ทำเกม แยกตามบทบาท เช่น director, Unity/Unreal dev, 3D art, rigging, animation และเสียง โดยข้อความในโพสต์ไม่ได้ระบุชื่อ repo</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ลิสต์นี้แบ่งงานผลิตเกมเป็นบทบาทของ agent ให้ทีมเล็กใช้เป็น checklist เลือกงานที่จะลองใช้ AI ได้ แต่โพสต์ไม่มีข้อมูลว่า repo ไหนใช้งานได้ดีแค่ไหน</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ทีม Unity เปิดลิงก์ Unity dev และ playtester ตรวจ license และความต่อเนื่องในการดูแล repo แล้วลองใช้หนึ่งตัวกับโปรเจกต์ทดลอง</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/OchoaLabs/status/2137870672080626153" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@lulucatlol</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 301 · 💬 5</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/lulucatlol/status/2137789109100052891">View @lulucatlol on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“The hardest part of animating FPS arms? Wrist IK. 😅 I let the shoulder move so the elbow can bend naturally without losing the grip. #gamedev #Unity”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>นักพัฒนาที่โพสต์ในแท็ก #Unity เล่าว่า wrist IK คือส่วนที่ยากที่สุดของการทำ animation แขน FPS จึงปล่อยให้ไหล่ขยับ เพื่อให้ข้อศอกงอเป็นธรรมชาติโดยมือยังจับอาวุธหรือของอยู่</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>การให้ไหล่ขยับแทนการล็อกไว้ เป็นวิธีแก้ที่ใช้ได้จริงเมื่อข้อศอกแข็งหรืองอผิดรูปใน rig แขนมุมมองบุคคลที่หนึ่ง ที่มือต้องติดอยู่กับวัตถุ</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เมื่อทีม Unity ทำแขนแบบ first-person หรือ XR ที่ใช้ IK ครั้งต่อไป ให้ลองปล่อยไหล่ขยับเล็กน้อยก่อนปรับ target ของข้อมือและข้อศอกเพิ่ม</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/lulucatlol/status/2137789109100052891" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@UnrealEngine</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 260 · 💬 12</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/UnrealEngine/status/2137957380776501702">View @UnrealEngine on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Animations and cinematics for UEFN use tools that you're familiar within in Unreal Engine: 🙋‍♂️ Pose custom meshes, MetaHumans and more with Control Rig 🏃 Import your own MoCap and animations 🖼️ Keyfr”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Account ของ Unreal Engine จาก Epic ระบุว่างาน animation ใน UEFN (Unreal Editor for Fortnite) ใช้เครื่องมือของ Unreal ได้ ทั้ง Control Rig กับ MetaHumans, import MoCap และ Sequencer</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมเล็กที่มีทักษะ animation บน Unreal นำไปใช้ทำ cinematic ในคอนเทนต์ Fortnite ได้ ส่วนงานที่ใช้ Unity อย่างเดียว ข้อมูลนี้เป็นเพียงข้อมูลอ้างอิง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/UnrealEngine/status/2137957380776501702" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@eneshalici44</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 257 · 💬 8</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/eneshalici44/status/2137741954633158735">View @eneshalici44 on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Water slash and impact effects for my Unity VFX pack 🌊 I tried giving the bigger drops more weight this time. The last hit was fun to sync to the shamisen. BGM: Utakata Soft #RealtimeVFX #unity3d #gam”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>VFX artist @eneshalici44 โชว์เอฟเฟกต์ water slash และ impact ใน Unity VFX pack ของตัวเอง โดยเพิ่มน้ำหนักให้หยดน้ำเม็ดใหญ่ และ sync ฮิตสุดท้ายเข้ากับเสียง shamisen</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เป็น reference เรื่อง game feel ที่จับต้องได้: ทีมเล็กนำการให้น้ำหนักหยดน้ำเม็ดใหญ่และการวางจังหวะฮิตสุดท้ายตามเสียงไปใช้กับ combat VFX ของตัวเองได้</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ในงาน water หรือ impact VFX ชิ้นถัดไป ทีม Unity ลองให้หยดน้ำเม็ดใหญ่เคลื่อนที่ดูหนักกว่าเม็ดเล็ก และวางจังหวะฮิตสุดท้ายให้ตรงกับ audio cue</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/eneshalici44/status/2137741954633158735" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@chhopsky</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 239 · 💬 9</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/chhopsky/status/2138119243006910941">View @chhopsky on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“one of the first things i did when i started learning unreal engine 4 was to make a game that worked like league. it took a month it had ground targeted abilities, skillshots, projectiles, autoattacks”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Developer @chhopsky เล่าว่า prototype ระบบต่อสู้แบบ League ที่ทำด้วย Blueprint ล้วนใน 1 เดือน ตอนเริ่มเรียน Unreal Engine 4 เปิดโอกาสในวงการให้หลายทาง</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ผู้เขียนบอกว่าการสร้างกลไกของเกมที่รู้จักขึ้นมาใหม่ ทำให้เข้าใจเกมจนอนุมานวิธีเขียน code และวิเคราะห์ต้นเหตุ bug ได้โดยไม่เคยเห็น source code</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ให้ทีม Unity ทำ prototype ฝึกฝีมือแบบกำหนดเวลา โดยสร้างกลไกหลักของเกมที่รู้จักหนึ่งเกม และส่งมอบเป็น build ที่เล่นได้จริง</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/chhopsky/status/2138119243006910941" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
