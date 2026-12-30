---
type: social-topic-report
date: '2026-12-30'
topic: ai-builders-watchlist
lang: th
pair: ai-builders-watchlist.en.md
generated_at: '2026-12-30T03:41:14+00:00'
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
- ai-video
- blender
- coding-agents
- llms-txt
- indie-builders
- prompting
thumbnail: https://pbs.twimg.com/media/HasdJDaWQAEVj4B.jpg
translated_by: claude-sonnet-4-6
---

# AI Builders Watchlist — 2026-12-30

## TL;DR
- AmirMushich เผยแพร่ agent workflow 3 ขั้นสำหรับวิดีโอลุค 3D: ขึ้นฉากสีเทาแบบหยาบพร้อม camera move ใน Blender ทำเฟรมแรกแบบสมบูรณ์ใน Nano Banana 3 แล้ว render ด้วย LTX "Layout to Render" ผ่าน Comfy Cloud API โดยแจก agent skill และ scripts ฟรี [7][35][40]
- marclou เปรียบเทียบ bot requests บนเว็บ 702 แห่งที่ใช้ DataFast ซึ่ง bot เรียกทั้งสองไฟล์: robots.txt ได้ 2,447,021 requests ส่วนตัวเลขของ llms.txt ถูกตัดหายในสำเนาที่มี จึงไม่ทราบอัตราส่วน [10]
- rileybrown รายงานว่าตอนนี้ใช้ Astra ราว 60%, Opus 5.6 30% และ Neon 10% พร้อมบอกว่า "OpenAI is back" [6]
- MengTo ปล่อย companion app แบบ open-source สำหรับ Codex และ Claude ใช้สร้างรูป วิดีโอ และ 3D assets คิดค่า API ตามต้นทุน และมี MCP access โดยตรง [5]
- godofprompt ระบุว่า OpenAI เปิดให้ผู้ใช้อธิบาย iOS app ใน Codex Cloud แล้วดู live preview ข้างแชตได้แล้ว รวมถึงจาก iPhone ข้อมูลนี้เป็นการเล่าต่อ ไม่ได้มาจาก OpenAI [59]

## เกิดอะไรขึ้น
โพสต์ที่ลงรายละเอียดมากที่สุดเป็นเรื่องการผลิตงาน 3D และวิดีโอ AmirMushich อธิบายการ block out ฉากใน Blender ด้วย coding agent สร้างเฟรมแรกที่ขัดเกลาแล้วหนึ่งเฟรม และ render ช็อตด้วย LTX [7][35] เขาบอกว่าเปลี่ยนอาคารทีละหลังได้ โดย gray model ยังตรึงกล้องและสัดส่วนไว้ [38] และแชร์ skill กับ scripts ให้ฟรี [40] นอกจากนี้ยังโชว์ demo ควบคุมแสงด้วย three.js ที่ทำด้วย Astra 6.3 ซึ่งใช้วิดีโอของผู้ใช้เป็น light map และเก็บข้อมูลไว้ในเครื่อง [24][53] ส่วน MengTo ปล่อยแอปสร้าง asset แบบ open-source ที่ใช้ร่วมกับ Codex และ Claude ได้ [5]

ด้านอื่น marclou เผยข้อมูล bot requests ของ llms.txt เทียบกับ robots.txt [10] rileybrown แชร์สัดส่วนการใช้ model [6] และ Chrome extension บล็อก social feed ที่สร้างในราว 10 นาที [25] ขณะที่ godofprompt สรุป prompting guide ของ OpenAI สำหรับ GPT-6.3 Astra [45] และการสร้าง iOS app ใน Codex Cloud [59] levelsio เสนอว่าการทำโปรเจกต์ต่อหลังคนอื่นเลิกกันตอน 30 วันถือเป็น moat อย่างหนึ่ง [2][9] เนื้อหาที่เหลือส่วนมากไม่ตรงหัวข้อ: levelsio คนเดียวกินไป 18 จาก 60 รายการ ส่วนใหญ่เป็นเรื่องเที่ยว สุขภาพ และการตอบสั้นๆ [4][11][13]

## ทำไมถึงสำคัญ (บทวิเคราะห์)
Blender workflow น่าสนใจตรงจุดที่วางการควบคุมไว้ gray model ล็อกกล้องและสัดส่วน ส่วน image และ video models เติมรายละเอียดพื้นผิว [35][38] วิธีนี้แก้จุดอ่อนที่พบบ่อยของการสร้างวิดีโอจากข้อความล้วน คือการคง layout ให้นิ่งในแต่ละ variation และลดเวลากับ tokens ที่เสียไปกับฉาก 3D ที่ละเอียด [7] ผลลัพธ์คือช็อตที่ render แล้ว ไม่ใช่ geometry พร้อมใช้ในเกม ประโยชน์จึงตกกับ trailer, pitch และวิดีโอบทเรียน มากกว่า runtime assets ของ Unity หรือ XR

