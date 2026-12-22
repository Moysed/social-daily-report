---
type: social-topic-report
date: '2026-12-22'
topic: ai-research
lang: th
pair: ai-research.en.md
generated_at: '2026-12-22T15:19:20+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- radar
- rss
- x
regions:
- global
post_count: 45
salience: 0.68
sentiment: mixed
confidence: 0.55
tags:
- model-evaluation
- open-weight-models
- coding-benchmarks
- model-pruning
- ai-security
- arxiv
thumbnail: https://pbs.twimg.com/amplify_video_thumb/2135071395302313985/img/wpWdCyW_CPfUH1U5.jpg
translated_by: claude-sonnet-4-6
---

# AI Research — 2026-12-22

## สรุปย่อ
- มีรายงานว่า Kimi K3.2 Flash (Max) เป็น open-weight model อันดับ 1 ตัวใหม่ใน Code Arena: WebDev นำ open-weight model อันดับ 2 อยู่ 70 คะแนน และอยู่อันดับ 5 ของตารางรวม โดยมี median cost ต่อ task ที่ $0.30 [4]
- Artificial Analysis ให้คะแนน Kimi K3.2 Flash ที่ 43 บน Intelligence Index เท่ากับ Kimi K3.1 Pro ของ Moonshot เอง [5]
- Anthropic ปล่อย Opus 5.6 และ Sonnet 5.6 (1,326 ความเห็น) [6] นักพัฒนารายหนึ่งรายงานว่า Claude ไม่ยอมทำ XSS audit เว็บของเขาเองจนจบหากไม่มี 'Defense Access' [7] และชื่อโพสต์ของ Simon Willison ก็ตั้งคำถามด้วยว่า Anthropic จะยอมให้ model ทำงานให้ผู้ใช้หรือไม่ [11]
- โพสต์ที่ Yann LeCun แชร์อ้างว่าตัด MoE neurons ออกจาก Qwen model ขนาด 35B ได้ราว 97% โดยไม่ต้อง retrain เลย แต่ข้อความถูกตัดก่อนถึงตัวเลขว่า accuracy เหลือเท่าไร [1]
- DeskEval-Slides ซึ่งเป็น benchmark ใหม่บน arXiv มุ่งวัด AI presentation generation ด้วยการประเมินแบบละเอียดที่อิงงาน production เป็น paper ที่ใกล้กับงานคอนเทนต์ e-learning มากที่สุดในรายการ [30]

## สิ่งที่เกิดขึ้น
Moonshot ปล่อย Kimi K3.2 Flash [9] โดย Arena จัดให้รุ่น Max เป็นอันดับ 1 ในกลุ่ม open-weight ของ Code Arena: WebDev และอันดับ 5 ของตารางรวม ที่ median $0.30 ต่อ task [4] ส่วน Artificial Analysis ให้ 43 บน Intelligence Index เท่ากับ Kimi K3.1 Pro [5] ด้าน Anthropic ปล่อย Opus 5.6 และ Sonnet 5.6 [6] การพูดคุยช่วงแรกมีทั้งเสียงบ่นเรื่อง XSS audit ที่ถูกบล็อก [7] และโพสต์ของ Simon Willison ที่ชื่อเรื่องตั้งคำถามเรื่องข้อจำกัดการเข้าถึง [11]

ฝั่งงานวิจัย โพสต์ที่แชร์กันแพร่หลายอ้างว่า Qwen MoE model ขนาด 35B ตัด MoE neurons ออกได้ราว 97% โดยไม่ต้อง retrain และเสนอว่าเป็นหลักฐานของ 'reasoning core' ขนาดเล็กที่ล้อมด้วยความรู้จากการจดจำ [1] รายการใหม่บน arXiv ได้แก่ DeskEval-Slides สำหรับ presentation generation [30], framework ด้านต้นทุนและการ rollout สำหรับ enterprise agents ที่เปรียบเทียบระบบหรือแนวทางที่พัฒนาแยกกัน 12 รายการ (abstract ถูกตัด) [38] และ RIPPLE ว่าด้วยการให้ language agent ปรับปรุง weights ของตัวเองแบบ unsupervised [42] ส่วน thread ของ Dawn Song ชี้ว่าทุกวันนี้การปล่อย patch แทบเท่ากับปล่อย exploit โดยยกกรณี PHP2Shell [21]

