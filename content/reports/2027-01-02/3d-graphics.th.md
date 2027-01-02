---
type: social-topic-report
date: '2027-01-02'
topic: 3d-graphics
lang: th
pair: 3d-graphics.en.md
generated_at: '2027-01-02T03:27:47+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 75
salience: 0.58
sentiment: positive
confidence: 0.5
tags:
- blender
- procedural-materials
- ai-agents
- real-time-vfx
- unity-pipeline
- 3d-reconstruction
thumbnail: https://pbs.twimg.com/amplify_video_thumb/2138814515185586176/img/zh2iXnBYf6bNOSfJ.jpg
translated_by: claude-sonnet-4-6
---

# 3D & Graphics — 2027-01-02

## TL;DR
- MatDuet เครื่องมือ open-source ที่มีการระบุว่าเป็นผลงานของนักวิจัยจาก Stanford, UC San Diego และที่อื่น แปลงรูปถ่ายหรือ text prompt เป็น procedural shader nodes ของ Blender ที่แก้ไขต่อได้ แทน pixel ที่ bake มาแล้ว [11][23]
- มีการโพสต์ procedural vehicle generator สำหรับ Blender ที่มี slider ควบคุม ปรับ polycount ได้ geometry ที่ระบุว่าสะอาดพอสำหรับเกม และสร้าง rig ที่ขับได้ในคลิกเดียว [3][48]
- ธีมที่พบซ้ำมากที่สุดคือ coding agent สั่งงาน Blender ผ่าน Python หรือ MCP โพสต์หนึ่งระบุว่า MCP for Blender มี 42.6K GitHub stars [20] และโพสต์อื่นอธิบายรูปแบบเดียวกันด้วย Astra 6.3 และ Opus 5.6 [5][52]
- มีเครื่องมือ VFX ที่ย้ายข้าม engine ได้สองตัว ได้แก่ชุด slash และ ground-cut แบบ modular สำหรับ UE5, Unity 6, Godot 4 และ Roblox [9] กับ VFX workbench บน browser ที่ผู้สร้างระบุว่า preview ตรงกับผลลัพธ์ใน Godot และ Unity [57]
- ไม่มีรายการใดรายงานการ release ด้าน Gaussian Splatting หรือ NeRF เนื้อหาด้าน capture มีเพียงโปรเจกต์ส่วนตัว [18][42] และบทสัมภาษณ์เรื่อง lidar เทียบกับ photogrammetry ที่มีสปอนเซอร์ [58][59]

## เกิดอะไรขึ้น
เครื่องมือฝั่ง Blender เป็นรายการที่นำไปใช้ได้จริงมากที่สุด MatDuet สร้าง procedural material เป็น Python shader code จากรูปถ่ายหรือ text prompt [11] และผู้โพสต์อีกรายระบุว่าเป็นผลงานของนักวิจัยจาก Stanford, UC San Diego และที่อื่น [23] ส่วน vehicle generator เปิดตัวด้วย slider ควบคุม [3] ตามด้วยการปรับ polycount และ rig ที่ขับได้ในคลิกเดียว [48] อีกโพสต์อ้างว่าทำ retopology ส่วนขาเสร็จใน 20 นาทีแทนสองวัน ได้ quad grid ที่สะอาดและ loop ที่เหมาะกับ animation [2] Meshy ประกาศขึ้น Google Antigravity Marketplace สำหรับ generate และ texture โมเดล 3D ภายใน coding environment [37]

หลายโพสต์เล่าถึง AI agent ที่สั่งงาน Blender ได้แก่ Astra 6.3 รัน Python เพื่อทำ animation ต่อสู้แบบ anime [5], Claude ผ่าน MCP [20] และหนังสั้นที่ใช้เวลาสร้างตัวละครและ props ด้วย Opus 5.6 ราว 2 ชั่วโมง [52] บางโพสต์เป็นเพียงรายชื่อ repository ไม่ใช่การ release [8][26][31][34] ด้าน real-time effect มีการโพสต์ชุด combat VFX สำหรับหลาย engine [9], VFX workbench บน browser [57] และ effect ใน UE5 เจ็ดแบบที่สร้างจาก master material ตัวเดียว [32] ด้าน capture นักพัฒนารายหนึ่งสร้าง Golden Temple ขึ้นใหม่เป็น 3D จากวิดีโอของคนแปลกหน้าใน 11 วันและ 460 commits บน MacBook Pro เครื่องเดียว [18] และโชว์ 4D replay ที่สร้างจากวิดีโอจาก Ray-Bans และโทรศัพท์ [42]