อีกประเด็นคือการสร้างมีต้นทุนถูกลง แต่การทำให้เสร็จและการกระจายสู่ตลาดไม่ได้ถูกลงตาม extension ที่ทำใน 10 นาที [25] และ app preview จากมือถือ [59] ช่วยลดต้นทุนในการเริ่มต้น ข้อโต้แย้งเรื่องความอึดของ levelsio [2][9] และคำกล่าวของ gregisenberg ว่า marketer ที่ใช้ AI agents เป็นคือตำแหน่งที่ต้องการตัวที่สุด [17] ต่างชี้ว่าทักษะที่ขาดแคลนอยู่ในช่วงหลังสร้างเสร็จ vasuman พูดถึงฝั่งผู้ซื้อในทำนองเดียวกัน: CFO ไม่ควรจ่าย margin ระดับแอปให้กับงาน commodity และ AI app อีกตัวก็ไม่ได้สร้างความเปลี่ยนแปลง [31] ทั้งหมดนี้เป็นความเห็นจากคนที่มีผู้ติดตามหรือมีบริการจะขาย ไม่ใช่ข้อมูลตลาด

เรื่อง prompting นั้น AmirMushich บอกว่าไม่จำเป็นต้องทำ advanced prompting อีกแล้ว [56] และ godofprompt บอกว่าคำแนะนำของ OpenAI เองสวนทางกับสิ่งที่คนทำกันทั่วไป [45] ทั้งสองไปทิศเดียวกัน แต่รายการดังกล่าวไม่แสดงเนื้อหาจริงของ guide

## ความเป็นไปได้
มีแนวโน้มสูง: จะมี agent workflows ที่จับคู่ 3D layout แบบหยาบกับ generative render เพิ่มขึ้น เพราะ scripts แจกฟรี [40] และ asset tooling ลักษณะเดียวกันก็เป็น open source พร้อม MCP access [5]

เป็นไปได้: builders จะยังแบ่งงานให้หลาย model แทนการยึดตัวเดียว แบบที่ rileybrown ทำ [6] แต่นี่เป็นการใช้งานของคนเดียว จึงเป็นหลักฐานที่อ่อนสำหรับแนวโน้มในวงกว้าง

เป็นไปได้: การสร้างแอปจากมือถือจะทำให้ลูกค้าถือ iOS prototype ง่ายๆ มาหา studio มากขึ้น [59] รายการดังกล่าวไม่ได้พูดถึง signing, store review หรือการ export code ซึ่งเป็นตัวตัดสินว่าจะไปไกลกว่า prototype ได้หรือไม่

ไม่น่าเกิดเมื่อดูจากหลักฐานตอนนี้: คำทำนายของ AmirMushich ว่าภายใน 12 เดือน วิดีโอ 90% จะเป็น 3D เต็มรูปแบบหรือสร้างบน 3D [29] เขาไม่ได้ให้ข้อมูลรองรับ และนำเสนอเป็นความรู้สึกส่วนตัว

## การนำไปใช้ในองค์กร — NDF DEV
ควรทำ:
- ทดสอบ workflow จาก Blender block-out ไป LTX กับ trailer สั้นหรือช็อต intro ของ e-learning หนึ่งชิ้น บันทึกเวลารวม ค่า API และการคง layout ในสอง variations ระดับแรง: กลาง [7][35][40]
- ถือว่า llms.txt เป็นตัวเลือกเสริมบนเว็บลูกค้า และไม่ขายเป็น feature เพิ่ม visibility เปิดโพสต์ต้นฉบับเพื่อดูตัวเลขที่ขาด และเช็ก bot requests ใน server logs ของตัวเอง ระดับแรง: ต่ำ [10]
- ประเมินแอป open-source ของ MengTo ในฐานะเครื่องมือทำ concept art และ placeholder assets เช็ก licence, การจัดการ API key และ format สำหรับ export 3D ก่อนใช้กับงานลูกค้า ระดับแรง: ต่ำถึงกลาง [5]
- ลอง iOS preview ของ Codex Cloud กับ prototype ใช้แล้วทิ้งหนึ่งตัว หลังยืนยัน feature จาก documentation ของ OpenAI แล้ว ระดับแรง: ต่ำ [59]
- อ่าน guide ของ GPT-6.3 Astra จาก OpenAI โดยตรง แล้วทดสอบ prompt ที่ยาวที่สุดในเวอร์ชันสั้นลงเทียบกับของเดิม ระดับแรง: ต่ำ [45]
- ใน proposal ให้ระบุต้นทุนหรือเวลาที่ลูกค้าประหยัดได้ แทนการไล่ลิสต์ AI features ระดับแรง: ต่ำ [31]

