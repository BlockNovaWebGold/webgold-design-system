---
version: "alpha"
name: "WebGold Design System v1.0"
description: "Shared dark interface for WebGold applications. Midnight Navy canvas, Deep Navy surfaces, gold actions and cyan verified identities. Support Thai and English. Keep authentication and transaction approval distinct."
colors:
  midnight-navy: "#06152D"
  deep-navy: "#102B50"
  electric-cyan: "#00C8F0"
  primary: "#D4AF37"
  champagne-gold: "#FFD76A"
  platinum-white: "#F8FAFF"
  text-muted: "#B7C7DB"
  border: "#39597D"
  control-border: "#6C89A8"
  success: "#56D8A0"
  error: "#FF808B"
typography:
  display:
    fontFamily: Inter
    fontSize: 3rem
    fontWeight: 700
    lineHeight: 1.25
  h1:
    fontFamily: Inter
    fontSize: 2rem
    fontWeight: 700
    lineHeight: 1.4
  h2:
    fontFamily: Inter
    fontSize: 1.5rem
    fontWeight: 600
    lineHeight: 1.4
  body:
    fontFamily: Inter
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.6
  body-th:
    fontFamily: "Noto Sans Thai"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.6
  action:
    fontFamily: Inter
    fontSize: 1rem
    fontWeight: 600
    lineHeight: 1.5
  caption:
    fontFamily: Inter
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.5
rounded:
  control: 8px
  card: 16px
spacing:
  unit: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  section: 48px
motion:
  feedback:
    duration: 150ms
    timingFunction: ease-out
  dialog:
    duration: 200ms
    timingFunction: ease-out
components:
  divider:
    backgroundColor: "{colors.border}"
    height: 1px
  input-outline:
    backgroundColor: "{colors.control-border}"
    size: 1px
  helper-text:
    backgroundColor: "{colors.deep-navy}"
    textColor: "{colors.text-muted}"
    typography: "{typography.caption}"
  status-success:
    backgroundColor: "{colors.deep-navy}"
    textColor: "{colors.success}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.midnight-navy}"
    typography: "{typography.action}"
    rounded: "{rounded.control}"
    padding: "{spacing.sm}"
  button-primary-hover:
    backgroundColor: "{colors.champagne-gold}"
    textColor: "{colors.midnight-navy}"
  button-secondary:
    backgroundColor: "{colors.deep-navy}"
    textColor: "{colors.platinum-white}"
    rounded: "{rounded.control}"
  button-danger:
    backgroundColor: "{colors.error}"
    textColor: "{colors.midnight-navy}"
    rounded: "{rounded.control}"
  card:
    backgroundColor: "{colors.deep-navy}"
    textColor: "{colors.platinum-white}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  input:
    backgroundColor: "{colors.midnight-navy}"
    textColor: "{colors.platinum-white}"
    typography: "{typography.body}"
    rounded: "{rounded.control}"
    padding: "{spacing.sm}"
  verified-identity:
    backgroundColor: "{colors.deep-navy}"
    textColor: "{colors.electric-cyan}"
    typography: "{typography.action}"
  dialog:
    backgroundColor: "{colors.deep-navy}"
    textColor: "{colors.platinum-white}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
---

# WebGold Design System v1.0

**Internet of Gold • 29 December 2026 • Dark theme • ไทย / English**

## Overview

**Agent instruction.** Read this file before editing UI. Inspect the app’s existing components and current product requirements. Reuse the `--wg-*` tokens and the approved app logo. Implement the default, loading, empty, error, success, keyboard and narrow-screen states that apply. Never grant access, sign, send funds or change business rules through a visual refactor. Report the states and viewports actually tested.

ใช้ร่วมกับทุก Web App ใน WebGold ทั้งหน้าสาธารณะและส่วนที่ต้องยืนยันตัวตน ผู้ใช้ควรมองออกทันทีว่าอยู่ในแอปใด ใช้บัญชีใด อยู่เครือข่ายใด และการกดปุ่มถัดไปจะเกิดอะไรขึ้น

