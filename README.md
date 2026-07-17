# 🚀 Docker Multi-Container Application

**Flask + Redis using Docker Compose**

---

# 📌 Project Overview

This project demonstrates how to build and run a multi-container application using **Docker** and **Docker Compose**.

The application consists of a **Flask** web server and a **Redis** database running in separate containers. Docker Compose orchestrates both containers by creating a private network, allowing the Flask application to communicate with Redis seamlessly.

The project follows containerization best practices by separating application logic from data services while simplifying deployment using Docker Compose.

---

# 🏗️ Architecture

<p align="center">
    <img src="architecture/docker_multicontainer_architecture.png" width="900">
</p>

---

# 🐳 Technologies Used

- Docker
- Docker Compose
- Python
- Flask
- Redis
- Git
- GitHub

---

# 📂 Project Structure

```text
docker-multicontainer-app/
│
├── app/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── architecture/
│   └── docker_multicontainer_architecture.png
│
├── screenshots/
│   ├── 01-project-structure.png
│   ├── 02-docker-compose.png
│   ├── 03-dockerfile.png
│   ├── 04-running-application.png
│   ├── 05-running-containers.png
│   ├── 06-docker-images.png
│   ├── 07-docker-compose-logs.png
│   └── 08-visitor-counter.png
│
├── docker-compose.yml
└── README.md
```

---

# ⚙️ Features

- Multi-container application
- Flask web application
- Redis integration
- Visitor counter using Redis
- Docker containerization
- Docker Compose orchestration
- Automatic Docker network creation
- Service-to-service communication
- Clean and reusable project structure

---

# 📖 Docker Workflow

### Build and Start Containers

```bash
docker compose up --build
```

### Run Containers in Background

```bash
docker compose up -d --build
```

### List Running Containers

```bash
docker ps
```

### View Container Logs

```bash
docker compose logs
```

### Stop Containers

```bash
docker compose down
```

---

# 📸 Project Screenshots

## 📁 Project Structure

<p align="center">
    <img src="screenshots/01-project-structure.png" width="900">
</p>

---

## 🐳 Docker Compose Configuration

<p align="center">
    <img src="screenshots/02-docker-compose.png" width="900">
</p>

---

## 📄 Dockerfile

<p align="center">
    <img src="screenshots/03-dockerfile.png" width="900">
</p>

---

## 🚀 Running Application

<p align="center">
    <img src="screenshots/04-running-application.png" width="900">
</p>

---

## 📦 Running Containers

<p align="center">
    <img src="screenshots/05-running-containers.png" width="900">
</p>

---

## 🐳 Docker Images

<p align="center">
    <img src="screenshots/06-docker-images.png" width="900">
</p>

---

## 📜 Docker Compose Logs

<p align="center">
    <img src="screenshots/07-docker-compose-logs.png" width="900">
</p>

---

## 👥 Visitor Counter

<p align="center">
    <img src="screenshots/08-visitor-counter.png" width="900">
</p>

---

# 🎯 Skills Demonstrated

- Docker Fundamentals
- Docker Images
- Docker Containers
- Dockerfile
- Docker Compose
- Multi-Container Applications
- Container Networking
- Port Mapping
- Redis Integration
- Python Flask
- Container Lifecycle Management
- Git Version Control

---

# 📚 Key Docker Concepts Learned

- Docker Images
- Docker Containers
- Dockerfile
- Docker Compose
- Build Process
- Container Networking
- Service Discovery
- Port Mapping
- Redis Integration
- Multi-Container Architecture
- Detached Mode
- Container Logs
- Container Lifecycle

---

# 🚀 Future Improvements

- Docker Volumes
- Environment Variables
- Health Checks
- Nginx Reverse Proxy
- MySQL Integration
- Multi-stage Docker Builds
- Docker Hub Image Publishing
- Kubernetes Deployment

---

# 📝 Resume Highlights

### Docker Multi-Container Application using Docker Compose

- Developed a multi-container application using Docker Compose with Flask and Redis.
- Containerized a Python Flask web application using Docker.
- Implemented service-to-service communication through Docker Compose networking.
- Integrated Redis to maintain a persistent visitor counter.
- Demonstrated container orchestration, networking, and deployment using Docker Compose.

---

# 👨‍💻 Author

**Sathya Moorthy S**

---

⭐ If you found this project useful, feel free to star the repository.