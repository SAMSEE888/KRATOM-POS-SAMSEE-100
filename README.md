# KRATOM-SAMSEE-POS v16.0.3

ท่อมกันเอง KRATOM POS SAMSEE — Production Ready · Commercial Grade

## ✨ v16.0.3 FIX — ลบรายการแล้วคืนสต็อกอัตโนมัติ 100%
- **FIX หลัก:** เมื่อลบรายการขาย (OUT) หรือรับเข้า (IN) ระบบจะคืน/ถอนสต็อกใน `StockBalance` ให้ถูกต้องทันที
- ลบ OUT (ขาย) → เพิ่ม balance กลับ + ลด outTotal
- ลบ IN (รับเข้า) → ลด balance กลับ + ลด inTotal
- จับคู่ชื่อสินค้าแบบ trim + case-insensitive (ลดเคสชื่อไม่ตรง)
- แก้ `readStockBalance` อ่านครบทุกแถว (เดิมพลาดแถวสุดท้าย)
- บันทึก StockHistory เป็น `delete_reverse` เพื่อ audit trail
- Frontend (index + dashboard) อัปเดต stock cache ฝั่ง client ให้ตรงกัน

## ✨ Product Stats / Analytics
- สถิติสินค้าทุกตัว: จำนวนขาย / รายได้ / กำไร / Margin / สัดส่วนตลาด
- ตารางยอดขายรายวัน + ตัวกรองช่วงเวลา
- Dashboard ↔ Index sync เสถียร

## Deploy (เริ่มใช้งานจริง)
1. สร้าง Google Sheet ใหม่ → Extensions → Apps Script
2. วางโค้ด `Code.gs` ทั้งไฟล์ → Save
3. Run ฟังก์ชัน `setupSpreadsheet` หรือ `installSystem` (ครั้งแรก)
4. Deploy → New deployment → Web app
   - Execute as: Me
   - Who has access: Anyone
5. คัดลอก Web App URL ไปใส่ในหน้า Settings ของ index.html / dashboard.html
6. (ถ้ามี LINE) ตั้ง Webhook URL เดียวกันใน LINE Developers
7. อัปโหลด HTML/JS ไป Netlify / Vercel / GitHub Pages หรือ host เอง

## ไฟล์ในแพ็ก
- `Code.gs` — Backend เต็ม (POS API + Stock + LINE)
- `index.html` — POS ลูกค้า / บันทึกขาย / สต็อก
- `dashboard.html` — BI Dashboard
- `analytics.html` — Advanced Analytics (addon)
- `web-console.js` / `sw.js` / `manifest.json` — PWA + console
- `setupSecrets.gs` — ตั้งค่า secret (optional)

## Links (ตัวอย่าง)
- GAS: ใส่ URL จาก Deploy ของคุณ
- Live: ตาม host ที่คุณ deploy

## หมายเหตุสต็อก
- แหล่งความจริงคือ sheet `StockBalance` + `StockHistory`
- ถ้าสต็อกเพี้ยนจากข้อมูลเก่า: เรียก action `REBUILD_STOCK` จาก API เพื่อคำนวณใหม่จาก Logs ทั้งหมด
