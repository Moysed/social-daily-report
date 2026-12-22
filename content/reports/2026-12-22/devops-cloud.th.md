---
type: social-topic-report
date: '2026-12-22'
topic: devops-cloud
lang: th
pair: devops-cloud.en.md
generated_at: '2026-12-22T15:24:45+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- lobsters
- x
regions:
- global
post_count: 31
salience: 0.35
sentiment: neutral
confidence: 0.55
tags:
- cloudflare
- rate-limiting
- kubernetes
- cve
- cost-observability
- opentofu
thumbnail: https://pbs.twimg.com/media/HaGdh85WkAA1-dZ.png
translated_by: claude-sonnet-4-6
---

# DevOps & Cloud — 2026-12-22

## TL;DR
- Cloudflare อธิบายระบบ global rate limiting ใหม่ที่ซิงก์ตัวนับทั่ว edge network ด้วย tiered, push-based replication ออกแบบมารับมือการโจมตี origin server จากแหล่งที่กระจายตัวสูง [1]
- มีการประกาศ CVE 4 รายการของ cluster-api-provider-azure (CAPZ) ทั้งหมดเกี่ยวกับ AzureClusterIdentity: CVE-2026-150035, CVE-2026-153059, CVE-2026-153060 และ CVE-2026-153061 [6][7][8][9]
- AWS เปิด preview การดูต้นทุน agent ใน Bedrock AgentCore Observability พร้อมติดตามค่าใช้จ่ายทุก step และแจ้งเตือนการใช้จ่าย [11]
- DNSimple เผยแพร่บทเรียนจากการย้ายจาก HCP Terraform ไป OpenTofu [10]
- ชุดข้อมูลนี้ไม่มีข่าว Supabase, Postgres หรือ CI/CD ส่วนโพสต์ของ Vercel สองรายการเป็นสรุปงาน design และประกาศ sponsorship [2][3]

## สิ่งที่เกิดขึ้น
Cloudflare ประกาศ global rate limiting ที่ปกป้อง origin จากการโจมตีแบบกระจายตัวสูง และอธิบาย tiered, push-based replication ที่ใช้ซิงก์ตัวนับทั่ว edge [1] บัญชี Kubernetes โพสต์ช่องโหว่ CAPZ 4 รายการ: allowedNamespaces ไม่ถูกบังคับใช้นอก controller สองตัว [6], อ่านไฟล์ใดก็ได้จาก controller pod ผ่าน spec.certPath [7], ยืนยันตัวตนเป็น managed identity อื่น [8] และใช้ Azure credentials จาก namespace อื่น [9] นอกจากนี้ Kubernetes v1.38 ยังปรับ kubectl user preferences (kuberc) เป็น stable [14]

AWS เปิด preview การติดตามต้นทุนราย step และการแจ้งเตือนค่าใช้จ่ายของ agent ใน Bedrock AgentCore Observability [11] DNSimple เขียนเล่าการย้ายจาก HCP Terraform ไป OpenTofu [10] Fly.io โปรโมตการแข่งขันสร้างผลงานช่วงวันหยุด [5] และ Raycast extension สำหรับจัดการ Fly apps [17] รายการที่เหลือส่วนใหญ่เป็นการตลาดของ AWS หรือการตอบกลับบน social

## ทำไมถึงสำคัญ (บทวิเคราะห์)
ข่าว Cloudflare เป็นเรื่องเดียวที่กระทบเป้าหมายด้าน reliability และต้นทุนของสตูดิโอโดยตรง หากตัวนับ rate limit แยกเก็บตามแต่ละ location การโจมตีที่กระจายหลาย location อาจอยู่ต่ำกว่าเกณฑ์ของทุกจุด ขณะที่ origin รับโหลดรวมทั้งหมด การซิงก์ตัวนับช่วยปิดช่องว่างนี้ [1] สำหรับ app บน hosting ที่คิดเงินตามการใช้งาน การบล็อก traffic ก่อนถึง origin อาจช่วยลด function call และ database query ที่ถูกคิดเงินด้วย ผลด้านต้นทุนนี้เป็นการอนุมาน ไม่ใช่ข้ออ้างในข่าว และข้อความที่ได้มาไม่ระบุว่าใช้ได้ใน plan ใด ราคา หรือ delay ในการซิงก์

