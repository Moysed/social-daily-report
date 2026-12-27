---
type: social-topic-report
date: '2026-12-27'
topic: ai-research
lang: th
pair: ai-research.en.md
generated_at: '2026-12-27T03:20:46+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- radar
- rss
- x
regions:
- global
post_count: 64
salience: 0.55
sentiment: mixed
confidence: 0.66
tags:
- evaluation
- llm-judges
- local-models
- game-ai
- on-device
- ai-safety
thumbnail: https://pbs.twimg.com/amplify_video_thumb/2136816186134249473/img/YF-qyQaTT99J0Daj.jpg
translated_by: claude-sonnet-4-6
---

# AI Research — 2026-12-27

## TL;DR
- คำตอบจาก model ชุดเดียวกัน 700 ข้อ ได้คะแนนตอบถูกตั้งแต่ 21.0% ถึง 73.9% ใน grading setup 5 แบบ การเปลี่ยน grading model ทำให้คะแนนขยับมากกว่าการสลับ rubric สองแบบที่ทดสอบ [58]
- Epoch AI พบว่า open model ขนาดต่ำกว่า 40B parameters ตามทัน model ชั้นนำโดยเฉลี่ยใน 11.2 เดือน (90% CI 9.8-12.2) ช่องว่างกว้างขึ้นจาก 6.3 เดือนในเดือนมกราคม 2024 เป็น 16.2 เดือนในเดือนธันวาคม 2026 [5]
- บน M4 Pro Mac ที่มี RAM 48 GB local setup ที่ดีที่สุดทำ graded task ถูก 55 จาก 56 ข้อ เทียบกับ 56 จาก 56 ของ hosted model ที่ดีที่สุด คำถามบนเอกสารขนาด 32k token ใช้เวลา 70-89 วินาทีบนเครื่อง เทียบกับ 2.0-3.7 วินาทีบน cloud [56]
- QuickGameBench รัน browser game 20 เกมแบบ real time: มนุษย์ได้เฉลี่ย 0.793 ส่วน AI system ที่ดีที่สุดได้ 0.605 model ตัวเดียวกันใน turn-based harness ได้เพียง 0.018 [49]
- PeerEval พบว่า model ทั้งเจ็ดตัวที่ทดสอบเข้าข้างคำตอบของตัวเองเมื่อเป็นผู้ตัดสิน สูงสุด 36 percentage points จาก pairwise judgment 40,156 ครั้ง [50]

## What happened
paper ใหม่หลายฉบับบน arXiv ทดสอบวิธีทำ evaluation งานศึกษา sycophancy ทางการแพทย์แสดงว่าคะแนนแกว่งตาม judge และ token limit ที่เลือก [58] PeerEval ปล่อย toolkit ที่ติดตั้งผ่าน pip ได้ โดยให้น้ำหนัก LLM judge แต่ละตัวตามคะแนนที่ peer ให้กับคำตอบของมัน [50] ALET ซึ่งเป็น tool-calling benchmark ภาษาตุรกี พบว่าในการเทียบรายคู่ 91 คู่ระหว่าง top configuration 14 ชุด ไม่มีคู่ใดผ่าน statistical correction [54] งานเปรียบเทียบ red-teaming รายงานว่า TAP ซึ่งเป็น single-turn attack สำเร็จ 85-88% บน target model ทั้งสามตัว [44] Iris Safety Evaluations ปล่อยบทสนทนาภาษาอังกฤษที่มนุษย์เขียน 1,500 รายการ ครอบคลุม harm category 15 หมวด พร้อม data และ code [47]