### ขอบเขตและที่มา

- **CI เดิม** ยึด WebGold-CI-v1.0-TH.pdf และ WebGold-CI-v1.0.css วันที่ 22 ธ.ค. 2026 เป็นฐานของสี แบบอักษร การแสดงชื่อและโลโก้ เก็บชื่อแปรเดิมทุกตัว โหลด CSS เดิมก่อนสไตล์คอมโพเนนต์
- **ค่าเริ่มต้นสำหรับตรวจรับ** สีสถานะ ขนาดและระยะใน CI เดิมเป็นค่าที่เสนอไว้ ใช้ทดสอบในรุ่นนี้ ส่วนสเกลตัวอักษร จุดเปลี่ยนเลย์เอาต์ พฤติกรรมคอมโพเนนต์และเวลาเปลี่ยนสถานะเป็นข้อเสนอเพิ่มของ Design System v1.0
- **สิทธิ์และธุรกรรม** ให้ยึดข้อกำหนดปัจจุบันของแต่ละแอปและ GWEB กฎภาพไม่มีสิทธิ์ขยายสิทธิ์ผู้ใช้ เปลี่ยนกระเป๋าที่รองรับ เพิ่มขั้นตอนบังคับล็อกอิน หรือเปลี่ยนค่าธรรมเนียม เมื่อข้อมูลขัดกันให้ระบุจุดขัดแย้งก่อนเปลี่ยนพฤติกรรม
- **ขอบเขตเวอร์ชัน** ระบบดีไซน์รุ่น 1.0 ใช้รูปแบบไฟล์ DESIGN.md รุ่น `alpha` ตัวเลขนี้แยกจากเวอร์ชันผลิตภัณฑ์ รองรับธีมมืดก่อน แยกการพิจารณา Light Mode และโลโก้ใหม่
- **ติดตั้ง** วาง `DESIGN.md` ที่ root ของแต่ละโปรเจกต์ หรืออ้างฉบับกลางที่ตรึงรุ่นไว้จากคู่มือ Agent ถ้ามี CSS อยู่แล้วให้ตรวจเทียบก่อนเพิ่มชุดใหม่ หากมีเฉพาะไฟล์นี้ ให้สร้างตัวแปรจากตารางและค่าฐานด้านล่าง

## Colors

ใน YAML ชื่อ `colors.primary` ตรงกับ `--wg-royal-gold` และ `--wg-primary-bg` ใน CSS น้ำเงินเข้มเป็นพื้นที่หลัก ใช้ทองกับสิ่งที่ผู้ใช้ควรทำต่อ ใช้ Cyan ชี้ตัวตนที่ยืนยันแล้วและตำแหน่งโฟกัส สีทุกสีในตารางเป็นค่าเดิมจาก CI ห้ามเปลี่ยนค่าสีฐานเฉพาะแอป

| หน้าที่ | CSS token | ค่า / ตัวแปรฐาน |
|---|---|---|
| พื้นหน้า | `--wg-bg` | `--wg-midnight-navy` #06152D |
| การ์ด เมนู กล่องโต้ตอบ | `--wg-surface` | `--wg-deep-navy` #102B50 |
| ข้อความหลัก | `--wg-text` | `--wg-platinum-white` #F8FAFF |
| คำอธิบายและเวลา | `--wg-text-muted` | #B7C7DB |
| ขอบการ์ดและเส้นแบ่งตกแต่ง | `--wg-border` | #39597D |
| ขอบช่องกรอกและตัวควบคุม | `--wg-control-border` | #6C89A8 |
| พื้นปุ่มหลัก | `--wg-primary-bg` | `--wg-royal-gold` #D4AF37 |
| ตัวอักษรและไอคอนบนทอง | `--wg-primary-text` | `--wg-midnight-navy` #06152D |
| ปุ่มหลักเมื่อชี้ | `--wg-primary-hover` | `--wg-champagne-gold` #FFD76A |
| Gold ID ที่ยืนยันแล้ว | `--wg-identity` | `--wg-electric-cyan` #00C8F0 |
| โฟกัส / ข้อมูล | `--wg-focus`, `--wg-info` | `--wg-electric-cyan` #00C8F0 |
| สำเร็จ / ซื้อ | `--wg-success`, `--wg-trade-buy` | #56D8A0 |
| ผิดพลาด / ขาย | `--wg-error`, `--wg-trade-sell` | #FF808B |
| เตือน / รอดำเนินการ | `--wg-warning` | `--wg-champagne-gold` #FFD76A |

