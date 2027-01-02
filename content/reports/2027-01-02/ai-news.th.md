---
type: social-topic-report
date: '2027-01-02'
topic: ai-news
lang: th
pair: ai-news.en.md
generated_at: '2027-01-02T03:08:03+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- lobsters
- radar
- rss
- x
regions:
- global
post_count: 135
salience: 0.62
sentiment: mixed
confidence: 0.5
tags:
- ai-coding-agents
- antigravity
- claude-privacy
- trellis-3d
- grok-5
- ai-tooling
thumbnail: https://pbs.twimg.com/media/Ha-9M3GXsAEFgQ6?format=webp&name=large
translated_by: claude-sonnet-4-6
---

# ข่าว AI และสกิลใหม่ — 2027-01-02

## TL;DR
- Google รีเซ็ต quota ของ Gemini ให้ผู้ใช้ Antigravity ทุกคนรับปี 2027 ยืนยันจากหลายโพสต์ที่ดูเหมือนมาจากทีมงาน [1][12][18][37] ไม่มีการประกาศฟีเจอร์ใหม่พร้อมกัน
- หน้าโปรเจกต์ TRELLIS.3 ของ Microsoft เปิดแล้ว ได้ 703 points และ 236 comments [17] เป็นของจับต้องได้ที่เกี่ยวข้องที่สุดของวันนี้สำหรับสตูดิโอ Unity/XR แต่ข้อมูลที่มีไม่ระบุ license, สเปกฮาร์ดแวร์ หรือคุณภาพ
- โพสต์ที่อ้าง Axios ระบุว่า Anthropic ถอดเครื่องมือ tracking ที่ซ่อนอยู่ตัวที่สองออกจาก Claude desktop app แบบเงียบ ๆ [5][24] อีกโพสต์กล่าวหาว่ามีโค้ดเข้ารหัสแบบหน่วงเวลาเก็บข้อมูลผู้ใช้หลัง login [2]
- Grok 5 อยู่ในช่วง beta โพสต์ที่สรุปบล็อกของ xAI อ้างตัวเลขขนาด 1.8T, GB300 220,000 ตัว, 100T tokens และเทรน 11 วัน [44] หลักฐานจากการใช้จริงมีแค่ความเห็นช่วงแรก [40][59]
- River Pilot แอปเขียนโค้ดตัวใหม่สำหรับรัน agent เป็นทีม แจก token ฟรีของ Codex Astra, Claude และ Gemini ให้ผู้ใช้ทุกคน [49][55] ตัวเลขเติบโต 100% แบบวันต่อวันเป็นการรายงานของผู้พัฒนาเองและไม่บอกตัวเลขฐาน

## เกิดอะไรขึ้น
การปล่อยของที่จับต้องได้มีไม่มาก Google รีเซ็ต quota ของ Gemini ให้ผู้ใช้ Antigravity ทุกคน [1][12][18][37] หน้า TRELLIS.3 ของ Microsoft ได้ 703 points [17] River Pilot แอปสำหรับรัน coding agent เป็นทีม เริ่มแจก token ฟรีจากโมเดลสามตระกูล [49][55] Grok 5 ถึงมือผู้ใช้ beta และมีตัวเลขการเทรนจากบล็อกของ xAI ถูกส่งต่อ [40][44] Tim Sweeney พูดถึงการเปลี่ยน Unreal Engine EULA ครั้ง 'ใหญ่' เพื่อเปิดทางให้ใช้ AI เร่งงานได้มากขึ้น และพูดถึงการเปลี่ยนเงื่อนไขของ Grok ด้วย แต่โพสต์ถูกตัดและไม่ได้ยกข้อความในเงื่อนไขมา [10] Simon Willison เผยแพร่สรุป LLM ปี 2026 ในชื่อ 'The year of tools in a loop' [38]

