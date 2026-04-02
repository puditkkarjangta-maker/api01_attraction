# DIT207 Class Note: สร้าง Attraction API ด้วย AI + TiDB + Vercel (ฟรี)

## 1) บทนำ
ในอดีต การสร้าง API อาจใช้เวลาหลายสัปดาห์ในการเขียนโค้ด แต่ปัจจุบันสามารถใช้เครื่องมือ AI (เช่น ChatGPT) ช่วยสร้างและ deploy ได้ภายในไม่กี่ชั่วโมง และเริ่มต้นได้แบบไม่มีค่าใช้จ่าย

สิ่งที่บทเรียนนี้ครอบคลุม:
- สร้าง REST API ด้วย AI prompts
- ตั้งค่าฐานข้อมูลฟรีด้วย TiDB Serverless
- Deploy API บน Vercel (ฟรี)

ค่าใช้จ่ายรวม: **0 บาท**

Resource ที่จะสร้าง:
- **Attraction** (`name`, `detail`, `coverimage`, `latitude`, `longitude`, `likes`)

---

## 2) สิ่งที่ต้องเตรียมก่อนเริ่ม
สมัครบัญชีฟรี:
- GitHub — สำหรับเก็บโค้ด
- Vercel — สำหรับ deploy (แนะนำสมัครด้วย GitHub)
- TiDB Cloud — สำหรับฐานข้อมูลฟรี
- ChatGPT — สำหรับช่วยสร้างโค้ด

เครื่องมือที่ต้องติดตั้ง:
- Node.js (LTS): https://nodejs.org/
- VS Code: https://code.visualstudio.com/
- Terminal / Command Prompt

---

## 3) Part 1: สร้าง Backend API ด้วย AI

### Step 1: สร้างโฟลเดอร์โปรเจกต์
```bash
d:
cd 6090059-dit207
mkdir api01_attraction
cd api01_attraction
npm init -y
code .
```

### Step 2: Prompt สำหรับให้ AI สร้าง Backend
ใช้ prompt นี้กับ ChatGPT:

```text
สร้าง RESTful API สำหรับระบบแหล่งท่องเที่ยว โดยใช้ Express.js และ mysql2 (ไม่ใช้ ORM)

โครงสร้างโปรเจกต์:
api01_attraction/
├── db.js
├── index.js
├── schema.sql
├── seed.sql
├── .env
└── routes/
    └── attractions.js

ฐานข้อมูล: TiDB
ชื่อฐานข้อมูล: attraction_db

ตาราง:
attractions (id, name, detail, coverimage, latitude, longitude, likes, created_at)

API Path: /api/attractions

API ที่ต้องมีสำหรับ resource (attractions):
- GET ทั้งหมด → คืนค่าเป็น array
- GET ตาม id → คืนค่าเป็นรายการเดียว หรือ 404
- POST → สร้างข้อมูลใหม่
- PUT → อัปเดตข้อมูลที่มีอยู่
- DELETE ตาม id → ลบข้อมูล

ข้อกำหนด:
- ใช้ port เริ่มต้น: 3333 (สำหรับพัฒนาในเครื่อง)
- ใช้ parameterized queries (เพื่อความปลอดภัย)
- ส่งข้อมูลเป็น JSON เท่านั้น
- ใช้ HTTP status code ให้ถูกต้อง (200, 201, 404, 500)
- เปิดใช้งาน CORS สำหรับทุก origin
- มีการจัดการ error
- export app สำหรับ deploy บน Vercel (serverless function)
- ให้ start server เฉพาะเมื่อไม่ใช่ production (NODE_ENV !== 'production')
- ไฟล์ .env ต้องมีตัวแปร DB_SSL
- ให้สร้างโค้ดครบทุกไฟล์ตามโครงสร้างด้านบน

เพิ่มเติม:
- คำสั่ง npm install
- ตัวอย่างไฟล์ .env พร้อมตัวแปรฐานข้อมูล
- คำสั่งทดสอบด้วย curl
```

### Step 3: คัดลอกโค้ดที่สร้างขึ้นลงไฟล์
สร้างไฟล์ตามโครงสร้าง:
- `db.js`
- `index.js`
- `schema.sql`
- `seed.sql`
- `.env`
- `routes/attractions.js`

