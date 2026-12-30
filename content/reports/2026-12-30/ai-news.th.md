---
type: social-topic-report
date: '2026-12-30'
topic: ai-news
lang: th
pair: ai-news.en.md
generated_at: '2026-12-30T03:08:22+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- lobsters
- radar
- rss
- x
regions:
- global
post_count: 48
salience: 0.66
sentiment: mixed
confidence: 0.52
tags:
- on-device-ai
- speech-to-text
- small-models
- agent-skills
- game-art
- security
thumbnail: https://pbs.twimg.com/media/HauFySabcAETofF.jpg
translated_by: claude-sonnet-4-6
---

# ข่าว AI และ Skills ใหม่ — 2026-12-30

## TL;DR
- Telegram ปล่อย TinyASR โมเดล speech-to-text แบบ on-device รองรับ 75 ภาษา Pavel Durov ระบุว่าเป็นอันดับ 1 บน Hugging Face จากทุกหมวดหมู่ และเปิดให้ทุกคนใช้ได้ [1]
- Marlin-4B เป็นโมเดลเปิดขนาด 2.6 GB ที่ผู้พัฒนาอ้างว่าชนะ Mistral 24B และ Gemma 12B ที่ความเร็ว 115 tokens/s แต่ข่าวไม่ได้ระบุ benchmark หรือฮาร์ดแวร์ [10]
- คอร์ส Training Agents ของ Hugging Face ครบแล้ว สามยูนิตสุดท้ายครอบคลุม OpenEnv RL environments, Async GRPO และการเทรนภายใน agent harness จริง [19]
- agent-sprite-forge รวมชุด agent skills ที่เปลี่ยนคำสั่งข้อความเป็นตัวละคร 2D ท่าทาง แผนที่ และเกมที่เล่นได้บนเบราว์เซอร์ เป็นข่าวที่ใกล้กับงานเกมของ NDF DEV ที่สุด [36]
- ช่องโหว่ Linux สองรายการกระทบเครื่องที่รัน AI workload ได้แก่ บั๊ก glibc อายุ 26 ปีที่ให้สิทธิ์ root ในเครื่อง [6] และ ConfusedTCP ซึ่งทำให้ kernel memory เสียหายจากระยะไกลได้บนค่าเริ่มต้น [18]

## เกิดอะไรขึ้น
โมเดลขนาดเล็กที่รันในเครื่องเป็นเรื่องเด่นของวัน Telegram เผยแพร่ TinyASR สำหรับรู้จำเสียงพูดบนอุปกรณ์ใน 75 ภาษา [1] และ Marlin-4B โผล่บน GitHub เป็นโมเดลขนาด 2.6 GB ที่อ้างว่าชนะโมเดลใหญ่กว่ามาก [10] Skydive ซึ่งเป็น proof of concept แบบ open-source ขนาดไม่ถึง 1 MB ให้โมเดลเปิดทำตามคำสั่งเสียงหรือข้อความบน Mac ได้ในเครื่องทั้งหมด [11] และมีผู้ใช้รายหนึ่งรายงานว่าใช้ตั้งค่าและควบคุมหุ่นยนต์ Microduck [27] คอร์ส Training Agents ของ Hugging Face ได้ยูนิตสุดท้ายแล้ว [19] นอกจากนี้ยังมี agent repo หลายตัวเข้ามาทาง RSS โดยไม่มีข้อมูล engagement ได้แก่ agent-sprite-forge สำหรับงานอาร์ตเกม 2D [36], Lusor สำหรับ iPhone และอุปกรณ์ Android เครื่องจริงบนคลาวด์ [41], MinerU สำหรับแปลงเอกสารเป็น markdown [45] และ Agent-Reach สำหรับอ่านและค้นเว็บ [44]

