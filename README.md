# PM Internship Scheme – Internship Portal

A full-stack web application for managing internship opportunities, student applications, authentication, and administration.

The project provides a modern platform where students can explore internship opportunities and submit applications, while administrators can manage internship applications and users.

---

## 👨‍💻 Developer

**Name:** Ayush Agrahari

**GitHub:** https://github.com/ayush17-agrahari

**Repository:** https://github.com/ayush17-agrahari/PM-Internship-Scheme

---

# 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Problem Statement](#-problem-statement)
- [Proposed Solution](#-proposed-solution)
- [Objectives](#-objectives)
- [Key Features](#-key-features)
- [User Workflow](#-user-workflow)
- [Admin Workflow](#-admin-workflow)
- [Technology Stack](#-technology-stack)
- [Project Architecture](#-project-architecture)
- [Project Structure](#-project-structure)
- [Database](#-database)
- [Authentication](#-authentication)
- [API Endpoints](#-api-endpoints)
- [Installation](#-installation)
- [Environment Variables](#-environment-variables)
- [Running the Project](#-running-the-project)
- [Production Build](#-production-build)
- [Deployment](#-deployment)
- [Security](#-security)
- [Future Enhancements](#-future-enhancements)
- [Benefits](#-benefits)
- [Learning Outcomes](#-learning-outcomes)
- [Project Status](#-project-status)
- [Author](#-author)
- [License](#-license)

---

# 📖 About the Project

The **PM Internship Scheme – Internship Portal** is a full-stack web application designed to simplify the process of internship discovery and application management.

The application provides an easy-to-use interface for students and an administrative system for managing applications.

The project consists of:

- A React-based frontend
- A Node.js and Express backend
- MongoDB database
- JWT-based authentication
- Password encryption
- Application management
- File upload functionality
- Admin functionality
- REST API architecture

---

# ❗ Problem Statement

Students often face difficulties while searching for suitable internship opportunities and managing their applications.

Traditional internship application processes may involve:

- Multiple platforms
- Manual application processes
- Difficult application tracking
- Lack of centralized information
- Complicated administrative management

There is a need for a centralized digital platform that simplifies internship discovery and application management.

---

# 💡 Proposed Solution

The proposed system provides a centralized internship portal where users can:

1. Register for an account
2. Login securely
3. Explore internship opportunities
4. Submit applications
5. Upload required documents
6. Track application information

Administrators can:

1. Manage users
2. Review applications
3. Manage internship-related information
4. Access application details
5. Perform administrative operations securely

---

# 🎯 Objectives

The main objectives of the project are:

- Build a centralized internship management platform.
- Provide secure user authentication.
- Simplify the internship application process.
- Store application data securely.
- Provide an administrative management system.
- Implement REST APIs for frontend-backend communication.
- Use MongoDB for scalable data storage.
- Create a responsive and modern user interface.
- Implement proper backend validation and security.
- Provide a foundation for future internship management features.

---

# 🚀 Key Features

## 👤 Student/User Features

- User registration
- User login
- Secure password handling
- JWT authentication
- Internship browsing
- Internship application
- Application data storage
- Document/file upload
- User-specific application information

---

## 🔐 Authentication Features

- User registration
- User login
- JWT token authentication
- Password hashing using bcrypt
- Protected routes
- Authentication middleware
- Admin authorization

---

## 👨‍💼 Admin Features

Administrators can access protected administrative functionality.

Possible administrative operations include:

- Managing users
- Viewing applications
- Reviewing application information
- Managing internship-related records
- Accessing uploaded documents
- Monitoring application data

---

## 📄 Application Features

Users can submit internship applications containing relevant information.

The backend provides:

- Application creation
- Application retrieval
- Application management
- User/application association
- File upload support

---

# 🔄 User Workflow

The general user workflow is:

```text
User
  |
  v
Register
  |
  v
Login
  |
  v
Browse Internship Opportunities
  |
  v
Select Internship
  |
  v
Submit Application
  |
  v
Upload Required Documents
  |
  v
Application Stored in Database

# 📂 Project Structure

The project is organized into separate frontend and backend modules to make the application easier to develop, maintain, and scale.

```text
PM-Internship-Scheme/
│
├── public/
│   └── assets/
│
├── src/
│   ├── components/
│   │   ├── ui/
│   │   └── ...
│   │
│   ├── pages/
│   │   ├── Index.tsx
│   │   ├── Login.tsx
│   │   ├── Register.tsx
│   │   ├── Dashboard.tsx
│   │   └── ...
│   │
│   ├── hooks/
│   │
│   ├── lib/
│   │
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
│
├── server/
│   │
│   ├── config/
│   │   └── db.js
│   │
│   ├── controllers/
│   │   ├── applicationController.js
│   │   └── authController.js
│   │
│   ├── middleware/
│   │   ├── adminMiddleware.js
│   │   ├── authMiddleware.js
│   │   ├── errorMiddleware.js
│   │   └── uploadMiddleware.js
│   │
│   ├── models/
│   │   ├── Application.js
│   │   └── User.js
│   │
│   ├── routes/
│   │   ├── applicationRoutes.js
│   │   └── authRoutes.js
│   │
│   ├── utils/
│   │   ├── generateToken.js
│   │   └── validators.js
│   │
│   ├── uploads/
│   │
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── vite.config.ts
├── tsconfig.json
└── README.md