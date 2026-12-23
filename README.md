# Learning Docker — Flask + MySQL, Two Containers Talking

This repo is me learning Docker properly, not just running `docker run hello-world` and calling it done. I wanted to understand what actually happens when an app and a database live in separate containers and have to find each other, so I built a small Flask app that connects to MySQL and returns the database version in the browser. Simple on paper. In practice it took me through image builds, system dependencies, custom networks, port mapping, Docker Compose, pushing to Docker Hub and Amazon ECR, and a multi-stage build attempt at the end.

The screenshots are the real session, in order — including the bits that failed. That's the honest version of learning this stuff, and honestly the failures taught me more than the parts that worked first time.

## What I was trying to build

- A **Flask** app in its own container, built from my own Dockerfile
- A **MySQL** database in a separate container (I didn't want everything stuffed into one image — separate containers is how it's done properly)
- Both on a **custom Docker network**, so Flask reaches MySQL by container name instead of IP address
- The app reachable from my browser on port **5002**
- Later: the same setup in **Docker Compose**, and the image pushed to a registry

The app itself is tiny on purpose — one route that connects to MySQL, runs `SELECT VERSION()`, and prints the result. If that page loads, everything underneath it (network, credentials, driver, ports) is working. That's why I built it that way: the page is the test.

## Starting from scratch: Python, pip and WSL

I was working in WSL Ubuntu through VS Code. First job was getting Python and pip sorted locally so I could write and test the app before containerising anything.

![Setting up Python and pip](screenshots/01-setup-python-pip.png)

Straight away I hit the `externally-managed-environment` error trying to pip install Flask system-wide. Ubuntu protects its own Python install and refuses to let pip mess with it — that's what virtual environments are for. I created a `.venv` and worked inside that instead. Small thing, but it was my first lesson of the session: read the error, it usually tells you exactly what it wants.

![pip externally-managed-environment error](screenshots/02-pip-externally-managed.png)

## My first Dockerfile

Once the app ran locally, I wrote my first Dockerfile. Nothing fancy: Python 3.8 slim base, copy the code in, install Flask, expose the port, run the app.

```dockerfile
FROM python:3.8-slim
WORKDIR /app
COPY . .
RUN pip install flask
EXPOSE 5000
CMD ["python", "app.py"]
```

![First Dockerfile](screenshots/03-first-dockerfile.png)

Then `docker build -t hello-flask .` — watching it pull the base image layers and transfer the build context was the first time Docker's layer system actually made sense to me. Each instruction is a step, and Docker caches the ones that haven't changed.

![First image build](screenshots/04-first-build.png)

I also had to sort Docker Desktop's WSL integration so the Docker engine was actually available inside my Ubuntu environment, not just on Windows. Without that, none of the commands in my terminal would have connected to anything.

![Docker Desktop WSL integration](screenshots/05-docker-desktop-wsl.png)

And there it was — my first container running, visible in Docker Desktop with its port mapping.

![First container running in Docker Desktop](screenshots/06-first-container-running.png)

![Checking the image](screenshots/07-docker-images.png)

## Adding MySQL: where it got interesting

A Flask app on its own is too easy. The real point was connecting it to a database in another container. So I changed the app to connect to MySQL using the container name as the hostname:

```python
db = MySQLdb.connect(
    host="mydb",    # Hostname of the MySQL container
    user="root",
    passwd="my-secret-pw",
    db="mysql"
)
```

The thinking here: on a custom Docker network, containers resolve each other by name. No IP addresses to chase, no exposing the database port to my machine. Flask just asks for `mydb` and Docker's internal DNS sorts it out. (And yes, the password is a dummy one for local learning — real credentials never go in code like that.)

![App connecting to MySQL by container name](screenshots/08-app-connects-mysql.png)

That meant adding `mysqlclient` to the image:

![Adding mysqlclient to the Dockerfile](screenshots/09-adding-mysqlclient.png)

And running MySQL itself on a custom network I created for the two containers to share:

![MySQL container on the custom network](screenshots/10-mysql-container-network.png)

