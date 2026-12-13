# 🔄 RentItOut — Peer-to-Peer Rental Platform API

A scalable RESTful backend API for a peer-to-peer everyday item rental platform, built with **Node.js**, **Express.js**, **PostgreSQL**, and **Sequelize ORM** following **MVC architecture**.

---

## ✨ Key Features
- **MVC Architecture:** Clean separation of concerns across routes, controllers, models, and middlewares.
- **User Authentication & Security:** Protected routes and middleware validation with hashed password management.
- **Item & Rental Management:** Full CRUD RESTful endpoints for listing rental items, managing bookings, and tracking availability.
- **Relational Database Modeling:** Structured PostgreSQL schema managed via Sequelize ORM and SQL definitions (`tables.sql`).
- **API Testing:** Endpoints tested and documented with **Postman** using environment-based configurations.

---

## 🛠️ Tech Stack
- **Runtime & Framework:** Node.js, Express.js
- **Database & ORM:** PostgreSQL, Sequelize
- **Architecture & Tools:** REST APIs, MVC Pattern, Postman, dotenv

---

## 📂 Project Structure
```text
├── controllers/    # Business logic & request handlers
├── middlewares/    # Authentication & request validation middlewares
├── models/         # Sequelize database models & associations
├── routes/         # Express API route definitions
├── db.js           # Database connection setup
├── tables.sql      # SQL schema reference
├── index.js        # Application entry point
└── package.json    # Project dependencies & scripts
```

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Walaessam27/RentItOut-Project.git
   cd RentItOut-Project
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Environment Variables**
   Create a `.env` file in the root directory with your PostgreSQL connection details and JWT/app secrets.

4. **Run the server**
   ```bash
   node index.js
   ```
