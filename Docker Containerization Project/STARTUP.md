# Startup Instructions

Once your environment is set up (see `SETUP.md`), you can manage the application lifecycle using Docker Compose.

## Starting the Application

To build the Java application and start all services in the background, run:

```bash
docker-compose up --build -d
```

* The `--build` flag ensures your Java application is compiled and the latest changes are included.
* The `-d` (detached) flag runs the containers in the background.

Once running, the application will be accessible at: **http://localhost**

## Viewing Logs

To monitor the output of your containers, you can view the logs:
```bash
# View logs for all services
docker-compose logs -f

# View logs for a specific service (e.g., the Java application)
docker-compose logs -f application
```

## Stopping the Application

To safely stop the application and spin down the containers (your database and redis data will persist):
```bash
docker-compose down
```