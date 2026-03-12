# 🍼 Tipat Halav Management System

A full-stack web application for managing **maternal and infant healthcare clinics (Tipat Halav)**.  
The system enables clinic staff and parents to manage babies, schedule appointments, track medical measurements, and communicate in real time.

Built with a **modern MERN stack architecture**, the platform provides role-based access for parents, nurses, and secretaries while supporting real-time communication and health data tracking.

---

## 🚀 Features

### 👩‍⚕️ Role-Based System
The application supports three main user roles:

- **Parent**
  - View baby information
  - Book appointments
  - View upcoming appointments
  - Chat with nurses
  - View baby growth statistics

- **Nurse**
  - View scheduled appointments
  - Record baby measurements
  - Generate medical reports
  - Chat with parents
  - Monitor baby growth statistics

- **Secretary**
  - Register babies in the system
  - Register nurses
  - Manage nurse schedules
  - Coordinate clinic operations

---

## 📊 Health Monitoring

The system tracks **baby growth data**, including:

- Height measurements
- Weight measurements
- Growth charts
- Percentile calculations
- Visual statistics dashboards

Charts help healthcare staff monitor baby development over time.

---

## 💬 Real-Time Communication

Parents and nurses can communicate through a **real-time chat system** powered by **Socket.IO**, enabling quick responses and better patient support.

---

## 🧱 System Architecture

The project follows a **client-server architecture**.


Frontend (React)
│
▼
REST API (Express.js)
│
▼
Database (MongoDB)
│
▼
Real-time communication (Socket.IO)


---

## 🖥️ Tech Stack

### Frontend
- ⚛️ React
- Redux Toolkit
- Redux Persist
- PrimeReact UI
- Chart.js
- Axios
- Socket.IO Client

### Backend
- 🟢 Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Multer (file uploads)
- Socket.IO
- Nodemailer

---

## 🔐 Authentication & Security

The system uses **JWT authentication** for secure login.

Key features include:

- Password hashing with **bcrypt**
- Token-based authentication
- Role-based authorization
- Secure API endpoints

---

## 📁 Project Structure

```
Project
│
├── client
│   └── my-app
│       ├── src
│       │   ├── Component
│       │   ├── redux
│       │   ├── utils
│       │   └── assets
│
├── server
│   └── server
│       ├── Controllers
│       ├── models
│       ├── routes
│       └── uploads
│
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/sara8192-git/Project.git
cd Project
```

### 2️⃣ Install frontend dependencies

```bash
cd client/my-app
npm install
```

### 3️⃣ Install backend dependencies

```bash
cd ../../server/server
npm install
```

### 4️⃣ Configure environment variables

Create a `.env` file in the server directory.

Example:

```env
PORT=7002
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### 5️⃣ Run the backend server

```bash
npm start
```

### 6️⃣ Run the frontend

```bash
cd client/my-app
npm start
```

---

## 📷 Example System Capabilities

✔ Manage babies in the clinic  
✔ Schedule and track appointments  
✔ Record baby medical measurements  
✔ Generate reports for nurses  
✔ Visualize growth charts  
✔ Real-time chat between parents and nurses  

---

## 📌 Future Improvements

Potential enhancements for the system:

- Persistent chat message storage
- Advanced analytics dashboards
- Notifications system
- Mobile-friendly UI improvements
- Integration with healthcare systems

---

## 👩‍💻 Author

Developed as a full-stack healthcare management system project demonstrating:

- Full-stack development
- Role-based application design
- REST API architecture
- Real-time communication
- Data visualization