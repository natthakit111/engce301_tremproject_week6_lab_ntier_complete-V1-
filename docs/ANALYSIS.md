# 📊 ANALYSIS.md
## N-Tier Architecture Analysis (Week 6)

**Course:** ENGCE301 - Software Design and Development  
**Student:** ณัฐกิตติ์ ยั่งยืนปิยรัตน์  
**Architecture:** N-Tier Architecture (Single VM)  
**Technologies:** Nginx, Node.js (Express), PostgreSQL  

---

# 1. Overview

ใน Lab สัปดาห์ที่ 3–6 ได้มีการทดลองสถาปัตยกรรมซอฟต์แวร์หลายรูปแบบ  
เพื่อให้เข้าใจการออกแบบระบบ Web Application ตั้งแต่ระดับพื้นฐานไปจนถึงระดับ Production

| Week | Architecture |
|-----|-------------|
| Week 3 | Monolithic Architecture |
| Week 4 | Layered Architecture |
| Week 5 | Client-Server Architecture |
| Week 6 | N-Tier Architecture |

ระบบที่สร้างในสัปดาห์นี้คือ **Task Board System**  
ซึ่งใช้ N-Tier Architecture เพื่อแยกหน้าที่ของระบบออกเป็นหลาย Tier

```
Browser
   ↓
Nginx (Web Server)
   ↓
Node.js (Application Server)
   ↓
PostgreSQL (Database Server)
```

การแยกระบบแบบนี้ช่วยให้

- ระบบมีความปลอดภัยมากขึ้น
- สามารถ scale ได้ง่าย
- บำรุงรักษาได้ง่ายขึ้น

---

# 2. Architecture Comparison (Week 3-6)

## 2.1 Monolithic Architecture

### Structure

```
Frontend + Backend + Database
           ↓
      Single Application
```

### Characteristics

- ทุกส่วนของระบบอยู่ในโปรแกรมเดียว
- ทำงานใน Process เดียว
- ใช้ SQLite เป็นฐานข้อมูล

### Advantages

- โครงสร้างง่าย
- พัฒนาเร็ว
- เหมาะสำหรับโปรเจกต์ขนาดเล็ก

### Disadvantages

- Scale ยาก
- หากระบบล่มจะล่มทั้งระบบ
- แก้ไขหรือเพิ่ม feature ยากเมื่อระบบใหญ่ขึ้น

---

## 2.2 Layered Architecture

### Structure

```
Controller
   ↓
Service
   ↓
Repository
   ↓
Database
```

### Characteristics

- แยกโค้ดตามหน้าที่ (Separation of Concerns)
- โครงสร้างอ่านง่ายขึ้น
- ใช้ pattern ที่นิยมใน backend development

### Advantages

- บำรุงรักษาง่าย
- แยก business logic ออกจาก data access
- โค้ดมีความเป็นระบบมากขึ้น

### Disadvantages

- ยังทำงานใน Process เดียว
- ยังไม่ใช่การแยก infrastructure จริง
- scalability ยังจำกัด

---

## 2.3 Client-Server Architecture

### Structure

```
Client (Browser)
        ↓
Server (Node.js API)
        ↓
Database
```

### Characteristics

- แยก frontend และ backend
- ใช้ REST API
- สื่อสารผ่าน HTTP

### Advantages

- Frontend และ Backend พัฒนาแยกกันได้
- รองรับผู้ใช้หลายคน
- สามารถ deploy แยกกันได้

### Disadvantages

- Server ต้องรับ request ทั้งหมด
- Static files serve โดย Node.js
- ยังไม่มี reverse proxy

---

## 2.4 N-Tier Architecture

### Structure

```
Browser
   ↓ HTTPS
Nginx (Web Server)
   ↓ HTTP
Node.js (Application Server)
   ↓ TCP
PostgreSQL (Database)
```

### Characteristics

- แยกระบบเป็นหลาย Tier
- ใช้ Reverse Proxy
- ใช้ Production Database

### Advantages

- Security สูงขึ้น
- Performance ดีขึ้น
- สามารถ scale แต่ละ tier ได้

### Disadvantages

- ระบบซับซ้อนขึ้น
- ต้องดูแลหลาย services
- debugging ยากขึ้น

---

# 3. Layer vs Tier

## Layer

Layer คือการแบ่งระบบตามหน้าที่ของโค้ด

```
Controller
Service
Repository
```

Layer เหล่านี้สามารถทำงานใน **Process เดียวกัน**

---

## Tier

