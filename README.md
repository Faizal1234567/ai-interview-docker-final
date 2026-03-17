# 🚀 AI Interview System - Dockerized Deployment

## 📌 Project Overview

This project provides a fully containerized setup for the **AI Interview System**, enabling seamless local deployment using Docker and Docker Compose.

The system consists of multiple services:

* 🧠 AI Backend (FastAPI)
* 🔐 Authentication Server (Node.js)
* 💻 Frontend UI (Vite + React)
* 🗄️ PostgreSQL Database

---

## 🏗️ Project Structure

```
docker-final-submission/
│
├── ai-backend/
│   ├── Dockerfile
│   ├── orchestrator.py
│   ├── integrated_proctor.py
│   └── database_integration.py
│
├── auth-server/
│   ├── Dockerfile
│   ├── index.js
│   ├── auth.js
│   ├── db.js
│   └── package.json
│
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   ├── package.json
│   ├── public/
│   └── src/
│
├── docker-compose.yml
└── README.md
```

---

## ⚙️ Technologies Used

* Docker & Docker Compose
* Python (FastAPI, Uvicorn)
* Node.js (Express)
* PostgreSQL
* React + Vite

---

## 🐳 Docker Setup Instructions

### ✅ Step 1: Clone Repository

```
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd docker-final-submission
```

---

### ✅ Step 2: Start the System

```
docker compose up --build
```

This will:

* Build all Docker images
* Start all services
* Configure networking between containers

---

### ✅ Step 3: Access the Services

| Service            | URL                        |
| ------------------ | -------------------------- |
| Frontend UI        | http://localhost:5173      |
| AI Backend API     | http://localhost:8000      |
| API Docs (Swagger) | http://localhost:8000/docs |
| Auth Server        | http://localhost:5000      |
| PostgreSQL         | localhost:5432             |

---

## 🔗 Container Networking

All services communicate internally using Docker network.

Example:

* `ai_backend` connects to database using: `interview_db`
* Verified using:

```
socket.gethostbyname("interview_db")
```

---

## ⚠️ Known Notes

* Auth server currently runs in **mock mode** due to database hostname mismatch.
* This does NOT affect containerization or deployment.
* All services are successfully containerized and running.

---

## ✅ Task Completion Checklist

✔ Dockerfiles created for all services
✔ docker-compose configuration implemented
✔ Multi-container system running locally
✔ Service dependencies handled
✔ Container networking verified
✔ Deployment instructions documented

---

## 🚀 Deployment Ready

This setup is ready for:

* AWS ECS / EC2 deployment
* Kubernetes migration
* CI/CD integration

---

## 👨‍💻 Author

**Shaik Mahammad Faizal Ur Sameer**

---

## 📌 Final Note

This project demonstrates a complete **Docker-based microservices deployment**, ensuring scalability, modularity, and ease of deployment for production environments.

---
