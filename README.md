# KRATOM-SAMSEE-POS v16.0.6

Production-ready POS + LINE OA + BI · Commercial grade

## ✨ v16.0.6 — Critical Audit Fix
- **parseSaleCommand:** แปลงปี พ.ศ. 4 หลัก (`> 2400`) เป็น ค.ศ. ถูกต้อง
- **addLog:** normalize timestamp ทุกรูปแบบ + คำนวณ `total` fallback จาก qty×unitPrice
- **addLog:** ตรวจสต็อกก่อนขาย (ห้ามติดลบ) — ตั้ง `ALLOW_NEGATIVE_STOCK` ได้
- **deleteLog:** rebuild `DailyStats` ของวันที่มีการลบ
- **Quota Guard:** ใช้ `CacheService` แทนตัวแปร global (ทำงานข้าม request)
- **saveProduct:** เปลี่ยนชื่อสินค้าแล้วยังผูก `StockBalance` ตาม productId
- **LINE Admin:** จำกัดคำสั่งการเงิน + บันทึกขายผ่านแชท (เมื่อตั้ง ADMIN_USER_ID)
- **API Key:** อ่านจาก Script Properties — บังคับเมื่อมีค่า `API_KEY`
- (v16.0.5) ลบ secret ออกจากโค้ด · คืนสต็อกตอนลบ · Analytics ตัวเลขตรง

## Deploy
1. Apps Script → วาง `Code.gs` → Save
2. Script properties:
   - `LINE_CHANNEL_ACCESS_TOKEN`
   - `LINE_CHANNEL_SECRET`
   - `LINE_ADMIN_USER_ID`
   - `API_KEY` (แนะนำ) → แล้วเก็บค่าเดียวกันใน localStorage `kratom_api_key` ฝั่งเว็บ
3. Run `setupSpreadsheet` / หรือ `setupSecrets`
4. Deploy Web App (Anyone)
5. อัปโหลด HTML/JS/manifest/sw

## ไฟล์
Code.gs · index.html · dashboard.html · analytics.html · web-console.js · sw.js · manifest.json · setupSecrets.gs
