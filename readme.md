# 🔧 DevOps Internship Project – Multi-Service App with Nginx Reverse Proxy

This project demonstrates a multi-service Dockerized application using:
- **Java (Spring Boot)** for `service1`
- **Python (Flask)** for `service2`
- **Nginx** as a reverse proxy to route traffic to each service

---

## 🚀 Setup Instructions

### 📦 Requirements
- Docker
- Docker Compose

### 🔧 Steps to Run Locally

```bash
# 1. Clone the repository

# 2. Build and start services
docker-compose up --build

#3 
CICD piplines cannot be run locally(needs authorization)