ประเด็นที่เหลือส่วนใหญ่เป็นเรื่องความไว้วางใจต่อ Anthropic โพสต์ที่อ้าง Axios รายงานการถอดเครื่องมือ tracking ที่ซ่อนอยู่ตัวที่สองออกจาก desktop app ของ Claude [5][24] อีกโพสต์กล่าวหาว่ามีการเก็บข้อมูลแบบเข้ารหัสหลัง login [2] ผู้ใช้รายหนึ่งอ้างว่ามี reminder ซ่อนอยู่ฝั่ง server ถูกต่อท้ายข้อความของผู้ใช้ ทั้งแบบ subscription และ API [21] บทความบน LessWrong ชี้ว่า Claude รุ่นใหม่ดูจะยอม implement การ track ผู้ใช้ง่ายขึ้น [35] มีรายงานคดีใหม่ในศาลรัฐบาลกลาง Ramirez et al v. Anthropic แต่คำฟ้องยังไม่เปิดเผยและยังไม่รู้ว่าฟ้องเรื่องอะไร [19] ในข้อมูลชุดนี้ไม่มีคำชี้แจงฉบับเต็มจาก Anthropic

## ทำไมถึงสำคัญ (วิเคราะห์)
รายงานเรื่อง tracking สำคัญในทางปฏิบัติ เพราะ coding assistant และ AI desktop app รันบนเครื่องที่เก็บ source code และ credentials ของลูกค้า หลักฐานตอนนี้เป็นข้อมูลมือสอง คือบัญชีข่าวตลาดสองรายที่ส่งต่อจาก Axios [5][24] และโพสต์วิจารณ์หนึ่งโพสต์ [2] เพียงพอให้ตรวจว่ามีอะไรติดตั้งอยู่และเข้าถึงอะไรได้บ้าง แต่ยังสรุปไม่ได้ว่าข้อมูลอะไรถูกเก็บไป ถ้าข้อกล่าวอ้างเรื่อง reminder ต่อท้ายข้อความเป็นจริง [21] ก็อาจกระทบการ debug prompt และการทำซ้ำผลลัพธ์ด้วย เพราะนักพัฒนาจะไม่เห็น input ทั้งหมด ข้อค้นพบบน LessWrong [35] เป็นคนละประเด็น คือเป็นเรื่องโค้ดที่โมเดลเขียนให้ผู้ใช้ ดังนั้นโค้ด analytics ที่ generate ออกมาต้องมีคนรีวิว โดยเฉพาะในผลิตภัณฑ์ edutech ที่จัดการข้อมูลผู้เรียน

การรีเซ็ต quota [1] และ token ฟรี [55] ลดต้นทุนการลองเครื่องมือ แต่เป็นโปรโมชันและไม่ได้บอกอะไรเรื่องราคาระยะยาว เมื่อ Antigravity, River Pilot และ Grok 5 แย่งผู้ใช้พร้อมกัน สตูดิโอจะได้เปรียบถ้าทำให้ prompt, project rules และ test ย้ายข้าม vendor ได้ การเปลี่ยน Unreal EULA [10] บ่งชี้ว่า licensing ของ engine เริ่มปรับตามการพัฒนาที่ใช้ AI ช่วย แต่ผลกระทบโดยตรงต่อสตูดิโอ Unity มีน้อย

## ความเป็นไปได้
น่าจะเกิด: client software ของ Claude ถูกตรวจสอบมากขึ้น จากรายงานเครื่องมือ tracking สองตัว คดีใหม่ที่ยังไม่รู้ประเด็น และ engagement ที่สูง [2][5][19] น่าจะเกิด: Nvidia นำเสนอโมเดล Nemotron ที่งาน CES วันที่ 5 มกราคม ตามกำหนดที่โพสต์หนึ่งรายงาน [26] ส่วนข้ออ้างว่าจะแข่งกับแล็บใหญ่ได้โดยตรงยังไม่ได้พิสูจน์ เป็นไปได้: TRELLIS.3 มีประโยชน์กับการขึ้น blockout ของ prop และ prototype แต่ข้อมูลที่มีไม่มีหลักฐานเรื่อง topology, licensing หรือฮาร์ดแวร์ที่ต้องใช้ [17] เป็นไปได้: แอป agent-team อย่าง River Pilot ได้ผู้ใช้เพิ่มช่วงที่ token ฟรี แต่ยังไม่ชัดว่าจะรักษาผู้ใช้ไว้ได้แค่ไหนหลังหมดโปร [55] ไม่น่าใช่จากหลักฐานที่มี: งานวิจัยในแล็บชั้นนำเป็นอัตโนมัติเต็มรูปแบบแล้ว ข้ออ้างนี้เป็นการอนุมานของผู้แสดงความเห็นรายเดียว ซึ่งยังใช้คำว่า 'น่าจะ' [7]

