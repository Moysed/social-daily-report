---
type: social-topic-report
date: '2026-11-22'
topic: ai-news
lang: th
pair: ai-news.en.md
generated_at: '2026-11-22T15:06:27+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- lobsters
- radar
- rss
regions:
- global
post_count: 35
salience: 0.55
sentiment: mixed
confidence: 0.5
tags:
- agent-skills
- claude-code
- cursor-plugins
- ai-supply-chain-security
- local-llm
- mobile-compliance
translated_by: claude-sonnet-4-6
---

# ข่าว AI & Skill ใหม่ — 2026-11-22

## TL;DR
- รีลีส AI ที่เป็นรูปธรรมที่สุดในชุดนี้คือ Inkling-2-Mini: repo จากชุมชนระบุว่ารันโมเดลได้ด้วยหน่วยความจำ 5.4 GB (score 503, 126 comments) [2] แต่ต้นทางไม่ได้บอกว่าต้องใช้ฮาร์ดแวร์แบบใด และคุณภาพลดลงเท่าไร
- มี 2 รายการรายงานความล้มเหลวในการจัดการข้อมูลของ AI โดย OpenRouter เผยแพร่โพสต์เรื่อง data-processing incidents ที่ inference providers ของตน [5] ส่วน Ars Technica รายงานว่านักวิจัยฝัง canary 2 ล้านตัวใน AI supply chain และพบข้อมูลลับของผู้ใช้รั่วในอัตราที่น่ากังวล [13]
- skill repo หลายตัวมีรูปแบบซ้ำกัน คือเขียน skill ครั้งเดียวเป็น Markdown แล้วรันได้ในหลาย coding agent เช่น wshobson/agents (Claude Code, Codex CLI, Cursor, OpenCode, Copilot และอื่นๆ) [34], stitch-skills ของ Google บนมาตรฐานเปิด Agent Skills [27], repo spec ปลั๊กอินทางการของ Cursor [21] และ diagram-design (diagram 45 ประเภท, 7 agent) [25]
- skill bundle บางชุดเจาะจงงานเฉพาะ: app-store-compliance รวบรวม 124 รูปแบบการถูกปฏิเสธจาก App Store และ Google Play [28] ส่วน Claude-BugHunter รวม 82 skill และ 15 slash command สำหรับทดสอบความปลอดภัย [17]
- jingyaogong/minimind อ้างว่าเทรน LLM ขนาด 64M parameter จากศูนย์ได้ใน 2 ชั่วโมง ด้วยต้นทุนราว 3 RMB [20]

## What happened
รายการ AI ที่มี engagement สูงสุดบน Hacker News วันนี้เป็นเรื่อง infrastructure และความเสี่ยง ไม่ใช่การเปิดตัวผลิตภัณฑ์ repo หนึ่งรายงานว่า quantize Inkling-2-Mini จนใช้หน่วยความจำ 5.4 GB [2] OpenRouter เปิดเผย data-processing incidents ที่ inference providers [5] Ars Technica รายงานการศึกษาด้วย canary ที่พบความลับของผู้ใช้รั่วผ่าน AI supply chain [13] กระทู้บน Hacker News พูดถึงข้ออ้างว่า 87% ของพลังงานที่ Anthropic ใช้จะมาจากก๊าซ และ 11% จากถ่านหินในปี 2028 [4] รายการเล็กกว่านั้น: Pandex ให้บริการกฎหมาย EU ฉบับทางการแก่ agent ผ่าน MCP [9], Muru เป็น Rust server ที่ใช้ AI ช่วยสำหรับแอป Python จากผู้สร้าง mod_wsgi [16], fast-anything เสนอให้เขียนใหม่เฉพาะ 5% ที่ช้าของ codebase [11]

รายการจาก RSS เป็น GitHub repo ที่ไม่มีข้อมูล engagement และไม่มีวันที่รีลีส จึงควรมองว่าเป็นของที่กำลังมาแรง ไม่ใช่ของใหม่ ส่วนใหญ่เป็นชุด skill หรือปลั๊กอินสำหรับ agent ได้แก่ ตัวสร้าง skill ข้าม agent [34], Google Stitch skills [27], spec ปลั๊กอินของ Cursor [21], methodology ของ Superpowers [18], CLI-Anything ที่ทำให้แอปถูก agent ใช้งานได้ [19], การสร้าง diagram [25], skill วิจัยจากหลายแหล่ง [26], workflow วิจัยเชิงวิชาการ [33], app-store compliance [28] และการล่าบั๊กด้านความปลอดภัย [17] เครื่องมืออื่นในชุดนี้: Firecrawl สำหรับให้ agent เข้าถึงข้อมูล [22], OpenVINO สำหรับ inference [24], OpenSRE สำหรับวินิจฉัย CI ที่ล้มเหลว [29], AutoClip สำหรับตัดวิดีโอยาวเป็นคลิปสั้น [32] และ minimind สำหรับเทรน LLM ขนาดเล็ก [20]

