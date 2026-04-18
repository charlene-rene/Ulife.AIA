# uLife AIA — Insurance Premium Calculator

PWA (Progressive Web App) สำหรับคำนวณเบี้ยประกัน AIA

---

## วิธี Deploy บน Vercel (ฟรี)

### ขั้นตอนที่ 1 — อัปโหลดโค้ด
1. สมัคร [GitHub](https://github.com) (ฟรี)
2. สร้าง repository ใหม่ชื่อ `ulife-aia`
3. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้

### ขั้นตอนที่ 2 — Deploy บน Vercel
1. สมัคร [vercel.com](https://vercel.com) (ฟรี) ด้วย GitHub account
2. กด **"Add New Project"**
3. เลือก repository `ulife-aia`
4. กด **"Deploy"** — รอประมาณ 1 นาที
5. ได้ลิงก์เช่น `ulife-aia.vercel.app`

### ขั้นตอนที่ 3 — ติดตั้งบน iPhone
1. เปิดลิงก์ใน **Safari** (ต้องเป็น Safari เท่านั้น)
2. กดปุ่ม Share (กล่องมีลูกศรขึ้น)
3. เลือก **"Add to Home Screen"**
4. ตั้งชื่อ `uLife AIA` → กด Add
5. ไอคอนจะปรากฏบน Home Screen เหมือนแอพ

---

## แชร์ให้คนอื่น
ส่งลิงก์ `ulife-aia.vercel.app` ได้เลย
คนอื่นก็ทำขั้นตอนที่ 3 เพื่อติดตั้งบนมือถือตัวเองได้

---

## โครงสร้างไฟล์
```
ulife-aia/
├── app/
│   ├── layout.js      — PWA meta tags
│   └── page.js        — หน้าหลัก
├── components/
│   └── Calculator.js  — โค้ดคำนวณเบี้ย
├── public/
│   ├── manifest.json  — PWA config
│   ├── icon-192.png   — App icon
│   ├── icon-512.png   — App icon (ใหญ่)
│   └── apple-touch-icon.png — iOS icon
├── next.config.js
└── package.json
```
