🎓 MERN E-Learning Platform

A full-stack E-Learning Platform built using the MERN Stack (MongoDB, Express, React, Node.js) with secure authentication, course management, file uploads, and payment integration.

This project demonstrates scalable backend architecture, role-based access control (Admin/User), and production-ready folder structuring.

🚀 Tech Stack
🖥️ Frontend

React (Vite)

Context API

Axios

React Router DOM

Tailwind CSS (if configured)

⚙️ Backend

Node.js

Express.js

MongoDB (Mongoose)

JWT Authentication

bcrypt (Password Hashing)

Multer (File Uploads)

Nodemailer (Email Service)

Razorpay (Payment Gateway)

UUID

CORS & Dotenv

📁 Project Structure
Mern-ELearning
│
├── frontend
│   ├── public
│   ├── src
│   │   ├── admin
│   │   ├── assets
│   │   ├── components
│   │   ├── context
│   │   ├── pages
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── App.css
│   │
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── server
│   ├── controllers
│   ├── database
│   ├── middlewares
│   ├── models
│   ├── routes
│   ├── index.js
│   └── package.json
│
└── README.md

✨ Features
👤 Authentication

User Registration & Login

Password hashing using bcrypt

JWT-based authentication

Protected routes

📚 Course Management

Create / Update / Delete Courses (Admin)

Enroll in Courses (User)

Course Listing & Details Page

💳 Payment Integration

Razorpay payment gateway integration

Secure payment verification

📁 File Uploads

Multer for course thumbnails / materials

📧 Email Service

Nodemailer for verification / notifications

🛡️ Security

Middleware-based route protection

Role-based access control (Admin/User)

Environment variable configuration

🧠 Backend Architecture

Controllers → Business logic

Routes → API endpoints

Models → MongoDB schemas

Middlewares → Auth & validation

Database → MongoDB connection setup

Follows clean separation of concerns for scalability and maintainability.

⚙️ Installation & Setup
🔧 Backend Setup
cd server
npm install


Create a .env file inside server folder:

PORT=5000
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
RAZORPAY_KEY=your_key
RAZORPAY_SECRET=your_secret
EMAIL_USER=your_email
EMAIL_PASS=your_email_password


Run backend:

npm run dev


Backend runs on:

http://localhost:5000

🎨 Frontend Setup
cd frontend
npm install
npm run dev


Frontend runs on:

http://localhost:5173

📦 Available Scripts
Server
npm run dev     → Start with nodemon
npm start       → Production start

Frontend
npm run dev     → Development server
npm run build   → Production build

🔄 Application Flow

User registers / logs in.

JWT token is generated and stored.

Protected routes validate token via middleware.

Admin creates courses.

User enrolls and completes payment.

Payment is verified before enrollment confirmation.

Course content becomes accessible.

🌍 Future Improvements

Video streaming integration

Progress tracking per course

Quiz & certification system

Review & rating feature

Deployment (Render / Vercel / AWS)

Stripe payment integration
