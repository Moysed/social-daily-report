---
type: social-topic-report
date: '2026-11-22'
topic: ai-builders-watchlist
lang: th
pair: ai-builders-watchlist.en.md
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
translated_by: claude-sonnet-4-6
---

# AI Builders Watchlist — 2026-11-22

## TL;DR
- levelsio ดูแล blocklist สำหรับ AI reply spam ราว 4,000 บัญชี รายงาน false positive 3 ราย (ต่ำกว่า 0.1%), false negative 1 ราย, มี manual review และช่องทางอุทธรณ์ และบอกว่า X ใช้ข้อมูล blocklist ของเขาในงานป้องกัน spam ของตัวเอง [23][26][37]
- โพสต์คะแนนสูงสุดของ Greg Isenberg (score 2,701) มองว่ามีโอกาสใหญ่ในพื้นที่ hangout ที่ปลอดภัยและไม่มีโครงสร้างตายตัวสำหรับเด็กวัย tween และวัยรุ่น เหตุผลคือเด็กไม่ได้เดินเล่นแถวบ้านอีกแล้ว เวลานั้นจึงไปอยู่กับ TikTok และ Roblox [1]
- ทิปที่ได้ engagement 1,064: ให้ Claude เร่งการสร้างวิดีโอ AI ด้วย ffmpeg โดยใช้ hardware encoder VideoToolbox ของ Apple [3]
- Riley Brown บอกว่าใช้เวลาราวหนึ่งเดือนให้ Claude Code เช่า GPU เพื่อรัน Blender และ fine-tune โมเดล AI ยังไม่มี write-up [6]
- jackfriks ปรับ prize pool $100k ของ hackathon ให้จ่ายผู้ชนะหลายคนแทนคนเดียว อันดับยังเป็นแบบชั่วคราวจนกว่าจะตรวจสอบกำไรที่รายงานเสร็จ [11][17]

## What happened
บทสนทนาส่วนใหญ่เป็นแคมเปญของ levelsio ต่อต้าน AI-generated reply spam บน X เขาเปรียบมันกับกราฟฟิตี้บนโพสต์ของคนอื่น [10] ชี้ไปที่ผลิตภัณฑ์ (ClimbX) ที่เขียน reply ด้วยสำนวนของผู้ใช้เอง [19] และแชร์ตัวเลข blocklist: ราว 4,000 บัญชี, false positive 3, false negative 1, มีการตรวจด้วยมือและอุทธรณ์ได้ [26][37] เขาบอกว่า X กำลังแก้ปัญหานี้โดยใช้ข้อมูล blocklist ของเขา [23] และประสานงานกับ third-party detector อย่าง AIReplyCheck [29][30]

ที่เหลือเป็นโพสต์เดี่ยว ๆ Greg Isenberg อธิบายพื้นที่ออฟไลน์และออนไลน์สำหรับวัยรุ่นว่าเป็นโอกาส [1] ผู้ปฏิบัติงานคนหนึ่งแชร์ prompt บรรทัดเดียวสำหรับ Claude เพื่อทำ ffmpeg แบบ hardware-accelerated บน Mac [3] Riley Brown โชว์ Claude Code เช่า GPU สำหรับ Blender และ fine-tune โมเดล [6] และโพสต์คลิป podcast ที่ Suhail บอกวิศวกรให้ 'scale up your ambition' ท่ามกลางความรู้สึกว่า software engineering ถูกคุกคาม [8] jackfriks โพสต์เรื่อง logistics ของ hackathon และ Black Friday sale ของเครื่องมือ scheduling postbridge [11][14][17] โพสต์คะแนนสูงของ levelsio หลายโพสต์เป็นปฏิกิริยาต่อผู้พูดที่ไม่ระบุชื่อ และไม่มีเนื้อหาที่ใช้ประโยชน์ได้ [2][4][18]

## Why it matters (reasoning)
ศึก reply spam แสดงว่า AI-generated engagement ถูกมองเป็นต้นทุนของแพลตฟอร์มแล้ว ไม่ใช่การเติบโต builder ที่มีชื่อเสียงดูแล blocklist กันเอง และ levelsio บอกว่า X ใช้ข้อมูลของเขา [23] บัญชีที่โพสต์ reply หรือคอมเมนต์ที่ AI ร่างเสี่ยงเสียชื่อเสียงและมีโอกาสถูกบล็อกจริง [19][24] เรื่องนี้สำคัญกับสตูดิโอใดก็ตามที่ใช้เครื่องมือ AI ดูแล social presence

ตัวอย่าง Claude Code [3][6] ต่อเนื่องจากแนวโน้มที่ coding agent รัน infrastructure และ media pipeline ไม่ได้แค่เขียนโค้ด การเช่า GPU เสี่ยงกว่า เพราะ agent ที่สั่งเปิดเครื่องที่คิดเงินได้ก็ลืมปิดได้เช่นกัน [6] เป็นแค่ demo ไม่มีรายละเอียดเรื่องต้นทุน มาตรการป้องกัน หรือความล้มเหลว

