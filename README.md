# 🚗 Vehicle Rental Database Management System

A relational database project built with **PostgreSQL** that manages users, vehicles, and bookings for a vehicle rental service. The project demonstrates database design, table relationships, constraints, and SQL queries using JOIN, EXISTS, GROUP BY, and HAVING.

---

## 📖 Project Overview

This project simulates a simple Vehicle Rental System where customers can book vehicles while administrators manage vehicle information. It focuses on relational database design and SQL operations.

---

## ✨ Features

- User management (Admin & Customer)
- Vehicle management
- Vehicle booking management
- Primary Key & Foreign Key relationships
- Data integrity using constraints
- Sample data insertion
- SQL queries using:
  - JOIN
  - EXISTS
  - WHERE
  - GROUP BY
  - HAVING

---

## 🛠 Technologies

- PostgreSQL
- SQL

---

## 📂 Database Schema

The project consists of three tables:

### Users

Stores user information.

- User ID
- Name
- Email (Unique)
- Phone
- Role (Admin/Customer)

---

### Vehicles

Stores vehicle information.

- Vehicle ID
- Name
- Type
- Model
- Registration Number
- Rental Price
- Availability Status

---

### Bookings

Stores booking information.

- Booking ID
- User ID (Foreign Key)
- Vehicle ID (Foreign Key)
- Start Date
- End Date
- Total Price
- Booking Status

---

## 🔗 Database Relationships

- One User ➝ Many Bookings
- One Vehicle ➝ Many Bookings
- Each Booking belongs to exactly one User and one Vehicle

---

## 📁 Project Structure

```
Vehicle-Rental-Database-System/
│
├── schema.sql
├── insert_data.sql
├── queries.sql
├── README.md
└── ERD.png
```

---

## 📊 Sample SQL Queries

### Retrieve all bookings with customer and vehicle information

- Uses INNER JOIN

### Find vehicles that have never been booked

- Uses NOT EXISTS

### Find all available cars

- Uses WHERE clause

### Count bookings for each vehicle

- Uses GROUP BY and HAVING

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Jakia123sultana/Vehicle-Rental-Database-System.git
```

### 2. Open PostgreSQL

Open pgAdmin or your preferred PostgreSQL client.

### 3. Create a new database

```sql
CREATE DATABASE vehicle_rental_db;
```

### 4. Connect to the database

```sql
\c vehicle_rental_db
```

### 5. Execute the schema

Run:

```
schema.sql
```

### 6. Insert sample data

Run:

```
insert_data.sql
```

### 7. Execute SQL queries

Run:

```
queries.sql
```

---

## 📌 Learning Outcomes

- Database Design
- Entity Relationship Diagram (ERD)
- Primary Key & Foreign Key
- SQL Constraints
- JOIN Operations
- EXISTS Clause
- Filtering with WHERE
- GROUP BY & HAVING
- Database Normalization

---

## 👩‍💻 Author

**Jakia Sultana**

- GitHub: https://github.com/Jakia123sultana
- Email: jakiasultanaania@gmail.com