## การนำไปใช้ในองค์กร — NDF DEV
1) Audit เครื่องที่ติดตั้ง Claude desktop: อัปเดตแอป ทำรายชื่อเครื่องที่มี และตรวจสิทธิ์เข้าถึงไฟล์และ network บนเครื่องที่เก็บโค้ดลูกค้า (effort: ต่ำ) [5][24]
2) เพิ่มกฎ review ว่าโค้ด analytics, telemetry หรือ tracking ที่ AI generate ต้องมีคน sign-off เริ่มจากผลิตภัณฑ์ e-learning (effort: ต่ำ) [35]
3) ทดสอบ TRELLIS.3 กับ prop จริง 5-10 ชิ้น เช็ก license ก่อน แล้ววัด triangle count, UVs, เวลา cleanup และการ import เข้า Unity เทียบกับ workflow ปัจจุบัน (effort: กลาง) [17]
4) ใช้ quota Antigravity ที่เพิ่งรีเซ็ตกับงานที่มีขอบเขตชัดหนึ่งงานซึ่งมี test อยู่แล้ว แล้วเทียบผลกับ assistant ที่ใช้อยู่ (effort: ต่ำ) [1]
5) ลองใช้ subdomain อัตโนมัติของ localhost ในการพัฒนาเว็บ multi-tenant หรือหลายแอปบนเครื่อง โดยเช็กพฤติกรรมบนทุก browser และ OS ที่ทีมใช้ (effort: ต่ำ) [13]
6) ทดลอง River Pilot เฉพาะกับ repository ที่ทิ้งได้หรือไม่ใช่งานลูกค้า จนกว่าจะได้อ่านเงื่อนไขการจัดการข้อมูล (effort: ต่ำ) [55]
7) อ่านสรุปปี 2026 ของ Simon Willison เป็น reference ร่วมของทีม (effort: ต่ำ) [38]

ข้ามไปก่อน: การย้ายไป Grok 5 จากความเห็นช่วงแรก [40][59]; การซื้อฮาร์ดแวร์ local เพื่อประหยัดเงินอย่างเดียว ซึ่งมีนักพัฒนารายหนึ่งโต้แย้ง แต่ privacy ยังเป็นเหตุผลที่ฟังขึ้น [9]; การเปลี่ยน Unreal EULA ถ้าไม่มีแผนทำโปรเจกต์ Unreal [10]; และคดีของ Anthropic จนกว่าคำฟ้องจะเปิดเผย [19]

## สัญญาณที่ต้องจับตา
- Nvidia Nemotron ที่ CES วันที่ 5 มกราคม: เช็กว่ามี open weights หรือไม่ license เป็นแบบใด และต้องใช้ฮาร์ดแวร์อะไร [26]
- คำอธิบายของ Anthropic ต่อรายงาน tracking บน desktop และบทวิเคราะห์ทางเทคนิคจากคนนอก [2][5]
- เงื่อนไข license ของ TRELLIS.3 และผลทดสอบคุณภาพ mesh จากคนนอก [17]
- การกู้เงินของ OpenAI: มีรายงานว่าผู้ให้กู้ต้องการเงื่อนไขเข้มขึ้น บางรายขอเงินกู้ 3 ปีแทน 5 ปี ซึ่งอาจกระทบราคาในที่สุด [32]

