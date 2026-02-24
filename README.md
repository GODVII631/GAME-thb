# 📚 Quiz คำยืมจากภาษาจีน

## โครงสร้างไฟล์ (flat — ทุกไฟล์อยู่ใน root)
```
quiz-flat/
├── api/
│   └── score.js     ← Serverless Function
├── home.html
├── q1.html … q20.html
├── vercel.json
└── README.md
```

---

## 🚀 Deploy บนมือถือ — ทีละขั้น

### ขั้นที่ 1 — สร้าง GitHub Repo
1. เปิด **github.com** บน browser มือถือ
2. กด **"+"** มุมบนขวา → **New repository**
3. ตั้งชื่อ `quiz-chinese` → เลือก **Public** → กด **Create repository**

### ขั้นที่ 2 — อัปโหลดไฟล์ผ่าน GitHub mobile browser
1. เข้า repo ที่สร้าง
2. กด **"uploading an existing file"** หรือ **Add file → Upload files**
3. กด **"choose your files"** → เลือกไฟล์ทั้งหมด (HTML 21 ไฟล์ + vercel.json)
   - บน iOS: กด Select All หรือเลือกทีละไฟล์ได้
   - บน Android: กด & hold ไฟล์แรก แล้ว tap ไฟล์อื่น
4. กด **Commit changes** → ✅ ไฟล์ HTML ขึ้น GitHub แล้ว

### ขั้นที่ 3 — อัปโหลดโฟลเดอร์ api/
GitHub mobile **ไม่รองรับสร้างโฟลเดอร์** ด้วยการ upload ตรง ใช้วิธีนี้แทน:
1. ใน repo กด **"Create new file"**
2. ช่อง filename พิมพ์ว่า `api/score.js` (พิมพ์ slash จะสร้างโฟลเดอร์ให้อัตโนมัติ)
3. เปิดไฟล์ `score.js` จาก ZIP → copy ทั้งหมด → paste ในช่อง content
4. กด **Commit new file** → ✅

### ขั้นที่ 4 — Import บน Vercel
1. ไป **vercel.com** → Dashboard → **Add New Project**
2. **Import Git Repository** → เลือก `quiz-chinese`
3. กด **Deploy** → รอ ~1 นาที → ได้ URL เช่น `https://quiz-chinese.vercel.app`

### ขั้นที่ 5 — เปิด KV Store (สำคัญ!)
1. Vercel Dashboard → Project → แท็บ **Storage**
2. **Create Database** → เลือก **KV** → ตั้งชื่อ → Create
3. **Connect to Project** → เลือก project → Connect
4. ไปที่ **Deployments** → กด **⋯** → **Redeploy** (ต้อง redeploy ให้ env vars มีผล)

### ขั้นที่ 6 — ทดสอบ
เปิด `https://quiz-chinese.vercel.app/api/score`
ต้องได้ `{"ok":true,...}` → พร้อมใช้งาน ✅

---

## 🎮 URL สำหรับใส่ใน ZEP
```
q1.html  →  https://quiz-chinese.vercel.app/q1.html
...
q20.html →  https://quiz-chinese.vercel.app/q20.html
home     →  https://quiz-chinese.vercel.app/home.html
```

## 🔑 รหัสครู (รีเซ็ตคะแนน)
default: **1234**
เปลี่ยนได้ใน home.html บรรทัด: `if(pw!=='1234')`