## Why it matters (reasoning)
การแพ็กเกจ skill กำลังเข้าหากัน เมื่อ Google [27], Cursor [21] และตัวสร้างจากชุมชน [34][25] ต่างส่ง skill เป็น Markdown แบบพกพาสำหรับหลาย agent ทีมจึงเขียน skill ครั้งเดียวแล้วรันใน Claude Code, Cursor หรือ Codex ได้ การเลือก agent จึงสำคัญน้อยลง ราคาที่ต้องจ่ายคือความเสี่ยงด้าน supply chain: skill bundle จากบุคคลที่สามและ routing layer กลายเป็นช่องทางรั่วไหล และทั้ง [5] กับ [13] ชี้ว่าข้อมูลรั่วผ่านตัวกลาง ไม่ใช่ผ่านผู้ให้บริการโมเดล สตูดิโอที่ส่งโค้ดลูกค้าหรือข้อมูลนักเรียนผ่าน aggregator หรือ skill ที่ไม่ได้ตรวจสอบจึงรับความเสี่ยงนี้ไปด้วย quant ขนาด 5.4 GB [2] และโมเดล 64M ที่เทรนใน 2 ชั่วโมง [20] แสดงว่าโมเดลเล็กในเครื่องเริ่มใช้งานได้จริงสำหรับ demo และการใช้งานแบบออฟไลน์ ซึ่งเข้ากับงาน XR และ edutech ที่การเรียก cloud เป็นปัญหา แต่ทั้งสองแหล่งไม่มี benchmark จึงยังพิสูจน์คุณภาพไม่ได้ หลายรายการเป็นความเห็นหรือไม่เกี่ยวกับหัวข้อ ([1], [3], [6], [10], [12], [14], [15], [23], [30], [31], [35]) และไม่มีสัญญาณสำหรับหัวข้อนี้

## Possibility
น่าจะเกิด: ผู้ให้บริการอีกหลายรายเปิดตัวแค็ตตาล็อก skill หรือปลั๊กอินทางการบนรูปแบบร่วมกัน Cursor [21] และ Google [27] ทำไปแล้ว และตัวสร้างข้าม agent [34] ลดต้นทุนให้รายอื่น น่าจะเกิด: มีการเปิดเผยเรื่องการจัดการข้อมูลของ inference provider และ supply chain เพิ่มขึ้น เพราะ [5] กับ [13] ออกมาในช่วงเวลาเดียวกันและทั้งคู่อธิบายปัญหาเชิงระบบ ไม่ใช่บั๊กเฉพาะกรณี เป็นไปได้: โมเดลระดับ Inkling-2-Mini ที่รันในเครื่องบน GPU ผู้บริโภค 8 GB ใช้ทำ prototype ได้ [2] แต่เมื่อไม่มี benchmark คุณภาพที่เผยแพร่ จึงยังไม่แน่ว่าจะมีการใช้งานเกินระดับงานอดิเรกหรือไม่ ไม่น่าเกิดในระยะสั้น: โมเดลเล็กที่เทรนจากศูนย์อย่าง minimind จะมาแทนโมเดลแบบ hosted ใน production [20] เพราะวัตถุประสงค์ที่ระบุไว้คือการสอน