ข้าม:
- คำอ้างยอดวิว 5.5M ใน 14 วันจากเพจ Grok Bot และคำอ้างเรื่องโฆษณาอัตโนมัติราว 30 ชิ้นต่อวัน ทั้งคู่เป็นการรายงานตัวเองหรือเล่าต่อ ไม่แสดงวิธีการ [43][42]
- ทฤษฎีว่า Anthropic จงใจบ่อนทำลาย power users เป็นการคาดเดาที่ไม่มีหลักฐาน [18]
- คอร์สทั่วไปเรื่อง "automate any business" เว้นแต่มีคนต้องการปูพื้น [16]

## สัญญาณที่ต้องจับตา
- gray-model workflow จะรับมือกับตัวละครที่เคลื่อนไหวและช็อตยาวได้หรือไม่ ตัวอย่างที่เห็นในนี้เป็นฉากเมืองและอาคาร [38][40]
- จำนวน requests ของ llms.txt แบบเต็ม และ bot ตัวไหนเป็นคนดึง เพราะเป็นตัวตัดสินว่าไฟล์นี้ควรได้เวลาจากงานลูกค้าหรือไม่ [10]
- คนเลือกใช้ AI models ตัวไหนตัดต่อวิดีโอ ซึ่ง rileybrown ตั้งใจจะติดตามตลอดหกเดือนข้างหน้า [23]
- รายละเอียดทางการจาก OpenAI เรื่อง iOS builds บน Codex Cloud โดยเฉพาะการ export code และการ submit ขึ้น App Store [59]

