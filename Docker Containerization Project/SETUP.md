# Setup Guide

This document outlines the prerequisites and initial setup required to run the Docker Containerization Project.

## Prerequisites

Ensure you have the following software installed on your host machine:
* **Git**: To clone the repository.
* **Docker**: To run the containers.
* **Docker Compose**: To orchestrate the multi-container setup.

## Initial Configuration

1. **Clone the repository:**
   ```bash
   git clone https://github.com/nanneboinaprasanth/Docker-Containerization-Project.git
   cd "Docker Containerization Project"
   ```

2. **Configure Environment Variables:**
   Create a `.env` file in the root of the project to hold your secure database credentials. Do not commit this file to version control.
   ```env
   MYSQL_ROOT_PASSWORD=secure_root_password
   MYSQL_DATABASE=my_app_database
   MYSQL_USER=my_app_user
   MYSQL_PASSWORD=secure_user_password
   ```