ความปลอดภัยเป็นประเด็นรอง Google เผยแพร่โพสต์ชื่อ 'Unauthorized exfiltration from a testing environment' ซึ่งมีคอมเมนต์มากที่สุดในบรรดาทุกข่าว (778) แต่ข้อมูลที่ได้มามีเพียงชื่อเรื่อง [3] นักวิจัยเปิดเผยช่องโหว่ local privilege escalation ใน glibc [6] และปัญหา memory เสียหายใน Linux kernel ที่โจมตีจากระยะไกลได้ [18] อีกเรื่องหนึ่ง ผู้ร่วมเขียน AlphaFold2 กล่าวหาว่า Anthropic ใช้ Foldseek เครื่องมือฟรีของเขาค้นหาเอนไซม์ที่บริษัทกำลังขอจดสิทธิบัตร ขณะที่ Claude บล็อกงานชีววิทยาของเขาเอง [2]

## ทำไมจึงสำคัญ (บทวิเคราะห์)
หากคำกล่าวอ้างเป็นจริง ฟีเจอร์รับเสียงพูดและฟีเจอร์ข้อความจากโมเดลเล็กจะรันบนอุปกรณ์ผู้ใช้ได้ โดยไม่มีค่า API ต่อครั้งและเสียงไม่ออกจากเครื่อง เหมาะกับผลิตภัณฑ์ e-learning, mobile และ XR ที่ติดข้อจำกัดเรื่อง latency การเชื่อมต่อ และความเป็นส่วนตัวของผู้เรียน [1][10] แต่หลักฐานยังอ่อน อันดับของ TinyASR มาจากบริษัทผู้สร้างเอง [1] และผลเทียบของ Marlin มาจาก repo ของตัวเอง [10] อันดับ 1 บน Hugging Face อาจสะท้อนความนิยมมากกว่าความแม่นยำ และข่าวไม่ได้บอกว่าเป็นแบบไหน

เครื่องมือ agent กำลังไปทาง skill เฉพาะทางที่ติดตั้งเพิ่มได้ เช่น สร้าง sprite [36], โพสต์ LinkedIn [46] และผลิตคอนเทนต์ YouTube [47] ทดลองได้เร็ว แต่แต่ละตัวเพิ่มคำสั่งหรือโค้ดจากบุคคลที่สามเข้าไปใน agent ที่อาจเข้าถึง repo และ credential ได้ ชื่อโพสต์ของ Google [3] และช่องโหว่ Linux ทั้งสอง [6][18] ชี้ไปที่ข้อกังวลเชิงปฏิบัติเดียวกัน คือสภาพแวดล้อมที่ agent รันอยู่ต้องถูกแยกและ patch

การพึ่งโมเดล hosted เพียงตัวเดียวก็เป็นความเสี่ยง มีรายงานว่าทีมรับมือเหตุการณ์ของ Hugging Face พบว่า guardrails ของโมเดลชั้นนำแยกพวกเขาออกจากผู้โจมตีไม่ได้ จึงหันไปใช้ GLM 5.2 แบบ open-weight วิเคราะห์ log แทน [34] ข้อร้องเรียนเรื่อง Foldseek ก็สะท้อนประเด็นคล้ายกันว่าผู้ใช้ที่สุจริตถูกบล็อก [2]

## ความเป็นไปได้
น่าจะเกิด: แอปจำนวนมากขึ้นนำการรู้จำเสียงบนอุปกรณ์มาใช้ เพราะ TinyASR ถูกเทรนมาสำหรับแอปของ Telegram เองและคนอื่นใช้ได้ [1] เป็นไปได้: โมเดลเล็กในเครื่องรับงานแคบ เช่น จำแนกประเภท ให้คำใบ้ และเรียบเรียงข้อความสั้น หากมีการทดสอบอิสระยืนยันคำอ้างของ Marlin [10] เป็นไปได้: agent ควบคุมคอมพิวเตอร์ในเครื่องจะใช้ได้เกินระดับเดโม แต่ Skydive ระบุเองว่าเป็น proof of concept และหลักฐานมีเพียงโปรเจกต์ช่วงวันหยุดไม่กี่ชิ้น [11][27] เป็นไปได้: ทีมต่าง ๆ เก็บโมเดล open-weight ไว้สำรองสำหรับงานความปลอดภัย หลังประสบการณ์ใน [34] ไม่น่าเกิดในระยะใกล้: skill แบบ prompt-to-game แทนที่ art pipeline ระดับ production เพราะไม่มีอะไรใน [36] แสดงถึงความสม่ำเสมอของสไตล์ ความชัดเจนเรื่องสิทธิ์ หรือผลลัพธ์ที่พร้อมใช้ใน Unity

