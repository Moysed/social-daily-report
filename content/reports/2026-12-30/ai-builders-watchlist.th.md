---
type: social-topic-report
date: '2026-12-30'
topic: ai-builders-watchlist
lang: th
pair: ai-builders-watchlist.en.md
generated_at: '2026-12-30T15:39:07+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 79
salience: 0.45
sentiment: mixed
confidence: 0.5
tags:
- ai-builders
- 3d-motion
- coding-agents
- indie-saas
- threejs
- llms-txt
thumbnail: https://pbs.twimg.com/media/HasdJDaWQAEVj4B.jpg
translated_by: claude-sonnet-4-6
---

# AI Builders Watchlist — 2026-12-30

## TL;DR
- Marc Lou รายงานรายได้ $1.2M จาก 43 startups ในปี 2026, DataFast อยู่ที่ $30K MRR และช่วย founders 254 รายให้ขายกิจการได้ผ่าน TrustMRR ทั้งหมดเป็นตัวเลขที่รายงานเอง [2]
- Marc Lou เทียบจำนวน bot requests ของ llms.txt กับ robots.txt บน 702 sites ของ DataFast ที่ bots เรียกทั้งสองไฟล์ โดย robots.txt ถูกเรียก 2,447,021 ครั้ง ส่วนตัวเลขของ llms.txt ถูกตัดหายในสำเนาที่เรามี [10]
- Riley Brown ระบุว่าตอนนี้ใช้ Astra ราว 60%, Opus 5.6 30% และ Neon 10% พร้อมบอกว่า 'OpenAI is back' [4]
- งาน 3D ที่สร้างด้วย coding models เป็นประเด็นร่วมที่ชัดที่สุด: Meng To เผยแพร่ tutorial เรื่อง motion design แบบ 3D ด้วย Astra 6.3 ยาว 39 นาที [34] และ Amir Mushich โชว์งาน Three.js กับ Blender [22][28]
- Meng To ปล่อย companion app แบบ open-source สำหรับ Codex/Claude ใช้สร้าง assets, video และ 3D โดยคิดค่า APIs ตามต้นทุน และเข้าถึง MCP ได้โดยตรง [5]

## เกิดอะไรขึ้น
Marc Lou โพสต์สรุปปี 2026: รายได้ $1.2M จาก 43 startups, กำไรจากตลาดหุ้น $102K และ DataFast ที่ $30K MRR [2] พร้อมเผยแพร่ข้อมูล bot requests ของ llms.txt กับ robots.txt จาก 702 sites [10] Pieter Levels แชร์ภาพลานจอดรถที่เขาบอกว่าออกแบบด้วย app ของตัวเองแล้วสร้างจริง เป็นครั้งแรกเท่าที่เขาจำได้ว่าเห็นผลงานจาก app ในโลกจริง [11] Greg Isenberg ระบุว่านักการตลาดที่ใช้ AI agents เป็นคืออาชีพที่ตลาดต้องการตัวมากที่สุดตอนนี้ [12]

ด้านเครื่องมือ Meng To ปล่อย companion แบบ open-source ด้าน assets, video และ 3D สำหรับ Codex และ Claude [5] รวมถึง tutorial เรื่อง 3D motion design ด้วย Astra 6.3 [34] Amir Mushich โพสต์ demo การคุมงานออกแบบด้วยกล้องมือถือ ไฟฉาย และ Three.js [22] กับเครื่องมือที่นำ video ที่อัปโหลดมาใช้เป็น light map โดยข้อมูลยังอยู่ในเครื่องของผู้ใช้ [51] Riley Brown เล่าถึง Chrome extension สำหรับบล็อก social feeds ที่ใช้เวลาสร้างราว 10 นาที [23] God of Prompt รายงานว่า Codex Cloud สร้าง iOS apps จากมือถือได้แล้วพร้อม live preview [54] และคู่มือ GPT-6.3 Astra ของ OpenAI แนะนำให้ใช้ prompts ที่เรียบง่ายขึ้น [44] feed ส่วนใหญ่ที่เหลือเป็นเรื่องท่องเที่ยว การเมือง โพสต์รูป หรือ replies สั้น ๆ

