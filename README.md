# Employee Management System

A full-stack Employee Management System built using React, Spring Boot, PostgreSQL and Docker. This project demonstrates containerization, application deployment, database integration and DevOps practices.

## Project Overview

The application provides employee management functionality through a web-based interface backed by REST APIs.

### Technology Stack

| Component | Technology |
|---|---|
| Frontend | React 19, Vite |
| Backend | Spring Boot 4.1.0 |
| Programming Language | Java 21 |
| Build Tool | Maven |
| Database | PostgreSQL |
| Web Server | Nginx |
| Containerization | Docker |
| Container Orchestration | Docker Compose |
| Version Control | Git, GitHub |

## Architecture

```text
                 User / Browser
                       |
                       |
                 Port 8081
                       |
                       v
               React Frontend
                  (Nginx)
                       |
                       |
                  /api/*
                       |
                       v
              Spring Boot Backend
                  Port 8080
                       |
                       |
                       v
                  PostgreSQL
                  Port 5432
```

## Project Structure

```text
employee-management-system-ci-cd/
│
├── backend/
│   └── employee-management-backend/
│       ├── src/
│       ├── pom.xml
│       └── Dockerfile
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── package-lock.json
│
├── database/
│   └── docker-compose.yml
│
├── docker/
│   ├── docker-compose.yml
│   └── jenkins/
│       └── Dockerfile
│
├── .gitignore
├── Jenkinsfile
└── README.md
```

## Application Features

- Employee creation
- Employee listing
- Employee details retrieval
- Employee information updates
- Employee deletion
- REST API integration
- React-based user interface
- PostgreSQL database integration

## Prerequisites

Install the following tools:

- Ubuntu Linux
- Docker Engine
- Docker Compose
- Java 21
- Node.js 22 or compatible version
- Git

## Environment Configuration

The application uses environment variables to configure database connectivity.

Create a `.env` file inside the `docker/` directory.

Example:

```env
DB_PASSWORD=your_secure_password
```

Do not commit `.env` files or database credentials to GitHub.

## Running the Application

Navigate to the project directory:

```bash
cd employee-management-system-ci-cd
```

Build and start the application:

```bash
docker compose --env-file docker/.env -f docker/docker-compose.yml up -d --build
```

Check running containers:

```bash
docker ps
```

Check application logs:

```bash
docker logs employee-backend
docker logs employee-frontend
```

## Accessing the Application

| Component | Address |
|---|---|
| Frontend | http://localhost:8081 |
| Backend API | http://localhost:8080/api/employees |
| PostgreSQL | localhost:5432 |

**Database note:** The application Compose configuration currently connects to PostgreSQL installed on the Ubuntu host through `host.docker.internal`. The separate `database/docker-compose.yml` provides an optional PostgreSQL container configuration.

## Docker Networking

The application uses a Docker bridge network to allow communication between the frontend and backend containers.

Nginx forwards API requests to the Spring Boot backend.

```text
Browser
   |
   v
Nginx Container
   |
   | /api/
   v
Backend Container
   |
   v
PostgreSQL
```

## Security Practices

- Database credentials are supplied through environment variables.
- Environment files are excluded using `.gitignore`.
- Database passwords are not hardcoded in application configuration.
- Application containers communicate through Docker networking.

## DevOps Roadmap

Planned improvements:

- [x] Spring Boot backend development
- [x] React frontend development
- [x] PostgreSQL integration
- [x] Backend Dockerfile
- [x] Frontend Dockerfile
- [x] Nginx reverse proxy configuration
- [x] Docker Compose deployment
- [ ] Jenkins CI/CD pipeline
- [ ] Kubernetes deployment
- [ ] Helm chart implementation
- [ ] Prometheus monitoring
- [ ] Grafana dashboards
- [ ] Terraform infrastructure provisioning
- [ ] AWS deployment

## Author

**Jai Parkash (Jay Pee)**

GitHub: https://github.com/dauntlessjaypee

Project: Employee Management System – CI/CD
