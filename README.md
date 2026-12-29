# WebGold Design System v1.0

เริ่มที่ [DESIGN.md](DESIGN.md) สำหรับกฎการออกแบบ หรือเปิด [WebGold-Preview.html](WebGold-Preview.html) ในเบราว์เซอร์เพื่อทดลองภาษาไทยและอังกฤษ หน้าแสดงผลเป็นตัวอย่างแบบออฟไลน์ ข้อมูลและการเชื่อมต่อทั้งหมดเป็นแบบจำลอง

## ใช้กับ AI Dev

คัดลอก DESIGN.md ไปที่ root ของแต่ละแอป ถ้ามีคู่มือ AI อยู่แล้ว ให้เพิ่มคำสั่งด้านล่างลงในคู่มือเดิมและรักษาคำสั่งเฉพาะโปรเจกต์ไว้

> Read DESIGN.md before implementing any WebGold UI. Use the shared WebGold CSS tokens, licensed fonts and the approved logo for this app. Only change the requested scope. Preserve GWEB identity boundaries, wallet permissions, API contracts, transaction behavior and existing business rules. Document any conflicts before changing behavior. Check Thai and English at 320, 390, 768, 1024 and 1440 CSS px. Report the actual tests, untested states and exceptions in the pull request.

## โหลดสไตล์

ใช้เส้นทางตามโปรเจกต์ หากมีชุดค่า CI อยู่แล้วให้ใช้ชุดกลางเพียงชุดเดียว ตรวจความต่างของรุ่นก่อนรวม

```html
<link rel="stylesheet" href="./fonts/fonts.css">
<link rel="stylesheet" href="./WebGold-CI-v1.0.css">
<link rel="stylesheet" href="./WebGold-UI-v1.0.css">
<main class="wg" lang="th">
  <section class="wg-wrap">
    <div class="wg-card">
      <h1>เข้าสู่ระบบ</h1>
      <button type="button" class="wg-btn wg-primary" lang="en">
        Connect With Gold Wallet
      </button>
    </div>
  </section>
</main>
```

- `WebGold-CI-v1.0.css` เป็นค่าฐานเดิม ส่วน `WebGold-UI-v1.0.css` เพิ่มคลาสภายใน .wg ถ้าใช้ portal สำหรับ modal ให้ใส่ .wg ที่บรรพบุรุษของ portal ด้วย
- ปุ่มตัวอย่างเป็น HTML สำหรับแสดงรูปแบบเท่านั้น เชื่อม logic จาก SDK และ backend ที่ทีมอนุมัติ ตรวจสิทธิ์แยกจากสีและชื่อ class
- `fonts/` มี Inter Latin และ Noto Sans Thai แบบ variable จาก Fontsource พร้อมใบอนุญาตของแต่ละชุด เก็บ license ไว้เมื่อแจกจ่าย ตัวอย่าง HTML ฝังฟอนต์ในตัวพร้อมสำเนา license
- เก็บฉบับแม่ไว้ในที่เดียว ตรึงรุ่นหรือ commit แล้วอัปเดตแอปผ่าน PR เทียบ screenshot ทั้งมือถือและเดสก์ท็อปทุกครั้ง ตัวอย่าง standalone เป็นภาพรวมของรุ่นนี้ หากแก้ CSS ให้ปรับสำเนาใน HTML ให้ตรงกัน

## ตรวจรับ

ตรวจ YAML และส่วนประกอบด้วย `npx @google/design.md@0.5.0 lint DESIGN.md` ส่วนผลตรวจของฉบับนี้อยู่ใน [lint.json](lint.json) มี 11 ค่าสีแบบไม่ซ้ำ 7 ระดับข้อความ และ 12 รายการคอมโพเนนต์รวมสถานะย่อย จำนวนรายการในไฟล์เป็นข้อกำหนดทางภาพ ไม่ใช่จำนวน React components

ตัวอย่างผ่านการทดสอบใน Chromium จำลองความกว้าง 320, 390, 768, 1024 และ 1440px ตรวจขนาดเป้ากด การล้นแนวนอนที่ขนาดปกติและเมื่อเพิ่มขนาดตัวอักษรรากเป็น 200% การคัดลอกสี การเปิดและปิด dialog ด้วย Escape การคืน focus การจำลองสถานะบัญชี การค้นหาตัวอย่างและการลด motion ของปุ่ม

ก่อนเผยแพร่ให้ทดสอบกับเครื่องจริง Safari, Firefox, โปรแกรมอ่านหน้าจอ, เปลี่ยนภาษาทั้งหน้า และระบบ GWEB ของแอปเป้าหมาย ผลตรวจไฟล์และตัวอย่างยังไม่ครอบคลุมขั้นตอนเหล่านี้
