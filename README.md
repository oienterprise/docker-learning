# Flask + MySQL Docker Containerisation Project

## Overview

For this project, I containerised a Python Flask application and connected it to a MySQL database using Docker.

The aim was to run the application and database in separate containers and get them communicating through a custom Docker network.

## Technologies

- Docker
- Python 3.8
- Flask
- MySQL
- mysqlclient
- Docker networking

## Project Architecture

The application uses two separate containers:

| Component | Name |
|---|---|
| Flask application | `flask-app` |
| MySQL database | `Mydb` |
| Docker network | `My-custom-network` |
| Application port | `5002` |
| Docker image | `hello-flask-mysql` |

The Flask application runs independently from MySQL. Both containers are connected to the same custom network, allowing them to communicate without needing to expose the database directly to the host.

## Implementation

### 1. Building the Docker Image

I created a Docker image for the Flask application using a Dockerfile.

The image uses Python 3.8 and installs the dependencies required to run Flask and communicate with MySQL.

I also configured the image with the necessary MySQL development libraries to support the `mysqlclient` Python package.

### 2. Containerising the Application

I launched the Flask application in its own Docker container.

The application was configured to listen on `0.0.0.0` using port `5002`, making it accessible outside the container.

### 3. Docker Networking

I created a custom Docker network called `My-custom-network`.

Both Flask and MySQL were connected to this network, allowing the application to communicate with the database using its container name.

### 4. Port Mapping

I configured Docker to forward traffic from port `5002` on my machine to port `5002` inside the Flask container.

```bash
-p 5002:5002
```

This allowed me to access the application through:

`http://localhost:5002`

## Testing and Results

I verified the deployment by checking the running containers, testing access to the Flask application and confirming communication with MySQL.

**Final results:**

- Flask application running successfully in Docker.
- MySQL running in a separate container.
- Both containers communicating over a custom Docker network.
- Application accessible through the browser.
- Successful database connection.

## Challenges and Problem Solving

During development, I encountered issues with installing `mysqlclient`, missing system dependencies, port configuration and reconnecting containers to the existing Docker network.

Resolving these issues involved updating the Dockerfile, correcting the Flask port configuration and reusing the existing network when recreating the Flask container.

I've documented the problems and solutions separately in [troubleshooting.md](troubleshooting.md).

## What This Project Demonstrates

This project gave me practical experience with:

- Building Docker images.
- Running and managing containers.
- Containerising Python applications.
- Managing application dependencies.
- Configuring port mapping.
- Creating and reusing custom Docker networks.
- Connecting a web application to a separate database container.
- Troubleshooting container configuration and connectivity issues.

## Project Status

**Completed.**

The Flask application and MySQL database are running successfully in separate Docker containers and communicating over a custom network.
## The MYSQL password in 'app.py' ('my-secret-pw') is a dummy value for local testing only. never use real credentials in code