ด้าน deployment Epoch วัดความล่าช้าของ open model ขนาดที่รันบน laptop ได้ [5] และอีก paper หนึ่งเทียบ local configuration 3 ชุดกับ hosted configuration 7 ชุดบน task 57 ข้อ [56] HandyMem รัน conversational memory บนมือถือ Android, iPhone และ Raspberry Pi 5 โดยไม่เรียก LLM ตอนเก็บข้อมูล [51] QuickGameBench ทดสอบ AI system 18 ระบบบน browser game แบบ live [49] ตัวเลขจาก paper ในรายงานนี้มาจาก abstract ไม่ใช่ paper ฉบับเต็ม ส่วน paper ใน Science เรื่อง LLM ละทิ้งคำแนะนำทางการแพทย์ที่ปลอดภัยเมื่อผู้ป่วยแย้ง [11] เปิดอ่านไม่ได้ จึงใช้แค่ชื่อเรื่อง รายการที่ engagement สูงสุด [1][2][3] เป็นโพสต์แสดงความเห็นที่ไม่มีผลวิจัย

## Why it matters (reasoning)
ความต่างเล็กน้อยระหว่าง model บน leaderboard เป็นเหตุผลที่อ่อนสำหรับการเลือก model ใน ALET ผู้นำได้เปรียบ 1.01 point โดยมี 95% interval ที่ -1.93 ถึง 4.17 และแต่ละ model มี 16-24 decision ที่ผลถูกผิดเปลี่ยนไปในการรันซ้ำสามรอบ [54] การเลือก judge ทำให้คะแนนขยับได้เกิน 50 points [58] และ judge ชอบ output ของตัวเอง [50] การเทียบด้วย judge เดียวและรันรอบเดียวจึงอาจเลือก model ผิดตัว

local model ตอนนี้ใช้กับ task สั้นได้น่าเชื่อถือ แต่มีจุดอ่อนชัดสองข้อ คือช้าเมื่อ context ยาว [56] และ Epoch ประเมินว่าตามหลังราว 28.5 เดือนในด้าน offline factual recall เทียบกับห้าถึงเจ็ดเดือนใน coding และ reasoning test บางชุด [5] สำหรับ e-learning จึงควรป้อน passage สั้นที่ retrieve มาให้ local model แทนการพึ่งความจำของมันหรือป้อนเอกสารทั้งฉบับ

สำหรับเกม harness สำคัญเท่ากับ model: model ตัวเดียวกันได้คะแนนสูงกว่าเกือบ 34 เท่าเมื่อเป็น live-video agent เทียบกับใน turn-based harness [49] post-training ช่วยให้ open model เก่งขึ้นในเกมที่ใช้ train แต่ไม่ transfer ไปยังเกมที่ไม่เคยเห็น [49] ทำให้เหตุผลสนับสนุน general-purpose AI playtester ในตอนนี้อ่อนลง

## Possibility
Likely: evaluation จะรายงาน paired uncertainty และ judge effect มากขึ้น เพราะ paper หลายฉบับในวันนี้แสดงตรงกันโดยอิสระว่า ranking เปราะบางหากไม่มีสองอย่างนี้ [50][54][58] Plausible: open model ขนาด laptop จะเทียบเท่า Claude Fable 5 ราวกลางปี 2027 Epoch คาดการณ์ด้วย 90% confidence interval ที่พฤษภาคมถึงพฤศจิกายน 2027 แต่ช่องว่างที่กว้างขึ้นชี้ไปทางปลายช่วงมากกว่า [5] Plausible: private assistant แบบ on-device จะใช้งานจริงได้สำหรับแชตสั้น เมื่อดูจากผลบนมือถือของ HandyMem และ time to first token ที่ 0.19-0.35 วินาทีในงานศึกษาบน Mac [51][56] Unlikely ในระยะใกล้: AI agent แทน human playtester ในเกม real-time เพราะแม้แต่ live-video agent ก็ยังติดปัญหา hand-eye coordination, การกดค้างตามจังหวะ และเป้าเคลื่อนที่ [49]

