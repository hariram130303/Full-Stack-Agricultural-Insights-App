Here’s the improved **`README.md`** version in Markdown format for your SmartFarm project.
You can save this as `README.md` directly in your repo.

---

```markdown
# 🌾 SmartFarm – Full Stack Agriculture Management System

**SmartFarm** is a full-stack web application built for **farmers, agriculture experts, and government administrators**.  
It provides an **all-in-one dashboard** to manage farms, get expert advice, track weather, access government schemes, and view analytics.

---

## ✨ Key Features

- 🔐 **Role-based Authentication** – Farmer, Expert, Admin (JWT-based login)  
- 📦 **Farm, Soil & Crop Management** – CRUD operations via RESTful APIs  
- 💬 **Expert Consultation** – Real-time query and response system for farmers  
- 🌤 **Weather Integration** – OpenWeatherMap API for live farm weather  
- 📊 **Admin Dashboard** – Analytics, role-wise statistics, and filterable charts  
- 📩 **Notifications & Schemes** – Government scheme announcements and alerts  
- 💡 **Protected Routing** – Role-based access control (React + Spring Security)  
- 🚀 **Deployment** – Frontend on Vercel, Backend on Render  

---

## 🛠 Tech Stack

**Frontend:** React.js, Bootstrap 5  
**Backend:** Spring Boot (Java), Spring Security  
**Authentication:** JWT Token-based login  
**Database:** MySQL  
**API Communication:** Axios  

---

## 👥 User Roles

### 👨‍🌾 Farmer
- Register/Login & Manage Profile  
- Add/View Farms, Soil & Crop data  
- Ask Queries to Experts  
- Receive Alerts & Schemes  
- View Weather for Farms  

### 🧑‍🔬 Expert
- Login  
- View & Answer Farmer Queries  

### 🛡 Admin
- Login  
- View Dashboard Analytics  
- Post Government Schemes  
- Send Notifications/Alerts  
- Manage Crop Guides  

---

## 📸 Screenshots

| Login Page | Register Page | Farmer Dashboard |
|------------|--------------|------------------|
| ![Login](screenshots/login_page.png) | ![Register](screenshots/register_page.png) | ![Farmer](screenshots/farmer_panel.png) |

| Expert Dashboard | Admin Dashboard |
|------------------|-----------------|
| ![Expert](screenshots/expert_panel.png) | ![Admin](screenshots/admin_panel.png) |

---

## 📂 Folder Structure
```

smartfarm/
├── backend/                  # Spring Boot backend
│   ├── controller/           # REST controllers
│   ├── dto/                  # Data Transfer Objects
│   ├── entity/               # JPA Entities
│   ├── repository/           # JPA Repositories
│   ├── service/              # Service Interfaces
│   ├── serviceImpl/          # Service Implementations
│   ├── security/             # JWT Security config
│   └── application.properties
│
├── frontend/                 # React frontend
│   ├── src/
│   │   ├── components/       # Navbar, Dashboard, etc.
│   │   ├── CSS/              # Custom styles
│   │   ├── pages/            # Profile, Login, etc.
│   │   └── api.js            # Axios config
│   └── vite.config.js
│
├── screenshots/              # Project screenshots
└── README.md

````

---

## 🚀 Getting Started

### 🟢 Backend (Spring Boot)
```bash
cd backend
./mvnw spring-boot:run
````

Runs on: [http://localhost:8080](http://localhost:8080)

---

### 🟣 Frontend (React.js)

```bash
cd frontend
npm install
npm run dev
```

Runs on: [http://localhost:3000](http://localhost:3000)

---

## 🙋‍♂ Developer Info

**Name:** Hari Ram
**GitHub:** [Github](https://github.com/hariram130303)
**Email:** [Mail to me](mailto:tmhariram@gmail.com)

```

---