ใช้ `--wg-gold-gradient` เฉพาะงานเน้นแบรนด์ โดยไล่ 135deg จาก Champagne Gold ไป Royal Gold หลีกเลี่ยงพื้นไล่สีใต้ข้อมูลการเงินและสีของสถานะ แยกคำว่า “ขาย” ออกจาก “ผิดพลาด” ด้วยข้อความและสัญลักษณ์ เช่น ลูกศรกับเครื่องหมายเตือน

**Contrast reference** คำนวณที่ความทึบ 100% ข้อความทั่วไปอย่างน้อย 4.5:1 ขอบที่จำเป็นต่อการมองเห็นตัวควบคุมและตัวบ่งชี้โฟกัสอย่างน้อย 3:1 กับพื้นติดกัน ตรวจซ้ำเมื่อซ้อนภาพหรือปรับความทึบ

| คู่สี | อัตราส่วน | ข้อกำหนด |
|---|---:|---|
| Platinum White บน Midnight Navy | 17.44:1 | เนื้อหาหลัก |
| Midnight Navy บน Royal Gold | 8.66:1 | ข้อความปุ่ม |
| Electric Cyan บน Deep Navy | 7.09:1 | ชื่อที่ยืนยันและโฟกัส |
| Control border บน Deep Navy | 3.90:1 | ขอบช่องกรอก |
| Card border บน Deep Navy | 1.95:1 | ตกแต่งเท่านั้น ห้ามใช้เป็นขอบที่จำเป็นต่อการระบุช่องกรอก |

ห้ามใช้ตัวอักษรขาวบนปุ่มทอง สำหรับกรอบโฟกัสบนปุ่มทองให้เว้นช่องพื้น Navy 3px ก่อนเส้น Cyan หนา 3px ทดสอบว่า container ไม่ตัดเส้น

## Typography

กำหนด `--wg-font: "Inter", "Noto Sans Thai", system-ui, sans-serif` สำหรับทุกส่วน รวม input และ button เตรียม Inter สำหรับอักษรละติน และ Noto Sans Thai สำหรับไทย น้ำหนัก 400 / 600 / 700 ระบุ `lang` ของหน้าและข้อความต่างภาษาให้ตรงกับเนื้อหา

| ระดับ | จอแคบ / จอกว้าง ที่ฐาน 16px | น้ำหนัก | ความสูงบรรทัด |
|---|---|---|---|
| Display สำหรับหน้าเปิดตัว | 32 / 48px | 700 | 1.25 หรือ 1.4 สำหรับไทย |
| H1 ชื่อหน้า | 28 / 32px | 700 | 1.4 |
| H2 ชื่อส่วน | 20 / 24px | 600 | 1.4 |
| Body / ช่องกรอก | 16 / 16px | 400 | 1.6 |
| ปุ่ม / ชื่อที่ยืนยัน | 16 / 16px | 600 | 1.5 |
| คำอธิบายรอง | 14 / 14px | 400 | 1.5 |

ใช้ rem และความสูงบรรทัดแบบไม่มีหน่วย ทดสอบสระบนล่างและวรรณยุกต์ด้วย “ยืนยันคำสั่งซื้อแล้ว” ห้ามใช้ letter-spacing ติดลบหรือบังคับ uppercase กับภาษาไทย ช่องป้อนข้อความต้องขยายได้ ใช้ `font-variant-numeric: tabular-nums` กับราคา ยอดคงเหลือและตาราง จัดตัวเลขชิดปลายบรรทัด

## Layout

