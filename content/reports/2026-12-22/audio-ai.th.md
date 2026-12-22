---
type: social-topic-report
date: '2026-12-22'
topic: audio-ai
lang: th
pair: audio-ai.en.md
generated_at: '2026-12-22T15:29:14+00:00'
generator: social-daily-report v0.1
model: claude-opus-4-7
platforms:
- x
regions:
- global
post_count: 3
salience: 0.3
sentiment: neutral
confidence: 0.5
tags:
- audio-ai
- text-to-speech
- speech-to-text
- deepgram
- vercel-ai-gateway
- voice-agents
thumbnail: https://pbs.twimg.com/media/HaFpwZ9boAA0Yzb.jpg
translated_by: claude-sonnet-4-6
---

# Audio AI — 2026-12-22

## TL;DR
- โมเดลของ Deepgram 5 ตัวเข้ามาอยู่บน AI Gateway ของ Vercel แล้ว ได้แก่ Nova-3, Nova-3 Medical, Flux STT, Aura-2 และ Flux TTS [1][2]
- ชุดนี้ครอบคลุม speech-to-text ทั้งแบบไฟล์บันทึกและ real-time, การถอดเสียงสดพร้อม turn detection และ text-to-speech สำหรับการตอบกลับ [1][2]
- ไม่มีรายการใดพูดถึงการรองรับภาษาไทย ตัวเลข latency ราคา หรือเงื่อนไข license เชิงพาณิชย์ จึงยังไม่มีหลักฐานว่าเหมาะกับงานบรรยายภาษาไทย [1][2]
- วันนี้ไม่มีข่าว voice cloning หรือการสร้างเพลง รายการที่สามเป็นโปรโมชันรถไอศกรีมของ AssemblyAI ที่ไม่มีเนื้อหาเชิงเทคนิค [3]

## เกิดอะไรขึ้น
Deepgram และ Vercel ประกาศว่าโมเดลเสียงของ Deepgram ใช้งานผ่าน AI Gateway ของ Vercel ได้แล้ว [1][2] Deepgram อธิบายว่า Nova-3 คือโมเดลสำหรับถอดเสียงอย่างแม่นยำ, Nova-3 Medical คือรุ่นสำหรับงานคลินิก, Flux STT คือโมเดลที่รู้ว่าควรตอบเมื่อไรในบทสนทนา ส่วน Aura-2 และ Flux TTS คือโมเดลสร้างเสียงพูด [2] โพสต์ของ Vercel ระบุว่ามี speech-to-text ทั้งแบบไฟล์บันทึกและ real-time รวมถึงการถอดเสียงสดพร้อม turn detection [1]

อีกรายการเดียวที่เหลือคือโพสต์ของ AssemblyAI เรื่องแจกไอศกรีมช่วง SF Tech Week ซึ่งไม่มีข้อมูลผลิตภัณฑ์ [3]

## ทำไมถึงสำคัญ (การวิเคราะห์)
นี่เป็นการเปลี่ยนแปลงด้านช่องทางให้บริการ ไม่ใช่หลักฐานว่าคุณภาพดีขึ้น ประกาศพูดถึงช่องทางเข้าถึงโมเดล และทั้งสองโพสต์ไม่ได้ให้ benchmark [1][2] สำหรับทีมที่ใช้ AI Gateway อยู่แล้ว ประโยชน์ที่น่าจะได้คืองาน integration ที่น้อยลง เพราะ speech input และ output อยู่หลัง gateway เดียวกับการเรียกโมเดลอื่นได้ [1]

ไลน์อัปนี้มุ่งไปที่ voice agent แบบสนทนา คือถอดเสียง ตรวจจับ turn แล้วตอบกลับเป็นเสียงพูด [2] จึงเหมาะกับติวเตอร์แบบโต้ตอบหรือบทพูดของ NPC มากกว่างานบรรยายที่ render ไว้ล่วงหน้า ซึ่ง turn detection ไม่ได้ช่วยอะไร ทั้งสองรายการที่มีเนื้อหามาจากผู้ให้บริการเองและมี engagement ต่ำ (คะแนน 21 และ 3) จึงยังไม่มีการยืนยันจากแหล่งอิสระ [1][2]

## ความเป็นไปได้
น่าจะเกิด: ทีมเว็บที่ใช้ AI Gateway อยู่แล้วจะทำ prototype ฟีเจอร์เสียงด้วยโมเดลเหล่านี้ เพราะการถอดเสียง turn detection และเสียงพูดมีครบในที่เดียวแล้ว [1][2] เป็นไปได้: ผู้ให้บริการด้านเสียงรายอื่นจะหาทางเข้าไปอยู่บน gateway ในลักษณะเดียวกัน แม้ไม่มีรายการใดรายงานเรื่องนี้ เป็นเพียงการอนุมานจากกรณีของ Deepgram [1] ไม่น่าเป็นไปได้จากหลักฐานปัจจุบัน: การเข้ามาอยู่บน gateway ครั้งนี้เพียงอย่างเดียวจะตอบโจทย์งานบรรยายภาษาไทยหรือเสียงตัวละครได้ เพราะทั้งสองโพสต์ไม่ได้พูดถึงภาษาไทยหรือ voice cloning [1][2]

