# Docker Multi-Container Application with Flask and Redis

> **TL;DR:** A multi-container application that runs Flask and Redis as separate services using Docker Compose. Flask communicates with Redis through Docker Compose service discovery to maintain a visitor counter. The project focuses on containerization, multi-container orchestration, service-to-service networking, port mapping, and container lifecycle management.

## Overview

This project demonstrates how to containerize and run a multi-service application using Docker and Docker Compose.

The application consists of two services:

- **Flask** — serves the web application and displays a visitor counter.
- **Redis** — stores the visitor count used by the Flask application.

Each service runs in a separate container. Docker Compose defines and manages the application stack, creates the required network, and allows the Flask container to communicate with Redis using the Redis service name rather than a manually assigned container IP address.

The project was built to gain hands-on experience with Docker images, containers, Dockerfiles, Docker Compose, container networking, service discovery, port mapping, logs, and multi-container application design.

This application was later used as the foundation for a separate Kubernetes project, where the same Flask and Redis services were deployed as Kubernetes workloads to explore orchestration concepts such as Deployments, Services, ConfigMaps, Secrets, persistent storage, health probes, scaling, rolling updates, Ingress, and Helm.

## Architecture

![Docker Multi-Container Architecture](architecture/docker_multicontainer_architecture.png)

The application flow is:

1. A user accesses the Flask application through the host port mapped to the Flask container.
2. The request is handled by the Flask application.
3. Flask connects to Redis using the Docker Compose service name.
4. Redis stores and increments the visitor count.
5. Flask retrieves the updated count and displays it to the user.

The two services communicate through the Docker network created for the Compose application.

## Technology Stack

| Technology | Role in the Project |
|---|---|
| Docker | Builds and runs application containers |
| Docker Compose | Defines and manages the multi-container application |
| Python | Application programming language |
| Flask | Web application framework |
| Redis | Stores the application visitor count |
| Dockerfile | Defines the Flask application image |
| Compose Networking | Enables communication between application services |
| Git | Version control |
| GitHub | Source code repository |

## Project Structure

```text
docker-multicontainer-app/
│
├── app/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── architecture/
│   └── docker_multicontainer_architecture.png
│
├── screenshots/
│   ├── 01-project-structure.png
│   ├── 02-docker-compose.png
│   ├── 03-dockerfile.png
│   ├── 04-webpage.png
│   ├── 05-docker-ps.png
│   ├── 06-docker-images.png
│   ├── 07-compose-logs.png
│   └── 08-visitor-counter.png
│
├── docker-compose.yml
└── README.md
```

The main application files are:

- `app/app.py` — contains the Flask application and Redis connection logic.
- `app/Dockerfile` — defines how the Flask application image is built.
- `app/requirements.txt` — defines the Python dependencies required by the application.
- `docker-compose.yml` — defines the Flask and Redis services and their container configuration.
- `architecture/docker_multicontainer_architecture.png` — illustrates the application architecture.

## Application Design

The application separates the web application and data service into independent containers.

```text
User
  |
  | HTTP
  v
Flask Container
  |
  | Redis connection
  v
Redis Container
```

The Flask container handles incoming web requests, while the Redis container maintains the visitor count.

This separation allows each service to run in its own container rather than combining the application and data store into a single container.

## Technical Decisions and Considerations

### Why Use Multiple Containers?

Flask and Redis serve different responsibilities and are therefore run as separate containers.

The Flask container contains the application runtime and application code, while Redis runs from its own container image as a separate service.

This separation makes the application components independently manageable and reflects the service-based design that Docker Compose is intended to support.

### Why Docker Compose?

Running the application manually would require starting and configuring each container individually.

Docker Compose allows the application stack to be defined declaratively in a single configuration file:

```text
docker-compose.yml
```

The Flask and Redis services can then be built and started together using:

```bash
docker compose up --build
```

This makes the multi-container environment easier to reproduce than managing each container separately through individual `docker run` commands.

### Service Discovery

The Flask application connects to Redis using the Redis Compose service name rather than a hardcoded container IP address.

The connection uses:

```text
redis:6379
```

Docker Compose provides DNS-based service discovery within the application network, allowing Flask to resolve the Redis service by name.

This avoids depending on container IP addresses, which can change when containers are recreated.

### Container Networking

Docker Compose creates a network for the application services.

Both Flask and Redis are attached to this network, allowing them to communicate internally.

The Redis service does not need to be accessed directly by the user. The application communicates with Redis through the internal Compose network.

### Port Mapping

The Flask application port is mapped from the container to the host so that the web application can be accessed from the local machine.

The traffic flow is:

```text
Browser
   |
   | Host Port 5000
   v
Flask Container
   |
   | Internal Compose Network
   v
Redis Container
```

Only the Flask application needs to be exposed to the host for normal application access.

### Redis Data Lifecycle

Redis stores the visitor count used by the Flask application.

The current implementation does not use a Docker volume for Redis persistence. This means the visitor data is tied to the lifecycle of the Redis container and can be lost when the container is removed.

For this learning project, Redis is used primarily to demonstrate communication between separate application and data-service containers rather than production-grade persistent data storage.

## Docker Workflow

### Build and Start the Application

Build the required image and start the Compose services:

```bash
docker compose up --build
```

### Run in Detached Mode

Start the application in the background:

```bash
docker compose up -d --build
```