## Org applicability — NDF DEV
1) เพิ่ม mjmirza/app-store-compliance เป็นการตรวจก่อนส่งสำหรับรีลีสมือถือ ครอบคลุม 124 รูปแบบการถูกปฏิเสธ รวมถึงรายการ privacy-manifest และ Data-safety ความพยายาม: ต่ำ [28] 2) อ่านโพสต์เหตุการณ์ของ OpenRouter และรายงาน canary ของ Ars แล้วระบุว่าข้อมูลลูกค้าหรือผู้เรียนผ่าน inference router หรือ skill จากชุมชนของบุคคลที่สามตรงจุดใดบ้าง จากนั้นตั้งกฎว่าห้ามส่ง secret หรือ PII ของนักเรียนไปยัง provider ที่ไม่ได้ตรวจสอบ ความพยายาม: กลาง [5][13] 3) เลือกวิธีเขียน skill ภายในองค์กรหนึ่งแบบ ลองแนวทาง write-once ของ wshobson/agents หรือมาตรฐาน Agent Skills ที่ stitch-skills ใช้ เพื่อให้ skill ทำงานได้ทั้งใน Claude Code และ Cursor ความพยายาม: กลาง [34][27][21] 4) ลอง diagram-design สำหรับ diagram สถาปัตยกรรมและรายวิชาในข้อเสนอและสื่อ e-learning ความพยายาม: ต่ำ [25] 5) ทดสอบ AutoClip สำหรับตัดบทเรียนที่บันทึกไว้เป็นคลิปสั้นเพื่อการตลาด edutech ตรวจคุณภาพเอาต์พุตและ license ก่อน ความพยายาม: ต่ำ [32] 6) benchmark quant ของ Inkling-2-Mini บน GPU ของสตูดิโอสำหรับ prototype แบบออฟไลน์หรือ XR ก่อนจะพึ่งพามัน ความพยายาม: กลาง [2] ข้าม: Claude-BugHunter เว้นแต่สตูดิโอได้รับอนุญาตให้ทดสอบระบบของลูกค้า [17]; minimind เว้นแต่กำลังทำสื่อสอน ML [20]; Pandex ซึ่งเกี่ยวเฉพาะงานลูกค้าที่อยู่ภายใต้กฎระเบียบ EU [9]