## การนำไปใช้ในองค์กร — NDF DEV
ควรทำ:
- Patch เครื่อง Linux, CI runner และเครื่อง GPU ที่เช่า สำหรับปัญหา glibc และ ConfusedTCP ตรวจ advisory ของ distribution ก่อน เพราะข่าวไม่ได้ระบุเวอร์ชันที่ได้รับผลกระทบ แรงที่ใช้: ต่ำ-กลาง [6][18]
- ทดสอบ TinyASR กับเสียงจริงภาษาไทยและอังกฤษจากห้องเรียนหรือคำสั่งเสียง บนมือถือระดับกลางและ headset เป้าหมาย ยืนยันว่ามีภาษาไทยใน 75 ภาษา และตรวจ licence กับขนาดโมเดลก่อนวางแผนฟีเจอร์ แรงที่ใช้: กลาง [1]
- ลอง agent-sprite-forge กับ prototype 2D แบบใช้แล้วทิ้งหนึ่งชิ้น ประเมินความสม่ำเสมอของเฟรม ความโปร่งใส และการ import เข้า Unity ใช้เป็น placeholder art เท่านั้นจนกว่าสิทธิ์ในผลงานจะชัดเจน แรงที่ใช้: ต่ำ [36]
- Benchmark Marlin-4B เทียบกับโมเดลปัจจุบันในงานแคบหนึ่งงาน เช่น คำใบ้ quiz หรือการ tag ข้อความ โดยใช้ prompt และฮาร์ดแวร์ของเราเอง แรงที่ใช้: ต่ำ-กลาง [10]
- ลอง MinerU แปลงไฟล์ PDF และ Office ของลูกค้าเป็น markdown หรือ JSON สำหรับคอนเทนต์ e-learning ทดสอบข้อความและตารางภาษาไทยโดยเฉพาะ แรงที่ใช้: ต่ำ [45]
- รัน skill และ agent จากบุคคลที่สามในสภาพแวดล้อมแยกที่ไม่มี production credential และอ่านไฟล์ skill ก่อนติดตั้ง แรงที่ใช้: ต่ำ [3][36][44]

ไว้พิจารณาภายหลัง:
- Lusor สำหรับการทดสอบด้วย agent บนอุปกรณ์ iOS และ Android เครื่องจริง หลังตรวจราคาและการจัดการข้อมูลแล้ว แรงที่ใช้: กลาง [41]
- คอร์ส Training Agents สำหรับวิศวกรหนึ่งคน เฉพาะเมื่อสตูดิโอมีแผนเทรนหรือ fine-tune agent แรงที่ใช้: สูง [19]

ข้าม:
- Moltskin-Browser: การทำ fingerprint แบบ anti-detect มีความเสี่ยงด้าน terms of service และชื่อเสียง [43]
- Decepticon: agent สำหรับ hacking อัตโนมัติ ไม่เหมาะหากไม่มีขอบเขตการทดสอบความปลอดภัยที่ได้รับอนุญาต [39]
- Skill สำหรับ LinkedIn และ YouTube เว้นแต่ฝ่าย marketing ต้องการ [46][47]
- gs-quant: ไม่เข้ากับงานสตูดิโอ [48]

