# KRATOM-SAMSEE-POS v16.0.3 + Advanced Analytics Pro

ท่อมกันเอง KRATOM POS SAMSEE — Production Ready Commercial System

## ไฟล์ในโปรเจกต์

| ไฟล์ | คำอธิบาย |
|------|----------|
| `Code.gs` | Backend เต็ม (POS API + LINE Bot + StockBalance + 41 KPIs) |
| `index.html` | หน้า POS หลัก + เครื่องคิดเลข + Inventory + BI พื้นฐาน |
| `dashboard.html` | Executive Dashboard |
| **`analytics.html`** | **Advanced Analytics Pro (ใหม่)** — วิเคราะห์ขั้นสูง |
| `web-console.js` | Command Console 47+ คำสั่ง |
| `manifest.json` | PWA Manifest (อัปเดต shortcut Analytics) |
| `sw.js` | Service Worker |

## ✨ analytics.html — Advanced Analytics Pro

หน้าวิเคราะห์ระดับมืออาชีพ ครบทุกมิติธุรกิจ:

### 1. ภาพรวม Executive
- KPI หลัก (รายได้ · ปริมาณ · กำไร · Margin · ATV · Velocity)
- การเติบโตเทียบช่วงก่อนหน้า
- Insights อัตโนมัติ

### 2. วิเคราะห์การเงิน
- Profit & Loss Statement เต็มรูปแบบ
- Break-Even Analysis + Margin of Safety
- Financial Ratios (GM / NM / Expense Ratio / COGS Ratio)
- โครงสร้างต้นทุน + สัดส่วนชำระเงิน (Chart)

### 3. วิเคราะห์สินค้า
- Performance Matrix (ขาย / รายได้ / กำไร / Margin / Share / Velocity / ABC)
- Pareto Chart (80/20)
- ABC Analysis สรุปกลุ่ม
- Dead Stock & Low Performers

### 4. แนวโน้ม & พยากรณ์
- แนวโน้มรายวัน (รายได้ + ปริมาณ)
- แนวโน้มรายสัปดาห์
- พยากรณ์ 7/30 วัน (Moving Average)
- Growth Rates

### 5. KPI & Scorecard
- Business Health Score (0–100)
- Sales KPIs + Operational KPIs
- เป้าหมาย vs ผลจริง (จาก Config)

### 6. รูปแบบการขาย
- Heatmap จันทร์–อาทิตย์
- รูปแบบตามชั่วโมง
- สัดส่วนเงินสด / โอน

### 7. วิเคราะห์ขั้นสูง
- HHI (Concentration Index)
- Inventory Velocity
- Anomaly Detection
- แนะนำเชิงกลยุทธ์อัตโนมัติ

### ตัวกรอง
- วันนี้ / เมื่อวาน / สัปดาห์นี้ / เดือนนี้ / เดือนก่อน
- 7 / 30 / 90 วัน / ทั้งหมด
- กำหนดเอง (วัน-เดือน-ปี)
- กรองตามสูตร (ฝาแดง / BM / Original)

## การใช้งาน
1. อัปโหลดไฟล์ทั้งหมดไปยัง Netlify / Vercel / GitHub Pages
2. ตั้งค่า API URL จากหน้า POS (Settings)
3. เปิด `analytics.html` หรือใช้ shortcut จาก PWA
4. ข้อมูลดึงจาก Google Sheets ผ่าน API แบบเรียลไทม์ (หรือ localStorage)

## Deploy GAS
1. สร้าง Google Sheet → Extensions → Apps Script
2. วาง `Code.gs` ทั้งไฟล์
3. Run `installSystem`
4. Deploy > New deployment > Web app (Execute as: Me, Access: Anyone)
5. นำ URL ไปใส่ในหน้า POS Settings

## Links
- GAS Example: https://script.google.com/macros/s/AKfycbx-0X87ItbJet3Yf-0wPOs5hyG4j_7XAZwHtKdj_qsA3UQWxRXoyMbD_vsLfitHZTYeKw/exec
- Live: https://kratompos.netlify.app
