# Hotel-Management-System

Hotel management system project...........
Frontend = ReactJS,
Backend = Spring Boot,
Database = MySQL

# Hotel Management System – Backend

This is the **backend module** of the Hotel Management System developed using **Spring Boot**.
It provides secure REST APIs for user authentication, room management, and booking operations.

---

## 🚀 Features

- User Registration & Login (JWT Authentication)
- Role-based access control (ADMIN / USER)
- Room management (Add, Update, Delete)
- Room availability search by date and type
- Booking management
- Booking cancellation
- Admin and user dashboards
- Secure APIs with Spring Security

---

## 🛠️ Tech Stack

- Java
- Spring Boot
- Spring Security (JWT)
- Hibernate / JPA
- MySQL
- Maven

---

## 👥 User Roles

### 👨‍💼 Admin
- Add, update, delete rooms
- View all rooms
- View all bookings
- View all users
- Delete users

### 👤 User
- Register & login
- View available rooms
- Book rooms
- Cancel bookings
- View booking history
- View profile information

---

## 🔐 Authentication & Security

- JWT-based authentication
- Role-based authorization using `@PreAuthorize`
- Secure password handling
- Protected endpoints for admin and user operations

---

## 📌 API Endpoints (Overview)

### 🔑 Authentication
- `POST /auth/register`
- `POST /auth/login`

### 🏨 Rooms
- `POST /rooms/add` (ADMIN)
- `GET /rooms/all`
- `GET /rooms/types`
- `GET /rooms/room-by-id/{roomId}`
- `GET /rooms/all-available-rooms`
- `GET /rooms/available-rooms-by-date-and-type`
- `PUT /rooms/update/{roomId}` (ADMIN)
- `DELETE /rooms/delete/{roomId}` (ADMIN)

### 📅 Bookings
- `POST /bookings/book-room/{roomId}/{userId}`
- `GET /bookings/all` (ADMIN)
- `GET /bookings/get-by-confirmation-code/{confirmationCode}`
- `DELETE /bookings/cancel/{bookingId}`

### 👤 Users
- `GET /users/all` (ADMIN)
- `GET /users/get-by-id/{userId}`
- `DELETE /users/delete/{userId}` (ADMIN)
- `GET /users/get-logged-in-profile-info`
- `GET /users/get-user-bookings/{userId}`

---

## ⚙️ How to Run Backend

1. Navigate to backend directory  # Hotel Management System – Frontend

This is the **frontend module** of the Hotel Management System.
It provides a user-friendly interface for users and admins to interact with the backend APIs.

---

## 🚀 Features

### 👤 User
- User registration and login
- View available rooms
- Search rooms by date and type
- Book rooms
- View booking history
- Cancel bookings
- View profile details

### 👨‍💼 Admin
- Admin login
- Add new rooms with images
- Update and delete rooms
- View all rooms
- View all bookings
- Manage users

---

## 🛠️ Tech Stack

- JavaScript
- React.js / Vite
- HTML
- CSS
- Tailwind CSS
- Axios (API communication)

---

## 🔗 Backend Integration

- Communicates with Spring Boot backend
- JWT token used for secure API calls
- Role-based UI rendering (Admin / User)

---

## 📂 Folder Structure
