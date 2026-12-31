# KRATOM-SAMSEE-POS v16.0.5

ท่อมกันเอง KRATOM POS SAMSEE — Production Ready · Commercial Grade

## ✨ v16.0.5 — Audit Fix Pack
- **Security:** ลบ LINE Token/Secret ออกจากโค้ด — ใช้ Script Properties เท่านั้น
- **Stock:** `readStockBalance` ใช้ `numRows = lastRow - 1` ตาม Sheet API จริง
- **LINE Bot:** กัน `QR_handleMessage` ด้วย `typeof` + try/catch
- **parseCommand:** ตัดคำสั่งซ้ำที่ทับกัน (สัปดาห์นี้ / ตัวชี้วัด / แบ่งกลุ่มลูกค้า)
- **Analytics:** แสดง `rASP` (Avg Selling Price) + วันที่/ต้นทุนตรงกับ POS
- **PWA:** `sw.js` cache `analytics.html` · `manifest.json` เป็น JSON บริสุทธิ์
- **Stock delete reverse** (v16.0.3): ลบรายการแล้วคืนสต็อกถูกต้อง

## Deploy (เริ่มใช้งานจริง)

### 1) Google Apps Script
1. สร้าง Google Sheet → Extensions → Apps Script
2. วาง `Code.gs` ทั้งไฟล์ → Save
3. **Project Settings → Script properties** เพิ่ม:
   - `LINE_CHANNEL_ACCESS_TOKEN` = (จาก LINE Developers)
   - `LINE_CHANNEL_SECRET` = (จาก LINE Developers)
   - `LINE_ADMIN_USER_ID` = Uxxxxxxxx (User ID ของแอดมิน)
4. Run `setupSpreadsheet` (ครั้งแรก)
5. Deploy → New deployment → Web app
   - Execute as: **Me**
   - Who has access: **Anyone**
6. คัดลอก Web App URL

### 2) LINE Developers
1. Messaging API → Webhook URL = Web App URL
2. เปิด Use webhook
3. **Revoke token เก่า** ถ้าเคย hardcode ในโค้ด แล้วออก token ใหม่ใส่ Script Properties

### 3) Frontend
1. อัปโหลด `index.html`, `dashboard.html`, `analytics.html`, `web-console.js`, `sw.js`, `manifest.json`
2. ใส่ API URL ในหน้า Settings ของแอป

## ไฟล์ในแพ็ก
| ไฟล์ | หน้าที่ |
|------|--------|
| `Code.gs` | Backend เต็ม (POS + Stock + LINE Bot + BI replies) |
| `index.html` | POS ขาย / สต็อก / ตั้งค่า |
| `dashboard.html` | Executive BI Dashboard |
| `analytics.html` | Advanced Analytics |
| `web-console.js` | คอนโซลคำสั่ง |
| `sw.js` / `manifest.json` | PWA |
| `setupSecrets.gs` | ตัวช่วยตั้ง Script Properties (optional) |

## สต็อก
- ความจริงอยู่ที่ `StockBalance` + `StockHistory`
- ลบรายการขาย (OUT) → คืน balance อัตโนมัติ
- ถ้าเพี้ยน: เรียก action `REBUILD_STOCK`
