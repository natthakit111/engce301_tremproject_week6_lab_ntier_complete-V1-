# 📋 Task Board - N-Tier Architecture (Week 6)

ENGSE207 Software Engineering Laboratory  
Week 6 – **N-Tier Architecture (Single VM)**

This project demonstrates a **3-Tier Architecture Web Application** using:

- 🌐 Nginx – Web Server + Reverse Proxy + HTTPS
- ⚙️ Node.js + Express – Backend REST API
- 🗄️ PostgreSQL – Database Server
- 💻 HTML / CSS / JavaScript – Frontend

---

## 🏗 System Architecture

This project implements **N-Tier Architecture** on a single Ubuntu VM.  
Browser → Nginx (HTTPS) → Node.js (API) → PostgreSQL (Database)

### Tier Description

| Tier | Technology | Role |
|-----|------------|------|
| Tier 1 | Nginx | Web Server, Reverse Proxy, HTTPS |
| Tier 2 | Node.js + Express | Backend API & Business Logic |
| Tier 3 | PostgreSQL | Database |

---

## 📊 Architecture Diagram

```
┌──────────────┐
│   Browser    │
│  (Frontend)  │
└──────┬───────┘
       │ HTTPS
       ▼
┌──────────────────────┐
│        Nginx         │
│ Web Server           │
│ Reverse Proxy        │
│ Port 443             │
└──────┬───────────────┘
       │ HTTP
       ▼
┌──────────────────────┐
│    Node.js + Express │
│    Backend API       │
│    Port 3000         │
└──────┬───────────────┘
       │ SQL
       ▼
┌──────────────────────┐
│  PostgreSQL Database │
│      Port 5432       │
└──────────────────────┘
```

---

## 📂 Project Structure

```
week6-ntier/
│
├── server.js
├── package.json
├── .env
├── README.md
│
├── src/
│   ├── config/
│   │   └── database.js
│   │
│   ├── models/
│   │   └── Task.js
│   │
│   ├── repositories/
│   │   └── taskRepository.js
│   │
│   ├── services/
│   │   └── taskService.js
│   │
│   ├── controllers/
│   │   └── taskController.js
│   │
│   ├── routes/
│   │   └── taskRoutes.js
│   │
│   └── middleware/
│       └── errorHandler.js
│
├── public/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── app.js
│
├── database/
│   └── init.sql
│
├── nginx/
│   └── taskboard.conf
│
├── scripts/
│   ├── start-all.sh
│   └── test-api.sh
│
└── screenshots/
```

---

## ⚙️ Installation & Setup

### 1. Clone Project

```
git clone https://github.com/yourusername/week6-ntier.git
cd week6-ntier
```

---

### 2. Install Dependencies

```
npm install
```

---

### 3. Setup Environment Variables

Create `.env`

```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=taskboard_db
DB_USER=taskboard
DB_PASSWORD=taskboard123

PORT=3000
NODE_ENV=development
```

---

### 4. Setup PostgreSQL

```
sudo -u postgres psql
```

Create database

```
CREATE USER taskboard WITH PASSWORD 'taskboard123';
CREATE DATABASE taskboard_db OWNER taskboard;
GRANT ALL PRIVILEGES ON DATABASE taskboard_db TO taskboard;
```

Run schema

```
psql -h localhost -U taskboard -d taskboard_db -f database/init.sql
```

---

### 5. Start Backend Server

```
node server.js
```

or

```
npm run dev
```

Backend API

```
http://localhost:3000/api
```

---

### 6. Setup Nginx Reverse Proxy

Copy configuration

```
sudo cp nginx/taskboard.conf /etc/nginx/sites-available/taskboard
```

Enable site

```
sudo ln -s /etc/nginx/sites-available/taskboard /etc/nginx/sites-enabled/
```

Test configuration

```
sudo nginx -t
```

Restart nginx

```
sudo systemctl restart nginx
```

---

## 🚀 Run All Services

```
./scripts/start-all.sh
```

---

## 🔗 API Endpoints

| Method | Endpoint | Description |
|------|------|------|
| GET | /api/tasks | Get all tasks |
| GET | /api/tasks/:id | Get task by id |
| POST | /api/tasks | Create task |
| PUT | /api/tasks/:id | Update task |
| PATCH | /api/tasks/:id/status | Update task status |
| DELETE | /api/tasks/:id | Delete task |
| GET | /api/health | System health check |

---

## 📸 Screenshots

### PostgreSQL Running
<p align="center">
<img src="screenshots/postgresql-running.png" width="700">
</p>

### Backend API Running
<p align="center">
<img src="screenshots/backend-api-running.png" width="700">
</p>

### Web Application
<p align="center">
<img src="screenshots/web-page.png" width="700">
</p>

### CRUD Operations
<p align="center">
<img src="screenshots/crud-operation.png" width="700">
</p>

### Task Status Management
<p align="center">
<img src="screenshots/crud-operation2.png" width="700">
</p>
---

## 🛠 Technologies Used

| Technology | Purpose |
|-----------|--------|
| Node.js | Backend Runtime |
| Express.js | REST API Framework |
| PostgreSQL | Database |
| Nginx | Web Server |
| HTML CSS JS | Frontend |
| PM2 | Process Manager |

---

## 🔒 Security

The system implements:

- HTTPS with SSL Certificate
- Reverse Proxy via Nginx
- Database connection isolation
- Environment variable configuration

---

## 📈 Advantages of N-Tier Architecture

| Advantage | Description |
|---------|-------------|
| Scalability | Each tier can scale independently |
| Security | Database is not directly exposed |
| Maintainability | Clear separation of responsibilities |
| Performance | Static files served by Nginx |

---

## 👨‍💻 Author

ENGSE207 Software Engineering  
Week 6 Laboratory – N-Tier Architecture

Student: **Your Name**

---

## 🎉 Result

Successfully implemented a **3-Tier N-Tier Web Architecture** including:

- Reverse Proxy
- HTTPS
- PostgreSQL Integration
- RESTful API
- Full CRUD Task Management