กำหนด `--wg-space-unit: 4px` เลือกระยะ 4, 8, 12, 16, 24, 32 และ 48px จากสเกลเดียวกัน จำกัดเนื้อหาทั่วไปที่ 1200px ตรงกลาง หน้าซื้อขายใช้พื้นที่เพิ่มได้หากรักษาความชัดเจนของคำสั่งซื้อขาย

| ความกว้าง CSS | คอลัมน์ | ขอบหน้า / ช่องว่าง | การจัดวาง |
|---|---:|---|---|
| ต่ำกว่า 768px | 4 | 16 / 12px | งานหลักก่อน เนื้อหาคอลัมน์เดียว ย้ายเมนูรองลง drawer |
| 768–1023px | 8 | 24 / 16px | ฟอร์ม 1–2 คอลัมน์ เลือกตามความยาวป้าย |
| ตั้งแต่ 1024px | 12 | 32 / 24px | แสดงเมนูหลักและเครื่องมือประกอบได้พร้อมกัน |

- Header เรียงโลโก้แอป ชื่อบริการ เมนู และสถานะบัญชีตามพื้นที่ แสดงชื่อเครือข่ายที่อ่านได้ก่อนลงมือทำธุรกรรม บนมือถือแยกบัญชีลงแถวใหม่ได้
- วาง H1 เดียวต่อหน้า ถัดมาเป็นข้อมูลสำคัญและงานหลัก ใช้การ์ดเมื่อมีขอบเขตข้อมูลชัดเจน หลีกเลี่ยงการ์ดซ้อนกันหลายชั้น
- จอ 320px ต้องอ่านและทำงานหลักได้โดยไม่มีแถบเลื่อนแนวนอนทั้งหน้า ตารางสองมิติและกราฟเลื่อนภายในส่วนที่มีชื่อกำกับได้ จัดทางเลือกเป็นรายการเมื่อทำได้
- ปุ่มติดขอบล่างต้องเผื่อ safe area และพื้นที่เลื่อนของเนื้อหา ตรวจเมื่อแป้นพิมพ์มือถือเปิด ซูมข้อความ 200% และเมื่อชื่อยาวขึ้นสองเท่า

## Elevation & Depth

ใช้ Midnight Navy เป็นชั้นหน้า Deep Navy เป็นพื้นยกระดับ และขอบการ์ด 1px แสดงการจัดกลุ่ม เมนูทับเนื้อหาได้เมื่อเปิดจากปุ่มที่ชัดเจน กล่องโต้ตอบใช้ฉากหลัง Midnight Navy ที่ความทึบ 72% และเส้นรอบกล่องที่มองเห็นได้ ใช้ native dialog หรือ primitive ที่รองรับการจัดการ focus ป้องกันการโต้ตอบกับพื้นหลังขณะเปิด

## Shapes

- `--wg-radius-control: 8px` สำหรับปุ่ม ช่องกรอก และเมนูย่อย ใช้ `--wg-radius-card: 16px` สำหรับการ์ดและ dialog
- `--wg-min-touch-target: 44px` คือพื้นที่กดอย่างน้อย 44 × 44 CSS px บนมือถือ ให้ไอคอน 20–24px อยู่กึ่งกลางพร้อมชื่อที่เทคโนโลยีช่วยอ่านเข้าถึงได้
- ใช้รูปทรงวงกลมสำหรับ avatar และจุดสถานะที่มีข้อความกำกับเท่านั้น คงสี สัดส่วน ระยะว่าง และรูปแบบไฟล์โลโก้ที่ได้รับอนุมัติ ห้ามวาดตราใหม่แทนไฟล์ที่ขาด

## Motion & Micro-interaction

ใช้ transition 150ms ease-out สำหรับการชี้และการตอบสนองปุ่ม 200ms สำหรับเปิดปิด dialog ให้กรอบ focus ปรากฏทันที เมื่อ `prefers-reduced-motion: reduce` ให้ปิดการเลื่อนหรือเคลื่อนไหวตกแต่ง เปลี่ยน spinner เป็นข้อความสถานะที่ยังสื่อสารได้ ห้ามใช้เวลาของ animation ตัดสินสถานะธุรกรรม

