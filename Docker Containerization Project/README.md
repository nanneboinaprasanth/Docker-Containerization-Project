# Docker Containerization Project

Maintainer: Prasanth Devops

This repository contains a basic Docker setup with the following structure:

- app/        # Application source (mount into container during development)
- nginx/      # Nginx configuration
- mysql/      # MySQL persistent data and configuration
- redis/      # Redis data/config
- docker-compose.yml
- Dockerfile

Quick start:

```bash
# Build and start services
docker-compose up --build -d

# Stop services
docker-compose down
```
