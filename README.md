# 🏠 Airbnb Clone – Backend

This project is the **backend implementation** of an Airbnb Clone. It provides core features like user authentication, property management, booking, and payment processing. The backend is built to be **secure, scalable, and extensible**, following best practices for modern web applications.

---

## 📌 Project Overview
The goal of this project is to simulate the **core functionalities of Airbnb** using a RESTful API design.  
It serves as the **server-side component** that manages users, listings, bookings, and payments, supporting frontend clients such as web or mobile applications.

---

## 🚀 Tech Stack
- **Node.js** with **Express.js** – Server-side framework  
- **JSON Server / PostgreSQL (planned)** – Database (mock or relational)  
- **JWT Authentication** – Secure login sessions  
- **bcrypt** – Password hashing  
- **Payment Integration** – Mock APIs (Stripe/PayPal)  
- **RESTful API** – Standardized endpoints for communication  

---

## ⚡ Features and Functionalities

### ✅ User Authentication
- Register, login, and profile management  
- Secure password storage with bcrypt  
- JWT-based authentication system  

### 🏘️ Property Management
- Hosts can add, update, and delete property listings  
- Guests can search and filter properties  
- Property details include location, price, and availability  

### 📅 Booking System
- Guests can create and manage bookings  
- Booking availability validation  
- Cancel or update bookings  
- Host/Admin access to booking records  

### 💳 Payment System
- Secure payment processing for bookings  
- Supports multiple payment methods (mock integration for now)  
- Transaction history for each user  
- Automatic update of booking status after payment  

---