## Voice & Content Strategy

- ภาษาไทยสั้น ตรงกับงาน และบอกทางไปต่อ เช่น “ยังยืนยัน Gold ID ไม่ได้ ลองอีกครั้ง” ใช้ชื่อที่อนุมัติตรงตัว เช่น GoldWallet.Gold, xChange.Gold, mySwap.Gold และ AIpedia.Gold
- บอกผลตามหลักฐาน “ส่งคำขอแล้ว” “รอการยืนยัน” และ “ยืนยันแล้ว” เป็นคนละขั้น ห้ามเขียนว่าบันทึกหรือชำระสำเร็จเมื่อยังไม่มีผลยืนยัน
- แสดงจำนวนพร้อมหน่วยและชื่อเครือข่าย ห้ามสลับ XAU กับ XGA แสดงราคาประเมินพร้อมแหล่งและเวลา ใช้ “ไม่มีข้อมูลราคา” เมื่อแหล่งข้อมูลใช้ไม่ได้ ห้ามแทนข้อมูลขาดด้วยศูนย์
- ใช้ address แบบย่อในแถวสรุปได้ แต่เปิดดูและคัดลอกค่าเต็มได้เสมอ หน้ายืนยันธุรกรรมต้องแสดงค่าจริงเต็มที่ตัดบรรทัดได้ แยกข้อความตัวระบุด้วย `bdi` ห้ามใส่ seed phrase หรือ private key ใน UI ตัวอย่าง log หรือภาพหน้าจอ
- หลีกเลี่ยงข้อความเร่งรัดและตัวเลขผู้ใช้ที่ไม่มีหลักฐาน ตัวอย่างจำลองต้องติดป้าย “ตัวอย่าง” หรือ “Demo” ชัดเจน

## Components

### Actions and inputs

| องค์ประกอบ | พฤติกรรมที่ต้องมี |
|---|---|
| Primary | มีเพียงหนึ่งปุ่มหลักต่องาน พื้น Royal Gold ตัวอักษร Navy เมื่อชี้ใช้ Champagne เมื่อกดใช้เส้นด้านใน Navy เมื่อรอให้คงขนาด เปลี่ยนคำและป้องกันการส่งซ้ำ |
| Secondary / link | พื้น Navy ขอบ control และข้อความ Platinum ใช้ลิงก์ขีดเส้นใต้สำหรับนำทาง ปุ่มแบบไอคอนต้องมี accessible name |
| Destructive | ใช้พื้น Error กับอักษร Navy ระบุสิ่งที่จะลบและผลกระทบ แยกตำแหน่งจากปุ่มทั่วไป ให้ยกเลิกได้ก่อนยืนยัน |
| Disabled | ลดความเด่นด้วยพื้น Deep Navy ข้อความ muted ระบุเหตุผลข้างปุ่ม ใช้ disabled จริง หรือ aria-disabled พร้อมป้องกันเหตุการณ์ |
| Input / select | ป้ายกำกับถาวรและคำแนะนำที่เชื่อมกับช่อง ห้ามพึ่ง placeholder อย่างเดียว สถานะผิดพลาดใช้ไอคอน ข้อความ `aria-invalid` และ `aria-describedby` รักษาค่าที่กรอกไว้ |
| Tabs / navigation | แสดงหน้าปัจจุบันด้วยเส้นหรือรูปทรงร่วมกับสี ใช้ `aria-current` สำหรับลิงก์ ใช้ arrow keys และสถานะ selected สำหรับ widget แบบ tabs |
| Dialog / drawer | มีชื่อ กลับด้วย Escape ปุ่มปิดเข้าถึงได้ กัก focus ระหว่างเปิดและคืนสู่จุดเดิมเมื่อปิด การปิดหน้าต่างติดตามผลไม่ยกเลิกธุรกรรมที่ส่งแล้ว |
| Feedback | ใช้ `role="status"` สำหรับงานรอ และ `role="alert"` สำหรับข้อผิดพลาดที่ต้องจัดการทันที มีสัญลักษณ์และคำกำกับร่วมกัน เก็บผลธุรกรรมสำคัญไว้บนหน้า |

