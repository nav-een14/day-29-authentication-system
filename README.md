# 🔐 MERN Authentication System

A full-stack Authentication System built using the MERN Stack. This project demonstrates secure user registration, login, JWT authentication, password hashing, protected routes, and logout functionality.

---

## 🚀 Features

- User Registration
- User Login
- Password Hashing (bcryptjs)
- JWT Authentication
- Protected Routes
- User Profile
- Logout
- Responsive UI

---

## 🛠 Tech Stack

### Frontend
- React
- React Router DOM
- Axios
- CSS

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- bcryptjs
- JSON Web Token (JWT)
- dotenv

---

## 📁 Folder Structure

```text
mern-authentication

backend
│── middleware
│   └── authMiddleware.js
│── models
│   └── User.js
│── routes
│   └── authRoutes.js
│── server.js
│── .env

frontend
│── src
│   ├── components
│   │   └── Navbar.jsx
│   ├── pages
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   └── Dashboard.jsx
│   ├── App.jsx
│   ├── main.jsx
│   ├── App.css
│   └── index.css
```

---

## 📦 Installation

### Backend

```bash
cd backend
npm install
npm run dev
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## 🔑 Environment Variables

Create a `.env` file inside the backend folder.

```env
PORT=5000

MONGO_URL=your_mongodb_connection_string

JWT_SECRET=your_secret_key
```

---

## 🔄 Authentication Flow

1. User registers.
2. Password is hashed using bcryptjs.
3. User logs in with email and password.
4. JWT token is generated.
5. Token is stored in Local Storage.
6. Protected routes verify the JWT token.
7. User accesses the dashboard.
8. User logs out.

---

## 📌 API Endpoints

### Register

```
POST /api/auth/register
```

### Login

```
POST /api/auth/login
```

### Get User Profile (Protected)

```
GET /api/auth/profile
```

---

## 📚 Learning Outcomes

- MERN Stack Development
- REST API Development
- MongoDB Integration
- User Authentication
- Password Hashing
- JWT Authentication
- Protected Routes
- React Router
- Axios API Calls
- Local Storage Management

---

## 📸 Screens

- Register Page
- Login Page
- Dashboard
- Protected Profile Page

---

## 👨‍💻 Author

**Naveena S**

---

## ⭐ Project

**Day 29 – MERN Authentication System**
