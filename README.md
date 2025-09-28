# 📘 REST API Baseline Course (Express.js)

This project demonstrates a simple **REST API** using Node.js and Express, covering the essential concepts of REST and HTTP.  
It includes two mini applications: **Todos API** and **Users API**.

---

## 🔹 Topics Covered
- Introduction to REST API  
- What is REST?  
- The Six Constraints of REST  
- REST Quick Tips  
- HTTP Methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)  
- Resource Naming  
- Safety related to API  
- HTTP Status Codes  
- REST API Concept Overview  

---

## 🔹 Applications

### 1. Todos API
Manage tasks with Create, Read, Update, Delete (CRUD) operations.  

**Endpoints**:
- `GET /api/todos` → Fetch all todos  
- `GET /api/todos/:id` → Fetch a single todo  
- `POST /api/todos` → Create a new todo  
- `PUT /api/todos/:id` → Replace a todo  
- `PATCH /api/todos/:id` → Partially update a todo  
- `DELETE /api/todos/:id` → Delete a todo  

### 2. Users API
Manage users with CRUD operations.  

**Endpoints**:
- `GET /api/users` → Fetch all users  
- `GET /api/users/:id` → Fetch a single user  
- `POST /api/users` → Create a new user  
- `PUT /api/users/:id` → Replace a user  
- `PATCH /api/users/:id` → Partially update a user  
- `DELETE /api/users/:id` → Delete a user  

---

## 🔹 HTTP Status Codes Used
- `200 OK` → Successful GET/PUT/PATCH/DELETE  
- `201 Created` → Resource created successfully (POST)  
- `400 Bad Request` → Invalid request data  
- `404 Not Found` → Resource not found  
- `500 Internal Server Error` → Unexpected server error  

---

## 🔹 Steps to Run
Run the server
node server.js