### Step 4: ติดตั้ง dependencies
```bash
npm install express mysql2 cors dotenv
```

---

## 4) Part 2: ตั้งค่าฐานข้อมูลฟรี (TiDB)

### Step 1: สร้าง TiDB Serverless Cluster
1. เข้า https://tidbcloud.com
2. เลือก **Create Cluster** → **TiDB Serverless**
3. เลือก region ที่ใกล้ที่สุด
4. รอระบบสร้าง cluster (ประมาณ 1–2 นาที)

### Step 2: สร้างฐานข้อมูล
- เข้า SQL Editor หรือ Chat to TiDB
- รัน SQL จาก `schema.sql` และ `seed.sql`

### Step 3: รับข้อมูลเชื่อมต่อ
- ไปหน้า Overview
- คลิก Connect
- เลือกการเชื่อมต่อแบบ `.env`
- Generate password และคัดลอกค่ามาใส่ในไฟล์ `.env`

ตัวอย่าง `.env`:
```env
DB_HOST=your-tidb-host.gateway.prod.aws.tidbcloud.com
DB_PORT=4000
DB_USERNAME=xxx.root
DB_PASSWORD=your-password
DB_DATABASE=attraction
DB_SSL=true
```

> ตรวจสอบว่า `DB_SSL=true`

---

## 5) Part 3: ทดสอบ API บนเครื่อง (Local)

### Start Server
```bash
node --watch index.js
```

ควรเห็นข้อความ:
```text
Server running on port 3333
```

ทดสอบผ่าน browser/Postman:
- `http://localhost:3333/api/attractions`
- `http://localhost:3333/attractions`

### สร้าง Postman Collection ด้วย AI
Prompt ตัวอย่าง:
```text
สร้างไฟล์ Postman Collection ในรูปแบบ JSON สำหรับ API แหล่งท่องเที่ยว
Base URL: http://localhost:3333
ให้สร้างไฟล์ Postman collection แบบ export JSON ที่สามารถนำไป import ใช้งานได้
```

จากนั้น:
1. คัดลอก JSON
2. เปิด Postman → Create Workspace → Import
3. วาง JSON

---

## 6) Part 4: Deploy API ไปยัง Vercel

### สร้าง `.gitignore`
```gitignore
node_modules
.env
```

### Push ขึ้น GitHub (ผ่าน VS Code)
- เปิด Source Control (`Ctrl+Shift+G`)
- เลือก **Publish to GitHub**
- เลือก public repository

### Deploy บน Vercel
1. ไป https://vercel.com
2. Add New → Project
3. Import GitHub repository
4. เพิ่ม Environment Variables จาก `.env`
5. กด Deploy

เมื่อ deploy สำเร็จ:
- URL API เช่น `https://your-project.vercel.app/api/attractions`
- ตัวอย่าง: `https://api01-attraction-01.vercel.app/api/attractions`

ใน Postman ให้เปลี่ยน `{{base_url}}` เป็น URL ของ Vercel

---

## 7) Part 5: สร้าง API Reference
ก่อนทำ frontend ควรจัดทำเอกสาร API ให้ครบถ้วน โดยใช้ AI ช่วยจากไฟล์โค้ดจริง

Prompt ตัวอย่าง:

```text
สร้างเอกสารอ้างอิง API (API Reference) แบบสมบูรณ์สำหรับ Attraction API

ด้านล่างนี้คือไฟล์ route ของโปรเจกต์:

=== File: index.js ===
[วางเนื้อหาของไฟล์ index.js]

=== File: routes/attractions.js ===
[วางเนื้อหาของไฟล์ routes/attractions.js]

ให้สร้างเอกสารในรูปแบบ markdown โดยมีรายละเอียดดังนี้:
- Base URL: [Vercel Based URL เช่น: https://your-project.vercel.app]
- จัดกลุ่ม endpoint ตาม resource
- ในแต่ละ endpoint ให้มี:
  - HTTP method และ path
  - คำอธิบาย
  - Request body (สำหรับ POST/PUT)
  - ตัวอย่าง response
  - HTTP status codes

จัดรูปแบบให้ง่ายต่อการคัดลอกไปใช้ต่อในการพัฒนา frontend
```

แนะนำให้บันทึก API Reference ไว้ใช้ต่อในขั้นตอนสร้าง frontend