## ทำไมถึงสำคัญ (การวิเคราะห์)
การเปลี่ยนแปลงที่มีประโยชน์อยู่ที่รูปแบบของ output โดย node graph, parametric generator และ script ยังแก้ไขต่อได้ artist จึงปรับแก้ได้ ขณะที่ texture หรือ mesh ที่ generate มามักต้องทำใหม่ มีผู้แสดงความเห็นยกเหตุผลนี้กับ MatDuet โดยตรง [23] และ vehicle generator ใช้ตรรกะเดียวกันด้วย polycount ที่ปรับได้ [48] agent ที่เขียน Blender Python เข้ากับรูปแบบนี้ เพราะผลลัพธ์เป็น Blender scene ปกติ [5][20]

ผลต่อเนื่องคือคอขวดย้ายจากการทำ draft แรกไปอยู่ที่การ cleanup และ validation โดย topology, deformation และ rigging ยังต้องใช้ความใส่ใจจากคนมีทักษะ artist รายหนึ่งกำลังจูนการงอเข่าด้วยมือโดยใช้ corrective shape keys และ drivers [38] และคนอื่นระบุว่า rigging เป็นทักษะที่ติดขัดหรืออยากเรียนรู้ [27][29] หลักฐานยังอ่อนในบางจุด รายการเกือบทั้งหมดเป็นโพสต์ social ที่เจ้าของรายงานเอง ไม่มีการทดสอบอิสระ ตัวเลข frame time หรือผลบน headset และ engagement สะท้อนการเข้าถึงมากกว่าคุณภาพ นอกจากนี้ procedural nodes ของ Blender โดยทั่วไปต้อง bake หรือสร้างใหม่ก่อนใช้ใน Unity ซึ่งเป็นต้นทุนที่โพสต์เกี่ยวกับ MatDuet ไม่ได้กล่าวถึงในข้อความที่ได้มา [11][23]

## ความเป็นไปได้
มีแนวโน้มสูง: workflow ที่ใช้ agent สั่งงาน Blender และ skill สำเร็จรูปจะเพิ่มขึ้น เพราะมีโพสต์ที่ไม่เกี่ยวข้องกันจำนวนมากอธิบาย setup แบบเดียวกัน [5][20][31][45] เป็นไปได้: การ generate procedural material จะกลายเป็นขั้นตอนปกติสำหรับ props และ environment เพราะผลลัพธ์แก้ไขได้ [11][23] ทั้งนี้ขึ้นกับว่าผลลัพธ์ bake เป็น texture ใน engine ได้ดีแค่ไหน ซึ่งยังไม่มีรายการใดแสดง เป็นไปได้: การสร้าง VFX บน browser ที่ export ได้หลาย engine จะมีผู้ใช้เพิ่ม หาก preview ตรงจริงตามที่อ้าง [57] ไม่น่าเกิดในระยะใกล้: agent แทนที่ character rigger และ technical artist เพราะตัวอย่างปัจจุบันส่วนใหญ่เป็นคลิปสั้นและ demo ไม่ใช่ game asset ที่ ship จริง [5][34][52] การ reconstruct จากวิดีโอทั่วไปอาจมีประโยชน์กับฉากด้านมรดกวัฒนธรรมและการศึกษา แต่ตัวอย่างที่แสดงใช้ 11 วันและ 460 commits จึงยังไม่ใช่ pipeline ที่ทำได้เร็ว [18]