## แหล่งข้อมูลดิบ
| platform | author | engagement | url |
|---|---|---|---|
| x | egeberkina | ^2491 c10 | [O Fenômeno https://t.co/UdXFw6Tyi0](https://x.com/egeberkina/status/2137834968818585624) |
| x | levelsio | ^1417 c363 | [I do think "sticking with it when everyone's abandoning projects 30 days after i](https://x.com/levelsio/status/2137840638540312913) |
| x | vasuman | ^1149 c26 | ["Ok Claude they caught us, write an apology note" https://t.co/Kz3RcQ3kul](https://x.com/vasuman/status/2137791526868799976) |
| x | levelsio | ^1134 c73 | [@sumxxt Everyone I know who went to India said "it changed my life" and then "I ](https://x.com/levelsio/status/2137822029713924197) |
| x | MengTo | ^745 c86 | [I made a Codex/Claude companion app for creating assets, videos and 3d https://t](https://x.com/MengTo/status/2137850716891013527) |
| x | rileybrown | ^721 c76 | [I'm about 60% Astra, 30% Opus 5.6, 10% Neon. OpenAI is back.](https://x.com/rileybrown/status/2137956181780103535) |
| x | AmirMushich | ^634 c48 | [Stop spending a ton of time & tokens on 3D scenes Use this workflow: 1. Open Cod](https://x.com/AmirMushich/status/2137613396744777778) |
| x | levelsio | ^613 c63 | [There's gorgeous architecture in and coming to China No matter what the politica](https://x.com/levelsio/status/2137876636863471741) |
| x | levelsio | ^485 c140 | [Very good point Because people with no passion will jump from project to project](https://x.com/levelsio/status/2137959744191213757) |
| x | marclou | ^404 c182 | [Does anyone care about llms.txt? I was curious how often bots request llms.txt v](https://x.com/marclou/status/2137876546035806692) |
| x | levelsio | ^393 c103 | [Phuket feels like a Russian enclave There's Russian signs, shops and restaurants](https://x.com/levelsio/status/2137906895260455315) |
| x | AmirMushich | ^331 c13 | [@OpenAIDevs hol' my beer now https://t.co/bxrxO8PMnc](https://x.com/AmirMushich/status/2137634409763230182) |
| x | levelsio | ^319 c155 | [Sports shoes are really bad for your feet I learnt this from @nosilverv who wear](https://x.com/levelsio/status/2137790280891813972) |
| x | levelsio | ^312 c45 | [This is a great point Many of the people building great things around the world ](https://x.com/levelsio/status/2137878981005197412) |
| x | levelsio | ^219 c26 | [🏋️‍♀️ Lifting saves lives!](https://x.com/levelsio/status/2137824777125453921) |
| x | EXM7777 | ^216 c22 | [just posted a free course on exactly how to automate ANY business with Claude Co](https://x.com/EXM7777/status/2137617738885415059) |
| x | gregisenberg | ^184 c75 | [the most in demand job right now is the cracked marketer aka the marketing engin](https://x.com/gregisenberg/status/2138068963082780816) |
| x | eptwts | ^180 c35 | [i believe that anthropic is consciously sabotaging its unprofitable power users.](https://x.com/eptwts/status/2137894108274270230) |
| x | egeberkina | ^148 c1 | [Caught in blue --sref 1571725897 https://t.co/eqqShLKqoI](https://x.com/egeberkina/status/2137905478198026662) |
| x | levelsio | ^145 c19 | [@sumxxt Relatedly this is why I don't think India will ever be a geopolitical or](https://x.com/levelsio/status/2137852879700640250) |
| x | egeberkina | ^136 c4 | [You're a wizard, Harry https://t.co/aUvfN8W9AU](https://x.com/egeberkina/status/2137958060002021439) |
| x | levelsio | ^107 c47 | [Grok confirms sports shoes are terrible for your feet!](https://x.com/levelsio/status/2137972777579954477) |
| x | rileybrown | ^85 c34 | [Which AI models are people using to edit videos? This will be very interesting t](https://x.com/rileybrown/status/2137941394559746234) |
| x | AmirMushich | ^84 c9 | [Design control is getting ridiculously simple (phone camera + flashlinght, three](https://x.com/AmirMushich/status/2138017016430952648) |
| x | rileybrown | ^84 c36 | [If you struggle with focus you can ask claude / codex to make a chrome extension](https://x.com/rileybrown/status/2137988446623019427) |
| x | vasuman | ^79 c1 | [If you’re building agents but you don’t understand their underlying technology, ](https://x.com/vasuman/status/2138019179030835249) |
| x | rileybrown | ^72 c16 | [This isn't true btw.](https://x.com/rileybrown/status/2138055430492307800) |
| x | levelsio | ^70 c6 | [@CTO_Scott_007 You mean like the iPhone you typed this on?](https://x.com/levelsio/status/2137909018551267709) |
| x | AmirMushich | ^69 c11 | [In 12 months 90% of videos will be either "fully 3D" or "built on 3D", it feels ](https://x.com/AmirMushich/status/2137670175076090136) |
| x | steipete | ^63 c4 | [@badlogicgames this is threatening me with a good time. bring on that future](https://x.com/steipete/status/2137719046439379137) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@egeberkina</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2491 · 💬 10</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/egeberkina/status/2137834968818585624">View @egeberkina on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“O Fenômeno https://t.co/UdXFw6Tyi0”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@egeberkina โพสต์แค่ caption &quot;O Fenômeno&quot; (ภาษาโปรตุเกส แปลว่า &quot;ปรากฏการณ์&quot;) พร้อมลิงก์ โดยข้อความไม่ได้ระบุ tool, เทคนิค หรือ release ใดเลย</dd>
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
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1417 · 💬 363</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2137840638540312913">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I do think &quot;sticking with it when everyone's abandoning projects 30 days after is what works&quot; Is a kind of moat (moat starting to become a cringe word now too btw) Because most people have the attenti”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Pieter Levels (@levelsio) indie founder มองว่าการทำ project เดียวต่อเนื่อง ขณะที่หลายคนทิ้งงานหลัง 30 วัน ถือเป็น moat แบบหนึ่งและช่วยสร้างความต่าง</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>สำหรับทีมเล็ก การดูแล product เดียวระยะยาวเป็นข้อได้เปรียบที่ไม่ขึ้นกับจำนวนคน แต่โพสต์นี้เป็นความเห็นของ founder คนเดียว ไม่มีข้อมูลรองรับ</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เลือก project ภายในของ studio หนึ่งตัว แล้วนัดทบทวนหลังวันที่ 30 เพื่อตัดสินใจชัดๆ ว่าจะทำต่อไหม แทนที่จะปล่อยให้เงียบหายไป</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2137840638540312913" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@vasuman</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1149 · 💬 26</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/vasuman/status/2137791526868799976">View @vasuman on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“&quot;Ok Claude they caught us, write an apology note&quot; https://t.co/Kz3RcQ3kul”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@vasuman โพสต์มุกสั้นๆ เรื่องให้ Claude เขียนคำขอโทษหลังถูกจับได้ พร้อมลิงก์ที่ไม่มีเนื้อหาแนบมา จึงยืนยันไม่ได้ว่าเป็นเหตุการณ์อะไรหรือเกี่ยวกับใคร</dd>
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
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1134 · 💬 73</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2137822029713924197">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“@sumxxt Everyone I know who went to India said &quot;it changed my life&quot; and then &quot;I will never go back&quot;”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@levelsio ซึ่งเป็น indie founder ตอบผู้ใช้รายหนึ่งว่า คนรู้จักทุกคนที่เคยไปอินเดียบอกว่าเป็นประสบการณ์เปลี่ยนชีวิต แล้วก็บอกว่าจะไม่กลับไปอีก</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2137822029713924197" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@MengTo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 745 · 💬 86</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/MengTo/status/2137850716891013527">View @MengTo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I made a Codex/Claude companion app for creating assets, videos and 3d https://t.co/eiWCzwC5Kt It's fully open-source. All the apis are at cost and you can use the MCP directly in your favorite harnes”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Meng To เปิด open-source app ที่ใช้คู่กับ Codex/Claude สำหรับสร้าง asset, video และ 3D พร้อม MCP รัน local ด้วย API key ของตัวเอง ส่วน hosted plan แบบเสียเงินเพิ่ม collaboration และ hosting</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>งาน game, XR และ e-learning ต้องใช้ asset ทั้ง 3D และ video ซึ่ง MCP ช่วยให้ทีมสั่งสร้างได้จาก coding harness ที่ใช้อยู่แล้ว</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลองรัน open-source version แบบ local ด้วย API key ของ studio กับงาน asset ตัวอย่าง 1 งาน แล้วตรวจ license และคุณภาพ output ก่อนใช้จริงในวงกว้าง</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/MengTo/status/2137850716891013527" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@rileybrown</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 721 · 💬 76</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/rileybrown/status/2137956181780103535">View @rileybrown on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I'm about 60% Astra, 30% Opus 5.6, 10% Neon. OpenAI is back.”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Riley Brown ซึ่งเป็น AI builder เผยว่าตอนนี้ใช้ Astra ราว 60%, Opus 5.6 30% และ Neon 10% พร้อมมองว่า OpenAI กลับมาแล้ว โดยไม่ได้ระบุประเภทงานหรือผลทดสอบ</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เห็นว่า builder ที่ใช้งานจริงคนหนึ่งแบ่งงานให้หลายตัว โดย Astra ได้สัดส่วนมากที่สุด ใช้ประกอบการเลือก model ได้ แต่ไม่ใช่ benchmark</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลองให้ Astra และ model ที่ทีมใช้อยู่ทำ coding task จริงใน stack ของสตูดิโอสักสองสามงาน แล้วเทียบคุณภาพ ความเร็ว และค่าใช้จ่าย</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rileybrown/status/2137956181780103535" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@AmirMushich</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 634 · 💬 48</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/AmirMushich/status/2137613396744777778">View @AmirMushich on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Stop spending a ton of time &amp; tokens on 3D scenes Use this workflow: 1. Open Codex or Claude Code 2. Build a rough blocky scene &amp; animate it in Blender with your agent 3. Make a final-looking first fr”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ครีเอเตอร์ @AmirMushich แชร์ workflow ทำ 3D previs: สร้างและ animate ฉากบล็อกใน Blender ด้วย Codex หรือ Claude Code ทำเฟรมแรกใน Nano Banana 3 แล้ว render ด้วย LTX &quot;Layout to Render&quot;</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมเช็ก look และ motion ของฉากได้ก่อนสร้าง asset จริง โดยโพสต์ระบุว่า LTX render ได้ในไม่กี่นาทีผ่าน Comfy Cloud API หรือรันฟรีบนเครื่องตัวเอง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลองใช้ workflow นี้กับ cutscene สั้นหรือฉาก XR หนึ่งฉาก: ทำ blockout ใน Blender, render ด้วย LTX แล้วเทียบเวลาและคุณภาพกับขั้นตอน previs ปัจจุบัน</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/AmirMushich/status/2137613396744777778" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@levelsio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 613 · 💬 63</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/levelsio/status/2137876636863471741">View @levelsio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“There's gorgeous architecture in and coming to China No matter what the political anti-China hawks will keep telling you We should all visit and learn from them!”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@levelsio ผู้ก่อตั้งสาย indie ชื่นชมสถาปัตยกรรมในจีนทั้งที่มีอยู่และกำลังจะสร้าง และชวนให้ไปดูและเรียนรู้ แม้จะมีสายแข็งทางการเมืองที่ต่อต้านจีน</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2137876636863471741" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
