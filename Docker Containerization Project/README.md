# Docker Containerization Project

Maintainer: Prasanth Devops

This repository contains a production-ready Docker setup for a Java application using Tomcat, Nginx (as a reverse proxy), MySQL, and Redis.

## Project Structure

- app/        # Java Application source code (Maven project)
- nginx/      # Nginx configuration
- mysql/      # MySQL persistent data and configuration
- redis/      # Redis data/config
- docker-compose.yml
- Dockerfile

## Prerequisites

Before starting the containers, create a `.env` file in the root directory to securely pass your MySQL environment variables:

```env
MYSQL_ROOT_PASSWORD=my_secure_root_password
MYSQL_DATABASE=my_database
MYSQL_USER=my_user
MYSQL_PASSWORD=my_secure_password
```

## Quick start:

```bash
# Build and start services
docker-compose up --build -d

# Stop services
docker-compose down
```