## การนำไปใช้ในองค์กร — NDF DEV
1) ทดสอบ MatDuet กับ material ของ prop จริง 3 ถึง 5 ชิ้น bake เป็น PBR maps, import เข้า Unity แล้วเทียบเวลาและคุณภาพกับวิธีปัจจุบัน ตรวจ licence ก่อน (effort: low) [11][23] 2) ลอง vehicle generator หากมีโปรเจกต์ที่ต้องใช้ยานพาหนะ ตรวจ triangle count, UVs และดูว่า rig ยังอยู่หลัง export เป็น FBX ไป Unity หรือไม่ (effort: low) [3][48] 3) ประเมิน VFX workbench บน browser ด้วย effect หนึ่งตัว ตรวจว่าภาพใน Unity ตรงกันและดู frame cost บน headset ก่อนนำมาใช้ (effort: low) [57] 4) ดูชุด slash และ ground-cut แบบ modular สำหรับ prototype เกม action บน Unity 6 (effort: low) [9] 5) ทำ pilot แบบจำกัดเวลา โดยต่อ agent เข้ากับ Blender ผ่าน MCP กับงานซ้ำ ๆ เช่น blockout, batch edit และ export script ทำบนสำเนาไฟล์เพราะ agent รันโค้ดได้ (effort: med) [5][20] 6) สำหรับการ pitch งานด้านมรดกวัฒนธรรมหรือ edutech ให้ถือว่าการ reconstruct จากวิดีโอเป็นการทดลอง R&D ที่กำหนด scope ไว้ ไม่ใช่ deliverable ที่เสนอราคา (effort: high) [18][44] ข้าม: การใช้โพสต์รายชื่อ repository เป็นฐานตัดสินใจ [8][26][36], เนื้อหา lidar ที่มีสปอนเซอร์ [58][59] และคำอ้าง retopology 20 นาที จนกว่าจะทดสอบกับ sculpt ของทีมเอง [2]