### Wallet and Gold ID

ลำดับนี้ใช้เฉพาะแอปที่รองรับระบบ Wallet ยึดข้อมูลจริงจากตัวเชื่อมต่อและ backend ของแอป สถานะการเชื่อมต่ออย่างเดียวไม่เพียงพอสำหรับแสดงตัวตนว่ายืนยันแล้ว

| สถานะ | แสดงผลและการกระทำ |
|---|---|
| Disconnected | ปุ่มแนะนำ `Connect With Gold Wallet` แสดงตัวเลือกอื่นเฉพาะที่แอปอนุมัติ เปิดหน้าสาธารณะตามสิทธิ์เดิม |
| Connecting | “กำลังเชื่อมต่อ…” ป้องกันคำขอซ้ำ เมื่อผู้ใช้ยกเลิกให้กลับสถานะเดิมได้ |
| Connected / unverified | “เชื่อมต่อแล้ว รอยืนยันตัวตน” ยังไม่แสดงตรายืนยัน ปิดงานที่ต้องใช้สิทธิ์จนกว่าจะผ่านการตรวจ |
| Wrong network | แสดงเครือข่ายจริงและเครือข่ายที่ต้องใช้พร้อมวิธีเปลี่ยน บล็อกคำสั่งที่เสี่ยง ห้ามเปลี่ยนเครือข่ายเงียบ ๆ |
| Verified | แสดงชื่อเช่น BlockNova.Gold ด้วย Cyan พร้อมสัญลักษณ์ คำกำกับและเครือข่ายจริง แยก Mainnet 1932 และ Testnet 1933 ด้วยข้อความชัดเจน |
| Expired / changed / revoked | เอาตรายืนยันออกทันที ล้างข้อมูลที่ผูกเซสชัน ปิดงานที่ต้องใช้สิทธิ์ ตรวจสถานะใหม่ก่อนแสดงข้อมูลส่วนตัว |

หนึ่ง Web App ผูกหนึ่งเซสชันตามขอบเขตของแอป การเปลี่ยน Gold ID ให้ Disconnect แล้ว Connect ใหม่ บังคับผลทุกแท็บในแอปเดียวกันตาม GWEB คงเซสชันของแอปอื่น ชื่อที่ซื้อขายได้ไม่ใช่ตัวตัดสินสิทธิ์ในไฟล์หรือประวัติเดิม

### Transactions and data

1. **Review** แสดงการกระทำ จากบัญชีใด ผู้รับหรือสัญญา จำนวน หน่วย เครือข่าย ค่าธรรมเนียม และผลที่คาดหมายก่อนขออนุมัติ แยกคำขอเข้าสู่ระบบออกจากการลงนามธุรกรรม
2. **Approve** ให้ผู้ใช้ตัดสินใจใน Wallet แสดงสถานะรอและทางออก หากบัญชีหรือเครือข่ายเปลี่ยนให้ยกเลิกข้อมูลก่อนส่งและทบทวนใหม่
3. **Pending** แสดง transaction hash เมื่อมี พร้อมลิงก์ explorer ที่กำหนดสำหรับเครือข่ายนั้น เมื่อผลไม่แน่ชัดให้ “ตรวจสถานะ” ก่อนเสนอทำซ้ำ
4. **Result** แยกยืนยันสำเร็จ ล้มเหลว ถูกปฏิเสธ และยังตรวจไม่ได้ เก็บใบรับหรือรหัสอ้างอิงเมื่อมี ห้ามส่งคำสั่งเดิมซ้ำอัตโนมัติ
5. **Tables / charts** หัวตารางและหน่วยชัดเจน ตัวเลขชิดขวา ระบุทิศทางพร้อมคำ เช่น “ซื้อ” หรือ “ขาย” กราฟมีสรุปข้อความและข้อมูลทางเลือกที่เข้าถึงได้
6. **Async views** แสดงกำลังโหลด ไม่มีข้อมูล ไม่พบตามตัวกรอง ข้อมูลเก่า ออฟไลน์ และผิดพลาดแยกกัน ให้ทางออกที่เหมาะกับแต่ละกรณี เช่น ล้างตัวกรอง หรือดึงข้อมูลใหม่