CVE ของ CAPZ ทั้ง 4 รายการมีประเด็นร่วมกันคือการแยกขอบเขตรอบ identity object ที่ใช้ร่วมกันยังอ่อน ซึ่งสำคัญที่สุดบน management cluster แบบ multi-tenant [6][7][8][9] ช่องโหว่เหล่านี้ไม่กระทบ stack ที่ใช้ Vercel และ Supabase เว้นแต่โปรเจกต์ลูกค้าจะรัน CAPZ ส่วน preview ของ AWS สะท้อนปัญหาในทางปฏิบัติ: คุมค่าใช้จ่าย agent ได้ยากเมื่อเห็นแค่ยอดรวม การแยกต้นทุนราย step และการแจ้งเตือนจึงมีประโยชน์ไม่ว่าจะใช้ provider ใด

## ความเป็นไปได้
น่าจะเกิด: ทีมที่รัน CAPZ ต้องตรวจสอบการใช้ AzureClusterIdentity และติดตั้ง fix จาก vendor เพราะมีช่องโหว่ที่เกี่ยวข้องกัน 4 รายการเปิดเผยในเวลาใกล้กัน [6][7][8][9] เป็นไปได้: จะพบปัญหา identity ของ CAPZ เพิ่ม เพราะการเปิดเผยเป็นกลุ่มมักมาจากการ review แบบเจาะจง แต่ข่าวเหล่านี้ไม่ได้ยืนยัน เป็นไปได้: การติดตามต้นทุนราย step จะกลายเป็นสิ่งที่ผู้ใช้คาดหวังจาก agent platform แต่ฟีเจอร์ preview เดียวยังเป็นหลักฐานที่บาง [11] ไม่น่าเกิด: ไม่มีอะไรในชุดนี้บังคับให้ต้องแก้ production setup ที่ใช้ Next.js และ Supabase ในระยะใกล้ เพราะไม่มีข่าว breaking change, outage หรือการเปลี่ยนราคาของ Vercel หรือ Supabase

## การนำไปใช้ในองค์กร — NDF DEV
ควรทำ:
- อ่านโพสต์ของ Cloudflare และยืนยัน plan ที่ใช้ได้ ราคา และขอบเขตของตัวนับก่อนพึ่งพา หากมี production app อยู่หลัง Cloudflare แล้ว ให้ทดสอบ rule กับ login, OTP และ API route อื่นที่มีต้นทุนสูงใน zone ที่ไม่ใช่ production ก่อน (effort: low ถึง med) [1]
- สอบถามว่า infrastructure ของลูกค้ารายใดใช้ cluster-api-provider-azure หรือไม่ ถ้าใช้ ให้ตรวจ advisory ทั้ง 4 เรื่อง version ที่ได้รับผลกระทบและ fix ถ้าไม่ใช้ ให้ปิดประเด็น (effort: low) [6][7][8][9]
- สำหรับ AI feature ที่อยู่บน production ให้ log ต้นทุน model ราย step และตั้งการแจ้งเตือนค่าใช้จ่าย เป็นการนำแนวคิดจาก preview ของ AWS มาใช้โดยไม่ต้องรับ Bedrock (effort: med) [11]
- อ่านบทความของ DNSimple เฉพาะกรณีที่สตูดิโอจัดการ infrastructure ด้วย Terraform หรือ HCP Terraform (effort: low) [10]

ข้ามได้: สรุปงาน design และโพสต์ sponsorship ของ Vercel [2][3], การแข่งขันและ Raycast extension ของ Fly.io เว้นแต่ทีมใช้ Fly [5][17], kuberc เว้นแต่ทีมใช้ kubectl [14] และการตลาดของ AWS Quick กับ re:Invent [12][13][15]

## สัญญาณที่ต้องจับตา
- Plan ที่ใช้ได้ ราคา และ delay ในการซิงก์ตัวนับของ global rate limiting จาก Cloudflare ซึ่งไม่มีในข้อความที่ได้มา [1]
- Version ที่ patch แล้วและระดับความรุนแรงของ CVE ทั้ง 4 ของ CAPZ เกี่ยวข้องเฉพาะกรณีลูกค้ารัน Azure cluster ผ่าน Cluster API [6][7][8][9]
- การดูต้นทุนใน AgentCore จะออกจาก preview หรือไม่ และด้วยเงื่อนไขใด [11]