This is where Docker started pushing back. I tried to create the network again when it already existed, then tried to run a second container with the name `mydb` when one was already using it. Docker is strict about names — a container name is unique, full stop. I had to stop and actually check what was already running instead of blindly re-running commands. That habit — check state before acting — is probably the most DevOps lesson in this whole repo.

![Network and container name conflicts](screenshots/11-network-name-conflicts.png)

## The mysqlclient build failure

Then the build itself started failing. `pip install mysqlclient` blew up because mysqlclient isn't a pure Python package — it compiles against MySQL's C libraries, and the slim Python image doesn't include the system packages it needs. The error mentioned `pkg-config` not finding a valid name, which sent me down the right path: the image was missing build dependencies.

![Build failing on mysqlclient](screenshots/12-build-failed-mysqlclient.png)

![The pkg-config error in the build output](screenshots/13-pkg-config-error.png)

My first attempt at fixing it used the wrong package name (`gcc-mysqlclient-dev` doesn't exist — I was guessing). The build failed again, which was fair enough. Guessing package names isn't a strategy.

![First fix attempt with the wrong package](screenshots/14-apt-deps-attempt.png)

VS Code also flagged that `MySQLdb` couldn't be resolved locally, which confused me for a bit — but that's just the editor not having the package in my local environment. It only needs to exist inside the container. Learning to separate "my editor is unhappy" from "the build is broken" saved me time after that.

![Import unresolved in the editor](screenshots/15-import-mysqldb-unresolved.png)

The actual fix was installing the right system packages in the Dockerfile *before* the pip install:

```dockerfile
RUN apt-get update && apt-get install -y default-libmysqlclient-dev pkg-config build-essential
RUN pip install flask mysqlclient
```

![Dockerfile with the system dependencies added](screenshots/16-dockerfile-with-deps.png)

This time the build went through — apt packages, then pip compiling mysqlclient against them, layer by layer.

![Build progressing with dependencies](screenshots/17-build-progress.png)

![Build succeeded](screenshots/18-build-succeeded.png)

## It works: Hello, World! MySQL version: 5.7.44

With MySQL running on the custom network and the Flask container joined to the same network with port 5002 mapped, I opened the browser and got the page: **"Hello, World! MySQL version: 5.7.44"**. That one line proved the whole chain — browser to host port, host port to container, Flask to MySQL over the custom network, query executed, result returned.

![Hello World with the MySQL version](screenshots/19-hello-world-mysql.png)

Getting the port right took some fiddling too. Flask was originally listening on 5000 while I was mapping 5002, and at one point port 5002 was already taken by an earlier container I'd left running. I set the app to listen on `0.0.0.0:5002` — `0.0.0.0` matters, because inside a container, listening only on localhost means nothing outside can reach it — and mapped `-p 5002:5002`. I also learned that editing code or rebuilding an image does nothing to a container that's already running; you have to recreate it.

![The working single-stage Dockerfile](screenshots/20-dockerfile-final-single-stage.png)

## Doing it properly with Docker Compose

Running containers by hand with long `docker run` commands works, but it doesn't scale and it's easy to forget a flag. So I rewrote the setup as a Compose file: a `web` service built from my Dockerfile, a `mydb` service from the `mysql:5.7` image, `depends_on` so the database starts first, and the port mapping declared once in the file instead of typed every time.

![Writing the Compose file](screenshots/21-compose-file.png)

`docker compose up` built the image and brought both services up together. Compose even warned me the `version` attribute is obsolete — noted, it still works, but it's the kind of detail I'll clean up as I go.

![docker compose up](screenshots/22-compose-up.png)

Watching the MySQL logs through Compose showed the database initialising and becoming ready. One thing I took from this: `depends_on` controls start order, but it doesn't guarantee MySQL is actually ready to accept connections the moment Flask starts. That's what healthchecks are for, and it's on my list.

![MySQL logs through Compose](screenshots/23-compose-mysql-logs.png)

Then I committed the Compose setup to Git, because if it isn't in version control it didn't happen.

![Committing the Compose file](screenshots/24-committing-compose.png)

## Pushing the image: Docker Hub and ECR

An image that only exists on my laptop isn't much use, so next I pushed it to Docker Hub as `oissa3/flask-mysql:v1`. Watching the layers push — and only the layers that weren't already there — made the layer caching idea click properly.

![Pushing to Docker Hub](screenshots/25-push-docker-hub.png)

Then I did the same with Amazon ECR, since AWS is where I'm heading with all of this. Tagging the image for the ECR registry and pushing it there felt like a proper step: same image, now stored where a real deployment could pull it from.

![Pushing to Amazon ECR](screenshots/26-push-ecr.png)

And there it was in the ECR console — `flask-mysql`, latest tag, image size and all.

![The image in the ECR console](screenshots/27-ecr-console.png)

## Running it again from the pushed image

To prove the pushed image was the real deal, I removed the old Flask container and ran it fresh from the image on the custom network:

![Re-running the Flask container](screenshots/28-rerun-flask-app.png)

Browser test again — "Hello, World! MySQL version: 8.4.13" this time, because the MySQL container had been recreated from a newer image along the way. Either way, the app connected and answered, which was the point.

![Working again from the image](screenshots/29-working-again.png)

## Last experiment: multi-stage build

To finish, I tried converting the Dockerfile to a multi-stage build — compile everything in a build stage with all the heavy build tools, then copy only what's needed into a clean production stage. The idea is a smaller, cleaner final image without compilers sitting in it.

It didn't fully work first time: the Compose logs showed `ModuleNotFoundError: No module named 'flask'` in the production stage, because copying site-packages across stages isn't as simple as I assumed. I've left the attempt in the repo as it is. I'd rather have the honest version with the lesson attached than pretend it worked — fixing the multi-stage build properly is next on my list.

![Multi-stage build attempt and the flask import error](screenshots/30-multistage-attempt.png)

And finally, housekeeping: `docker system prune` to clear out the stopped containers, dangling images and build cache I'd accumulated over the session. A few hundred MB reclaimed. Docker fills your disk quietly if you let it.

![docker system prune](screenshots/31-docker-system-prune.png)

## What I actually learned

- **Images, containers and layers are different things.** The Dockerfile builds an image, the image runs as a container, and each instruction is a cached layer. Editing code doesn't change a running container — rebuild and recreate.
- **System dependencies are part of the build.** `mysqlclient` needs C libraries and build tools in the image before pip can install it. Slim images are slim because they leave that stuff out.
- **Custom networks are how containers talk.** Flask reaches MySQL at host `mydb` because they're on the same network. No IPs, no exposed database port.
- **Names and ports are unique, and Docker will tell you.** Network already exists, container name in use, port already allocated — check what's running before re-running commands.
- **`0.0.0.0` and port mapping both matter.** The app has to listen on all interfaces inside the container, and the host port has to map to the port the app is actually on.
- **Compose replaces long commands with a file** you can commit, share and re-run. `depends_on` is start order, not readiness.
- **Registries are where images live for real.** Docker Hub and ECR both took the same image; only changed layers push.
- **Multi-stage builds are worth doing properly** — my first attempt broke on copied packages, and understanding why is the next lesson.

## Project structure

```
hello_flask/
├── app.py              # Flask app — connects to MySQL, returns its version
├── dockerfile          # Multi-stage build (build stage + production stage)
└── docker-compose.yml  # web + mydb services
troubleshooting.md      # Problems I hit and how I fixed them
troubleshooting2.md     # More troubleshooting notes
```

## How to run it

```bash
cd hello_flask
docker compose up --build
```

Then open http://localhost:5002 — you should see the Hello World page with the MySQL version. (If MySQL is still initialising, give it a few seconds and refresh.)

## Where I'm taking this next

I checked it end to end while it was running and it worked — containers built, Flask connected to MySQL, and the version page loaded. I've since torn it all down and deleted the containers, images and cloud resources to keep costs at zero, so there's nothing live left to check — the screenshots above are the record of it working. Next for me is deploying the ECR image onto AWS properly instead of just storing it there.

---

*Another one in my learning series — building it, breaking it, and writing down what it taught me.*