## ทำไมจึงสำคัญ (การวิเคราะห์)
โพสต์ด้าน 3D สำคัญที่สุดสำหรับ studio สาย Unity และ XR หลายโพสต์ใช้แนวทางเดียวกัน คือให้ coding model สั่งงาน Three.js หรือ Blender ผลลัพธ์จึงเป็น code หรือ scene ที่แก้ไขต่อได้ ไม่ใช่แค่คลิปสำเร็จรูป [22][28][34] วิธีนี้อาจลดต้นทุน prototypes, ภาพสินค้า และ animation บทเรียน แต่หลักฐานเป็น demos ที่คัดมาแล้วจากคนที่ขายหรือโปรโมตงานประเภทนี้ และไม่มีรายการใดพูดถึง polygon budgets, performance บน headset หรือการ import เข้า Unity

ความนิยมของแต่ละ model ดูยังเปลี่ยนได้ง่าย Brown แบ่งการใช้งานเป็นสาม models [4] ส่วน Meng To ยกผลงาน creative ชิ้นหนึ่งให้ Opus 5.6 และบอกว่าต้องเคี่ยวเข็ญกว่าจะได้ [59] ทั้งหมดเป็นพฤติกรรมส่วนบุคคล ไม่ใช่ benchmarks แต่ชี้ว่าควรวาง workflows ให้ย้ายข้าม vendors ได้ เครื่องมือที่เปิดให้ใช้ผ่าน MCP เช่น app ของ Meng To เข้ากับแนวทางนี้ [5]

ความเห็นเรื่องการจ้างงานของ Isenberg [12] และผลประกอบการของ Lou [2] ต่างบ่งชี้ว่าเมื่อการสร้างมีต้นทุนถูกลง distribution ยิ่งสำคัญ ทั้งนี้ Lou มีผู้ติดตาม 435K [2] รายได้ของเขาจึงไม่เหมาะเป็น baseline สำหรับ studio ที่รับงานลูกค้า

## ความเป็นไปได้
น่าจะเกิด: workflows ด้าน 3D และ motion ที่ใช้ coding models ร่วมกับ Three.js หรือ Blender จะมีมากขึ้น เพราะสองคนใน watchlist เผยแพร่ demos และสื่อการสอนอยู่แล้ว [22][28][34] เป็นไปได้: ความนิยมจะยังสลับไปมาระหว่าง models ของ OpenAI กับ Anthropic ดูจากการใช้งานแบบผสมใน [4] และ [59] ไม่น่าเกิด: คำคาดการณ์ของ Mushich ว่าภายใน 12 เดือน 90% ของ videos จะเป็น 3D เต็มรูปแบบหรือสร้างบน 3D [28] ซึ่งเขาเสนอเป็นความรู้สึกและไม่มีข้อมูลรองรับ ส่วนคำกล่าวว่าในปี 2027 จะไม่มีใครเขียน prompt เพราะมี skill files สามไฟล์มาแทน ก็ไม่น่าเป็นจริงตามที่ว่า [48] แม้การใช้ instruction files ซ้ำจะเป็นแนวปฏิบัติที่สมเหตุสมผล

## การนำไปใช้ในองค์กร — NDF DEV
- ทดลอง workflow 3D motion ด้วย Astra 6.3 แบบจำกัดเวลา กับ animation สำหรับ e-learning หรือ scene สินค้าบนเว็บหนึ่งชิ้น บันทึกเวลา แรงที่ใช้แก้งาน และขนาดไฟล์ (med) [34]
- ประเมิน companion app แบบ open-source ของ Meng To สำหรับทำ concept assets โดยตรวจ licence, ค่า API และคุณภาพผลงานก่อนใช้กับงานลูกค้า (low ถึง med) [5]
- ตรวจ server logs ของตัวเองว่ามี requests เรียก llms.txt หรือไม่ ก่อนลงเวลาทำให้ sites ลูกค้า และอ่านโพสต์ฉบับเต็มเพื่อดูตัวเลขที่ขาดไป (low) [10]
- ลอง iOS preview บน Codex Cloud กับ prototype ที่ทิ้งได้ หลังยืนยัน feature นี้จากเอกสารของ OpenAI เอง เพราะแหล่งข่าวเป็น account สายโปรโมต (low) [54]
- ทดสอบ prompts ที่สั้นลงกับงานเดิมแล้วเทียบผล โดยอิงคู่มือของ OpenAI โดยตรง ไม่ใช่โพสต์สรุป (low) [44]
- ใช้ browser extensions ขนาดเล็กที่ทำหน้าที่เดียวเป็น internal tools แบบเร่งด่วน หรือเป็นแบบฝึกหัด (low) [23]