## การนำไปใช้ในองค์กร — NDF DEV
1. ตรวจเอกสารของ Deepgram ว่า Nova-3, Flux STT, Aura-2 และ Flux TTS รองรับภาษาไทยหรือไม่ก่อนเขียนโค้ด ถ้าไม่รองรับ ให้หยุดตรงนั้นสำหรับผลิตภัณฑ์ภาษาไทย (effort: low) [2]
2. หากมีโปรเจกต์เว็บหรือ e-learning ที่ต้องโต้ตอบด้วยเสียงภาษาอังกฤษ ให้ทำ prototype เล็ก ๆ แบบ speech-in, speech-out ผ่าน AI Gateway แล้ววัด latency แบบ round-trip จากเชียงใหม่ (effort: med) [1]
3. ก่อนปล่อยเสียงที่สร้างขึ้นในเกมหรือคอร์สเรียน ให้ยืนยันเงื่อนไขการใช้เชิงพาณิชย์ การเผยแพร่ต่อ และการ cache กับทั้ง Deepgram และ Vercel เพราะโพสต์ไม่ได้ระบุไว้ (effort: low) [1][2]

ข้าม: Nova-3 Medical เว้นแต่ลูกค้าด้าน healthcare ต้องการ [2]; การเปลี่ยน workflow งานบรรยายที่มีอยู่โดยอิงจากประกาศนี้ ซึ่งไม่มีข้อมูลด้านคุณภาพ [1][2]; โพสต์ของ AssemblyAI [3]

## สัญญาณที่ต้องจับตา
- รายชื่อภาษาที่ Aura-2 และ Flux TTS เผยแพร่ โดยเฉพาะว่ามีภาษาไทยหรือไม่ [2]
- ราคาบน Gateway และ latency ที่วัดจริงของการถอดเสียง real-time และการสร้างเสียงพูด ซึ่งทั้งสองอย่างไม่มีในโพสต์ [1]
- การทดสอบ turn detection ของ Flux STT จากแหล่งอิสระ เพราะตอนนี้เป็นเพียงคำกล่าวอ้างของผู้ให้บริการ [2]

## แหล่งข้อมูลดิบ
| แพลตฟอร์ม | ผู้เขียน | engagement | url |
|---|---|---|---|
| x | DeepgramAI | ^21 c1 | [RT @vercel_dev: Audio models from @DeepgramAI are now available on AI Gateway, s](https://x.com/DeepgramAI/status/2135134104761008360) |
| x | DeepgramAI | ^3 c1 | [▲ Five Deepgram models just joined @vercel's AI Gateway. Nova-3 for accurate tra](https://x.com/DeepgramAI/status/2135106360857735437) |
| x | AssemblyAI | ^3 c0 | [We drove an ice cream truck around San Francisco for SF Tech Week. Jackson Squar](https://x.com/AssemblyAI/status/2135050999983157353) |


## โพสต์เด่น

<div class="post-stream">
<article class="ndf-card platform-x">
  <header class="ndf-card-head">
    <span class="ndf-author">@DeepgramAI</span>
    <span class="ndf-platform">x</span>
    <span class="ndf-engagement">♥ 21 · 💬 1</span>
  </header>
  <blockquote class="twitter-tweet ndf-x-embed" data-dnt="true"><a href="https://x.com/DeepgramAI/status/2135134104761008360">View @DeepgramAI on X</a></blockquote>
  <div class="ndf-card-body">
    <p class="ndf-quote">“RT @vercel_dev: Audio models from @DeepgramAI are now available on AI Gateway, spanning Nova-3, Flux, and Aura-2. • Speech-to-text, recorded and real-time • Live transcription with turn detection • Te”</p>
    <dl class="ndf-fields">
      <dt>เนื้อหา</dt>
      <dd>Vercel ประกาศว่าโมเดลเสียง Nova-3, Flux และ Aura-2 ของ Deepgram ใช้ผ่าน AI Gateway ได้แล้ว ครอบคลุม speech-to-text, live transcription พร้อม turn detection และ text-to-speech</dd>
      <dt>ทำไมน่าสนใจ</dt>
      <dd>ทีมที่ใช้ AI Gateway อยู่แล้วเพิ่ม voice input, เสียงบรรยาย หรือ voice agent ใน web และ e-learning app ผ่าน gateway เดียวกันได้</dd>
      <dt class="ndf-adapt-label">ใช้กับ NDF DEV ยังไง</dt>
      <dd class="ndf-adapt">ลองทดสอบ speech-to-text และ text-to-speech สั้นๆ ผ่าน AI Gateway โดยเช็กก่อนว่าโมเดลรองรับภาษาที่สตูดิโอต้องใช้ โดยเฉพาะภาษาไทย</dd>
    </dl>
    <a class="ndf-source" href="https://x.com/DeepgramAI/status/2135134104761008360" target="_blank" rel="noopener">เปิดบน x →</a>
  </div>
</article>
</div>