## ทำไมจึงสำคัญ (การวิเคราะห์)
ผลของ Kimi มีน้ำหนักเพราะผู้ประเมินสองรายชี้ไปทางเดียวกัน คือ arena ด้าน web development [4] และ composite index [5] การที่ model ระดับ Flash ทำได้เท่ารุ่น Pro ก่อนหน้าของผู้พัฒนารายเดียวกัน [5] บ่งว่างาน web coding ทั่วไปอาจไม่ต้องใช้ model ที่แพงที่สุด แต่มีข้อจำกัดชัดเจน: อันดับใน arena โดยทั่วไปสะท้อนความชอบต่อผลงานจาก task สั้น ๆ ไม่ได้วัด maintainability หรือประสิทธิภาพใน codebase ที่มีอยู่เดิม และ median $0.30 ไม่ได้บอกอะไรเกี่ยวกับกรณีที่แพงผิดปกติ [4]

ประเด็น Claude 5.6 แสดงให้เห็นว่าคะแนนความสามารถมองข้ามตัวแปรที่สำคัญในทางปฏิบัติ คือ model จะยอมทำ task จนจบหรือไม่ หากงาน security ที่ชอบธรรมอาจถูกปฏิเสธหรือถูกจำกัดสิทธิ์ [7][11] อัตราการปฏิเสธก็ควรเป็นเกณฑ์เลือก model ควบคู่กับคุณภาพและต้นทุน หลักฐานมีเพียงรายงานจากผู้ใช้หนึ่งรายกับชื่อโพสต์หนึ่งชิ้น จึงยังสรุปไม่ได้ว่าเกิดบ่อยแค่ไหน ประเด็นนี้มีน้ำหนักขึ้นเมื่อดูคู่กับ [21] เพราะการพัฒนา exploit ที่เร็วขึ้นหลังออก patch ทำให้ทีมมีเวลา audit และอัปเดตน้อยลง

คำอ้างเรื่อง Qwen pruning หากเป็นจริงจะสำคัญต่อ local และ on-device inference ซึ่งมี memory เป็นข้อจำกัดหลัก แต่ข้อความที่มีไม่ได้แสดงว่า task ไหนยังทำได้ ความรู้ส่วนไหนหายไป หรือการใช้ memory จริงลดลงหรือไม่ [1] จึงเป็นเพียงเบาะแสงานวิจัย ยังไม่ใช่ทางเลือกสำหรับ deploy

## ความเป็นไปได้
น่าจะเกิด: หลายทีมทดลอง Kimi K3.2 Flash กับงาน web coding มากขึ้น จากอันดับในกลุ่ม open-weight และต้นทุนต่อ task ที่ระบุ [4][5] อาจเกิด: ระดับสิทธิ์เข้าถึงสำหรับงาน security กลายเป็นเรื่องปกติที่ต้องพิจารณาตอนเลือก model อิงจากรายงาน 'Defense Access' [7] และมุมมองของ Willison [11] หลักฐานยังบาง อาจเกิด: MoE pruning แบบหนักนำไปสู่ model ขนาดเล็กเฉพาะงานที่พึ่ง retrieval สำหรับข้อเท็จจริง หากมีการทำซ้ำคำอ้างเรื่อง 'reasoning core' ได้ [1] ไม่น่าเกิดในระยะใกล้: model ที่ถูก prune 97% เข้ามาแทน model เต็มในงาน production ทั่วไป เพราะตัวคำอ้างเองก็บ่งว่าความรู้ที่จดจำไว้ถูกตัดออกเกือบหมด [1]