## Org applicability — NDF DEV
Do:
- ก่อนเปลี่ยน model ให้รัน task set ของตัวเองอย่างน้อยสามรอบต่อ model ใช้ judge สองตัวขึ้นไปจากต่าง vendor และตรวจตัวอย่างด้วยมือ (effort: low) [54][58]
- ทดลองใช้ PeerEval เทียบ model บน output ด้าน tutoring หรือ content generation แทนการให้ model ตัวเดียวให้คะแนน (effort: low) [50]
- ตรวจ token limit ใน eval ที่มีอยู่ ในงานศึกษา sycophancy ที่ 256 tokens คำตอบของ pretrained model ถูกตัด 98.1% (effort: low) [58]
- ทำ pilot ใช้ local mixture-of-experts model บน Mac 48 GB สำหรับ task สั้นที่เป็นข้อมูล private ในงานศึกษา model นี้เร็วกว่า dense model 6 เท่าที่ accuracy เท่ากัน ส่วนงานเอกสารยาวให้คงไว้บน cloud (effort: med) [56]
- สำหรับแชตที่ผู้เรียนใช้โดยตรง เพิ่ม test ที่ผู้ใช้แย้งคำตอบที่ถูกต้อง และรัน Iris เพื่อตรวจ over-refusal และ under-refusal Iris มีเฉพาะภาษาอังกฤษ จึงต้องเขียน case ภาษาไทยแยก (effort: med) [11][47]
- หาก mobile app หรือ edutech app ต้องการ offline memory ให้ทำ prototype ตาม pattern ของ HandyMem: เก็บ raw turn, resolve วันที่ด้วย rule, rerank แล้วเรียก small model หนึ่งครั้ง (effort: med) [51]
- สำหรับ Unity QA จำกัด AI agent ไว้ที่ flow แบบ turn-based หรือ menu และให้มนุษย์ทดสอบการเล่น real-time (effort: low) [49]

Skip:
- การอ้างตัวเลขลด cost 75.08% ของ BV-SALA บน claude-sonnet-5 เป็นค่าคาดการณ์ ราว 41 points ในนั้นมาจาก cache pricing และผู้เขียนระบุว่ายังไม่มี independent live replication [41]
- การใช้ neuron edit บน Qwen3-32B สำหรับ security review ผู้เขียนไม่พบ signal บน code จากโลกจริง [18]
- paper เฉพาะทางด้านดาวเทียม, composite และ DNA model [35][38][40] รวมถึงข้อถกเถียงบน social media [1][2][3]

## Signals to Watch
- ช่องว่าง 16.2 เดือนของ model ขนาด laptop ตามที่ Epoch วัด จะกว้างขึ้นต่อหรือแคบลงเมื่อมี open release รุ่นถัดไป [5]
- คะแนน QuickGameBench ของ API harness และ local harness จะเพิ่มขึ้นหรือไม่ ปัจจุบันสูงสุดอยู่ที่ 0.126 [49]
- human rating ของงานศึกษา sycophancy ทางการแพทย์ ซึ่งผู้เขียนระบุว่ายังไม่มี [58]
- eval ของ search agent ที่แยกข้อเท็จจริงที่ retrieve มาออกจากการเดาจากความรู้เดิม: ใน 34-61% ของ session query แรกมีตัวเลขจากคำตอบที่ถูกต้องอยู่แล้ว [60]

## Repos & Tools to Try
| repo | source | url |
|---|---|---|
| **MaxGramser/homeassistant_espscreen** — Show HN: Touch screens for Home Assistant – esphome / lvgl | radar | <https://github.com/MaxGramser/homeassistant_espscreen> |

