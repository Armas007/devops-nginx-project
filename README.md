# DevOps Docker + Nginx Project

## 📌 Overview
This project demonstrates a multi-service architecture using Docker Compose and Nginx reverse proxy.

It includes two independent web applications and a reverse proxy that routes traffic based on domain names.

---

## ⚙️ Technologies Used
- Docker
- Docker Compose
- Nginx
- HTML

---

## 🧱 Architecture
- site1 → Company website
- site2 → Media website
- nginx → Reverse proxy

Nginx routes traffic:
- company.test → site1
- media.test → site2

---

## 🚀 How to Run

1. Clone the repository
2. Navigate to project folder

```bash
docker compose up --build