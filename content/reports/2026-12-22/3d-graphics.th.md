---
type: social-topic-report
date: '2026-12-22'
topic: 3d-graphics
lang: th
pair: 3d-graphics.en.md
generated_at: '2026-12-22T15:21:45+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 5
salience: 0.25
sentiment: neutral
confidence: 0.35
tags:
- meshy
- ai-3d-generation
- chatgpt
- game-assets
- rigging
- spline
thumbnail: https://pbs.twimg.com/amplify_video_thumb/2135217963590668288/img/sfjQgHjf7IhQMTmY.jpg
translated_by: claude-sonnet-4-6
---

# 3D & Graphics — 2026-12-22

## TL;DR
- Meshy ประกาศเปิดตัว 3D workspace ใน ChatGPT ที่สร้างตัวละครและ asset พร้อมใช้ในเกม แสดงผลแบบ 3D ทำ rig และ animation แล้วเก็บไว้ใน My Assets [3]
- Meshy โพสต์ไฮไลต์ Z-Axis Awards ตอนที่ 2 รวมโลกเกมโทนมืด เน้นเงาหนัก จากผู้ส่งผลงาน [2] ได้แก่ LONE FRAME, Shadow Bestiary, Project Zaenus, GODSPEED และ Closer to the Light [5]
- โพสต์ของ Spline ที่ได้คะแนนสูงสุด (13 คะแนน) มีเพียงคำว่า "Massive." กับลิงก์ จึงใช้สรุปอะไรไม่ได้ [1]
- สัญญาณยังน้อย: มีโพสต์ X 5 รายการ เป็นของ Meshy 4 รายการ คะแนนสูงสุด 13 และไม่มีรายการใดพูดถึง Blender, shader, Gaussian Splatting, NeRF, photogrammetry, Unity หรือ Unreal [1][2][3][4][5]

## What happened
Meshy ระบุว่า 3D workspace ของตนใช้งานใน ChatGPT ได้แล้ว ตามโพสต์ ผู้ใช้สร้างตัวละครและ asset พร้อมใช้ในเกม ดูแบบ 3D ทำ rig และ animation และเก็บไว้ใน My Assets ข้างหน้าต่างแชตได้ [3] ส่วนโพสต์ต่อมามีแค่ลิงก์ [4]

Meshy ยังเผยแพร่ไฮไลต์ Z-Axis Awards ตอนที่ 2 ในธีมโลกเกมบรรยากาศหม่น เน้นเงาหนัก [2] พร้อม thread รวมรายชื่อผลงานที่ได้นำเสนอ [5] ด้าน Spline โพสต์ teaser คำเดียว ซึ่งในข้อความที่ได้มาไม่มีรายละเอียดให้อ่าน [1]

## Why it matters (reasoning)
การเชื่อมต่อของ Meshy เป็นรายการเดียวที่เกี่ยวกับ workflow การรวม generation, preview, rigging และ animation ไว้ในหน้าต่างแชตช่วยลดการสลับเครื่องมือในงาน concept ช่วงต้น และให้คนที่ไม่ใช่ artist สร้างโมเดล placeholder ได้ [3] ผลต่อเนื่องที่น่าจะตามมาคือ asset ฉบับร่างจาก designer และ producer จะมีมากขึ้น ทำให้ภาระงานย้ายจากการปั้นโมเดลไปเป็นการ review, cleanup และ optimisation

หลักฐานเป็นสื่อการตลาดของผู้ขาย คำว่า "game-ready" เป็นคำของ Meshy เอง และข้อความโพสต์ที่ตัดมาไม่ได้ระบุจำนวน polygon, รายละเอียด topology, สเปก texture, รูปแบบไฟล์ export, ราคา หรือเงื่อนไข licence [3] ผลงานในการประกวดบ่งชี้ว่าผู้ส่งผลงานใช้ Meshy ในโปรเจกต์เกม แต่ showcase ที่ผู้ขายคัดเองไม่ได้พิสูจน์คุณภาพระดับ production หรือบอกว่าต้องแก้ด้วยมือมากแค่ไหน [2][5]

## Possibility
น่าจะเกิด: Meshy จะโปรโมต use case ด้านเกมต่อ เพราะทั้งการเปิดตัวใน ChatGPT และโพสต์ประกวดมุ่งไปที่ผู้สร้างเกม [2][3] เป็นไปได้: การ generate ผ่านแชตจะกลายเป็นจุดเริ่มต้นทั่วไปสำหรับ prototype และ prop แบบ placeholder เพราะ generation, rigging และ animation อยู่ในที่เดียว [3] ไม่น่าเกิดเมื่อดูจากหลักฐานปัจจุบัน: เครื่องมือนี้จะมาแทน production ที่นำโดย artist สำหรับ asset บน mobile หรือ XR เพราะไม่มีรายการใดแสดงข้อมูล performance หรือผลการ import เข้า engine [3] ส่วนทิศทางของ Spline ประเมินจากโพสต์ไม่ได้ [1]

