
# Flask + MySQL | Docker Containerisation Project

## Overview

A containerisation project involving a Python Flask application connected to a MySQL database using Docker.

The objective was to run the application and database in separate containers and establish communication between them using a custom Docker network.

## Technologies

- Docker
- Python 3.8
- Flask
- MySQL
- mysqlclient
- Docker Networking
- Linux

## Project Architecture

The application consists of two separate containers:

| Component | Name |
|---|---|
| Flask application | `flask-app` |
| MySQL database | `Mydb` |
| Docker network | `My-custom-network` |
| Application port | `5002` |
| Docker image | `hello-flask-mysql` |

Both containers are connected to the same custom network, allowing Flask to communicate with MySQL using its container name without exposing the database directly to the host.

## Implementation

### 1. Building the Docker Image

Created a custom Docker image using a Dockerfile based on Python 3.8.

Installed Flask, mysqlclient and the required system dependencies to support the application and database connection.

### 2. Containerising Flask

Built and launched the Flask application inside its own Docker container.

Configured the application to listen on `0.0.0.0` and mapped port `5002` to make it accessible through the host machine.

### 3. Docker Networking

Created a custom Docker network named `My-custom-network`.

Connected both containers to this network, allowing them to communicate using Docker's container-name resolution.

### 4. MySQL Integration

Kept MySQL running in its own container rather than combining it with Flask.

Configured the Flask application to connect to the existing `Mydb` container over the custom network.

### 5. Rebuilding the Application

During development, I needed to rebuild and recreate the Flask container without unnecessarily replacing the existing MySQL container.

This allowed me to update the application while preserving the database container and custom network configuration.

### 6. Port Mapping

Configured Docker port mapping:

```bash
-p 5002:5002
```

This allowed me to access the application through:

`http://localhost:5002`

## Challenges & Problem Solving

Several issues came up during development, including:

- **mysqlclient installation:** Missing system dependencies prevented the Python package from installing correctly.
- **Docker image builds:** Adjusted the Dockerfile to install the required MySQL development libraries and build tools.
- **Container networking:** Worked through connecting Flask to an existing custom Docker network.
- **Application connectivity:** Investigated connection failures and reset errors between the application and its services.
- **Port configuration:** Checked Flask's listening address and Docker port mapping to resolve browser connectivity issues.
- **Container recreation:** Rebuilt the Flask application while keeping the existing MySQL container and network.

These challenges helped me understand how to troubleshoot Docker environments rather than simply starting containers and expecting everything to work.


## Testing & Results

Verified the completed deployment by:

- Checking running containers using `docker ps`.
- Confirming Flask was accessible through the browser.
- Testing the connection between Flask and MySQL.
- Verifying communication over the custom Docker network.
- Confirming the application was running successfully on `localhost:5002`.

## What This Project Demonstrates

- Building custom Docker images.
- Containerising Python applications.
- Managing application dependencies.
- Running multiple containers independently.
- Creating and managing custom Docker networks.
- Configuring port mapping.
- Connecting applications to databases.
- Rebuilding containers without unnecessarily replacing existing services.
- Troubleshooting Docker builds, networking and application connectivity.

## Project Status

**Completed** — Flask and MySQL successfully running in separate Docker containers and communicating over a custom Docker network.

---

**Project Focus:** Docker | Containerisation | Flask | MySQL | Networking | Application Deployment

**Security Note:** The MySQL password `my-secret-pw` is a dummy credential used for local testing only. Real credentials should never be hardcoded into application code.
