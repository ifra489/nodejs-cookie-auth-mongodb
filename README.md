# 🔐 Node.js Authentication & Authorization System

A full authentication and authorization system built with Node.js, Express, MongoDB, cookies, bcryptjs, and EJS.

This project demonstrates secure user authentication, password hashing, cookie-based sessions, protected routes, and role-based authorization using custom middleware.

---

## 🚀 Features

- User Registration
- User Login System
- Password Hashing with bcryptjs
- Cookie-Based Authentication 🍪
- Protected Dashboard Route
- Admin-Only Authorization
- Logout Functionality
- MongoDB Integration
- Custom Authentication Middleware
- Role-Based Access Control

---

## 🛠️ Tech Stack

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- bcryptjs
- cookie-parser
- EJS

---

## 📂 Project Structure

```bash
project-folder/
│
├── views/
│   ├── home.ejs
│   ├── login.ejs
│   ├── register.ejs
│   ├── dashboard.ejs
│   └── admin.ejs
│
├── server.js
├── package.json
└── README.md
```
# 🔐 Authentication Flow

# User Registration
- User submits username and password
- Password is hashed using bcrypt
- User data is stored in MongoDB

# User Login
- User enters credentials
- Server verifies username
- bcrypt compares passwords
- Cookie is created after successful login

# Protected Routes
- Cookies are checked before accessing protected pages
- Unauthorized users are redirected or denied access

# Admin Authorization
- Middleware checks user role
- Only admin users can access admin routes

# 🌐 Routes

GET   /              → Home page
GET   /login         → Login page
POST  /login         → Login logic
GET   /register      → Register page
POST  /register      → Register logic
GET   /dashboard     → Protected dashboard
GET   /admin-only    → Admin-only route
GET   /logout        → Logout user

# 🔒 Security Features

✔ Password hashing using bcryptjs
✔ httpOnly cookies
✔ sameSite cookie protection
✔ Protected routes using middleware
✔ Role-based authorization

# ▶️ Installation & Setup

# 1. Clone Repository
git clone https://github.com/your-username/nodejs-cookie-auth-mongodb.git

# 2. Navigate to Project
cd nodejs-cookie-auth-mongodb

# 3. Install Dependencies
npm install

# 4. Start Server
node server.js

# OR
npm run server

# 🌍 Server
http://localhost:3000

# 📚 Concepts Learned

✔ Authentication vs Authorization
✔ Cookie-Based Authentication
✔ Password Hashing
✔ Middleware in Express
✔ Protected Routes
✔ MongoDB Integration
✔ Role-Based Access Control
✔ Session Management Concepts

# 🚀 Future Improvements

- JWT Authentication
- Refresh Tokens
- Email Verification
- Password Reset System
- OAuth Authentication
- Better Error Handling
- Environment Variables (.env)

# 👨‍💻 Author

Developed by Ifra Malik

# ⭐ Support

If you found this project helpful, give it a star ⭐
