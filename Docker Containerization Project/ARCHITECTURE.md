# System Architecture

This project utilizes a microservices-style container architecture orchestrated by Docker Compose.

## Services Overview

### 1. Nginx (Reverse Proxy)
* **Role:** Acts as the entry point for all web traffic.
* **Port:** `80` (Exposed to host).
* **Details:** Receives HTTP requests and securely proxies them to the backend Java application. It sets headers like `X-Real-IP` to ensure the backend knows the client's true IP address.

### 2. Java Application (Tomcat)
* **Role:** The core backend business logic.
* **Port:** `8080` (Internal Docker network only).
* **Details:** Built using a multi-stage `Dockerfile`. 
  1. The `builder` stage uses Maven to download dependencies and compile the `.war` file.
  2. The final stage deploys the `.war` into a secure, non-root Tomcat 9 server running on Eclipse Temurin Java 17.

### 3. MySQL (Database)
* **Role:** Persistent relational data storage.
* **Port:** `3306` (Internal Docker network only).
* **Details:** Uses a named Docker volume (`mysql_data`) to ensure data is not lost when containers are recreated. Passwords and users are configured securely via the `.env` file.

### 4. Redis (Cache)
* **Role:** In-memory data structure store for caching.
* **Port:** `6379` (Internal Docker network only).
* **Details:** Uses a named Docker volume (`redis_data`) for persistence. Runs using a custom configuration file mounted from `./redis/redis.conf`.

## Network Flow
`User/Browser` -> `[Port 80] Nginx Container` -> `[Port 8080] Tomcat Container` <--> `MySQL / Redis Containers`