ข้ออ้างเรื่อง teen hangout ของ Greg Isenberg [1] เป็นความเห็น ไม่ใช่ข้อมูล แต่สอดคล้องกับ pattern ที่รู้จักกัน: พื้นที่ร่วมแบบ Roblox มาแทนที่การรวมตัวในโลกจริง ซึ่งเกี่ยวกับสตูดิโอที่ทำเกม, XR และผลิตภัณฑ์การเรียนรู้สำหรับผู้ใช้วัยเยาว์โดยตรง

## Possibility
Likely: X ปล่อยหรือขยายการกรอง AI reply อัตโนมัติ levelsio บอกว่า X ทำงานเรื่องนี้อยู่แล้วโดยใช้ข้อมูล blocklist ของเขา [23] และมีเครื่องมือภายนอกอย่าง AIReplyCheck [29] Plausible: การให้ agent เช่า GPU กลายเป็น workflow ทั่วไปสำหรับงาน 3D และ fine-tuning โดยวิดีโอฉบับยาวของ Riley Brown กำลังจะออก [6] แต่เรื่องต้นทุนและความปลอดภัยยังพิสูจน์ไม่ได้ Plausible แต่เป็นการคาดเดา: builder มากขึ้นไล่ตามพื้นที่ social หรือ maker ที่เน้นเยาวชน [1] โพสต์ไม่มีหลักฐานตลาด Unlikely to matter: โพสต์ 'AI videos are finally cracked' [7] ที่ไม่มีรายละเอียดสนับสนุน

## Org applicability — NDF DEV
1) บัญชี social ของสตูดิโอ: อย่าใช้เครื่องมือ AI auto-reply หรือ 'voice-cloned' reply ทำการตลาดเกมหรือ edutech ของ NDF DEV เขียน reply ด้วยมือ Effort: low [10][19][26] 2) Video pipeline บน Mac: ถ้ามีใคร render trailer หรือคลิป edutech ด้วย ffmpeg บนฮาร์ดแวร์ Apple ให้ทดสอบ VideoToolbox encoder (h264_videotoolbox / hevc_videotoolbox) เทียบกับการ encode แบบ software ปัจจุบัน และวัดความเร็วกับคุณภาพก่อนสลับ Effort: low [3] 3) งาน GPU ที่ agent รัน: ถ้าจะลองให้ Claude Code เช่า GPU สำหรับ render Blender หรือ fine-tuning ให้ตั้งเพดานการใช้จ่ายแบบตายตัวและ auto-shutdown ก่อนที่ agent จะสั่งรันอะไรได้ รอ write-up ฉบับยาวของ Riley Brown ก่อนพึ่งพา Effort: med [6] 4) Product discovery: สำหรับ pitch งาน XR, Unity หรือ edutech ให้ดูพื้นที่ที่มีการดูแลและเน้นความปลอดภัยเป็นหลักสำหรับเด็กวัย tween ไว้ hangout หรือสร้างงาน ถือเป็นสมมติฐานที่ต้องทดสอบกับโรงเรียนและผู้ปกครอง ไม่ใช่ตลาดที่พิสูจน์แล้ว Effort: med [1] Skip: leaderboard ของ hackathon และ sale ของ postbridge [11][14][17], ปฏิกิริยาต่อผู้พูด [2][4][18], ข้ออ้าง AI video 'cracked' [7] และการเชียร์การแข่งขันของโมเดลโดยรวม [5]