## แหล่งข้อมูลดิบ
| platform | author | engagement | url |
|---|---|---|---|
| x | Cloudflare | ^679 c30 | [Cloudflare's new global rate limiting protects origin servers from highly distri](https://x.com/Cloudflare/status/2135013684472594880) |
| x | vercel | ^459 c20 | [Vercel's year in design, 2026. https://t.co/23xu47BqLV](https://x.com/vercel/status/2135162131888611345) |
| x | vercel | ^157 c5 | [Vercel is supporting four people who started early, broke records, and still shi](https://x.com/vercel/status/2135097362888446189) |
| x | awscloud | ^96 c15 | [Your SaaS works for today's customers. But...](https://x.com/awscloud/status/2134947232751206503) |
| x | flydotio | ^80 c6 | [It's beginning to look a lot like Hackmas! Build something on a Fly sprite using](https://x.com/flydotio/status/2135116548595437680) |
| x | kubernetesio | ^49 c3 | [CVE-2026-150035: cluster-api-provider-azure: AzureClusterIdentity allowedNamespa](https://x.com/kubernetesio/status/2135014606976274480) |
| x | kubernetesio | ^34 c1 | [CVE-2026-153059: cluster-api-provider-azure: AzureClusterIdentity spec.certPath ](https://x.com/kubernetesio/status/2135076102913581171) |
| x | kubernetesio | ^32 c5 | [CVE-2026-153061: cluster-api-provider-azure: AzureClusterIdentity userAssignedId](https://x.com/kubernetesio/status/2135209654913294834) |
| x | kubernetesio | ^28 c3 | [CVE-2026-153060: cluster-api-provider-azure: AzureClusterIdentity spec.clientSec](https://x.com/kubernetesio/status/2135120133458743509) |
| lobsters | caius | ^22 c6 | [Migrating from HCP Terraform to OpenTofu: What We Learned](https://blog.dnsimple.com/2026/12/hcp-terraform-to-opentofu-migration/) |
| x | awscloud | ^22 c14 | [Scaling AI agents starts with understanding what drives their costs. With agent ](https://x.com/awscloud/status/2135080409322942750) |
| x | awscloud | ^17 c5 | [See how sales teams are taking back their time with AWS Quick. https://t.co/M8gl](https://x.com/awscloud/status/2135087924894929122) |
| x | awscloud | ^17 c9 | [“Foundation first.” 🏗️ Backstage at #AWSreInvent, Marianne Johnson, Chief Produc](https://x.com/awscloud/status/2135000411727650938) |
| x | kubernetesio | ^16 c0 | [Kubernetes v1.38: kubectl user preferences (kuberc) are now stable - https://t.c](https://x.com/kubernetesio/status/2135376567723299147) |
| x | awscloud | ^13 c12 | [Want to see how you can turn analytics tools from a cost center into a revenue g](https://x.com/awscloud/status/2134929409853251606) |
| x | awscloud | ^10 c7 | [...will it pass SOC 2, GDPR & a 99.99% SLA for tomorrow's enterprise deal? Find ](https://x.com/awscloud/status/2134947234844234208) |
| x | flydotio | ^9 c1 | [Manage your Fly apps directly from @raycast with their new extension. List, view](https://x.com/flydotio/status/2135379311750479883) |
| x | awscloud | ^4 c5 | [Learn how. https://t.co/ueiNotMGns](https://x.com/awscloud/status/2135080413445918812) |
| x | awscloud | ^4 c5 | [Learn more: https://t.co/6DBY7iMcxV](https://x.com/awscloud/status/2135000414076497924) |
| x | flydotio | ^3 c2 | [@getcontextdev And just when we thought we'd be the only service doing a hackmas](https://x.com/flydotio/status/2135164217141674106) |
| x | awscloud | ^3 c1 | [@TezWells Wonderful accomplishment! 🥳 ☁️](https://x.com/awscloud/status/2134855353166700839) |
| x | awscloud | ^2 c0 | [@iamjayagurur @iamravinar @iamjayagurur Well deserved! Congratulations on your a](https://x.com/awscloud/status/2135023864061075749) |
| x | awscloud | ^2 c0 | [@iamjayagurur @iamravinar @iamjayagurur Amazing achievement. Congratulations!😀](https://x.com/awscloud/status/2134743812111036885) |
| x | awscloud | ^1 c0 | [@mattenarle This certification shows real dedication. Congratulations! 😁 🙌](https://x.com/awscloud/status/2134966334672769223) |
| x | awscloud | ^1 c0 | [@tradeshift AWS Quick doesn’t just make time for @Tradeshift, but also savings &](https://x.com/awscloud/status/2134929417411461612) |
| x | awscloud | ^1 c1 | [@tradeshift After upgrading to AWS Quick, Tradeshift used its embedded dashboard](https://x.com/awscloud/status/2134929414689271853) |
| x | awscloud | ^1 c2 | [@IBinabo_Samm111 Congratulations on achieving your AWS milestone! 🙌 👏](https://x.com/awscloud/status/2134750435860705442) |
| x | awscloud | ^0 c0 | [@Mahnoor_khan26 😀 ☁️ ❤️](https://x.com/awscloud/status/2135340203824878051) |
| x | awscloud | ^0 c3 | [@Tradeshift was managing growing data loads & rising customer expectations with ](https://x.com/awscloud/status/2134929411963035754) |
| x | awscloud | ^0 c0 | [@mihai_chindris That’s strong consistency. Nice job! 💪 😊](https://x.com/awscloud/status/2134740951230763168) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@Cloudflare</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 679 · 💬 30</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/Cloudflare/status/2135013684472594880">View @Cloudflare on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Cloudflare's new global rate limiting protects origin servers from highly distributed attacks. Learn how we built a tiered, push-based replication system to synchronize counters across our edge networ”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Cloudflare เปิดตัว global rate limiting ที่ป้องกัน origin server จากการโจมตีแบบกระจายสูง โดย sync ตัวนับข้าม edge network ด้วยระบบ replication แบบแบ่งชั้นและ push-based</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>การโจมตีที่กระจายหลายจุดอาจไม่เกิน limit ของแต่ละจุด แต่รวมกันทำให้ origin ล่มได้ และแนวทางนี้ใช้อ้างอิงเรื่องการ sync ตัวนับในระบบ distributed ได้</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ตรวจว่า rate limit ของ public API ของ studio นับ request แยกตามจุดหรือรวมทั้งระบบ โดยเฉพาะ login และ endpoint ที่ใช้ทรัพยากรสูง</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/Cloudflare/status/2135013684472594880" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@vercel</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 459 · 💬 20</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/vercel/status/2135162131888611345">View @vercel on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Vercel's year in design, 2026. https://t.co/23xu47BqLV”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Vercel บริษัทด้าน web hosting และ devtools โพสต์ลิงก์วิดีโอสรุปงาน design ปี 2026 ข้อความในโพสต์ไม่ได้ระบุ release, tool หรือบทเรียนใด และเปิดดูวิดีโอไม่ได้</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/vercel/status/2135162131888611345" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@vercel</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 157 · 💬 5</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/vercel/status/2135097362888446189">View @vercel on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Vercel is supporting four people who started early, broke records, and still ship everyday. https://t.co/D5jjG3S4Vs https://t.co/FkbEiBW0IX”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Vercel บริษัทผู้ให้บริการ web hosting และ developer platform ระบุว่ากำลังสนับสนุนคน 4 คนที่เริ่มตั้งแต่อายุน้อย ทำลายสถิติ และยัง ship งานทุกวัน โดยข้อความในโพสต์ไม่ได้ระบุชื่อ</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/vercel/status/2135097362888446189" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@awscloud</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 96 · 💬 15</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/awscloud/status/2134947232751206503">View @awscloud on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“Your SaaS works for today's customers. But...”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>บัญชีทางการด้าน cloud ของ AWS โพสต์ teaser เรื่อง SaaS ที่เริ่มด้วยประเด็นลูกค้าปัจจุบันแล้วตัดจบที่ &quot;But...&quot; โดยข้อความที่มีไม่ระบุ tool, release, วิธีการ หรือตัวเลขใด</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ไม่เกี่ยวข้อง</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ไม่มี action</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/awscloud/status/2134947232751206503" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@flydotio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 80 · 💬 6</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/flydotio/status/2135116548595437680">View @flydotio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“It's beginning to look a lot like Hackmas! Build something on a Fly sprite using a connector for a chance to win cash prizes and more! Learn More: https://t.co/oV2YNZahyP”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Fly.io จัดแข่ง &quot;Hackmas&quot; ให้สร้างโปรเจกต์บน Sprite ซึ่งเป็น sandbox VM บน cloud ของบริษัท โดยใช้ connector เพื่อชิงเงินรางวัลและของรางวัลอื่น</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>เป็นโอกาสให้ลองใช้ Sprites กับ connector ผ่าน prototype ขนาดเล็ก แต่โพสต์ไม่ได้ระบุ deadline กติกา หรือมูลค่ารางวัล</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เช็กกติกาและ deadline จากลิงก์ในโพสต์ แล้วตัดสินใจว่าจะให้ developer ใช้เวลาแบบจำกัดสร้าง prototype เล็ก ๆ บน Sprite หรือไม่</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/flydotio/status/2135116548595437680" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@kubernetesio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 49 · 💬 3</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/kubernetesio/status/2135014606976274480">View @kubernetesio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“CVE-2026-150035: cluster-api-provider-azure: AzureClusterIdentity allowedNamespaces not enforced outside AzureCluster and AzureManagedControlPlane controllers - https://t.co/D44s2MSVXl”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Kubernetes เปิดเผย CVE-2026-150035: ใน Cluster API provider สำหรับ Azure มีเพียง controller ของ AzureCluster และ AzureManagedControlPlane ที่บังคับใช้ allowedNamespaces ของ identity</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมที่ใช้ management cluster ร่วมกันหลาย namespace ไม่สามารถพึ่ง allowedNamespaces อย่างเดียวเพื่อกันไม่ให้ namespace หนึ่งใช้ Azure identity ของอีกที่ได้</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ตรวจว่ามี cluster ใดใช้ cluster-api-provider-azure หรือไม่ ถ้ามี ให้อ่าน advisory เรื่องเวอร์ชันที่กระทบและวิธีแก้ และทบทวนสิทธิ์สร้าง resource ของมันในแต่ละ namespace</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/kubernetesio/status/2135014606976274480" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@kubernetesio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 34 · 💬 1</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/kubernetesio/status/2135076102913581171">View @kubernetesio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“CVE-2026-153059: cluster-api-provider-azure: AzureClusterIdentity spec.certPath allows reading arbitrary files from the CAPZ controller pod - https://t.co/KsIMRscY0B”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Kubernetes เปิดเผย CVE-2026-153059: ใน Cluster API Provider Azure (CAPZ) ฟิลด์ spec.certPath ของ AzureClusterIdentity เปิดให้อ่านไฟล์ใดก็ได้จาก CAPZ controller pod</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมที่จัดการ Kubernetes cluster บน Azure ด้วย CAPZ เสี่ยงที่ไฟล์ใน controller pod จะถูกอ่าน โดยช่องโหว่นี้เจาะจงเฉพาะ provider ตัวนี้</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เช็กว่ามี cluster ไหนใช้ CAPZ หรือไม่ ถ้ามี ให้อ่าน advisory เรื่องเวอร์ชันที่กระทบและเวอร์ชันที่แก้แล้ว พร้อมทบทวนสิทธิ์สร้างหรือแก้ AzureClusterIdentity</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/kubernetesio/status/2135076102913581171" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@kubernetesio</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 32 · 💬 5</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/kubernetesio/status/2135209654913294834">View @kubernetesio on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“CVE-2026-153061: cluster-api-provider-azure: AzureClusterIdentity userAssignedIdentityCredentialsPath allows authenticating as another managed identity - https://t.co/B9pSFVHSbB”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Kubernetes ประกาศ CVE-2026-153061 ใน cluster-api-provider-azure: field userAssignedIdentityCredentialsPath ของ AzureClusterIdentity เปิดช่องให้ authenticate เป็น managed identity อื่นได้</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมที่จัดการ Kubernetes cluster บน Azure ด้วย Cluster API เจอช่องโหว่ด้านการแยกสิทธิ์ เพราะเข้าถึงในนาม managed identity อื่นที่ไม่ได้กำหนดไว้ได้</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">เช็กว่ามี cluster ไหนใช้ cluster-api-provider-azure ถ้ามีให้อ่าน advisory ตามลิงก์เพื่อดูเวอร์ชันที่กระทบและวิธีแก้ และทบทวนว่าใครแก้ AzureClusterIdentity ได้</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/kubernetesio/status/2135209654913294834" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
