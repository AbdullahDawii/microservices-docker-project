# 🚀 Dockerized Microservices

This project demonstrates a **microservices-based architecture** using **Docker** and **Docker Compose**.  
It includes multiple services such as App, Database, Cache, RabbitMQ, and Web.

---

## 🛠️ Tech Stack
- **Docker & Docker Compose**
- **Tomcat (App Service)**
- **MySQL 8 (Database)**
- **Memcached (Cache)**
- **RabbitMQ (Message Broker)**
- **Nginx (Web Service)**

---

## 📂 Project structure

```
docker-compose.yml          # 5 services, healthcheck + start order
Docker-files/
  app/Dockerfile            # multi-stage: Maven build → Tomcat 10
  db/Dockerfile             # MySQL 8 seeded with the app schema
  web/Dockerfile            # Nginx reverse proxy
  web/nginvproapp.conf
```

---

## 📸 Screenshots

### Project Architecture
<img width="1478" height="418" alt="Architecture" src="https://github.com/user-attachments/assets/5e8e6484-aae6-4446-9582-b4b4b9197ee1" />

### Running Containers
<img width="1374" height="818" alt="Containers" src="https://github.com/user-attachments/assets/eb4ba6bf-2414-4108-9d9d-1a29acca28dd" />

### Application Running
<img width="1374" height="824" alt="App Running" src="https://github.com/user-attachments/assets/ccdd03c0-e7bf-466b-b190-d722703302a0" />

### Logs & Monitoring
<img width="1376" height="345" alt="Logs" src="https://github.com/user-attachments/assets/782865ef-841c-41c8-8009-6550241d41b8" />

---

## ▶️ How to Run

```bash
# Start all services
docker compose up -d --build
# open http://localhost

# Stop all services
docker compose down
```

---

Application source: [hkhcoder/vprofile-project](https://github.com/hkhcoder/vprofile-project) (`docker` branch).