## การนำไปใช้ในองค์กร — NDF DEV
1) รัน Kimi K3.2 Flash เทียบกับ coding model ที่ใช้อยู่ บน ticket จริง 10-15 รายการจากโปรเจกต์เว็บ บันทึก acceptance rate, เวลาแก้งานซ้ำ และต้นทุนทั้ง median และ worst-case แรงที่ใช้: กลาง [4][5]
2) ก่อนย้ายไป Opus 5.6 หรือ Sonnet 5.6 ให้รัน prompt เดิมพร้อม security-review task ที่ได้รับอนุญาตแล้วสองสามรายการ และบันทึกการปฏิเสธ เตรียม model สำรองหรือ scanner ทั่วไปไว้สำหรับ audit แรงที่ใช้: ต่ำ [6][7][11]
3) ย่นระยะเวลาลง patch ของเว็บ PHP และ dependencies ที่เปิดสู่อินเทอร์เน็ต และตรวจว่ามีเว็บลูกค้ารายใดเสี่ยงต่อ PHP2Shell หรือไม่ แรงที่ใช้: ต่ำถึงกลาง [21]
4) หากใช้ AI สร้าง slide หรือ course deck ให้อ่าน DeskEval-Slides แล้วนำเกณฑ์มาทำ checklist สำหรับ review ภายใน โดยตรวจก่อนว่ามีการเผยแพร่ code และ data หรือไม่ แรงที่ใช้: ต่ำ [30]
5) สำหรับงาน on-device หรือ local model ให้อ่านต้นฉบับเรื่อง Qwen pruning ฉบับเต็ม แต่ยังไม่ควรวางแผน product บนสิ่งนี้จนกว่าจะยืนยันผลด้าน accuracy และ memory ได้ แรงที่ใช้: ต่ำ [1]
ข้ามได้: RIPPLE [42] และ world model แบบ point-trajectory [39] ซึ่งยังอยู่ขั้นวิจัยและรายการเหล่านี้ไม่มีหลักฐานการนำไปใช้จริง; Diana [40] เว้นแต่มีการ fine-tune บนข้อมูลส่วนตัว; และรายการด้านการแพทย์ วัสดุศาสตร์ ฮาร์ดแวร์ และนโยบาย [14][18][28][13][12]

## สัญญาณที่ต้องจับตา
- Kimi K3.2 Flash จะรักษาอันดับใน WebDev และ median cost ที่ $0.30 ได้หรือไม่ เมื่อมีคะแนนโหวตและ task สะสมมากขึ้น [4]
- การทำซ้ำโดยอิสระของคำอ้างเรื่อง MoE pruning 97% พร้อม accuracy ราย task และการใช้ memory ที่วัดจริง [1]
- เอกสารที่ชัดเจนจาก Anthropic ว่าใครมีสิทธิ์ได้ 'Defense Access' และครอบคลุม task ใดบ้าง [7]
- การเผยแพร่ code และ data ของ DeskEval-Slides ซึ่งจะชี้ขาดว่าใช้เป็น test suite ภายในได้หรือไม่ [30]