### Application profiles

| กลุ่ม | สิ่งที่ปรับได้ในขอบเขต CI |
|---|---|
| GoldID.Gold / YourName.Gold | เน้นช่องค้นหา แยกชื่อว่าง มีผู้จดแล้ว และตรวจสอบไม่ได้ ชื่อที่ค้นหาเป็นตัวอย่าง ห้ามให้ตรายืนยันตัวตน |
| GoldWallet.Gold / Validator.Gold / GoldScan.Gold | เน้นบัญชี เครือข่าย ยอด และเวลาตรวจล่าสุด ปิดบังยอดได้เมื่อแอปรองรับ |
| xChange.Gold / mySwap.Gold / MyShop.Gold | จัดลำดับจำนวน ค่าธรรมเนียม ทิศทาง และปุ่มตรวจทาน ทำหน้ายืนยันเต็มความกว้างบนมือถือ |
| AIpedia.Gold / GoldMail.Gold / GoldChat.Gold | เพิ่มพื้นที่อ่าน ใช้ความกว้างราว 65ch แยกผู้เขียน แหล่งอ้างอิงและเวลา |
| GoldTube.Gold / FaceGold.Gold | ให้เนื้อหาเด่น คงการนำทาง คำบรรยายและตัวควบคุมที่ใช้แป้นพิมพ์ได้ |
| GoldCloud.Gold | แยกพื้นที่ใช้จริง ยอดจอง และโควตา แยก Pause, Drain, Revoke และ Disconnect อธิบายผลต่อเครื่องก่อนยืนยัน |

## Do's and Don'ts

### Definition of done

- [ ] ใช้ token ร่วม ไม่มีค่าสีแบรนด์ใหม่ฝังในคอมโพเนนต์ มีโลโก้และตัวสะกดที่อนุมัติ หรือใช้ชื่อข้อความเมื่อยังไม่มีไฟล์
- [ ] ตรวจจอ 320, 390, 768, 1024 และ 1440px ทั้งไทยและอังกฤษ ตรวจการซูม 200% ตัวเลขยาว ตัวตนยาว และลำดับ focus
- [ ] ทดสอบ Tab, Shift+Tab, Enter, Space, Escape และปุ่มลูกศรตามชนิดคอมโพเนนต์ มี focus ชัดเจนและไม่ถูกบัง ทุกงานทำได้ด้วยแป้นพิมพ์
- [ ] ตรวจความเปรียบต่างทุกสถานะ รวม hover, focus และ error ตรวจเป้ากดมือถือ 44px ขึ้นไป ทดสอบ screen reader และ reduced motion
- [ ] ตรวจโหลด ว่าง ข้อมูลเก่า ผิดพลาด และการลองใหม่ ตรวจยกเลิก Wallet เปลี่ยนบัญชี ผิดเครือข่ายและคำสั่งซ้ำเมื่อเกี่ยวข้อง
- [ ] แนบภาพก่อนและหลัง รายการทดสอบที่รันจริง ข้อยกเว้น และผลต่อ flow เดิม ห้ามรายงานสิ่งที่ยังไม่ได้ทดสอบว่าผ่าน

### Adoption

เริ่มจากหน้าที่พัฒนาใหม่ สำหรับแอปออนไลน์ให้ย้ายทีละคอมโพเนนต์ ทดสอบการเข้าสู่ระบบและธุรกรรมเดิมก่อนเผยแพร่ บันทึกข้อยกเว้นพร้อมเหตุผล ผู้รับผิดชอบและวันทบทวนในโปรเจกต์นั้น ห้ามนำค่าทดลองเฉพาะแอปกลับไปเปลี่ยน CI กลางโดยอัตโนมัติ

**References** · [DESIGN.md format](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/)