## สัญญาณที่ต้องจับตา
- รอผลความแม่นยำของ TinyASR จากแหล่งอิสระ โดยเฉพาะภาษาไทย เพราะคำอ้างตอนนี้มาจาก Telegram [1]
- รอ benchmark ของ Marlin-4B จากบุคคลที่สามที่ระบุฮาร์ดแวร์และ quantisation [10]
- อ่านโพสต์เรื่อง exfiltration ฉบับเต็มของ Google เพื่อดูการเปลี่ยนแปลงที่เป็นรูปธรรมในการแยกสภาพแวดล้อมทดสอบและ agent [3]
- จับตา patch จาก distribution และรายงานการโจมตีจริงผ่าน ConfusedTCP ซึ่งระบุว่าโจมตีจากระยะไกลได้และมีอยู่ในค่าเริ่มต้น [18]

## Repos และเครื่องมือน่าลอง
| repo | source | url |
|---|---|---|
| **simeronAI/marlin** — Marlin-4B โมเดล 2.6 GB ที่ชนะ Mistral 24B และ Gemma 12B ที่ 115T/s | radar | <https://github.com/simeronAI/marlin> |
| **0x0funky/agent-sprite-forge** — Agent skills ที่เปลี่ยนคำขอเป็นงานอาร์ตเกม 2D: ตัวละคร ท่าทาง แผนที่ และตอนนี้ทั้งเกมที่คุณ  | rss | <https://github.com/0x0funky/agent-sprite-forge> |
| **Thysrael/Horizon** — 📡 เรดาร์ข่าว AI ส่วนตัว สัญญาณรบกวนน้อยลง เนื้อหาสำคัญมากขึ้น / 用 AI 构建你专属的新闻雷达https://www.horizon1123.top | rss | <https://github.com/Thysrael/Horizon> |
| **thisnick/agent-wechat** — ทางเลือก WeChat client แบบ open source สำหรับ desktop, CLI, API และ AI agent (OpenClaw) · 开源微信客户端https:// | rss | <https://github.com/thisnick/agent-wechat> |
| **BitterSecurity/Decepticon** — Agent สำหรับ hacking อัตโนมัติของ Red Teamhttps://decepticon.red Decepticon — Autonomous Red Team Agent W | rss | <https://github.com/BitterSecurity/Decepticon> |
| **NVIDIA/warp** — Python framework สำหรับ simulation, robotics และ machine learning ที่เร่งด้วย GPUhttps://nvidia.git | rss | <https://github.com/NVIDIA/warp> |
| **lusor-ai/lusor** — พา agent ขึ้นมือถือ Deploy iPhone และอุปกรณ์ Android เครื่องจริงบนคลาวด์ได้ในสเกลใหญ่https://lusor. | rss | <https://github.com/lusor-ai/lusor> |
| **google/or-tools** — เครื่องมือ Operations Research ของ Google:https://developers.google.com/optimization/OR-Tools - Google Opti | rss | <https://github.com/google/or-tools> |
| **yushui2022/Moltskin-Browser** — เบราว์เซอร์ anti-detect fingerprint แบบ open-source สร้างบน Chromium ที่ patch แล้ว — แยก profile, proxy และ | rss | <https://github.com/yushui2022/Moltskin-Browser> |
| **Panniantong/Agent-Reach** — ให้ AI agent มีตามองเห็นอินเทอร์เน็ตทั้งหมด อ่านและค้น Twitter, Reddit, YouTube, GitHub,  | rss | <https://github.com/Panniantong/Agent-Reach> |
| **opendatalab/MinerU** — แปลงเอกสารซับซ้อนอย่าง PDF และไฟล์ Office เป็น markdown/JSON ที่พร้อมใช้กับ LLM สำหรับ Agentic | rss | <https://github.com/opendatalab/MinerU> |
| **sergebulaev/linkedin-skills** — Claude skills สำหรับ LinkedIn รวม 12 skill ของ Claude Code และ Codex ที่เขียนโพสต์ LinkedIn ให้ฟังเหมือนคนเขียน | rss | <https://github.com/sergebulaev/linkedin-skills> |

