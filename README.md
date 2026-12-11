# คู่มือติดตั้งระบบเช็คชื่อกิจกรรมวิทยาลัย (LINE LIFF + GitHub Pages + Google Apps Script + Google Sheets)

แพ็กเกจนี้ประกอบด้วยโค้ดครบทั้งระบบพร้อมใช้งาน แบ่งเป็น 2 ส่วนหลัก:

| โฟลเดอร์ / ไฟล์ | หน้าที่ |
| :--- | :--- |
| `backend/Code.gs` | โค้ด Google Apps Script (แชทบอท LINE, ซิงก์ Google Form, API เช็คชื่อ, ล็อก GPS/เวลา/เครื่อง, แจ้งเตือนครูที่ปรึกษา) |
| `frontend/config.js` | ไฟล์ตั้งค่า URL ของ Google Apps Script และ LINE LIFF ID |
| `frontend/index.html` | หน้าเช็คชื่อสำหรับนักศึกษา (เปิดกล้องในเว็บ + MediaPipe ตรวจจับใบหน้า + GPS เรียลไทม์) |
| `frontend/admin.html` | หน้าจัดการสำหรับแอดมิน (เพิ่มกิจกรรม/หลายรอบต่อวัน, ปักหมุด GPS บนแผนที่, จัดการครู, ส่งแจ้งเตือน LINE) |


## ขั้นตอนที่ 1: เตรียม Google Sheets และ Google Form

1. สร้าง **Google Sheet** ใหม่ 1 ไฟล์ (เช่น ตั้งชื่อว่า `ระบบเช็คชื่อกิจกรรมวิทยาลัย`)
2. สร้าง **Google Form** ใหม่สำหรับลงทะเบียนนักศึกษา โดยมีคำถาม 4 ข้อเรียงลำดับดังนี้:
   - ข้อ 1: **LINE User ID** (คำตอบสั้นๆ — ระบุคำอธิบายว่า *"ห้ามแก้ไขข้อมูลช่องนี้"*)
   - ข้อ 2: **รหัสนักศึกษา** (คำตอบสั้นๆ)
   - ข้อ 3: **ชื่อ-นามสกุล** (คำตอบสั้นๆ)
   - ข้อ 4: **ห้องเรียน / แผนก** (คำตอบสั้นๆ หรือแบบเลือกตอบ เช่น `ปวช.1/1`, `ปวช.1/2` เพื่อให้ชื่อห้องตรงกับครูที่ปรึกษา 100%)
3. ใน Google Form ไปที่แท็บ **การตอบกลับ** -> กดไอคอน **ลิงก์ไปยังชีต** -> เลือก **เลือกสเปรดชีตที่มีอยู่** แล้วเลือกไฟล์ Google Sheet จากข้อ 1
4. สร้าง **ลิงก์กรอกข้อมูลล่วงหน้า (Pre-filled Link)**:
   - กดจุด 3 จุดมุมขวาบนของ Google Form -> เลือก **รับลิงก์ที่กรอกข้อมูลล่วงหน้า**
   - พิมพ์คำว่า `LINE_UID_PLACEHOLDER` ในช่อง **LINE User ID** (ช่องอื่นเว้นว่างไว้)
   - กด **รับลิงก์** -> กด **คัดลอกลิงก์** เก็บไว้ใส่ใน `Code.gs`
   https://docs.google.com/forms/d/e/1FAIpQLScBuO13DHrMBffHUIj1Kb4vqBhb1kW2Uegipudv2Vx3tp89WQ/viewform?usp=pp_url&entry.1425568177=LINE_UID_PLACEHOLDER

## ขั้นตอนที่ 2: ติดตั้ง Google Apps Script (หลังบ้าน)

1. เปิดไฟล์ Google Sheet -> ไปที่เมนู **ส่วนขยาย (Extensions)** -> **Apps Script**
2. ลบโค้ดเดิมทั้งหมด แล้วคัดลอกโค้ดจากไฟล์ `backend/Code.gs` มาวาง
3. แก้ไขค่าใน `CONFIG` ด้านบนสุดของ `Code.gs`:
   - `ADMIN_PIN`: ตั้งรหัสผ่านสำหรับหน้าแอดมิน
   - `GOOGLE_FORM_PREFILL_URL`: วางลิงก์ Pre-filled Form จากขั้นตอนที่ 1
   - *(ค่า `LINE_CHANNEL_ACCESS_TOKEN` และ `LIFF_STUDENT_URL` จะนำมาใส่ในขั้นตอนที่ 3–4)*
4. กดปุ่ม **บันทึก** แล้วเลือกฟังก์ชัน `setupDatabase` จากเมนูด้านบน -> กด **เรียกใช้ (Run)** เพื่อสร้างชีต `Students`, `Advisors`, `Events`, `Checkins` อัตโนมัติ (กดอนุญาตสิทธิ์เมื่อระบบถาม)
5. ตั้งค่า **Trigger** ให้ซิงก์ Google Form อัตโนมัติ:
   - เมนูซ้ายเลือก **ทริกเกอร์ (รูปนาฬิกา)** -> กด **+ เพิ่มทริกเกอร์**
   - เลือกฟังก์ชัน: `onFormSubmit`
   - เลือกแหล่งที่มาของเหตุการณ์: **จากสเปรดชีต**
   - เลือกประเภทเหตุการณ์: **เมื่อส่งฟอร์ม (On form submit)** -> กดบันทึก
