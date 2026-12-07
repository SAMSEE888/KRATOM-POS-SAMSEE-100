# ✨ ADDON: Advanced Analytics Page (v16.0.3)

## ไฟล์ใหม่ที่เพิ่ม (ไม่แก้ไฟล์เดิมใด ๆ)
- `analytics.html` — หน้าวิเคราะห์ขั้นสูงแบบมืออาชีพ

## คุณสมบัติหลัก
- **ภาพรวมธุรกิจ**: รายได้ · ปริมาณ · กำไรสุทธิ · จำนวนบิล + กราฟรายวัน + สัดส่วนสูตร
- **วิเคราะห์การเงิน**: งบ P&L · Gross/Net Margin · Break-Even · Cash Flow · อัตราส่วนการเงิน
- **วิเคราะห์สินค้า**: ABC Analysis (Pareto) · Sales Velocity · Contribution Margin · Top 5 · Dead Stock · Market Share
- **แนวโน้ม**: MoM / WoW Growth · Avg Daily Revenue · Velocity · แนวโน้มรายเดือน · รูปแบบตามวันในสัปดาห์
- **KPI & Scorecard**: เป้าหมาย vs จริง · Business Health Score (0-100) · Scorecard รายการ
- **Insights & Executive Summary**: คำแนะนำอัตโนมัติตามข้อมูลจริง

## วิธีใช้งาน
1. อัปโหลด `analytics.html` ไปยังโฟลเดอร์เดียวกับ `index.html` / `dashboard.html` (Netlify / Vercel / GitHub Pages)
2. เปิด `https://your-domain/analytics.html`
3. ระบบจะอ่าน API URL จาก localStorage เดียวกัน (`kratom_pos_apiUrl`) แล้วซิงค์ข้อมูลอัตโนมัติ
4. สามารถลิงก์จาก Sidebar ของหน้าอื่นได้ (เพิ่มเอง) หรือเปิดตรง

## หมายเหตุ
- หน้านี้เป็น Standalone 100% ไม่แก้ไข `index.html`, `dashboard.html`, `Code.gs`, `web-console.js` หรือไฟล์อื่นใด
- ใช้ Chart.js + Tailwind + Font Awesome เหมือนระบบหลัก
- รองรับตัวกรอง: เดือนนี้ / เดือนก่อน / 7-90 วัน / สัปดาห์นี้ / ทั้งหมด / กำหนดเอง