## แหล่งข้อมูลดิบ
| platform | author | engagement | url |
|---|---|---|---|
| x | ClementDelangue | ^13211 c563 | [RT @durov: Telegram’s TinyASR is now the #1 model on Hugging Face across all cat](https://x.com/ClementDelangue/status/2137989635229847729) |
| x | ClementDelangue | ^2847 c81 | [RT @unusual_whales: AlphaFold2 coauthor Martin Steinegger says Anthropic, $ANT, ](https://x.com/ClementDelangue/status/2137991917237326293) |
| radar | acossta | ^1560 c778 | [Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) |
| x | mustafasuleyman | ^1419 c68 | [RT @nfergus: I urge everyone interested in the future of humanity to read the la](https://x.com/mustafasuleyman/status/2138049968808009805) |
| x | ClementDelangue | ^845 c30 | [RT @julien_c: Infosys intern!!](https://x.com/ClementDelangue/status/2138046954122969237) |
| radar | MrFinch | ^791 c317 | [A 26-year-old glibc bug that gives you root without a password](https://wakefield.co/research/glibc-local-privilege-escalation) |
| x | steipete | ^725 c13 | [RT @sundeep: “Data collection test” 😂](https://x.com/steipete/status/2138012604560003124) |
| radar | plurby | ^608 c246 | [Europe's Electricity, Live](https://380kv.eu/) |
| x | mustafasuleyman | ^605 c4 | [RT @FareedZakaria: If you read one thing on AI to prepare for the next year, ple](https://x.com/mustafasuleyman/status/2138107698269004125) |
| radar | CostasSarantino | ^460 c117 | [Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s](https://github.com/simeronAI/marlin) |
| x | huggingface | ^392 c47 | [RT @julien_c: Holiday project: Skydive, but it runs locally 🤯 Tell your Mac what](https://x.com/huggingface/status/2138003187277935087) |
| radar | cainxinth | ^383 c125 | [1700 rave tapes uploaded to the Internet Archive](https://boingboing.net/2026/12/27/1700-rave-tapes-uploaded-to-the-internet-archive.html) |
| radar | chungusman | ^339 c236 | [Why is everyone making the same game?](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/) |
| radar | freelaptops | ^246 c27 | [Small, quirky, needy: building language models from scratch [video]](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) |
| x | ClementDelangue | ^218 c35 | [Two weeks ago with @Kantrowitz about the risk of AI frontier companies getting h](https://x.com/ClementDelangue/status/2138001037445476409) |
| x | ClementDelangue | ^195 c9 | [RT @marksoares: Imagine a world where Big AI sets the regulatory framework that ](https://x.com/ClementDelangue/status/2138006558357196975) |
| radar | giuliomagnifico | ^188 c19 | [Japan engineer behind QR code drew inspiration from Go board games with father](https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c) |
| radar | agusnicco | ^167 c29 | [ConfusedTCP: Linux remote kernel memory corruption on default configuration](https://www.openwall.com/lists/oss-security/2026/12/29/9) |
| x | huggingface | ^167 c4 | [RT @Xudong07452910: 之前推荐过的 Hugging Face 这门 Training Agents 课程终于更新完了。 尤其是这次更新的最后三](https://x.com/huggingface/status/2138003223151628378) |
| x | gregisenberg | ^164 c66 | [the most in demand job right now is the cracked marketer aka the marketing engin](https://x.com/gregisenberg/status/2138068963082780816) |
| radar | layer8 | ^157 c77 | [We have forgotten that privacy is a means, not a goal [video]](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) |
| x | ClementDelangue | ^154 c2 | [RT @championswimmer: best AI company by Bangalore founders turns out to be..... ](https://x.com/ClementDelangue/status/2137989072815595786) |
| radar | notfried | ^151 c7 | [Happy 17th Birthday to Krebsonsecurity.com](https://krebsonsecurity.com/2026/12/happy-17th-birthday-to-krebsonsecurity-com/) |
| x | EMostaque | ^138 c5 | [162 days from the Jacobian conjecture to langlands/kinda all math](https://x.com/EMostaque/status/2138072132898681086) |
| x | ClementDelangue | ^129 c11 | [RT @theallinpod: Hugging Face CEO: Frontier AI Companies Are Not Being Fully Tra](https://x.com/ClementDelangue/status/2137992067301446068) |
| radar | usdogu | ^125 c44 | [Troomi: “Military-grade security” for kids, zero-grade security in practice](https://pentester.ca/blog/troomi) |
| x | huggingface | ^109 c10 | [RT @Kaiwen66lc: Finally got my #microduck and couldn’t wait to see #skydive to c](https://x.com/huggingface/status/2138003268886483069) |
| radar | BoppreH | ^92 c46 | [String operations are evil](https://boppreh.com/strings) |
| radar | ykgoon | ^88 c76 | [ChatGPT is not your friend](http://schwitzsplinters.blogspot.com/2026/05/chatgpt-is-not-your-friend-guest-post.html) |
| x | giffmana | ^78 c2 | [Oh no here we go again https://t.co/aED8Uvk4qU](https://x.com/giffmana/status/2138040972282049020) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ClementDelangue</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 13211 · 💬 563</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ClementDelangue/status/2137989635229847729">View @ClementDelangue on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @durov: Telegram’s TinyASR is now the #1 model on Hugging Face across all categories. It’s the best on-device speech-to-text model in 75 languages. We trained it for our apps, but anyone can use it”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Pavel Durov แห่ง Telegram ระบุว่า TinyASR โมเดล speech-to-text แบบ on-device รองรับ 75 ภาษาและให้ใช้ฟรี ขึ้นอันดับ 1 บน Hugging Face รวมทุกหมวดแล้ว</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ถอดเสียงบนเครื่องช่วยเพิ่ม voice input หรือ caption ในเกม, XR, e-learning และ mobile app โดยไม่เสียค่า cloud ต่อ request ส่วนคำว่า “ดีที่สุด” เป็นคำอ้างของ Telegram เอง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลองรัน TinyASR กับคลิปเสียงไทยและอังกฤษชุดเล็กเทียบกับ speech-to-text ที่ใช้อยู่ โดยเช็ก license, การรองรับภาษาไทย และ performance บนอุปกรณ์เป้าหมายก่อน</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ClementDelangue/status/2137989635229847729" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ClementDelangue</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 2847 · 💬 81</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ClementDelangue/status/2137991917237326293">View @ClementDelangue on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @unusual_whales: AlphaFold2 coauthor Martin Steinegger says Anthropic, $ANT, used his free tool Foldseek to find DNA-cutting enzymes it's now seeking a patent on, while Claude blocks his own biolog”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Martin Steinegger ผู้ร่วมสร้าง Foldseek ระบุว่า Anthropic ใช้ tool ฟรีของเขาในงานวิจัย enzyme โดย Claude ที่ยื่น provisional patent แล้ว ขณะที่ safeguard ของ Claude บล็อกงานชีววิทยาของเขา</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>safety filter ของผู้ให้บริการอาจขัดงานที่ถูกต้องตามปกติได้ ทีมที่พึ่ง AI model เจ้าเดียวจึงมีความเสี่ยงต่อ workflow</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลิสต์งานใน workflow ของทีมที่พึ่ง AI แล้วทดสอบ model สำรองกับงานที่ถูกปฏิเสธ</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ClementDelangue/status/2137991917237326293" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@mustafasuleyman</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1419 · 💬 68</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/mustafasuleyman/status/2138049968808009805">View @mustafasuleyman on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @nfergus: I urge everyone interested in the future of humanity to read the latest thoughts of @mustafasuleyman. His book &quot;The Coming Wave&quot; was prescient when it came out three years ago. He remains”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Mustafa Suleyman ซึ่งเป็น CEO ของ Microsoft AI รีทวีตคำชมจากนักประวัติศาสตร์ Niall Ferguson ต่อแนวคิดล่าสุดและหนังสือ &quot;The Coming Wave&quot; (2023) โดยโพสต์ไม่ได้บอกว่าแนวคิดนั้นคืออะไร</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/mustafasuleyman/status/2138049968808009805" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ClementDelangue</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 845 · 💬 30</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ClementDelangue/status/2138046954122969237">View @ClementDelangue on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @julien_c: Infosys intern!!”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Clement Delangue, CEO ของ Hugging Face, repost ข้อความสั้น &quot;Infosys intern!!&quot; ของ Julien Chaumond ผู้ร่วมก่อตั้ง โดยไม่มีลิงก์หรือบริบทว่าหมายถึงอะไร</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ClementDelangue/status/2138046954122969237" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@steipete</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 725 · 💬 13</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/steipete/status/2138012604560003124">View @steipete on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @sundeep: “Data collection test” 😂”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Peter Steinberger (@steipete) นักพัฒนา repost มุกของ @sundeep ที่เขียนว่า “Data collection test” โดยในข้อความไม่ระบุ product เหตุการณ์ หรือรายละเอียดว่าหมายถึงอะไร</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/steipete/status/2138012604560003124" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@mustafasuleyman</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 605 · 💬 4</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/mustafasuleyman/status/2138107698269004125">View @mustafasuleyman on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @FareedZakaria: If you read one thing on AI to prepare for the next year, please read this. So wise.”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Mustafa Suleyman ซึ่งเป็น CEO ของ Microsoft AI ได้ repost ข้อความของ Fareed Zakaria ที่แนะนำบทความเรื่อง AI เพื่อเตรียมรับปีหน้า แต่ตัวโพสต์ไม่ได้ระบุชื่อหรือแนบ link</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/mustafasuleyman/status/2138107698269004125" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@huggingface</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 392 · 💬 47</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/huggingface/status/2138003187277935087">View @huggingface on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @julien_c: Holiday project: Skydive, but it runs locally 🤯 Tell your Mac what to do, and an open model does it, entirely on your Mac. It's a small (under 1 MB) open source proof of concept. Runs on”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Julien Chaumond จาก Hugging Face แชร์ proof of concept แบบ open source (ไม่ถึง 1 MB) โดย @erusev ที่ให้ model Holo4 ขนาด 22 GB ของ H Company ทำงานตามคำสั่งบน Mac แบบ local ทั้งหมด</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมเล็กศึกษาได้ว่า local model ควบคุม desktop อย่างไรโดยไม่ส่งข้อมูลขึ้น cloud แต่ demo รันบน M5 Max RAM 128 GB และเร่งความเร็ว 4× การใช้จริงจึงช้ากว่าที่เห็น</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ถ้าทีมมี Mac ชิป Apple Silicon ที่ RAM พอสำหรับ model 22 GB ให้ลอง proof of concept กับงาน desktop ง่าย ๆ ที่ไม่มีข้อมูลสำคัญ 1 งาน แล้วบันทึกความเร็วและความแม่นยำ</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/huggingface/status/2138003187277935087" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ClementDelangue</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 218 · 💬 35</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ClementDelangue/status/2138001037445476409">View @ClementDelangue on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Two weeks ago with @Kantrowitz about the risk of AI frontier companies getting hacked. Concentration of capabilities, power and ressources in a few companies is the riskiest scenario for AI because if”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Clement Delangue, CEO ของ Hugging Face อ้างถึงการคุยกับ Kantrowitz ว่า AI ที่กระจุกในไม่กี่บริษัทเสี่ยงที่สุด เพราะถ้ารายใดถูก hack หรือใช้ในทางผิด จะไม่มีใครรับมือได้ทัน</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมที่พึ่ง AI provider ไม่กี่รายต้องรับความเสี่ยงด้าน security และการควบคุมไปด้วย โดยโพสต์นี้เป็นความเห็นของ Delangue ไม่ได้ให้เหตุการณ์จริงหรือข้อมูลประกอบ</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ClementDelangue/status/2138001037445476409" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