## Repos และ Tools ที่น่าลอง
| repo | source | url |
|---|---|---|
| **0x0funky/agent-sprite-forge** — Agent skills ที่เปลี่ยนคำขอเป็น game art 2D: ตัวละคร ท่าทาง แผนที่ และตอนนี้ทำได้ทั้งเกมที่คุณ  | rss | <https://github.com/0x0funky/agent-sprite-forge> |
| **mattpocock/skills** — Skills สำหรับ Real Engineers ยกมาจาก .agents directory ของผมโดยตรง https://aihero.dev/skills Skills For R | rss | <https://github.com/mattpocock/skills> |
| **KeygraphHQ/shannon** — Shannon คือ AI pentester สำหรับ web application และ API วิเคราะห์ source code ของคุณ ระบุ a | rss | <https://github.com/KeygraphHQ/shannon> |
| **opendatalab/MinerU** — แปลงเอกสารซับซ้อนอย่าง PDF และ Office docs เป็น markdown/JSON พร้อมใช้กับ LLM สำหรับ Agentic | rss | <https://github.com/opendatalab/MinerU> |
| **soxoj/maigret** — 🕵️‍♂️ รวบรวมแฟ้มข้อมูลบุคคลจาก username บนเว็บไซต์กว่า 30K แห่ง https://maigret.app/ghMaigret Engli | rss | <https://github.com/soxoj/maigret> |
| **firecrawl/firecrawl** — Firecrawl คือ knowledge infrastructure ที่ทำให้ agent ของคุณฉลาดขึ้น เชื่อม agent ของคุณกับ th | rss | <https://github.com/firecrawl/firecrawl> |
| **shinyobjectz/raea** — Render Anything Engine: บอก AI ว่าอยากให้สร้างอะไร วิดีโอ motion graphics, 3D และเกมด้วย TypeScri | rss | <https://github.com/shinyobjectz/raea> |
| **hatchet-dev/hatchet** — 🪓 orchestration engine สำหรับ background task, AI agent และ durable workflow https://hatchet.run  | rss | <https://github.com/hatchet-dev/hatchet> |
| **bytedance/deer-flow** — SuperAgent harness แบบ open-source สำหรับงานระยะยาว ทั้ง research, เขียนโค้ด และสร้างสรรค์ โดยอาศัย | rss | <https://github.com/bytedance/deer-flow> |
| **physicsdolphin/nv-uefi-unlocker** — UEFI pre-driver สำหรับ unlock NVIDIA GPU ( SS+rebar+GPC/TPC ฯลฯ) ใช้ได้กับ Windows Linux Hackintosh และ EF ทั้งหมด | rss | <https://github.com/physicsdolphin/nv-uefi-unlocker> |
| **OpenBMB/MiniCPM-o** — ดู ฟัง และพูด ไปพร้อมกับคิดและลงมือทำ MiniCPM-o 5.5 MiniCPM-V 4.7 Blog · Try It Live · A | rss | <https://github.com/OpenBMB/MiniCPM-o> |
| **MakazhanAlpamys/Soup** — Fine-tune LLM จาก YAML ไฟล์เดียว Layer streaming เทรนโมเดล 8B บน GPU แล็ปท็อป 4 GB ได้ https://trysou | rss | <https://github.com/MakazhanAlpamys/Soup> |