## สัญญาณที่ต้องจับตา
- ดูว่าผู้ใช้ MatDuet จะเผยแพร่ผลลัพธ์ที่ bake แล้วและรันใน engine ไม่ใช่แค่ render ใน Blender หรือไม่ [11][23]
- รอการยืนยันจากแหล่งอิสระว่า VFX workbench บน browser ให้ผลตรงกับ Unity [57]
- ดูว่า rig และ topology ของ vehicle generator ใช้งานได้จริงใน game engine หรือไม่ [48]
- ดูว่าการที่ Meshy ขึ้น marketplace ใน coding environment จะได้ game asset ที่ใช้งานได้ หรือเป็นแค่ placeholder แบบเร็ว ๆ [37]

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | ad_astra_saturn | ^6862 c31 | [Liminal Godot - Compositor Effects The VHS compositor effect is free https://t.c](https://x.com/ad_astra_saturn/status/2138830990256541873) |
| x | DailyRabbitFeed | ^1669 c13 | [Retopology of the legs in 20 minutes instead of two days? The video shows how a ](https://x.com/DailyRabbitFeed/status/2138971877619925477) |
| x | Atomic0111 | ^1498 c37 | [Procedural vehicle generator in Blender Made any kind of vehicle with just a few](https://x.com/Atomic0111/status/2138578067476066733) |
| x | lulucatlol | ^1287 c33 | [The secret to FPS weapon bob that doesn’t feel like procedural slop? Break the s](https://x.com/lulucatlol/status/2138588059394605168) |
| x | solyatic | ^779 c12 | [Astra 6.3 × Blender made this anime combat animation and it's genuinely insane h](https://x.com/solyatic/status/2138676122799751583) |
| x | mindblown_ai | ^586 c83 | [I spent 200B+ frontier tokens to map Open World. Starting at the Big Bang. Walki](https://x.com/mindblown_ai/status/2139044273165070752) |
| x | GathogoBMwangi | ^511 c20 | [Binance is untagging itself from @eddiebutita 😂😂😂 Corporates don’t like politica](https://x.com/GathogoBMwangi/status/2138822265395609716) |
| x | kanesy0x | ^493 c9 | [20 free GitHub repos turn Opus 5.6 into a motion design studio this is f*cking g](https://x.com/kanesy0x/status/2138636332171747588) |
| x | Blueskygvuo | ^388 c3 | [Heard some of you wanted practical combat VFX for real games - try this, feedbac](https://x.com/Blueskygvuo/status/2138704911068266873) |
| x | OnagiHanzo | ^377 c5 | [As 2026 comes to a close, I want to take a look back at what the DFAC team got d](https://x.com/OnagiHanzo/status/2138732339429773801) |
| x | Stefan_3D_AI | ^361 c30 | [AI Texture Generators Give You Pixels. MatDuet Gives You Blender Nodes You Can E](https://x.com/Stefan_3D_AI/status/2138983012218130829) |
| x | wltnwang | ^356 c37 | [i spent some time writing about the trajectory of robotics and physical work. on](https://x.com/wltnwang/status/2138685378337124854) |
| x | lettier | ^354 c0 | [Blender 3D 2D Shader Material Robot Animation NPR Rig Nodes Game Development Dev](https://x.com/lettier/status/2139151525595562345) |
| x | luccacerf | ^350 c37 | [I've created this frenetic webapp mobile pve/pvp clash royale meets warcraft rum](https://x.com/luccacerf/status/2139065841870422291) |
| x | jeantimex | ^338 c16 | [Finally created a beach miniature using Intertidal project. I saw so many cool l](https://x.com/jeantimex/status/2138742395797909619) |
| x | A4Sculptors | ^316 c0 | [Create realistic 3D hair in Blender: https://t.co/PPP3NwyFWE Our new VFX Groomin](https://x.com/A4Sculptors/status/2138998680245932322) |
| x | Arma__Christi | ^307 c16 | [Took me not even two days of investigation and researching to establish that RZ ](https://x.com/Arma__Christi/status/2138636119809876334) |
| x | bilawalsidhu | ^271 c43 | [the Golden Temple, built in 3D from videos strangers shot years apart. 11 days, ](https://x.com/bilawalsidhu/status/2139038406969602102) |
| x | 0xSatoshiv | ^250 c5 | [THIS IS AN ACTUAL F*CKING GOLDMINE Stop using Claude Opus 5.6 for raw 5-second A](https://x.com/0xSatoshiv/status/2138589006283579722) |
| x | BIGMayrr | ^241 c6 | [YOUR BLENDER CHARACTERS DON'T HAVE TO JUST STAND THERE. Claude can animate them ](https://x.com/BIGMayrr/status/2138689382324302322) |
| x | bilawalsidhu | ^215 c23 | [Turns out you can bend video models to your will by having Astra write code to d](https://x.com/bilawalsidhu/status/2138477819625668768) |
| x | zodchiii | ^174 c11 | [This is f*cking unreal 21 GitHub repos that turn GPT-6.3 Astra into your persona](https://x.com/zodchiii/status/2138984810840203376) |
| x | acroqube | ^166 c5 | [Finally! I always thought generating textures made no sense. But generating proc](https://x.com/acroqube/status/2138963416958095613) |
| x | vikthors_ | ^148 c10 | [My 2027 gift to aspiring filmmakers. 🎁 🎨 100 animation styles & prompts 🎥 10 ess](https://x.com/vikthors_/status/2139087160808767574) |
| x | bilawalsidhu | ^144 c28 | [Who knew the metaverse would present itself in such unexpected ways? For years i](https://x.com/bilawalsidhu/status/2138783361271525770) |
| x | eluchocha | ^136 c3 | [Opus 5.6 can make anything in 3D with these 18 GitHub repos this is f*cking GOLD](https://x.com/eluchocha/status/2138583845196669183) |
| x | artificial0wl | ^117 c6 | [does anybody have any resources for (re)learning blender? specifically modelling](https://x.com/artificial0wl/status/2138688022841348330) |
| x | aakashgupta | ^103 c0 | [Marvel is reportedly paying Robert Downey Jr. $100 million for two movies, then ](https://x.com/aakashgupta/status/2138984084143763646) |
| x | angelayve | ^101 c12 | [i thought i’d quit blender because of rigging but no i lost to this shit maybe i](https://x.com/angelayve/status/2139112955795083331) |
| x | DeRonin_ | ^100 c22 | [i finally figured out why your AI 3D looks cheap (10 switches to make it rich) i](https://x.com/DeRonin_/status/2139105488260546816) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ad_astra_saturn</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 6862 · 💬 31</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ad_astra_saturn/status/2138830990256541873">View @ad_astra_saturn on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Liminal Godot - Compositor Effects The VHS compositor effect is free https://t.co/8xQrc1YbzX HAPPY NEW YEAR #godot #indiedev #liminal #dreamcore #liminalspaces #modeling #blender #gamedev #postprocess”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ครีเอเตอร์ @ad_astra_saturn แชร์ Compositor Effects สำหรับ Godot ในสไตล์ liminal space และระบุว่า VHS post-processing effect ในชุดนี้ดาวน์โหลดได้ฟรี</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เป็นตัวอย่างลุค VHS สำเร็จรูปแบบฟรีที่สร้างบน compositor pipeline ของ Godot ใช้กับ art direction แนว retro หรือ horror ได้</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เมื่อมีโปรเจกต์ที่ต้องการลุค VHS ทีมกราฟิกใช้ effect นี้เป็น visual reference ได้ และควรเช็ก license ก่อนนำโค้ดไปใช้ต่อ</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ad_astra_saturn/status/2138830990256541873" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@DailyRabbitFeed</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1669 · 💬 13</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/DailyRabbitFeed/status/2138971877619925477">View @DailyRabbitFeed on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Retopology of the legs in 20 minutes instead of two days? The video shows how a clean quad grid with normal loops for animation is obtained from a dense sculpture. And this is not just another auto-re”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>บัญชีแนว repost เล่าถึงวิดีโอทำ quad retopology ช่วงขาและสะโพกใน Blender ทับ sculpt ความละเอียดสูง โดยอ้างว่าใช้ 20 นาทีแทนสองวัน แต่ไม่ระบุวิธีหรือ tool</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>การวาง edge loop ที่สะโพก ก้น และเข่ามีผลต่อการ deform ของตัวละครเกมหรือ XR ตอน squat เดิน และวิ่ง ส่วนเรื่องความเร็วยังไม่มีหลักฐานยืนยัน</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ให้ทีม 3D ตรวจ edge loop บริเวณสะโพกและเข่าด้วยการทดสอบท่า squat ก่อนส่งตัวละครไปทำ rigging</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/DailyRabbitFeed/status/2138971877619925477" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@Atomic0111</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1498 · 💬 37</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/Atomic0111/status/2138578067476066733">View @Atomic0111 on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Procedural vehicle generator in Blender Made any kind of vehicle with just a few sliders and clicks. Try it here- https://t.co/O2LU5n9IEM https://t.co/xt63XySM2T”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ผู้ใช้ X @Atomic0111 แชร์ procedural vehicle generator บน Blender ที่สร้างยานพาหนะได้หลายแบบด้วยการปรับ slider และคลิกไม่กี่ครั้ง พร้อมลิงก์ให้ลองใช้</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เครื่องมือแบบนี้ลดงานปั้นโมเดลยานพาหนะหลายแบบสำหรับฉากเกมหรือ XR ช่วยได้มากสำหรับทีมที่มีเวลาทำ 3D art จำกัด</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ให้ทีม Unity ลองสร้างยานพาหนะหนึ่งคันจากเครื่องมือในลิงก์ แล้วเช็ก license, การ export เข้า Unity และ polygon count ก่อนใช้ในโปรเจกต์</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/Atomic0111/status/2138578067476066733" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@lulucatlol</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1287 · 💬 33</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/lulucatlol/status/2138588059394605168">View @lulucatlol on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“The secret to FPS weapon bob that doesn’t feel like procedural slop? Break the sine wave. 30% of the step to slam down. 70% to push back up. Follow the yellow dot. One sway. Two dips. A figure 8. Stea”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>นักพัฒนาแชร์วิธีทำ weapon bob ในเกม FPS พร้อม Unity curves: แทน sine wave ด้วยจังหวะกดลง 30% ดันขึ้น 70% ของแต่ละก้าว เป็นเส้นทางเลข 8 (ส่าย 1 ครั้ง ยุบ 2 ครั้ง)</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>จังหวะที่ไม่สมมาตรทำให้แต่ละก้าวมีน้ำหนักขึ้น และใช้แค่ animation curve ทีมเล็กจึงปรับ feel มุมมองบุคคลที่หนึ่งได้โดยไม่ต้องทำ animation asset เพิ่ม</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ทีม Unity ลองใช้ AnimationCurve แบบลง 30 ขึ้น 70 กับ view model มุมมองบุคคลที่หนึ่ง เทียบกับ sine bob และไม่ใช้กับกล้อง VR เพื่อเลี่ยงอาการเมา</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/lulucatlol/status/2138588059394605168" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@solyatic</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 779 · 💬 12</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/solyatic/status/2138676122799751583">View @solyatic on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Astra 6.3 × Blender made this anime combat animation and it's genuinely insane here's how to crack this in few steps: &gt; connect astra to blender so it can run python inside blender (codex or a blender”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@solyatic แชร์ขั้นตอนให้ Astra 6.3 รัน Python ใน Blender (ผ่าน Codex หรือ Blender MCP) สร้าง anime combat animation 30 วินาที: rigged character, toon shader, ดาบเปลี่ยนรูป และ VFX</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ขั้นตอนนี้แตกงาน combat animation เป็นงานที่สั่งด้วย script ได้ (shape keys, emission, keyframes, trails) ทีม Unity หรือ XR ลองใช้ทำ previs ได้ แต่โพสต์ไม่บอกเวลา ค่าใช้จ่าย หรืองานเก็บแก้</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลองกับท่าโจมตีสั้น 5 วินาที: ต่อ AI agent เข้า Blender ผ่าน MCP ใช้ rigged character ที่มีอยู่ แล้วเช็ก FBX export ใน Unity และจดงานที่ต้องแก้มือ</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/solyatic/status/2138676122799751583" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@mindblown_ai</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 586 · 💬 83</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/mindblown_ai/status/2139044273165070752">View @mindblown_ai on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I spent 200B+ frontier tokens to map Open World. Starting at the Big Bang. Walking next to Dinosaurs on Pangea. Seeing mammoths in Ice Age. How Pyramids were built. There are 2.5B buildings in it. Gen”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ผู้ใช้ X @mindblown_ai ระบุว่าใช้ AI agent 2,600 ตัวและ token กว่า 200B (88% เป็น Opus 5.6) สร้างโลกหลายยุคที่สำรวจได้บน browser พร้อม engine ที่เขียนเอง และข้อมูลราว 260 GB</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เป็นกรณีที่เจ้าของงานรายงานเองว่า agent สร้าง engine และโลกขนาดใหญ่จากเส้นแผนที่จริงกับ procedural generation ซึ่งเกี่ยวกับทีมที่ทำงาน 3D หรือ e-learning</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ให้ทีม Unity หรือ web ลองเปิด demo บน laptop และมือถือทั่วไป แล้วจด load time กับ frame rate ก่อนสรุปว่าแนวทางนี้ใช้ได้แค่ไหน</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/mindblown_ai/status/2139044273165070752" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@GathogoBMwangi</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 511 · 💬 20</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/GathogoBMwangi/status/2138822265395609716">View @GathogoBMwangi on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Binance is untagging itself from @eddiebutita 😂😂😂 Corporates don’t like political affiliations especially ones that attract a negative reaction. He will loose the gig as well as the government he is f”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ผู้ใช้รายหนึ่งอ้างว่า Binance กำลังถอนตัวจากการถูกเชื่อมโยงกับ Eddie Butita คนบันเทิงชาว Kenya เพราะจุดยืนทางการเมืองของเขา และคาดว่าเขาจะเสียงานนี้</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/GathogoBMwangi/status/2138822265395609716" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@kanesy0x</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 493 · 💬 9</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/kanesy0x/status/2138636332171747588">View @kanesy0x on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“20 free GitHub repos turn Opus 5.6 into a motion design studio this is f*cking gold if you design anything with Opus 5.6 3D. Motion. Logos. Posters. Fonts. Blender Animation → this burger and this bir”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ผู้ใช้ X รวม GitHub repo ฟรีที่ระบุว่าเพิ่มงาน motion design, 3D animation, logo, poster และ font ให้ Claude Opus 5.6 โพสต์อ้างว่ามี 20 ตัว แต่ข้อความที่ได้มาตัดจบที่ตัวที่ 12</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ลิสต์นี้มีทั้ง Blender motion design, โฆษณาสินค้า และเว็บ 3D ที่ขยับตามการ scroll ซึ่งตรงกับงานเกม, XR และเว็บ แต่โพสต์ไม่ได้แสดงผลตรวจคุณภาพหรือ license</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลอง 1–2 repo เช่น Nemo สำหรับ Blender หรือ Immersive Section สำหรับเว็บ กับ asset ทดลอง แล้วตรวจ license และ code ก่อนใช้ในงานจริง</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/kanesy0x/status/2138636332171747588" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