## Signals to Watch
- X จะประกาศระบบตรวจจับหรือกรอง AI reply ในตัวหรือไม่ โดยต่อยอดจากงาน blocklist ของ levelsio [23]
- วิดีโอฉบับยาวที่ Riley Brown สัญญาไว้เรื่อง Claude Code เช่า GPU: ดูตัวเลขต้นทุนและมาตรการป้องกัน [6]
- AIReplyCheck จะเริ่มเผยแพร่หลักฐาน หรือรวมเข้ากับ list ของ levelsio หรือไม่ [28][29]
- thread ติดตามผลจาก Greg Isenberg เรื่อง youth hangout หรือ maker space ที่มีข้อมูลจริง [1]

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
| x | levelsio | ^8 c1 | [@axhoff @AIReplyCheck Awesome work man thanks! What do you mean positive example](https://x.com/levelsio/status/2124479002207244385) |


## โพสต์เด่น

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
      <dt>เนื้อหา</dt>
      <dd>Greg Isenberg ลิสต์โอกาสทำธุรกิจ รวมถึง private/on-premise AI สำหรับโรงพยาบาล สำนักงานกฎหมาย และผู้รับเหมาด้านกลาโหมที่ส่งข้อมูลลูกค้าขึ้น cloud chatbot ไม่ได้ พร้อมไอเดียพื้นที่ออฟไลน์วัยรุ่นและสุขภาพสัตว์เลี้ยง</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>มีเฉพาะข้อ 4 ที่เกี่ยวกับ dev: ธุรกิจที่ถูกกำกับดูแลอยากใช้ AI แต่ห้ามใช้ cloud จึงมีความต้องการ self-hosted LLM ส่วนที่เหลือเป็นความเห็นทั่วไป</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/gregisenberg/status/2124292261479321960" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>@levelsio โพสต์ชมสั้น ๆ ว่าคนหนึ่ง (ไม่ระบุชื่อ) 'พูดเก่งมาก' โดยไม่ระบุว่าพูดเรื่องอะไร ไม่มีเครื่องมือ รีลีส หรือบทเรียน</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2124243178870255864" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>โพสต์บน X แนะนำให้สั่ง Claude ปรับ ffmpeg สำหรับวิดีโอ AI ให้ใช้ VideoToolbox (hardware encoder ของ Apple) เพื่อให้เร็วขึ้น โดยโยนงาน encode ไปที่ media engine ของ Mac</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>encoder แบบ software เช่น libx264 ทำงานบน CPU ส่วนบน Mac การใช้ VideoToolbox มักเร็วกว่ามากตอน render/export วิดีโอ แต่โพสต์ไม่ได้ให้ตัวเลข benchmark</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">บนเครื่อง Mac ที่ใช้ build/render ลองเปลี่ยน `-c:v libx264` เป็น `-c:v h264_videotoolbox` ใน ffmpeg script ของสตูดิโอ แล้วเทียบเวลา encode และคุณภาพภาพ</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/0xROAS/status/2124231046249984048" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>@levelsio นักสร้างโปรดักต์อินดี้ชื่อดัง โพสต์ว่าคนในวิดีโอพูดเหมือนแชทกลุ่มกับเพื่อนสนิทของเขา โพสต์ไม่ได้พูดถึงเครื่องมือหรือการปล่อยตัวใหม่</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/levelsio/status/2124419241252446690" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>Riley Brown บอกว่าเขาเชียร์ Google, OpenAI, Anthropic, SpaceX และ Meta และมองว่าการแข่งขันระหว่างค่ายโมเดลชั้นนำเป็นผลดีต่อทุกฝ่าย</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เป็นความเห็นส่วนตัว ไม่มี release ข้อมูล หรือเทคนิค ประเด็นเดียวคือมีหลายเจ้าแข่งกันทำให้ทีมมีทางเลือกมากขึ้น</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rileybrown/status/2124231393903559075" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>Riley Brown บอกว่าใช้เวลาหนึ่งเดือนให้ Claude Code เช่า GPU เองตามต้องการ เพื่อรันงาน Blender และ fine-tune โมเดล AI และจะมีวิดีโอฉบับยาวตามมา</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>agent ที่จัดหา GPU บนคลาวด์เองได้ ช่วยให้ทีมเล็กรัน rendering และ fine-tuning ได้โดยไม่ต้องดูแลเครื่อง GPU ด้วยมือ</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">รอวิดีโอฉบับยาวเพื่อดูว่าใช้ผู้ให้บริการ GPU และการตั้งค่าแบบไหน แล้วลองกับงาน Blender render หนึ่งงาน</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rileybrown/status/2124494355901640961" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>ผู้โพสต์อ้างว่าวิดีโอที่สร้างด้วย AI ทำได้สมบูรณ์แบบแล้ว แต่ไม่ระบุเครื่องมือหรือรายละเอียดทางเทคนิค มีเพียงลิงก์สั้นๆ แนบมา</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/0xROAS/status/2124271679555649728" target="_blank" rel="noopener">เปิดบน x →</a>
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
      <dt>เนื้อหา</dt>
      <dd>Riley Brown แชร์พอดคาสต์กับ Suhail ว่า software engineering กำลังตายหรือไม่ ครอบคลุมเรื่อง AI pricing/subsidies, จังหวะเปลี่ยนไปใช้ open model ที่ถูกกว่า และการสร้าง evals เองสำหรับงานที่ไม่ใช่โค้ด</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>พูดถึงการเลือกโมเดลตามต้นทุนและการทำ evals เองกับงานจริง ซึ่งทีมเล็กต้องตัดสินใจตอนเลือกเครื่องมือ AI แต่โพสต์มีแค่หัวข้อบท ไม่มีข้อสรุป</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ดูช่วง 'Building your own evals' (30:07) และ 'When to switch to cheaper open models' (27:10) แล้วลองร่างชุด eval เล็กๆ จากงานที่สตูดิโอทำซ้ำบ่อย</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/rileybrown/status/2124236237808558516" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