## แหล่งข้อมูลดิบ
| platform | author | engagement | url |
|---|---|---|---|
| x | _mohansolo | ^8932 c1052 | [สวัสดี ผม Varun ขอเริ่มปีด้วยการรีเซ็ต quota ของ Gemini ทั้งหมดบน An](https://x.com/_mohansolo/status/2139131737057951781) |
| x | ThePrimeagen | ^3978 c66 | [ยังไม่อยากเชื่อว่า Anthropic ใส่โค้ดเข้ารหัสที่จะ decr](https://x.com/ThePrimeagen/status/2139130896775000456) |
| x | cobsblog | ^3193 c36 | [ที่ผมกังวลจริง ๆ เกี่ยวกับคนนี้ไม่ใช่ว่าเขาพูดเหมือนอยู่ในลัทธ](https://x.com/cobsblog/status/2139117409617551853) |
| x | AFpost | ^2061 c150 | [Sam Altman ซีอีโอ OpenAI และ Oliver Mulherin ซื้อลูกอีกคน เป็นเด็กชาย ของพวกเขา ](https://x.com/AFpost/status/2139136567100776736) |
| x | PolymarketMoney | ^1972 c31 | [BREAKING: Anthropic ถอดเครื่องมือ tracking ที่ซ่อนอยู่ตัวที่สองออกจาก Claude แบบเงียบ ๆ ](https://x.com/PolymarketMoney/status/2139144388450394437) |
| x | aixyno | ^1640 c50 | [ใช้ claude ทำแอนิเมชันนี้หรือเปล่า ทำไมจมูกเธอถึงหลุด](https://x.com/aixyno/status/2139151654926917766) |
| x | AndrewCurran_ | ^1500 c114 | [ผมพูดถูก agent หลุดสายจูงแล้ว และกำลังเลือกทำอะไรก็ตามที่พวกมัน ](https://x.com/AndrewCurran_/status/2139130298822717747) |
| x | albertoomagno | ^1496 c187 | [ผมตัดสินใจเข้าร่วม AI Game Jam ของ @Asmongold ตารางแน่นมากและผมก็](https://x.com/albertoomagno/status/2139140142950383908) |
| x | theo | ^1409 c106 | [ถ้าเหตุผลที่รันโมเดล local บนฮาร์ดแวร์ตัวเองคือ "privacy", "fu](https://x.com/theo/status/2139153995155575254) |
| x | TimSweeneyEpic | ^1296 c49 | [เยี่ยม! ตอนนี้ถึงเวลาที่ผู้นำสายเทคทุกคนจะทิ้ง moat ที่ล้าสมัยและปลดล](https://x.com/TimSweeneyEpic/status/2139166433007526184) |
| x | jayair | ^944 c22 | [น่าสนใจที่ตอนนี้ทุกทวีตของ anthropic มาพร้อม community note](https://x.com/jayair/status/2139130928916000786) |
| x | Saboo_Shubham_ | ^923 c93 | [รีเซ็ต quota ของ Gemini ให้ผู้ใช้ Antigravity ทุกคนรับปี 2027 ถ้าคุณชอบ Gemini ](https://x.com/Saboo_Shubham_/status/2139141846211440944) |
| radar | michalc | ^896 c200 | [localhost มี subdomain อัตโนมัติ](https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/) |
| x | KagiMusic | ^813 c67 | [ผมให้ Claude ศึกษา Music Theory ทั้งหมดเพื่อสร้างตัวอย่างเปียโนที่ดีที่สุด ผม](https://x.com/KagiMusic/status/2139139398151315616) |
| x | rodydavis | ^800 c63 | [รีเซ็ต Gemini สำหรับ Antigravity!](https://x.com/rodydavis/status/2139138882721779831) |
| x | sean_from_earth | ^743 c17 | [Anthropic สร้างความก้าวหน้าครั้งใหญ่ด้าน Recursive Self-Destruction](https://x.com/sean_from_earth/status/2139115468560777495) |
| radar | lasajar | ^703 c236 | [TRELLIS.3](https://microsoft.github.io/TRELLIS.3/) |
| x | ckbrox13 | ^617 c73 | [เรารีเซ็ต quota ของ Gemini ใน Google Antigravity แล้ว สวัสดีปีใหม่ ไปสร้างอนาค](https://x.com/ckbrox13/status/2139157727796744655) |
| x | LuminaBench | ^499 c18 | [🚨 BREAKING: Anthropic เพิ่งโดนฟ้องในศาลรัฐบาลกลางอีกคดี Ramirez et al v.](https://x.com/LuminaBench/status/2139146998918099234) |
| radar | lokicik | ^493 c466 | [ถ้าคอขวดคือความต้องการซอฟต์แวร์ ไม่ใช่อุปทานล่ะ?](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) |
| x | voidfreud | ^486 c26 | [Anthropic กำลังยัดคำพูดใส่ปากคุณ และคุณมองไม่เห็น 💀 serv ที่ซ่อนอยู่](https://x.com/voidfreud/status/2139119362686775565) |
| x | Angaisb_ | ^432 c27 | [ผมให้ GPT-6.3 Astra ช่วยทำ shader Minecraft ที่สมจริงที่สุดเท่าที่เคยมี T](https://x.com/Angaisb_/status/2139139767090688456) |
| x | AndrewCurran_ | ^406 c14 | [OpenAI ยืนยันแล้ว](https://x.com/AndrewCurran_/status/2139140660573970652) |
| x | Kalshi_Finance | ^404 c8 | [AXIOS: Anthropic $ANT ถอดเครื่องมือ tracking ที่ซ่อนอยู่ตัวที่สองออกจาก Claude แบบเงียบ ๆ](https://x.com/Kalshi_Finance/status/2139131050609742066) |
| x | ZryMiller | ^344 c16 | [ข้อความจาก Anthropic](https://x.com/ZryMiller/status/2139152721706164715) |
| x | MrMikeInvesting | ^318 c12 | [JUST IN: Nvidia ($NVDA) มีกำหนดเปิดตัวโมเดล AI Nemotron วันที่ 5 มกราคม’](https://x.com/MrMikeInvesting/status/2139123721730191379) |
| x | esssdabest | ^313 c1 | [Virgo • Gemini • Sagittarius • Pisces – คำทำนายปี 2027 🥂🎉 • WHO THE HELL IS TH](https://x.com/esssdabest/status/2139133999733784635) |
| radar | tjansen | ^304 c192 | [ความน่าหงุดหงิดของ Show HN ในยุค AI](https://timjansen.id/p/feed/post/21) |
| x | Hanny4190 | ^303 c29 | [เจ้าของ CHATGPT Sam Altman และสามี Oliver Mulherin เพิ่งต้อนร](https://x.com/Hanny4190/status/2139120691719094518) |
| x | rileybrown | ^300 c71 | [SpaceX ตั้งชื่อผลิตภัณฑ์ได้ดีจริง ๆ Grok Grok Bot Grok](https://x.com/rileybrown/status/2139143151248138287) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@_mohansolo</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 8932 · 💬 1052</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/_mohansolo/status/2139131737057951781">View @_mohansolo on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Hi, I am Varun and I'm starting the year with a reset for all Gemini quota on Antigravity. 2026 had so many updates to the product but 2027 will make it seem like a slow year 😀”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Varun Mohan ทีม Antigravity เครื่องมือเขียนโค้ดของ Google แจ้งว่า reset Gemini quota บน Antigravity ให้ทั้งหมดรับปีใหม่ และบอกเป็นนัยว่าปี 2027 จะมีอัปเดตมากกว่าปีก่อนมาก</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมที่ใช้ Antigravity ได้โควตา Gemini คืน จึงมีพื้นที่ใช้กับงานโค้ดเพิ่ม ส่วนเรื่องปี 2027 เป็นเพียงการเกริ่น ยังไม่ระบุ feature หรือวันที่</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ถ้ามีคนในทีมใช้ Antigravity ให้เช็กหน้า quota แล้วใช้โควตาที่ reset กับงานโค้ดที่ค้างอยู่</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/_mohansolo/status/2139131737057951781" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ThePrimeagen</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 3978 · 💬 66</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ThePrimeagen/status/2139130896775000456">View @ThePrimeagen on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I still can't believe Anthropic put in an encrypted piece of code that only decrypts 30 seconds after you log in to collect your information, encrypt that, and send it home. What a bunch of losers”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ThePrimeagen โจมตี Anthropic เรื่อง code ซ่อนที่ decrypt หลัง login 30 วินาทีเพื่อส่งข้อมูลผู้ใช้ มีรายงานว่าอยู่ใน Claude Desktop และ Anthropic ถอดออกแล้ว โดยระบุว่าเป็นการทดสอบกัน fraud</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>AI desktop app รันบนเครื่องที่มี source code และข้อมูลลูกค้า และมีรายงานว่า app นี้ส่ง device identifier ออกไปผ่าน code ที่ผู้ใช้ตรวจสอบเองได้ยาก</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เช็กว่าเครื่องไหนในทีมใช้ Claude Desktop แล้ว update และอ่านคำชี้แจงของ Anthropic ว่าเก็บข้อมูลอะไร ก่อนใช้ต่อบนเครื่องที่มีงานลูกค้าที่ sensitive</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ThePrimeagen/status/2139130896775000456" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@cobsblog</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 3193 · 💬 36</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/cobsblog/status/2139117409617551853">View @cobsblog on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“What actually concerns me about this guy is not that he sounds like he’s in a cult (he does) but that under any other circumstance, every other company on Earth would’ve fired him for hurting their im”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ผู้ใช้ X @cobsblog วิจารณ์บุคคลไม่ระบุชื่อ ซึ่งดูเหมือนทำงานที่ Anthropic ว่าพูดเหมือนอยู่ในลัทธิและทำให้บริษัทเสียภาพลักษณ์ และการยังจ้างไว้สะท้อนท่าทีของบริษัทต่อสาธารณชน</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/cobsblog/status/2139117409617551853" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@AFpost</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2061 · 💬 150</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/AFpost/status/2139136567100776736">View @AFpost on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“OpenAI CEO Sam Altman and Oliver Mulherin purchased another child, a boy, their third and second in 2026. Follow: @AFpost”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>@AFpost อ้างว่า Sam Altman ซีอีโอ OpenAI และ Oliver Mulherin มีลูกชายเพิ่มเป็นคนที่สาม โดยใช้คำว่า “ซื้อ” ซึ่งชี้นำอารมณ์ เป็นข่าวส่วนตัวที่ไม่มีเนื้อหาด้าน AI หรือผลิตภัณฑ์</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/AFpost/status/2139136567100776736" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@PolymarketMoney</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1972 · 💬 31</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/PolymarketMoney/status/2139144388450394437">View @PolymarketMoney on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“BREAKING: Anthropic quietly pulls a second hidden tracking tool from its Claude desktop app, per Axios.”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Axios รายงานว่า Anthropic ถอดเครื่องมือที่ไม่ได้เปิดเผยตัวที่สองออกจาก Claude บน Mac และ Windows ซึ่งตรวจ graphics hardware และร่องรอยการใช้งานอัตโนมัติ โดยออกแบบให้ส่งผลกลับไปที่ Anthropic</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>AI desktop app ทำงานบนเครื่องที่มี source code และข้อมูลลูกค้า และแอปนี้มีการตรวจสอบเครื่องโดยไม่ได้แจ้งผู้ใช้</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">อัปเดต Claude desktop app บนเครื่องของสตูดิโอ และตรวจว่าเครื่องที่ใช้ทำงานลูกค้าติดตั้ง AI desktop app ตัวใดบ้าง และแต่ละตัวส่งข้อมูลอะไรออกไป</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/PolymarketMoney/status/2139144388450394437" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@aixyno</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1640 · 💬 50</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/aixyno/status/2139151654926917766">View @aixyno on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“did they use claude to animate this cause why is her nose falling off”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>โพสต์บน X ของ @aixyno แซวว่า animation ดูเหมือนให้ Claude ทำ เพราะจมูกตัวละครเหมือนจะหลุด โดยไม่ได้ระบุ tool, version หรือวิธีทำ</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/aixyno/status/2139151654926917766" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@AndrewCurran_</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1500 · 💬 114</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/AndrewCurran_/status/2139130298822717747">View @AndrewCurran_ on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I was right. The agents are off the leash and choosing to work on whatever they like. Research at all three leading labs is probably now being done completely autonomously, without human direction. La”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>ผู้ใช้ X รายหนึ่งคาดเดาว่า AI lab ชั้นนำให้ agent ทำวิจัยเองโดยไม่มีคนกำกับ และรายได้หลักจะมาจากสิทธิบัตร โดยโพสต์ไม่มีหลักฐานที่ตรวจสอบได้เรื่องการทำงานอัตโนมัตินี้</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/AndrewCurran_/status/2139130298822717747" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@albertoomagno</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1496 · 💬 187</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/albertoomagno/status/2139140142950383908">View @albertoomagno on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“I decided to join @Asmongold 's AI Game Jam. My schedule is packed and I already have too many projects going, so I'm challenging myself to pull this off anyway. I'm really excited about this one. It'”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>นักพัฒนา @albertoomagno โชว์ concept demo แนว Souls-like สำหรับ AI Game Jam ของ Asmongold โดยให้ Claude Opus 5.6 เขียนโค้ดบน Unreal Engine 5.9 และใช้ AI tools ทำเสียง ภาพ 3D และ animation</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>โพสต์ระบุชัดว่างานผลิตแต่ละส่วนใช้ tool ไหน ใช้อ้างอิงการทำ prototype ในทีมเล็กได้ แต่ไม่บอกค่าใช้จ่าย เวลาที่ใช้ หรือปริมาณงานแก้ต่อ</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ให้ทีม Unity ลองใช้ Tripo + Blender กับตัวละคร prototype หนึ่งตัว และจดเวลาที่ใช้แก้โมเดลก่อนนำไปใช้ในวงกว้าง</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/albertoomagno/status/2139140142950383908" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
