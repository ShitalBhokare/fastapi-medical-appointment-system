# 🏥 MediCare Appointment System API

A **FastAPI-based backend application** for managing doctors and appointments in a clinic.
This project demonstrates real-world backend concepts including CRUD operations, filtering, search, sorting, pagination, and workflow management.

---

## 🚀 Features

### 👨‍⚕️ Doctor Management

- Add, update, delete doctors
- View all doctors
- Filter doctors by:
  - Specialization
  - Fee
  - Experience
  - Availability

- Search doctors by name or specialization
- Sort doctors (fee, name, experience)
- Pagination support

---

### 📅 Appointment Management

- Create appointment
- Auto fee calculation:
  - Video → 20% discount
  - Emergency → 50% extra
  - Senior Citizen → 15% discount

- Appointment lifecycle:
  - Scheduled → Confirmed → Completed / Cancelled

- Cancel frees doctor availability

---

### 🔍 Advanced APIs

- Search appointments
- Sort appointments (date, fee)
- Pagination
- Active appointments filter
- Get appointments by doctor

---

## 🛠 Tech Stack

- FastAPI
- Python
- Pydantic
- Uvicorn

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/ShitalBhokare/fastapi-medical-appointment-system.git
cd fastapi-project
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

#### Windows:

```bash
venv\Scripts\activate
```

#### Mac/Linux:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Server

```bash
uvicorn main:app --reload
```

Server will run at:
👉 http://127.0.0.1:8000

---

## 📘 API Documentation

FastAPI provides built-in docs:

- Swagger UI → http://127.0.0.1:8000/docs
- ReDoc → http://127.0.0.1:8000/redoc

---

## 📂 Project Structure

```
project/
│── main.py
│── requirements.txt
│── README.md
```

---

## 🧠 Key Concepts Covered

- REST API Design
- CRUD Operations
- Query Parameters
- Data Validation (Pydantic)
- Business Logic Implementation
- Pagination, Filtering, Sorting
- Workflow State Management

---

## ⚡ Example Endpoints

| Method | Endpoint                   | Description         |
| ------ | -------------------------- | ------------------- |
| GET    | /doctors                   | Get all doctors     |
| POST   | /doctors                   | Add doctor          |
| GET    | /doctors/filter            | Filter doctors      |
| GET    | /appointments              | Get appointments    |
| POST   | /appointments              | Create appointment  |
| POST   | /appointments/{id}/confirm | Confirm appointment |

---

## 👩‍💻 Author

Shital Bhokare

---

---
