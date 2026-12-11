# Troubleshooting

During this project I ran into a few problems getting Flask and MySQL working together in Docker. These are the main issues I encountered and how I fixed them.

## 1. mysqlclient Installation Error

When building the Docker image, the installation of `mysqlclient` failed.

The error mentioned that a valid `pkg-config` name couldn't be found. The image was missing some of the system dependencies needed to install the MySQL Python driver.

I fixed this by adding the required packages to my Dockerfile before installing the Python packages:

```dockerfile
RUN apt-get update && apt-get install -y default-libmysqlclient-dev pkg-config build-essential
RUN pip install flask mysqlclient
```

After rebuilding the image, the installation completed successfully.

## 2. Port Already in Use

I also ran into an issue where Docker couldn't allocate port `5002` because it was already being used by an existing container.

I checked my running containers and found that my Flask application was already running.

I needed to account for the existing container rather than trying to publish the same port again.

## 3. Flask and Docker Port Mismatch

Another issue was that Flask was listening on port `5000`, while Docker was forwarding traffic to port `5002`.

This meant the application wasn't accessible through the browser as expected.

I updated the Flask configuration:

```python
app.run(host="0.0.0.0", port=5002)
```

I also had to remember that changing the local Python file or rebuilding an image doesn't automatically update an existing container.

I eventually recreated the Flask container with the correct port mapping.

## 4. Reconnecting to the Custom Network

After recreating Flask, I needed to make sure it could still communicate with MySQL.

My existing MySQL container was called `Mydb`, and my custom network was `My-custom-network`.

Rather than creating another network or replacing MySQL, I reused the existing one:

```bash
docker run -d --name flask-app --network My-custom-network -p 5002:5002 hello-flask-mysql
```

This allowed the new Flask container to communicate with the existing MySQL container.

## 5. Final Testing

After making the changes, I checked that both containers were running and tested the application in my browser.

The final checks were successful:

- Flask running in its own container.
- MySQL running separately.
- Both containers connected to the same custom network.
- Website accessible at `http://localhost:5002`.
- Flask successfully communicating with MySQL.

## What I Took Away

The biggest lesson from this project was that getting containers running is only one part of Docker.

I also had to understand how images are built, how dependencies work, how ports are mapped and how separate containers communicate over a network.

Working through these problems helped me understand Docker in practice rather than just following commands.