ข้าม: รายการ prompt รวยทางลัด [46], คำอ้างเรื่องการเติบโตของ faceless page [43], การใช้คำคาดการณ์ 3D video 90% ประกอบการวางแผน [28] และทฤษฎีว่า Anthropic จงใจบ่อนทำลาย power users ซึ่งระบุไว้ว่าเป็นความเชื่อ [19]

## สัญญาณที่ต้องจับตา
- งาน 3D ที่ใช้ Astra จะขยับจาก demos ไปเป็น assets ที่ใช้ซ้ำได้และพร้อมใช้ใน production หรือไม่ [28][34]
- bot requests ของ llms.txt จะเพิ่มขึ้นเมื่อเทียบกับ robots.txt ในการตรวจ DataFast รอบถัด ๆ ไปหรือไม่ [10]
- ผู้คนเลือกใช้ AI models ตัวไหนตัดต่อ video ซึ่ง Riley Brown ตั้งใจจะติดตามตลอดหกเดือนข้างหน้า [26]
- เสียงบ่นเรื่อง guardrails และข้อจำกัดต่อ power users ของ Claude จะลามออกไปไกลกว่าโพสต์แสดงความเห็นโพสต์เดียวหรือไม่ [19]

## แหล่งข้อมูลดิบ
| แพลตฟอร์ม | ผู้เขียน | engagement | url |
|---|---|---|---|
| x | egeberkina | ^2951 c12 | [O Fenômeno https://t.co/UdXFw6Tyi0](https://x.com/egeberkina/status/2137834968818585624) |
| x | marclou | ^1835 c250 | [2026 as a solo entrepreneur 💰 Made $1.2M with my 43 startups 📈 Made $102K in the](https://x.com/marclou/status/2138239366292201547) |
| x | vasuman | ^1158 c27 | ["Ok Claude they caught us, write an apology note" https://t.co/Kz3RcQ3kul](https://x.com/vasuman/status/2137791526868799976) |
| x | rileybrown | ^917 c94 | [I'm about 60% Astra, 30% Opus 5.6, 10% Neon. OpenAI is back.](https://x.com/rileybrown/status/2137956181780103535) |
| x | MengTo | ^901 c95 | [I made a Codex/Claude companion app for creating assets, videos and 3d https://t](https://x.com/MengTo/status/2137850716891013527) |
| x | levelsio | ^756 c73 | [There's gorgeous architecture in and coming to China No matter what the politica](https://x.com/levelsio/status/2137876636863471741) |
| x | levelsio | ^641 c164 | [Very good point Because people with no passion will jump from project to project](https://x.com/levelsio/status/2137959744191213757) |
| x | levelsio | ^474 c65 | [Crazy chart! https://t.co/ZvytUMLKVL](https://x.com/levelsio/status/2138151589672362133) |
| x | levelsio | ^465 c132 | [Phuket feels like a Russian enclave There's Russian signs, shops and restaurants](https://x.com/levelsio/status/2137906895260455315) |
| x | marclou | ^464 c211 | [Does anyone care about llms.txt? I was curious how often bots request llms.txt v](https://x.com/marclou/status/2137876546035806692) |
| x | levelsio | ^417 c139 | [The first time I think I've seen the result of something my apps created in real](https://x.com/levelsio/status/2138263111329013907) |
| x | gregisenberg | ^374 c181 | [the most in demand job right now is the cracked marketer aka the marketing engin](https://x.com/gregisenberg/status/2138068963082780816) |
| x | levelsio | ^347 c48 | [This is a great point Many of the people building great things around the world ](https://x.com/levelsio/status/2137878981005197412) |
| x | levelsio | ^342 c86 | [It's crazy to think 10 years ago the Canggu Shortcut, as it's called was just a ](https://x.com/levelsio/status/2138175242778316943) |
| x | AmirMushich | ^338 c13 | [@OpenAIDevs hol' my beer now https://t.co/bxrxO8PMnc](https://x.com/AmirMushich/status/2137634409763230182) |
| x | rileybrown | ^248 c46 | [is this completely made up or is this real?](https://x.com/rileybrown/status/2138160504543772849) |
| x | egeberkina | ^215 c2 | [Caught in blue --sref 1571725897 https://t.co/eqqShLKqoI](https://x.com/egeberkina/status/2137905478198026662) |
| x | egeberkina | ^204 c6 | [You're a wizard, Harry https://t.co/aUvfN8W9AU](https://x.com/egeberkina/status/2137958060002021439) |
| x | eptwts | ^199 c36 | [i believe that anthropic is consciously sabotaging its unprofitable power users.](https://x.com/eptwts/status/2137894108274270230) |
| x | vasuman | ^174 c3 | [If you’re building agents but you don’t understand their underlying technology, ](https://x.com/vasuman/status/2138019179030835249) |
| x | levelsio | ^170 c23 | [@sumxxt Relatedly this is why I don't think India will ever be a geopolitical or](https://x.com/levelsio/status/2137852879700640250) |
| x | AmirMushich | ^139 c10 | [Design control is getting ridiculously simple (phone camera + flashlinght, three](https://x.com/AmirMushich/status/2138017016430952648) |
| x | rileybrown | ^135 c50 | [If you struggle with focus you can ask claude / codex to make a chrome extension](https://x.com/rileybrown/status/2137988446623019427) |
| x | levelsio | ^116 c52 | [Grok confirms sports shoes are terrible for your feet!](https://x.com/levelsio/status/2137972777579954477) |
| x | rileybrown | ^100 c19 | [This isn't true btw.](https://x.com/rileybrown/status/2138055430492307800) |
| x | rileybrown | ^94 c35 | [Which AI models are people using to edit videos? This will be very interesting t](https://x.com/rileybrown/status/2137941394559746234) |
| x | levelsio | ^90 c9 | [@CTO_Scott_007 You mean like the iPhone you typed this on?](https://x.com/levelsio/status/2137909018551267709) |
| x | AmirMushich | ^72 c12 | [In 12 months 90% of videos will be either "fully 3D" or "built on 3D", it feels ](https://x.com/AmirMushich/status/2137670175076090136) |
| x | steipete | ^66 c4 | [@badlogicgames this is threatening me with a good time. bring on that future](https://x.com/steipete/status/2137719046439379137) |
| x | vasuman | ^55 c15 | [Chris just asked the question I've been answering for a year now. - A CFO should](https://x.com/vasuman/status/2137783938844434504) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@egeberkina</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2951 · 💬 12</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/egeberkina/status/2137834968818585624">View @egeberkina on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“O Fenômeno https://t.co/UdXFw6Tyi0”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@egeberkina โพสต์เพียงวลีภาษาโปรตุเกส &quot;O Fenômeno&quot; (&quot;ปรากฏการณ์&quot; ฉายาที่รู้จักกันดีของนักฟุตบอล Ronaldo Nazário) กับลิงก์ โดยไม่ระบุ tool หรือเทคนิคใด</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/egeberkina/status/2137834968818585624" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@marclou</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1835 · 💬 250</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/marclou/status/2138239366292201547">View @marclou on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“2026 as a solo entrepreneur 💰 Made $1.2M with my 43 startups 📈 Made $102K in the stock market 🧑‍💻 Grew my SaaS DataFast to $30K MRR 🤝 Helped 254 founders get acquired on TrustMRR 🐥 Reached 435K follow”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Marc Lou ผู้ก่อตั้งสาย indie สรุปปี 2026 โดยรายงานเองว่าทำเงิน $1.2M จาก 43 startups และ SaaS ชื่อ DataFast มี MRR $30K พร้อมเรื่องส่วนตัว การออกกำลังกาย และการลงทุน</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/marclou/status/2138239366292201547" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@vasuman</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1158 · 💬 27</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/vasuman/status/2137791526868799976">View @vasuman on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“&quot;Ok Claude they caught us, write an apology note&quot; https://t.co/Kz3RcQ3kul”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@vasuman โพสต์มุกบรรทัดเดียวเรื่องให้ Claude เขียนคำขอโทษหลังถูกจับได้ โดยข้อความไม่ระบุเหตุการณ์ บริษัท หรือข้อเท็จจริงใด และไม่มีเนื้อหาจากลิงก์แนบมา</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/vasuman/status/2137791526868799976" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@rileybrown</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 917 · 💬 94</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/rileybrown/status/2137956181780103535">View @rileybrown on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I'm about 60% Astra, 30% Opus 5.6, 10% Neon. OpenAI is back.”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Riley Brown ซึ่งเป็น AI builder บอกว่าใช้ Astra ของ OpenAI ราว 60%, Opus 5.6 ของ Anthropic 30% และ Neon ของ Google 10% พร้อมมองว่า OpenAI กลับมาแล้ว</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เป็นสัดส่วนของผู้ใช้คนเดียว ไม่ได้บอกประเภทงานหรือผลลัพธ์ แต่สะท้อนว่า builder รายนี้ใช้ model จาก 3 ค่ายผสมกัน ไม่พึ่งค่ายเดียว</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลองให้ Astra และ Opus 5.6 ทำงาน coding และ UI ที่ทีมทำประจำสัก 2-3 งาน แล้วเทียบคุณภาพกับค่าใช้จ่ายก่อนเปลี่ยน default model</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rileybrown/status/2137956181780103535" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@MengTo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 901 · 💬 95</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/MengTo/status/2137850716891013527">View @MengTo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I made a Codex/Claude companion app for creating assets, videos and 3d https://t.co/eiWCzwC5Kt It's fully open-source. All the apis are at cost and you can use the MCP directly in your favorite harnes”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>นักพัฒนา @MengTo ปล่อยแอป open-source ที่ใช้คู่กับ Codex/Claude สำหรับสร้าง asset, video และ 3D พร้อม MCP รัน local ด้วย API key ของตัวเอง หรือใช้แบบ hosted เสียค่าสมาชิกโดยไม่บวกราคา API</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมเล็กเรียกใช้การสร้าง asset, video และ 3D ผ่าน MCP จาก coding harness ที่ใช้อยู่ได้เลย เหมาะกับงาน content ด้าน game, XR และ e-learning</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลองรันเวอร์ชัน open-source แบบ local ต่อ MCP เข้ากับ Claude Code หรือ Codex แล้วทดสอบสร้าง asset ตัวอย่าง 1 ชิ้นเพื่อดูคุณภาพและค่า API โดยเช็ก license ก่อน</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/MengTo/status/2137850716891013527" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 756 · 💬 73</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2137876636863471741">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“There's gorgeous architecture in and coming to China No matter what the political anti-China hawks will keep telling you We should all visit and learn from them!”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Pieter Levels (@levelsio) นัก indie maker ชื่นชมสถาปัตยกรรมในจีนทั้งที่มีอยู่และกำลังจะสร้าง พร้อมชวนให้ไปดูและเรียนรู้ และโต้แย้งฝ่ายการเมืองที่ต่อต้านจีน</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2137876636863471741" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 641 · 💬 164</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2137959744191213757">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Very good point Because people with no passion will jump from project to project not finishing anything, maybe...”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>indie maker @levelsio เห็นด้วยกับประเด็นหนึ่งที่ไม่ได้แสดงในโพสต์ และมองว่าคนที่ไม่มี passion อาจเปลี่ยนโปรเจกต์ไปเรื่อย ๆ โดยทำไม่เสร็จ แต่ไม่มีข้อมูลหรือวิธีการประกอบ</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2137959744191213757" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 474 · 💬 65</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2138151589672362133">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Crazy chart! https://t.co/ZvytUMLKVL”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Pieter Levels (@levelsio) นักพัฒนาสาย indie แชร์ลิงก์พร้อมข้อความ &quot;Crazy chart!&quot; โดยตัวโพสต์ไม่ได้บอกว่ากราฟวัดอะไร มาจากแหล่งใด หรือมีตัวเลขเท่าไร</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2138151589672362133" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