## Signals to Watch
- OpenRouter จะระบุชื่อ provider เฉพาะรายหรือเปลี่ยนนโยบายการเก็บข้อมูลหลังการเปิดเผยนี้หรือไม่ [5]
- ความเคลื่อนไหวต่อจากการศึกษา canary 2 ล้านตัว โดยเฉพาะว่าเครื่องมือหรือผู้ให้บริการรายใดรั่ว [13]
- การนำมาตรฐาน Agent Skills และ plugin spec ของ Cursor ไปใช้นอกเหนือจาก Google และ Cursor เอง [27][21]
- benchmark คุณภาพที่เผยแพร่สำหรับ Inkling-2-Mini ที่ 5.4 GB [2]

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **ShinMegamiBoson/lookatmyquant** — Inkling-2-Mini in 5.4 GB Memory | radar | <https://github.com/ShinMegamiBoson/lookatmyquant> |
| **sebaandrada-cell/PcapAnalyzer** — PcapAnalyzer – self-hosted pcap analyzer with 27 problem detectors | radar | <https://github.com/sebaandrada-cell/PcapAnalyzer> |
| **EL4CTEO/fast-anything** — Fast-Anything: Don't rewrite it in Rust. Rewrite the 5% that's slow | radar | <https://github.com/EL4CTEO/fast-anything> |
| **tamnd/riemann-handbook** — Show HN: The Riemann Proof Handbook | radar | <https://github.com/tamnd/riemann-handbook> |
| **elementalsouls/Claude-BugHunter** — A Claude Code skill bundle for bug hunting and external red-team work - 82 skills, 15 slash commands | rss | <https://github.com/elementalsouls/Claude-BugHunter> |
| **obra/superpowers** — An agentic skills framework & software development methodology that works.Superpowers Superpowers is | rss | <https://github.com/obra/superpowers> |
| **HKUDS/CLI-Anything** — "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/https://clianyth | rss | <https://github.com/HKUDS/CLI-Anything> |
| **jingyaogong/minimind** — 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.https://jingyaogong.github.io/m | rss | <https://github.com/jingyaogong/minimind> |
| **cursor/plugins** — Cursor plugin specification and official pluginsCursor plugins Official Cursor plugins for popular d | rss | <https://github.com/cursor/plugins> |
| **firecrawl/firecrawl** — Knowledge infrastructure to make your agents smarter. Search, scrape and access 550+ data providers  | rss | <https://github.com/firecrawl/firecrawl> |
| **nginx/nginx** — The official NGINX Open Source repository.https://nginx.org/ NGINX (pronounced "engine x" or "en-jin | rss | <https://github.com/nginx/nginx> |
| **openvinotoolkit/openvino** — OpenVINO™ is an open source toolkit for optimizing and deploying AI inferencehttps://docs.openvino.a | rss | <https://github.com/openvinotoolkit/openvino> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| radar | zdw | ^767 c460 | [Toyota, Nissan, and Honda to standardize parts to lower costs](https://www.caranddriver.com/news/a74490092/toyota-nissan-honda-standardize-parts-lower-costs/) |
| radar | k__ | ^503 c126 | [Inkling-2-Mini in 5.4 GB Memory](https://github.com/ShinMegamiBoson/lookatmyquant) |
| radar | subdomain | ^372 c134 | [Sandwich Simulator](https://stulle.app/) |
| radar | happosai | ^304 c415 | [87% of the Anthropic power will come from gas and 11% from coal in 2028](https://betterdatacenterproject.com/2026/11/16/how-ai-is-powered-a-breakdown-of-byop-and-grid-power/) |
| radar | sdko | ^215 c72 | [Data Processing Incidents on Inference Providers](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) |
| radar | raphlinus | ^212 c95 | [Advice for the next 100 Rust GUIs](https://linebender.org/blog/next-100-guis/) |
| radar | sebaandrada | ^134 c19 | [PcapAnalyzer – self-hosted pcap analyzer with 27 problem detectors](https://github.com/sebaandrada-cell/PcapAnalyzer) |
| radar | f311a | ^134 c65 | [Upload2Shell (CVE-2026-125396)](https://pwn.ai/upload2shell) |
| radar | vasie | ^116 c29 | [Pandex – Official European Law for AI Agents, over MCP](https://www.pandex.io) |
| radar | Anon84 | ^100 c245 | [The Mythology of Conscious AI](https://www.noemamag.com/the-mythology-of-conscious-ai/) |
| radar | BaselAshraf81 | ^90 c66 | [Fast-Anything: Don't rewrite it in Rust. Rewrite the 5% that's slow](https://github.com/EL4CTEO/fast-anything) |
| radar | tamnd | ^74 c46 | [Show HN: The Riemann Proof Handbook](https://github.com/tamnd/riemann-handbook) |
| lobsters | itamarst | ^58 c10 | [Researcher plants 2m canaries into the AI supply chain. A privacy disaster surfa](https://arstechnica.com/security/2026/11/a-leaky-ai-supply-chain-is-exposing-secret-user-data-at-an-alarming-rate/) |
| radar | kouosi | ^51 c5 | [Notes on the discrete Fourier transform (DFT)](https://eli.thegreenplace.net/2026/notes-on-the-discrete-fourier-transform-dft/) |
| radar | turbocon | ^23 c22 | [Prisons get OK to jam contraband phones](https://arstechnica.com/tech-policy/2026/11/prisons-get-ok-to-jam-contraband-phones-ctia-says-nearby-phones-will-be-jammed-too/) |
| radar | joshcsimmons | ^20 c0 | [Muru – AI-assisted Rust server for Python apps by mod_WSGI's creator](https://simonwillison.net/2026/Nov/21/muru/) |
| rss | unknown | ^0 c0 | [elementalsouls/Claude-BugHunter A Claude Code skill bundle for bug hunting and e](https://github.com/elementalsouls/Claude-BugHunter) |
| rss | unknown | ^0 c0 | [obra/superpowers An agentic skills framework & software development methodology ](https://github.com/obra/superpowers) |
| rss | unknown | ^0 c0 | [HKUDS/CLI-Anything "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: ](https://github.com/HKUDS/CLI-Anything) |
| rss | unknown | ^0 c0 | [jingyaogong/minimind 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch i](https://github.com/jingyaogong/minimind) |
| rss | unknown | ^0 c0 | [cursor/plugins Cursor plugin specification and official pluginsCursor plugins Of](https://github.com/cursor/plugins) |
| rss | unknown | ^0 c0 | [firecrawl/firecrawl Knowledge infrastructure to make your agents smarter. Search](https://github.com/firecrawl/firecrawl) |
| rss | unknown | ^0 c0 | [nginx/nginx The official NGINX Open Source repository.https://nginx.org/ NGINX (](https://github.com/nginx/nginx) |
| rss | unknown | ^0 c0 | [openvinotoolkit/openvino OpenVINO™ is an open source toolkit for optimizing and ](https://github.com/openvinotoolkit/openvino) |
| rss | unknown | ^0 c0 | [cathrynlavery/diagram-design Editorial diagram design for Claude Code, Codex, Gi](https://github.com/cathrynlavery/diagram-design) |
| rss | unknown | ^0 c0 | [mvanhorn/last30days-skill AI agent skill that researches any topic across Reddit](https://github.com/mvanhorn/last30days-skill) |
| rss | unknown | ^0 c0 | [google-labs-code/stitch-skills A library of Agent Skills designed to work with t](https://github.com/google-labs-code/stitch-skills) |
| rss | unknown | ^0 c0 | [mjmirza/app-store-compliance Avoid common App Store and Google Play rejections. ](https://github.com/mjmirza/app-store-compliance) |
| rss | unknown | ^0 c0 | [Tracer-Cloud/opensre The open-source agent for CI/CD reliability.https://opensre](https://github.com/Tracer-Cloud/opensre) |
| rss | unknown | ^0 c0 | [toeverything/AFFiNE There can be more than Notion and Miro. AFFiNE(pronounced [ə](https://github.com/toeverything/AFFiNE) |