## แหล่งข้อมูลดิบ
| platform | author | engagement | url |
|---|---|---|---|
| x | ylecun | ^8298 c287 | [RT @shonuudle: What if big AI models are mostly a giant memorized encyclopedia w](https://x.com/ylecun/status/2135375399425048885) |
| x | airesearchtools | ^5525 c711 | [RT @_mohansolo: Launching the Antigravity mobile app on both Android and iOS tod](https://x.com/airesearchtools/status/2135279110435782937) |
| radar | ubutler | ^2497 c697 | ["I can't give you that tokenizer"](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) |
| x | airesearch12 | ^1420 c77 | [RT @arena: Kimi K3.2 Flash (Max) by @Kimi_Moonshot will be the new #1 open-weigh](https://x.com/airesearch12/status/2135283300881010992) |
| x | airesearch12 | ^1397 c77 | [RT @ArtificialAnlys: Kimi K3.2 Flash matches Kimi K3.1 Pro’s score of 43 on the ](https://x.com/airesearch12/status/2135283540799492172) |
| radar | _hmj | ^1241 c1326 | [Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) |
| radar | hoodied | ^1202 c336 | [Claude won't finish an XSS audit on my own website without “Defense Access”](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) |
| radar | 0xbadcafebee | ^953 c463 | [DeepSeek prices may be causing Anthropic to influence government regulations](https://mutable.cc/blog/deepseek-is-crushing-anthropic/) |
| radar | tocariimaa | ^776 c146 | [Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash) |
| x | ylecun | ^613 c79 | [RT @rohanpaul_ai: Yann LeCun: human-level AI is still a few conceptual breakthro](https://x.com/ylecun/status/2135367796766781855) |
| radar | acossta | ^603 c96 | [Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you](https://simonwillison.net/2026/Dec/21/claude-5-6/) |
| x | ylecun | ^224 c4 | [RT @pentagoniac: As cofounder and chief architect of Project Tapestry, which at ](https://x.com/ylecun/status/2135177129834791274) |
| radar | n03dic0de3 | ^187 c93 | [Bosch launches official heat pump APIs for local and remote access](https://developer.bosch-homecomfortgroup.com/) |
| radar | thelastgallon | ^176 c43 | [A simple shot shows promise to reverse osteoarthritis within weeks](https://www.colorado.edu/today/2026/04/06/simple-shot-shows-promise-reverse-osteoarthritis-within-weeks) |
| radar | jgoyvaerts | ^144 c75 | [Linux on Apple Silicon M1-M6](https://aurorasilicon.org/) |
| x | berkeley_ai | ^127 c3 | [RT @talking_kim: Robots don’t need to sense like us. Beyond hearing sound, what ](https://x.com/berkeley_ai/status/2135246023199224130) |
| x | berkeley_ai | ^101 c2 | [RT @serinachang5: Excited to share that our lab has three papers accepted to #IC](https://x.com/berkeley_ai/status/2135248774406824374) |
| radar | Topfi | ^93 c11 | [Endometriosis: A Cancer-Like Phenomenon](https://www.intechopen.com/chapters/1241764) |
| x | ylecun | ^80 c1 | [@SenSchumer @SenWarren @SenAdamSchiff @SenatorCantwell https://t.co/Z5Wln7aTKf](https://x.com/ylecun/status/2135177192946422154) |
| x | berkeley_ai | ^78 c4 | [RT @yuezhouhu: Today we are releasing brickcad, an open-source LEGO CAD for agen](https://x.com/berkeley_ai/status/2135247605886288130) |
| x | berkeley_ai | ^54 c7 | [RT @dawnsongtweets: 1/3 🚨The release of a patch is now effectively the release o](https://x.com/berkeley_ai/status/2135248545695625480) |
| x | hwchase17 | ^28 c2 | [RT @Hrushikeshhhh: https://t.co/bHlnNO0bJg](https://x.com/hwchase17/status/2135366180131188939) |
| x | hwchase17 | ^26 c1 | [RT @CobusGreylingZA: raven-1: Trajectory Models, a New Model Class for Analysing](https://x.com/hwchase17/status/2135365511366291816) |
| x | hwchase17 | ^25 c10 | [Agent lake and Raven-1 A pairing better than pb&j](https://x.com/hwchase17/status/2135370396895715704) |
| x | PyTorch | ^23 c2 | [A new model puts new demands on frameworks, compilers, kernels, inference engine](https://x.com/PyTorch/status/2135284255076835534) |
| x | berkeley_ai | ^21 c0 | [RT @Ishan__Gaur: Join us in SF this Spring! So excited to be co-organizing with ](https://x.com/berkeley_ai/status/2135246646707712366) |
| x | berkeley_ai | ^20 c1 | [RT @2plus2make5: New paper: SAEarth! We create interpretable earth embeddings: v](https://x.com/berkeley_ai/status/2135244238753595506) |
| rss | Hengwei Luan, Ying Li, Hengtong Bu | ^0 c0 | [AI-resistance of materials science: the ch\^ateau fort in the AI era arXiv:2612.](https://arxiv.org/abs/2612.31364) |
| rss | Qichuan Yin, Linwei Xin | ^0 c0 | [Better Reviews, Busier Area Chairs: Why a Little Human Judgment Matters in AI-As](https://arxiv.org/abs/2612.31382) |
| rss | Jiaxin Hong, Jian Hu, Kehan Wang, Yanpei Guo, Xinhao Zhong, Qianyu Li, Mengxuan Wu, Chonghua Liao, Hao Tan, Yinsong Liu, Yunfei Wu, Ziheng Qin, Yuhang Jiang, Xuanlei Zhao, Haiyang Guo, Wanbo Zhang, Zichang Tan, Mingjia Shi, Jason Li, Zheng Zhu, Shangchen Zhou, Kaijing Chen, Mingcai Jiang, Xiao Xiao, Weijie Chen, Zihan Xu, Ke Li, Yongxiang Hua, Zhixiang Wei, Xin Li, Xing Sun, Junyuan Hong, Yixiao Chen, Qiang Lin, Huazhe Xu, Atlas Wang, Haoyu Cao, Ruicheng Feng, Kai Wang | ^0 c0 | [DeskEval-Slides: A Production-Aligned, Fine-Grained Benchmark for AI Presentatio](https://arxiv.org/abs/2612.31455) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 8298 · 💬 287</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2135375399425048885">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @shonuudle: What if big AI models are mostly a giant memorized encyclopedia wrapped around a tiny &quot;reasoning core&quot;? We carved out ~97% of the MoE neurons from a 35B Qwen model (with zero retraining”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>thread ของ @shonuudle ที่ Yann LeCun repost รายงานว่าตัด MoE neurons ของ Qwen 35B ออกราว 97% โดยไม่ retrain และคัดเก็บตัวที่พบว่าช่วยในการ reasoning</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>การ prune โมเดลมีผลต่อต้นทุนการรัน LLM บนเครื่องของทีมเอง แต่โพสต์แรกจากทั้งหมด 6 โพสต์นี้ยังไม่ให้ผลด้าน accuracy หรือความเร็ว</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2135375399425048885" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@airesearchtools</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 5525 · 💬 711</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/airesearchtools/status/2135279110435782937">View @airesearchtools on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @_mohansolo: Launching the Antigravity mobile app on both Android and iOS today. It's been a pleasure to use for both managing remote agents and remote control. We know you've been waiting so pleas”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Varun Mohan ประกาศว่า Antigravity แพลตฟอร์ม agentic coding ของ Google มีแอปบน Android และ iOS แล้ว ใช้จัดการ remote agents และควบคุมจากระยะไกลได้</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมเล็กตรวจสอบและสั่งงาน coding agents จากมือถือได้ งานที่รันนานจึงไม่ต้องรอให้มีคนกลับมาที่โต๊ะ</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ให้ developer หนึ่งคนลองใช้แอปกับ remote agent บน repo ที่ไม่มีข้อมูลอ่อนไหว และตรวจสอบ permissions กับการเข้าถึง code ก่อนใช้ในวงกว้าง</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/airesearchtools/status/2135279110435782937" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@airesearch12</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1420 · 💬 77</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/airesearch12/status/2135283300881010992">View @airesearch12 on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @arena: Kimi K3.2 Flash (Max) by @Kimi_Moonshot will be the new #1 open-weight model in the Code Arena: WebDev by +70 pts from the #2. Overall, it is #5! At a median cost of $0.30 per task, Kimi K3”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Arena รายงานว่า Kimi K3.2 Flash (Max) ของ Moonshot จะขึ้นอันดับ 1 กลุ่ม open-weight ใน Code Arena: WebDev นำอันดับ 2 อยู่ 70 คะแนน และเป็นอันดับ 5 รวม ค่าใช้จ่าย median $0.30 ต่อ task</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>Arena ระบุว่าผลงานเทียบเท่า GPT-6.2 Astra (Max) แต่ต้นทุนต่อ task ต่ำกว่า 94.5% สำคัญกับทีมเล็กที่จ่ายค่า AI coding ทั้งงาน web และเกม (หมวด Gaming อันดับ 5)</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลองให้ Kimi K3.2 Flash กับ model ที่ทีมใช้อยู่ทำ coding task จริงด้าน web และเกมสัก 2-3 งาน แล้วเทียบคุณภาพกับต้นทุนต่อ task</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/airesearch12/status/2135283300881010992" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@airesearch12</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 1397 · 💬 77</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/airesearch12/status/2135283540799492172">View @airesearch12 on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @ArtificialAnlys: Kimi K3.2 Flash matches Kimi K3.1 Pro’s score of 43 on the Artificial Analysis Intelligence Index @Kimi_Moonshot 's Kimi K3.2 Flash is similar in Intelligence level as MiniMax-M4 ”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Artificial Analysis ให้ Kimi K3.2 Flash ของ Moonshot ได้ 43 คะแนนใน Intelligence Index เท่ากับ Kimi K3.1 Pro แต่ใช้ output 277K tokens ต่อ task หรือ 3.4 เท่าของรุ่น Pro</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ชื่อรุ่น Flash ไม่ได้แปลว่าใช้ tokens น้อย: output ที่เยอะอาจเพิ่มทั้งค่าใช้จ่ายและเวลารอในงาน agent หรือ coding แม้คะแนน benchmark จะเท่ารุ่น Pro</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เวลาทีมเปรียบเทียบ model ให้บันทึก output tokens, ค่าใช้จ่าย และเวลาต่อ task จากงานตัวอย่างของทีมเอง ควบคู่กับคะแนน benchmark</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/airesearch12/status/2135283540799492172" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 613 · 💬 79</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2135367796766781855">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @rohanpaul_ai: Yann LeCun: human-level AI is still a few conceptual breakthroughs away, and Silicon Valley has a financial reason to say otherwise. &quot;There is no question that machines will eventual”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Yann LeCun อดีต Chief AI Scientist ของ Meta ระบุว่า human-level AI ยังต้องมี conceptual breakthrough อีกหลายอย่าง จะไม่มาภายใน 5 ปี และ Silicon Valley อ้างต่างออกไปเพราะแรงจูงใจเรื่อง IPO</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>มุมมองเรื่อง timeline จากนักวิจัย AI ระดับแนวหน้า เป็นเหตุผลให้ทีมเล็กวางแผนจากสิ่งที่ model ทำได้จริงตอนนี้ ไม่ใช่จากคำสัญญาเรื่อง human-level AI</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เวลาวางแผน AI feature ให้ทีมกำหนด scope ตามความสามารถของ model ปัจจุบันที่ทดสอบยืนยันได้</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2135367796766781855" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@ylecun</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 224 · 💬 4</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/ylecun/status/2135177129834791274">View @ylecun on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @pentagoniac: As cofounder and chief architect of Project Tapestry, which at its core is about the democratization of intelligence, I strongly endorse this message from @ylecun. @SenWarren and @Sen”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Yann LeCun รีโพสต์ข้อความของ cofounder แห่ง Project Tapestry ที่สนับสนุนจุดยืนของ LeCun และเรียกร้องให้ ส.ว. Warren กับ Schumer จัดการฝ่ายที่ต่อต้าน &quot;intelligence democracy&quot;</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/ylecun/status/2135177129834791274" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@berkeley_ai</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 127 · 💬 3</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/berkeley_ai/status/2135246023199224130">View @berkeley_ai on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @talking_kim: Robots don’t need to sense like us. Beyond hearing sound, what if they could “see” sound? Introducing Acoustic-Video Robot Perception: it reveals evolving contact remotely, like a cam”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Berkeley AI รีโพสต์งานวิจัย Acoustic-Video Robot Perception ของ @talking_kim ที่แปลงเสียงขณะหุ่นยนต์จับหรือขยับวัตถุ ให้เป็นภาพการสัมผัสที่เปลี่ยนไปแบบกล้อง โดยรับรู้จากระยะไกล</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>แสดงแนวคิดใช้เสียงตรวจจับการสัมผัสจากระยะไกล ซึ่งเกี่ยวกับทีมที่ตาม XR interaction และ physical AI แต่โพสต์ไม่ได้ให้ผลทดสอบ, code หรือ release</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/berkeley_ai/status/2135246023199224130" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@berkeley_ai</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 101 · 💬 2</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/berkeley_ai/status/2135248774406824374">View @berkeley_ai on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @serinachang5: Excited to share that our lab has three papers accepted to #ICLR2027! 🎉 Two papers led by @JosephJSSuh - 1) quantifying the utility of user simulators based on how well LLM assistant”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Lab ของ Serina Chang (แชร์โดย @berkeley_ai) มี 3 papers เข้า ICLR 2027 โดยหนึ่งงานวัด user simulator จากผลของ LLM assistant เมื่อใช้กับคนจริง อีกงานพบลักษณะที่คงอยู่ใน human-AI datasets</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>Simulated user มีประโยชน์เมื่อ assistant ที่ train ด้วยใช้กับคนจริงได้ดี ประเด็นนี้สำคัญกับทีมที่ใช้บทสนทนาจาก AI เพื่อสร้างหรือทดสอบ chat feature</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เมื่อทดสอบ chat หรือ tutoring feature ด้วย AI-simulated users ทีมควรทดสอบกับผู้ใช้จริงกลุ่มเล็กด้วยก่อนเชื่อผล</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/berkeley_ai/status/2135248774406824374" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