## Org applicability — NDF DEV
1. ทดลอง Meshy ใน ChatGPT แบบเล็ก ๆ (effort: low) [3] สร้าง static prop 1 ชิ้นและตัวละครที่ rig แล้ว 1 ตัว import ทั้งสองเข้า Unity แล้วบันทึกจำนวน triangle, จำนวน material, ความเข้ากันได้ของ rig, ขนาด texture และเวลา cleanup เทียบกับกระบวนการปกติของสตูดิโอ
2. ตรวจสอบรูปแบบไฟล์ export, ราคา, สิทธิ์ใช้งานเชิงพาณิชย์ และการจัดการข้อมูลก่อนใช้กับงานลูกค้า (effort: low) [3] ข้อความโพสต์ที่ตัดมาไม่ครอบคลุมเรื่องเหล่านี้เลย
3. หากผลทดลองผ่าน ให้จำกัดการใช้ไว้ที่ prototype, greyboxing และ prop แบบ placeholder สำหรับ e-learning (effort: med) [3] กำหนดให้ artist ต้อง review และ optimise ก่อนนำสิ่งใดเข้า XR build

ข้าม: teaser ของ Spline ซึ่งไม่มีเนื้อหาที่ใช้ได้ [1] และ thread ประกวดในฐานะหลักฐานประกอบการเลือกเครื่องมือ แม้ใช้เป็น visual reference สำหรับฉากมืดได้ [2][5] ตอนนี้ยังไม่มีเหตุให้เปลี่ยน pipeline

## Signals to Watch
- การทดสอบอิสระกับ output ของ Meshy บน ChatGPT โดยเฉพาะ topology, คุณภาพ rig และการ import เข้า engine [3]
- ราคา เงื่อนไข export และ licence ที่ประกาศสำหรับเวอร์ชัน ChatGPT [3]
- ผู้ส่งผลงาน Z-Axis Awards จะปล่อย build ที่เล่นได้หรือ production breakdown ที่แสดงว่าใช้ output จาก Meshy จริงแค่ไหนหรือไม่ [2][5]
- โพสต์ต่อจาก Spline ที่อธิบายว่า "Massive." หมายถึงอะไร [1]

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | splinetool | ^13 c0 | [Massive.](https://x.com/splinetool/status/2135123593474568671) |
| x | MeshyAI | ^8 c4 | [Shoot a boss apart, piece by piece. Seal ancient beasts by lamplight. Walk on th](https://x.com/MeshyAI/status/2135218571496309122) |
| x | MeshyAI | ^1 c1 | [Your 3D workspace, now in ChatGPT. Generate characters and game-ready assets, vi](https://x.com/MeshyAI/status/2135389910810997131) |
| x | MeshyAI | ^0 c0 | [Here you go 👉 https://t.co/bFHlBFq0Rx](https://x.com/MeshyAI/status/2135389911553380365) |
| x | MeshyAI | ^0 c0 | [1/ LONE FRAME by https://t.co/b4MrKK6tF1 2/ Shadow Bestiary · 影戏山海 by https://t.](https://x.com/MeshyAI/status/2135218575204102418) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@splinetool</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 13 · 💬 0</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/splinetool/status/2135123593474568671">View @splinetool on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Massive.”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Spline ผู้พัฒนา 3D design tool บน browser โพสต์เพียงคำว่า &quot;Massive.&quot; โดยข้อความที่ได้มาไม่ระบุ release, feature หรือตัวเลขใด</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/splinetool/status/2135123593474568671" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@MeshyAI</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 8 · 💬 4</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/MeshyAI/status/2135218571496309122">View @MeshyAI on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Shoot a boss apart, piece by piece. Seal ancient beasts by lamplight. Walk on the shadows of toys 👀 Z-Axis Awards highlights, part 2: Moody. Dark, shadow-heavy game worlds from our entrants, with Mesh”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Meshy เครื่องมือสร้างโมเดล 3D ด้วย AI โชว์ผลงานเกมโทนมืดเน้นเงาจากผู้ร่วม Z-Axis Awards ที่ใช้ Meshy ทำงานฝั่ง 3D พร้อมลิงก์แนะนำผู้สร้าง</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เป็นตัวอย่างการใช้ 3D asset จาก AI ในเกมที่มีสไตล์ชัด แต่ตัวโพสต์ไม่ได้ให้รายละเอียดเรื่อง workflow, คุณภาพ หรือ performance</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ทีม Unity เปิดลิงก์ผู้สร้างดูว่าผลงานใช้ asset จาก Meshy ในฉากมืดอย่างไร เพื่อเป็น reference สำหรับ prototype ที่เน้นสไตล์</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/MeshyAI/status/2135218571496309122" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
