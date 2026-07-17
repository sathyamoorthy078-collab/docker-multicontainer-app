# 🚀 Docker Multi-Container Application

Flask + Redis using Docker Compose

---

# 📌 Project Overview

This project demonstrates how to build and run a multi-container application using **Docker** and **Docker Compose**.

The application consists of a Flask web server and a Redis database running in separate containers. Docker Compose orchestrates both containers by creating a private network, allowing the Flask application to communicate with Redis seamlessly.

The project follows containerization best practices by separating application logic from data services while simplifying deployment using Docker Compose.

---

# 🏗️ Architecture

![Architecture](architecture/docker_multicontainer_architecture.png)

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
├── docker-compose.yml
├── README.md
│
├── architecture/
│   └── docker_multicontainer_architecture.png
│
└── screenshots/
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

## Project Structure

Project Structure

---

## Docker Compose File

Docker Compose Configuration

---

## Dockerfile

Dockerfile

---

## Running Application

Application Running

---

## Running Containers

Docker Containers

---

## Docker Images

Docker Images

---

## Docker Compose Logs

Container Logs

---

## Visitor Counter

Visitor Counter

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
- Demonstrated container orchestration, networking, and application deployment using Docker Compose.

---

# 👨‍💻 Author

**Sathya Moorthy S**

---

⭐ If you found this project useful, feel free to star the repository.