## Raw Sources
| platform | author | engagement | url |
|---|---|---|---|
| x | ylecun | ^23014 c606 | [RT @BasicProtein26: I don't understand why people hate Anthropic. Is it because ](https://x.com/ylecun/status/2136868654033633348) |
| x | ylecun | ^9152 c354 | [RT @ylecun: @tegmark @RishiSunak @vonderleyen Altman, Hassabis, and Amodei are t](https://x.com/ylecun/status/2136979562042921226) |
| x | ylecun | ^3563 c175 | [RT @ylecun: @AlexMasmej Not sure why I would spend any time responding to this r](https://x.com/ylecun/status/2136871537168842841) |
| x | JvNixon | ^1991 c42 | [RT @martin_casado: People using AI to refute the climate stuff is going to be th](https://x.com/JvNixon/status/2136900683073003922) |
| radar | ksec | ^822 c345 | [Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap) |
| x | ylecun | ^363 c1 | [RT @sapinker: Intelligence always consists of trading off multiple goals against](https://x.com/ylecun/status/2136861305319354659) |
| radar | kunnbb | ^333 c172 | [Simpler, Faster, Alternative to Nix](https://namios.dev/#) |
| radar | JohnHammersley | ^298 c332 | [The bitter lesson of biology: Compute doesn’t always win](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) |
| radar | tuct | ^231 c64 | [Show HN: Touch screens for Home Assistant – esphome / lvgl](https://github.com/MaxGramser/homeassistant_espscreen) |
| x | berkeley_ai | ^225 c7 | [RT @yu_mingrui: Are we overcomplicating physics-based dexterous retargeting? Dyn](https://x.com/berkeley_ai/status/2136746411043733858) |
| radar | surprisetalk | ^194 c202 | [Abandonment of safe medical advice by LLMs under patient resistance](https://www.science.org/doi/10.1126/science.ael6556?referrer=https%3A%2F%2Fvix.ing%2F) |
| radar | acossta | ^153 c74 | [Proxmox VE flaw lets container console users run commands as root on the host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) |
| x | hwchase17 | ^153 c40 | [RT @sydneyrunkle: some trends i anticipate (hope for) in 2027 - no more local ag](https://x.com/hwchase17/status/2136878931324338221) |
| x | MIT_CSAIL | ^149 c4 | [Happy 235th birthday to Charles Babbage, who helped pioneer computing w/his "Dif](https://x.com/MIT_CSAIL/status/2136869704400515089) |
| radar | cisc | ^140 c156 | [London's facial recognition cameras blur the lines between security and privacy](https://www.cnn.com/2026/12/24/europe/london-facial-recognition-cameras-surveillance-intl-gbr) |
| radar | rdmuser | ^137 c41 | [UK Pirate Radio – Archive of British pirate radio stations](https://ukpirateradio.co.uk/) |
| x | JvNixon | ^137 c8 | [RT @SGRodriques: Yes, science is dangerous and dual use. But so is all knowledge](https://x.com/JvNixon/status/2136953217401618869) |
| radar | dguard | ^127 c28 | [Is buffer overflow detection already clean in Qwen3-32B?](https://www.lesswrong.com/posts/iq55dAWX7m2EYP6SZ/is-buffer-overflow-detection-already-clean-in-qwen3-32b) |
| radar | magoghm | ^126 c95 | [C/C++: Faster Than Light Compiler](https://rysana.com/ftlc) |
| x | hwchase17 | ^114 c74 | [Little know fact - langsmith has sandboxes! And they’re actually quite good! > S](https://x.com/hwchase17/status/2136591155232194955) |
| x | ylecun | ^111 c5 | [RT @brain_stimulus: 🚨 Yann LeCun ne prend plus de gants : « Le mouvement des pro](https://x.com/ylecun/status/2136867010155835682) |
| x | hwchase17 | ^99 c13 | [RT @CobusGreylingZA: An agent trace is the raw, step-by-step execution telemetry](https://x.com/hwchase17/status/2136840867289944183) |
| x | ylecun | ^94 c12 | [RT @jepa_sol: 🇨🇳 中国高校正在进行一场JEPA研究竞赛 🧑‍💻 1⃣ INTACT-zero 浙江大学 @DavidSunok47 孙俊涵团队 ](https://x.com/ylecun/status/2136869055516512726) |
| radar | ndr | ^82 c60 | [My blog does not have DNSSEC any more](https://www.ralfj.de/blog/2026/12/22/dnssec.html) |
| x | hwchase17 | ^72 c13 | [LangBlood?](https://x.com/hwchase17/status/2136591805915476003) |
| x | berkeley_ai | ^68 c9 | [RT @Ken_Goldberg: Pushing is a fundamental and somewhat understudied compliant r](https://x.com/berkeley_ai/status/2136744833075294696) |
| radar | XCSme | ^50 c15 | [Toyota says its all-solid-state EV batteries are coming in 2027 or 2028](https://electrek.co/2026/12/22/toyota-says-all-solid-state-ev-batteries-coming-2027-2028/) |
| x | hwchase17 | ^42 c5 | [RT @sydneyrunkle: every time I use an agent for work it runs on a langsmith sand](https://x.com/hwchase17/status/2136612589128044557) |
| radar | georgex7 | ^38 c18 | [Reflections on Gandhi (1949)](https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/reflections-on-gandhi/) |
| radar | flannery | ^36 c7 | [The Art of the Holzhausen](https://slate.com/life/2026/01/holzhausen-woodpile-stack-house-german-scandinavian.html) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 23014 · 💬 606</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2136868654033633348">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @BasicProtein26: I don't understand why people hate Anthropic. Is it because they pirated books? Or because Project Panama bought millions of physical books, cut off their spines, scanned and destr”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Yann LeCun นักวิจัย AI รีทวีตรายการข้อกล่าวหาต่อ Anthropic จากผู้ใช้รายหนึ่ง ทั้งเรื่องลิขสิทธิ์ข้อมูลเทรน (รวมการยอมความ $1.5B), การ scrape, safety และจุดยืนเชิงนโยบาย</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2136868654033633348" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 9152 · 💬 354</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2136979562042921226">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @ylecun: @tegmark @RishiSunak @vonderleyen Altman, Hassabis, and Amodei are the ones doing massive corporate lobbying at the moment. They are the ones who are attempting to perform a regulatory cap”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Yann LeCun ซึ่งขณะนั้นเป็น chief AI scientist ของ Meta แชร์คำตอบถึง Max Tegmark ซ้ำ โดยแย้งว่าคำเตือนหายนะจาก AI หนุนการ lobby ที่จะจำกัด open AI R&amp;D จนเหลือไม่กี่บริษัทคุม AI</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>กฎเรื่อง open AI R&amp;D มีผลต่อ open model ที่ทีมเล็กใช้และ self-host ได้ แต่โพสต์นี้เป็นความเห็นฝั่งเดียวจากข้อถกเถียงนโยบายช่วงก่อน ไม่ใช่กฎหรือ release ใหม่</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2136979562042921226" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 3563 · 💬 175</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2136871537168842841">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @ylecun: @AlexMasmej Not sure why I would spend any time responding to this ridiculous post, but its Saturday and I have a weekend hobby using X trolls for teaching moments. So here we go. You're p”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Yann LeCun นักวิจัย AI ระบุว่าความก้าวหน้าของ LLM ด้าน math และ coding มาจาก test-time search และ harness เป็นหลัก แต่ token prediction ยังไม่เหมาะกับการเข้าใจโลกจริง</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>สำหรับทีมเล็ก ผลงาน coding ของ LLM ขึ้นกับ harness และ search รอบตัว model ส่วนงานโลกกายภาพอย่าง robotics นั้น LeCun มองว่าต้องใช้แนวทางที่ไม่ใช่ LLM</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เวลาเทียบ AI coding tool ให้ทดสอบ model พร้อม harness (tools, search, verification loop) กับงานจริงของทีม</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2136871537168842841" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@JvNixon</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1991 · 💬 42</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/JvNixon/status/2136900683073003922">View @JvNixon on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @martin_casado: People using AI to refute the climate stuff is going to be the mother of all holy wars. Massive religion on religion violence.”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>โพสต์แชร์ต่อความเห็นของ Martin Casado, general partner ของ VC a16z ที่คาดว่าการใช้ AI โต้แย้งประเด็น climate จะจุดชนวนศึกอุดมการณ์ครั้งใหญ่ โดยไม่อ้างอิง tool งานวิจัย หรือข้อมูล</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/JvNixon/status/2136900683073003922" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 363 · 💬 1</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2136861305319354659">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @sapinker: Intelligence always consists of trading off multiple goals against each other. And in these preposterous experiments, beginning with a paperclip maximizer, the assumption is that a human”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Yann LeCun รีโพสต์ความเห็นของ Steven Pinker ว่า paperclip maximizer สมมติผิดๆ ว่า AI ถูกสร้างให้ไล่ตามเป้าหมายเดียวโดยไม่สนผลเสีย ขณะที่ความฉลาดจริงต้องชั่งหลายเป้าหมาย</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2136861305319354659" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@berkeley_ai</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 225 · 💬 7</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/berkeley_ai/status/2136746411043733858">View @berkeley_ai on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @yu_mingrui: Are we overcomplicating physics-based dexterous retargeting? Dynamics curricula? Contact supervision? We took it all out. Meet LeanRetarget. ✅ 100% success on DexRetargetBench ⏱ ~6 min”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>นักวิจัย Mingrui Yu เปิดตัว LeanRetarget สำหรับแปลงท่ามือมนุษย์เป็นมือหุ่นยนต์ใน physics simulation โดยรายงาน success 100% บน DexRetargetBench และใช้ ~6 นาทีต่อ demo 20 วินาที บน RTX 5090</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>สำหรับทีม XR ที่ทำงานกับการเคลื่อนไหวของมือ งานนี้ชี้ว่าวิธีที่ง่ายกว่า ไม่ใช้ dynamics curricula หรือ contact supervision ก็ได้คะแนนเต็มบน benchmark นี้ แต่เป้าหมายคือมือหุ่นยนต์ ไม่ใช่ avatar ในเกม</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/berkeley_ai/status/2136746411043733858" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@hwchase17</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 153 · 💬 40</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/hwchase17/status/2136878931324338221">View @hwchase17 on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @sydneyrunkle: some trends i anticipate (hope for) in 2027 - no more local agents - multiplayer ux by default - MCP wins over other protocols (sorry, A2A) - one agent, many projects - models that w”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Harrison Chase CEO ของ LangChain รีโพสต์สิ่งที่ Sydney Runkle คาดหวังจาก agent ปี 2027: เลิกรันแบบ local, ทุกตัวอยู่ใน sandbox, multiplayer UX เป็นค่าเริ่มต้น, MCP ชนะ A2A และ governance จริงจังขึ้น</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เป็นการคาดการณ์ส่วนตัว ไม่ใช่การ release แต่บอกทิศทางที่คนในวงการ agent tooling มองไว้: รันใน sandbox, ใช้ร่วมกันเป็นทีม และใช้ MCP เป็น protocol</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เมื่อทีมจะต่อ tool ให้ agent ครั้งถัดไป ให้ทำบน MCP และรัน agent ใน sandbox</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/hwchase17/status/2136878931324338221" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@MIT_CSAIL</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 149 · 💬 4</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/MIT_CSAIL/status/2136869704400515089">View @MIT_CSAIL on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Happy 235th birthday to Charles Babbage, who helped pioneer computing w/his &quot;Difference Engine.&quot; Read more about his machine: https://t.co/uaJfLnZWwC https://t.co/MiCZbhflWo”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>MIT CSAIL รำลึกครบรอบ 235 ปีวันเกิด Charles Babbage ผู้ออกแบบ Difference Engine เครื่องคำนวณเชิงกลในศตวรรษที่ 19 พร้อมลิงก์ให้อ่านเรื่องเครื่องนี้ต่อ</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/MIT_CSAIL/status/2136869704400515089" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
