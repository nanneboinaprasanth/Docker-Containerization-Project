# Troubleshooting Guide

If you run into issues while starting or running the application, check these common scenarios.

## 1. Port 80 is Already in Use
**Error:** `bind: An attempt was made to access a socket in a way forbidden by its access permissions` or `port is already allocated`.
**Solution:** Another web server (like Apache, IIS, or Skype) is using port 80 on your host machine. Stop the conflicting service, or change the exposed port for Nginx in `docker-compose.yml` (e.g., `"8080:80"`).

## 2. Nginx Returns "502 Bad Gateway"
**Error:** You visit `http://localhost` and see a 502 error.
**Solution:** Nginx is running, but it cannot connect to the Java application. 
1. The Java application might still be compiling or starting up. Wait a few moments and refresh.
2. Check the application logs for compilation or startup errors: `docker-compose logs application`.

## 3. Database Connection Fails
**Error:** The Java application logs show `java.sql.SQLException: Access denied` or `Communications link failure`.
**Solution:**
1. Ensure your `.env` file is located in the root directory and contains the correct `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, etc.
2. Verify the application code is attempting to connect to the hostname `mysql` (the container name) and not `localhost`.

## 4. Maven Build Fails during `docker-compose up`
**Error:** The build process stops at the `RUN mvn clean package` step in the Dockerfile.
**Solution:** 
1. Check your Java source code in the `app/src` directory for syntax errors.
2. Ensure `app/pom.xml` is valid and all dependencies can be resolved.

## 5. Cleaning Up Corrupted Data
If your MySQL or Redis data becomes corrupted and you want to start fresh:
```bash
# Stop the containers and delete the persistent data volumes
docker-compose down -v

# Rebuild and start everything again
docker-compose up --build -d
```