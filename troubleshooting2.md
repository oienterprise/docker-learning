# Troubleshooting – Flask & MySQL Docker Project

This document covers some of the challenges encountered while building and running the Flask and MySQL application using Docker.

## 1. MySQLclient Installation Error

**Problem:**  
The Docker image failed during the installation of `mysqlclient` because required system dependencies were missing.

**Solution:**  
Installed the required packages in the Docker build stage before installing the Python dependencies:

```dockerfile
RUN apt-get update && apt-get install -y \
    default-libmysqlclient-dev \
    pkg-config \
    build-essential
```

This provided the libraries and build tools needed to compile `mysqlclient`.

## 2. Port Already in Use

**Problem:**  
Docker returned a port allocation error because port `5002` was already being used by an existing container.

**Solution:**  
Checked the running containers and resolved the port conflict before starting the application again.

## 3. Flask Application Not Loading

**Problem:**  
The application was not responding correctly through the browser, despite the container running.

**Solution:**  
Checked the Flask startup output and port configuration. The Flask application needed to listen on `0.0.0.0` inside the container so it could accept connections from outside the container.

The Docker port mapping connected host port `5002` to the application's internal port `5000`.

## 4. Changes Not Appearing After Editing

**Problem:**  
Changes made to `app.py` were not appearing in the running application.

**Cause:**  
The running container was using an older Docker image.

**Solution:**  
Rebuilt the image and recreated the containers so the latest application code was included:

```bash
docker compose up --build
```

## 5. MySQL Connection and Startup

**Problem:**  
The Flask application could encounter database connection errors when the MySQL container had started but the database was not yet ready to accept connections.

**Explanation:**  
Docker Compose `depends_on` controls service startup order, but does not by itself guarantee that MySQL is ready to accept connections.

**Consideration:**  
A database health check and application-level connection handling can help manage startup timing.

---

## Key Takeaway

Troubleshooting this project helped develop a better understanding of Docker image builds, system dependencies, container networking, port mapping and communication between an application and its database.

Working through these issues was an important part of getting the application running successfully.