6. กดปุ่ม **ทำให้ใช้งานได้ (Deploy)** -> **การทำให้ใช้งานได้รายการใหม่ (New deployment)**:
   - ประเภท: **เว็บแอป (Web app)**
   - ดำเนินการในชื่อ: **ฉัน (Me)**
   - ผู้ที่มีสิทธิ์เข้าถึง: **ทุกคน (Anyone)**
   - กด Deploy แล้วคัดลอก **Web App URL** (ลงท้ายด้วย `/exec`) เก็บไว้

## ขั้นตอนที่ 3: อัปโหลดหน้าเว็บขึ้น GitHub Pages (ฟรี)

1. เปิดไฟล์ `frontend/config.js` แล้วนำ **Web App URL** จากขั้นตอนที่ 2 มาใส่ใน `GAS_API_URL`
2. สร้าง Repository ใหม่บน GitHub (ตั้งเป็น **Public**) เช่น `college-attendance`
3. อัปโหลดไฟล์ทั้ง 3 ไฟล์ในโฟลเดอร์ `frontend/` (`index.html`, `admin.html`, `config.js`) ขึ้นไปไว้ที่ root ของ Repository
4. ไปที่ **Settings** -> **Pages** -> ตรง Branch เลือก `main` และโฟลเดอร์ `/ (root)` -> กด **Save**
5. รอประมาณ 1–2 นาที จะได้ URL เว็บไซต์ เช่น:
   - หน้านักศึกษา: `https://<username>.github.io/college-attendance/`
   - หน้าแอดมิน: `https://<username>.github.io/college-attendance/admin.html`

## ขั้นตอนที่ 4: ตั้งค่า LINE Official Account, Messaging API และ LINE LIFF

1. เข้าไปที่ [LINE Developers Console](https://www.google.com/search?q=https%3A%2F%2Fdevelopers.line.biz%2Fconsole%2F) และสร้าง Provider + Channel 2 ตัวภายใต้ Provider เดียวกัน:
   - **Channel 1: Messaging API** (สำหรับแชทบอทและส่งแจ้งเตือนครู)
     - คัดลอก **Channel access token (long-lived)** ไปใส่ใน `CONFIG.LINE_CHANNEL_ACCESS_TOKEN` ใน `Code.gs`
     - นำ **Web App URL** ของ Google Apps Script ไปใส่ในช่อง **Webhook URL** แล้วเปิด **Use webhook**
     - ปิด Auto-reply messages ใน LINE Official Account Manager
   - **Channel 2: LINE Login** (สำหรับสร้าง LIFF)
     - ไปที่แท็บ **LIFF** -> กด **Add**
     - **Size**: `Full`
     - **Endpoint URL**: ใส่ URL หน้านักศึกษาบน GitHub Pages (`https://<username>.github.io/college-attendance/`)
     - **Scopes**: ติ๊ก `profile`, `openid`
     - กด Add จะได้ **LIFF ID** และ **LIFF URL** (`https://liff.line.me/...`)
2. นำ **LIFF ID** ไปใส่ใน `frontend/config.js` (`LIFF_ID_STUDENT`) แล้วอัปเดตไฟล์ขึ้น GitHub
3. นำ **LIFF URL** และ **Channel access token** ไปใส่ใน `backend/Code.gs` จากนั้นกด **Deploy -> Manage deployments -> แก้ไข (ไอคอนดินสอ) -> Version: New version -> Deploy** *(ทุกครั้งที่แก้ `Code.gs` ต้อง Deploy เป็น New version เพื่อให้ URL เดิมอัปเดตโค้ดใหม่)*

## ขั้นตอนการใช้งานจริง

1. **นักศึกษา:** แอดเพื่อนแชทบอท -> พิมพ์ `สมัครสมาชิก` -> กดลิงก์ Google Form กรอกข้อมูล 1 ครั้ง -> เมื่อถึงเวลากิจกรรม พิมพ์ `เช็คชื่อ` -> เปิดกล้องสแกนใบหน้า + เช็ค GPS แล้วกดส่ง
2. **ครูที่ปรึกษา:** แอดเพื่อนแชทบอท -> พิมพ์ `ลงทะเบียนครู ชื่อ-นามสกุล ห้องเรียน` (เช่น `ลงทะเบียนครู อ.สมชาย ปวช.1/1`)
3. **แอดมิน:** เปิดหน้า `admin.html` -> ใส่ PIN -> เพิ่มกิจกรรมพร้อมปักหมุด GPS และตั้งวันเวลา/รอบ -> หลังจบกิจกรรม เข้าแท็บ **สรุปคนขาด & แจ้งเตือน LINE** แล้วกดส่งรายงานไปยังครูที่ปรึกษาแต่ละห้องได้เลย