### Verify Running Containers

```bash
docker ps
```

This can be used to confirm that the Flask and Redis containers are running.

### View Application Logs

```bash
docker compose logs
```

To follow logs in real time:

```bash
docker compose logs -f
```

Logs can be used to inspect application startup and communication between the services.

### Stop and Remove the Compose Containers

```bash
docker compose down
```

This stops and removes the containers and network created by Docker Compose.

Because the current Redis service does not use a persistent Docker volume, removing the Redis container also removes the visitor-count data stored inside that container.

## Verification

The application was verified through the Docker Compose workflow.

The following were validated:

- The Flask application image built successfully.
- Docker Compose started the Flask and Redis services.
- Both containers were visible as running containers.
- The Flask application was accessible through the configured host port.
- Flask successfully communicated with Redis through the Compose network.
- Redis was resolved using its Compose service name.
- The visitor counter incremented across application requests.
- Container logs were accessible through Docker Compose.

The running services can be verified with:

```bash
docker compose ps
```

or:

```bash
docker ps
```

Application logs can be inspected with:

```bash
docker compose logs
```

## Troubleshooting

### Flask Container Exited Immediately After Startup

During the initial standalone container test, the Flask image built successfully and Docker returned a container ID when the container was started:

```bash
docker run -d -p 5000:5000 --name flask-container flask-app:v1
```

However, the container did not appear in the list of running containers:

```bash
docker ps
```

The issue was investigated by checking all containers, including those that had stopped:

```bash
docker ps -a
```

The container had exited shortly after startup. Its logs were then inspected using:

```bash
docker logs flask-container
```

The logs showed the following Python error:

```text
ModuleNotFoundError: No module named 'flask'
```

The root cause was an empty `requirements.txt` file.

During the Docker image build, the following instruction had completed successfully:

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt
```

However, because no dependencies were listed in `requirements.txt`, no Python packages were installed. When the container attempted to start the application, Python could not import Flask and the application process exited.

The required Flask dependency was added to `requirements.txt`:

```text
Flask==3.1.2
```

The Docker image was then rebuilt:

```bash
docker build --no-cache -t flask-app:v1 ./app
```

The failed container was removed:

```bash
docker rm flask-container
```

A new container was started from the rebuilt image:

```bash
docker run -d -p 5000:5000 \
  --name flask-container \
  flask-app:v1
```

The running container was verified with:

```bash
docker ps
```

After the dependency was included in the rebuilt image, the Flask application started successfully.

This troubleshooting demonstrated that a successful Docker image build does not guarantee that the application process inside the container will run successfully. Checking exited containers with `docker ps -a` and inspecting application output with `docker logs` helped identify the missing runtime dependency.

## Selected Project Evidence

The following screenshots highlight the main application and containerization results.

### Docker Compose Configuration

![Docker Compose](screenshots/02-docker-compose.png)

Shows the Compose configuration used to define the Flask and Redis services.

### Running Containers

![Running Containers](screenshots/05-docker-ps.png)

Shows the Flask and Redis containers running as separate services.

### Docker Compose Logs

![Docker Compose Logs](screenshots/07-compose-logs.png)

Shows application and container output from the Compose environment.

### Running Application

![Running Application](screenshots/04-webpage.png)

Shows the Flask application running through the containerized environment.

### Redis-Backed Visitor Counter

![Visitor Counter](screenshots/08-visitor-counter.png)

Shows the application visitor counter backed by the Redis service.

Additional screenshots, including the project structure, Dockerfile, and Docker images, are retained in the `screenshots/` directory as supporting project evidence without displaying every screenshot individually in the README.

## Relationship to the Kubernetes Project

This Docker Compose project focuses on understanding the fundamentals of containerizing and connecting multiple application services.

The same Flask and Redis application was later used in a separate Kubernetes project to explore how a containerized multi-service application can be managed through a container orchestration platform.

The progression between the projects is:

```text
Docker Compose
      |
      | Containerize and connect Flask + Redis
      v
Kubernetes
      |
      | Deploy and manage the same application
      v
Deployments, Services, Configuration,
Storage, Health Checks, Scaling and Helm
```

This project therefore focuses specifically on Docker containerization and Compose-based multi-container application management, while the separate Kubernetes project focuses on orchestration and application lifecycle management at the cluster level.

## Limitations and Next Steps

The project intentionally focuses on Docker and Docker Compose fundamentals rather than production deployment.

Current limitations and relevant next steps include:

- **Redis persistence:** The Redis service currently stores data within the container filesystem. A Docker volume could be added if the visitor count needs to survive Redis container removal and recreation.

- **Application configuration:** The Redis hostname and port are currently defined directly in the Flask application. These connection settings could be externalized through environment variables to make the application configuration independent of the container environment.

- **Health checks:** Docker Compose health checks could be added to provide explicit service health status and improve startup coordination between Flask and Redis.

- **Production application server:** The Flask development server is suitable for the scope of this local learning project but should be replaced with a production WSGI server such as Gunicorn for a production deployment.

- **Image optimization:** The Flask application image could be further optimized through image-layer improvements or multi-stage builds where appropriate.

The next major evolution of this application — deployment through Kubernetes — is implemented separately so that this repository remains focused on Docker and Docker Compose concepts.

## Author

**Sathya Moorthy S**

DevOps & Cloud