Tier คือการแบ่งระบบตามตำแหน่งทางกายภาพ

```
Web Server
Application Server
Database Server
```

แต่ละ Tier ทำงานเป็น **process หรือ machine แยกกัน**

---

## Comparison

| Feature | Layer | Tier |
|------|------|------|
| Separation | Logical | Physical |
| Deployment | Same Process | Different Process |
| Communication | Function Call | Network |
| Example | MVC | Web/App/DB |

---

# 4. Request Flow

การทำงานของระบบเมื่อผู้ใช้ส่ง request

### Step 1 – Browser Request

ผู้ใช้เปิด

```
https://taskboard.local
```

Browser ส่ง HTTPS request ไปยัง Nginx

---

### Step 2 – SSL Termination

Nginx ทำหน้าที่

- ถอดรหัส HTTPS
- ตรวจสอบ routing

---

### Step 3 – Static File Serving

หาก request เป็น

```
/css
/js
/index.html
```

Nginx จะส่งไฟล์จาก

```
/var/www/taskboard
```

---

### Step 4 – API Request

หาก request เป็น

```
/api/*
```

Nginx จะส่งต่อไปยัง

```
http://localhost:3000
```

---

### Step 5 – Backend Processing

Node.js จะทำงานตาม Layer

```
Controller
   ↓
Service
   ↓
Repository
```

---

### Step 6 – Database Query

Node.js ส่ง SQL query ไปยัง PostgreSQL

```
SELECT
INSERT
UPDATE
DELETE
```

---

### Step 7 – Response

```
Database → Node.js → Nginx → Browser
```

Browser จะแสดงผลข้อมูลที่ได้รับ

---

# 5. Security Improvements

Week 6 มีการเพิ่ม security หลายส่วน

## HTTPS

ใช้ SSL/TLS เพื่อ

- ป้องกันการดักข้อมูล
- encrypt traffic

---

## Reverse Proxy

Nginx ทำหน้าที่เป็น gateway

```
Internet
   ↓
Nginx
   ↓
Node.js
```

Node.js ไม่ถูกเปิด public โดยตรง

---

## Database Isolation

Database ทำงานเฉพาะภายในเครื่อง

```
localhost:5432
```

ไม่สามารถเข้าถึงจากภายนอกได้

---

# 6. Performance Improvements

## Static File Serving

Nginx สามารถ serve

```
HTML
CSS
JavaScript
```

ได้เร็วกว่า Node.js

---

## Gzip Compression

ลดขนาดข้อมูลที่ส่งผ่าน network

---

## Database Index

ใช้ index เพื่อเพิ่มความเร็วในการ query

```
idx_tasks_status
idx_tasks_priority
```

---

# 7. Scalability

## Horizontal Scaling

สามารถเพิ่มจำนวน Application Server

```
          Nginx
            │
            ▼
   ┌────────┼────────┐
   ▼        ▼        ▼
Node.js #1  Node.js #2  Node.js #3
```

Nginx จะทำหน้าที่เป็น **Load Balancer**

---

## Database Scaling

สามารถเพิ่ม

```
Read Replicas
```

เพื่อรองรับผู้ใช้จำนวนมาก

---

# 8. Conclusion

จากการทดลอง Week 3-6 พบว่า

| Architecture | Complexity | Scalability | Production Ready |
|---|---|---|---|
| Monolithic | Low | Low | ❌ |
| Layered | Medium | Low | ❌ |
| Client-Server | Medium | Medium | ⚠️ |
| N-Tier | High | High | ✅ |

N-Tier Architecture เหมาะสำหรับ **Production Web Systems**

เนื่องจาก

- แยกระบบเป็นหลาย Tier
- เพิ่มความปลอดภัย
- รองรับผู้ใช้จำนวนมาก

อย่างไรก็ตามระบบมีความซับซ้อนมากขึ้น  
จึงต้องมีการจัดการระบบและ monitoring ที่ดี

---

# 9. Technologies Used

| Tier | Technology | Role |
|---|---|---|
| Web Tier | Nginx | Reverse Proxy / HTTPS |
| App Tier | Node.js + Express | REST API / Business Logic |
| Data Tier | PostgreSQL | Database |

---

# 10. Future Improvements

สามารถพัฒนาระบบต่อได้โดยเพิ่ม

- Docker Deployment
- Kubernetes
- Load Balancer
- Database Replication
- CI/CD Pipeline

เพื่อให้ระบบรองรับ **Production Scale** ได้ดียิ่งขึ้น

---

✅ **End of Analysis**