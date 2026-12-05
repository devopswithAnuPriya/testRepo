# Microservices Application Containerization

## 1. Project Overview

This project demonstrates containerization of a Node.js-based microservices application using Docker and Docker Compose.

The application consists of four microservices:

- User Service
- Product Service
- Order Service
- Gateway Service

## 2. Technologies Used

- Node.js
- Express.js
- Docker
- Docker Compose
- Docker Bridge Network

## 3. Service Details

| Service | Port |
|---|---:|
| User Service | 3000 |
| Product Service | 3001 |
| Order Service | 3002 |
| Gateway Service | 3003 |

## 4. Project Structure

```text
Microservices/
├── user-service/
│   └── Dockerfile
├── product-service/
│   └── Dockerfile
├── order-service/
│   └── Dockerfile
├── gateway-service/
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

## 5. How to Run the Project

First, ensure Docker Desktop is running.

Open PowerShell in the project directory and execute:

```bash
docker compose up --build -d
```

Check running containers:

```bash
docker compose ps
```

## 6. Test Individual Services

```bash
curl.exe http://localhost:3000/health
curl.exe http://localhost:3001/health
curl.exe http://localhost:3002/health
curl.exe http://localhost:3003/health
```

## 7. Test Gateway APIs

```bash
curl.exe http://localhost:3003/api/users
curl.exe http://localhost:3003/api/products
curl.exe http://localhost:3003/api/orders
```

## 8. Docker Network

All services are configured to communicate through a shared Docker bridge network named microservices-network.

## 9. Stop the Application

```bash
docker compose down
```

## 10. Troubleshooting

- Ensure Docker Desktop is running.
- Check whether ports 3000, 3001, 3002 and 3003 are available.
- Use `docker compose ps` to check container status.
- Use `docker compose logs` to inspect errors.
- Rebuild the containers using `docker compose up --build -d`.

## 11. Author Details

Name: Anu Priya

Course: Hero Vired – DevOps Multicloud Architect

Assignment: Node.js Microservices Containerization using Docker and Docker Compose.