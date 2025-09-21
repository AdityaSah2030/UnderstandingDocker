# Docker: A Comprehensive Beginner's Guide

## Introduction

Docker is a containerization platform that allows developers to package applications and their dependencies into lightweight, portable containers. These containers can run consistently across different environments, solving the "it works on my machine" problem that has plagued software development for decades.

## What is Docker?

Docker is an open-source platform that uses OS-level virtualization to deliver software in packages called containers. Unlike traditional virtual machines that virtualize entire operating systems, Docker containers share the host OS kernel, making them much more efficient and faster to start.

### Key Benefits of Docker

- **Consistency**: Applications run the same way across development, testing, and production environments
- **Efficiency**: Containers use fewer resources than virtual machines
- **Portability**: Containers can run on any system that supports Docker
- **Scalability**: Easy to scale applications up or down
- **Isolation**: Applications run in isolated environments without conflicts

## Docker vs Virtual Machines

### Virtual Machines
- Each VM includes a full operating system
- Higher resource consumption (CPU, RAM, storage)
- Slower startup times (minutes)
- Better isolation but at the cost of efficiency

### Docker Containers
- Share the host operating system kernel
- Lightweight and efficient resource usage
- Fast startup times (seconds)
- Process-level isolation
- Better density (more containers per host)

```
Virtual Machine Architecture:
[App A] [App B]    [App C] [App D]
[OS A ] [OS B ]    [OS C ] [OS D ]
[    Hypervisor    ]
[    Host OS       ]
[    Hardware      ]

Docker Architecture:
[App A] [App B] [App C] [App D]
[    Docker Engine    ]
[    Host OS          ]
[    Hardware         ]
```

## Docker Architecture

Docker uses a client-server architecture:

- **Docker Client**: The command-line interface you interact with
- **Docker Daemon**: The background service that manages containers
- **Docker Registry**: Stores Docker images (Docker Hub is the default public registry)
- **Docker Images**: Read-only templates used to create containers
- **Docker Containers**: Running instances of Docker images

## What is Docker Hub?

Docker Hub is the world's largest library and community for container images. It's a cloud-based registry service that allows you to:

- Store and share container images
- Access official images from software vendors
- Collaborate with team members
- Automate builds from source code repositories

### Docker Hub Features

- **Public Repositories**: Free for open-source projects
- **Private Repositories**: For proprietary applications
- **Official Images**: Maintained by Docker and software vendors
- **Automated Builds**: Trigger builds from GitHub/Bitbucket
- **Webhooks**: Integrate with other services

## What is Docker Desktop?

Docker Desktop is an application for macOS, Linux, and Windows machines that provides:

- Easy installation and management of Docker
- Docker Engine and CLI tools
- Kubernetes integration
- GUI for managing containers and images
- Development tools and extensions

### Installing Docker Desktop

1. Visit [docker.com/products/docker-desktop](https://docker.com/products/docker-desktop)
2. Download for your operating system
3. Follow the installation wizard
4. Start Docker Desktop
5. Verify installation:
   ```bash
   docker --version
   docker-compose --version
   ```

## Docker Images

A Docker image is a lightweight, standalone, executable package that includes everything needed to run an application: code, runtime, system tools, libraries, and settings.

### Understanding Images

- Images are read-only templates
- Built using a Dockerfile
- Composed of layers (more on this later)
- Stored in registries like Docker Hub
- Used to create containers

### Image Commands

#### List All Local Images
```bash
docker images
```

#### Pull an Image from Docker Hub
```bash
# Pull latest version
docker pull ubuntu

# Pull specific version
docker pull ubuntu:20.04

# Pull from specific registry
docker pull nginx:alpine
```

#### Search for Images on Docker Hub
```bash
docker search nginx
```

#### Build an Image from Dockerfile
```bash
# Build with tag
docker build -t my-app:1.0 .

# Build without cache
docker build -t my-app:1.0 . --no-cache

# Build with custom Dockerfile name
docker build -f MyDockerfile -t my-app .
```

#### Remove Images
```bash
# Remove specific image
docker rmi ubuntu:20.04

# Remove image by ID
docker rmi 1a2b3c4d5e6f

# Remove all unused images
docker image prune

# Remove all images (dangerous!)
docker rmi $(docker images -q)
```

#### Inspect an Image
```bash
docker inspect ubuntu:20.04
```

## Docker Containers

A container is a running instance of a Docker image. Containers are isolated from each other and the host system, but they're much more lightweight than virtual machines.

### Understanding Containers

- Containers are ephemeral (temporary)
- Each container gets its own filesystem
- Containers can communicate with each other
- Data in containers is lost when they're removed (unless volumes are used)

### Container Lifecycle

1. **Created**: Container exists but isn't running
2. **Running**: Container is executing
3. **Paused**: Container execution is suspended
4. **Stopped**: Container has stopped running
5. **Removed**: Container is deleted

### Basic Container Commands

#### Create and Run a New Container
```bash
# Create and run container
docker run ubuntu

# Run with interactive terminal
docker run -it ubuntu /bin/bash

# Run in background (detached mode)
docker run -d nginx

# Run with custom name
docker run --name my-nginx nginx

# Run and remove after exit
docker run --rm ubuntu echo "Hello Docker"
```

#### List Containers
```bash
# List running containers
docker ps

# List all containers (running and stopped)
docker ps -a

# List only container IDs
docker ps -q
```

#### Start, Stop, and Restart Containers
```bash
# Start a stopped container
docker start container_name

# Stop a running container
docker stop container_name

# Restart a container
docker restart container_name

# Pause a container
docker pause container_name

# Unpause a container
docker unpause container_name
```

#### Remove Containers
```bash
# Remove a stopped container
docker rm container_name

# Force remove a running container
docker rm -f container_name

# Remove all stopped containers
docker container prune
```

### Port Binding

Containers run in isolation, so you need to explicitly expose ports to access applications.

```bash
# Bind container port 80 to host port 8080
docker run -p 8080:80 nginx

# Bind to specific host interface
docker run -p 127.0.0.1:8080:80 nginx

# Bind random host port
docker run -P nginx

# Multiple port bindings
docker run -p 8080:80 -p 4443:443 nginx
```

### Environment Variables

Pass configuration to containers using environment variables:

```bash
# Set single environment variable
docker run -e MYSQL_ROOT_PASSWORD=secret mysql

# Set multiple environment variables
docker run -e NODE_ENV=production -e PORT=3000 my-node-app

# Load environment variables from file
docker run --env-file .env my-app
```

### Executing Commands in Running Containers

```bash
# Open interactive shell in running container
docker exec -it container_name /bin/bash

# Run a single command
docker exec container_name ls -la

# Run command as specific user
docker exec -u root container_name whoami
```

## Docker Layers and Image Architecture

Docker images are built using a layered architecture. Each instruction in a Dockerfile creates a new layer.

### How Layers Work

```dockerfile
FROM ubuntu:20.04        # Layer 1: Base Ubuntu image
RUN apt-get update       # Layer 2: Update package lists
RUN apt-get install -y nginx  # Layer 3: Install nginx
COPY index.html /var/www/html/  # Layer 4: Copy files
EXPOSE 80               # Layer 5: Metadata (no actual layer)
CMD ["nginx", "-g", "daemon off;"]  # Layer 6: Default command
```

### Benefits of Layered Architecture

- **Caching**: Unchanged layers are reused across builds
- **Efficiency**: Multiple images can share common layers
- **Speed**: Faster builds and pulls
- **Storage**: Reduced disk usage through layer sharing

### Layer Best Practices

- Order instructions from least to most likely to change
- Combine related RUN instructions to reduce layers
- Use multi-stage builds for smaller final images
- Leverage build cache effectively

## Dockerfile: Building Custom Images

A Dockerfile is a text file containing instructions to build a Docker image.

### Essential Dockerfile Instructions

#### FROM
Specifies the base image:
```dockerfile
FROM ubuntu:20.04
FROM node:16-alpine
FROM scratch  # Empty base image
```

#### WORKDIR
Sets the working directory for subsequent instructions:
```dockerfile
WORKDIR /app
```

#### COPY and ADD
Copy files from host to container:
```dockerfile
# Copy specific files
COPY package.json /app/

# Copy directory
COPY src/ /app/src/

# ADD can also extract archives and download URLs
ADD archive.tar.gz /app/
```

#### RUN
Execute commands during image build:
```dockerfile
RUN apt-get update && apt-get install -y curl
RUN npm install
RUN mkdir -p /app/logs
```

#### EXPOSE
Document which ports the application uses:
```dockerfile
EXPOSE 80
EXPOSE 443 80/tcp 53/udp
```

#### ENV
Set environment variables:
```dockerfile
ENV NODE_ENV=production
ENV PATH="/app:${PATH}"
```

#### CMD and ENTRYPOINT
Define the default command to run:
```dockerfile
# CMD (can be overridden)
CMD ["nginx", "-g", "daemon off;"]
CMD echo "Hello World"

# ENTRYPOINT (cannot be overridden)
ENTRYPOINT ["docker-entrypoint.sh"]

# Combined usage
ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]
```

#### USER
Set the user for subsequent instructions:
```dockerfile
USER node
USER 1001:1001
```

#### VOLUME
Create mount points for volumes:
```dockerfile
VOLUME ["/data", "/var/log"]
```

### Sample Dockerfile for Node.js Application

```dockerfile
# Use official Node.js runtime as base image
FROM node:16-alpine

# Set working directory
WORKDIR /app

# Copy package files first (for better caching)
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

# Change to non-root user
USER nodejs

# Expose port
EXPOSE 3000

# Define the command to run the application
CMD ["node", "server.js"]
```

### Multi-Stage Builds

Use multiple FROM statements to create smaller production images:

```dockerfile
# Build stage
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:16-alpine AS production
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force
COPY --from=builder /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

## Docker Volumes

Volumes are Docker's mechanism for persisting data generated and used by containers.

### Types of Storage

1. **Volumes**: Managed by Docker, best for production
2. **Bind Mounts**: Direct mapping to host filesystem
3. **tmpfs Mounts**: Stored in host memory (Linux only)

### Volume Commands

#### Create and Manage Volumes
```bash
# Create a named volume
docker volume create my-volume

# List all volumes
docker volume ls

# Inspect a volume
docker volume inspect my-volume

# Remove a volume
docker volume rm my-volume

# Remove all unused volumes
docker volume prune
```

### Named Volumes

Named volumes are managed by Docker and persist data across container lifecycles:

```bash
# Create and use named volume
docker run -v my-data:/app/data ubuntu

# Using --mount syntax (preferred)
docker run --mount type=volume,source=my-data,target=/app/data ubuntu

# Multiple volumes
docker run -v vol1:/data1 -v vol2:/data2 ubuntu
```

### Anonymous Volumes

Anonymous volumes are created automatically but harder to manage:

```bash
# Creates anonymous volume for /app/data
docker run -v /app/data ubuntu
```

### Bind Mounts

Bind mounts directly map host directories to container directories:

```bash
# Bind mount using -v
docker run -v /host/path:/container/path ubuntu

# Using --mount (more explicit)
docker run --mount type=bind,source=/host/path,target=/container/path ubuntu

# Read-only bind mount
docker run -v /host/path:/container/path:ro ubuntu
```

### Volume Best Practices

- Use named volumes for persistent data
- Use bind mounts for development (code sharing)
- Don't use volumes for temporary data
- Back up important volumes regularly
- Use volume drivers for advanced storage needs

## Docker Networks

Docker networking enables communication between containers and the outside world.

### Network Types

#### Bridge Network (Default)
- Default network for containers
- Containers can communicate with each other
- NAT'd to host network

#### Host Network
- Container uses host's network directly
- Better performance but less isolation

#### None Network
- Container has no network access
- Maximum isolation

### Network Commands

```bash
# List networks
docker network ls

# Create custom network
docker network create my-network

# Create network with specific driver
docker network create --driver bridge my-bridge

# Inspect network
docker network inspect my-network

# Remove network
docker network rm my-network

# Remove unused networks
docker network prune
```

### Container Communication

#### Using Custom Networks
```bash
# Create network
docker network create app-network

# Run containers on same network
docker run -d --name db --network app-network postgres
docker run -d --name web --network app-network nginx

# Connect existing container to network
docker network connect app-network existing-container
```

#### Container Name Resolution
```bash
# Containers can communicate using container names as hostnames
docker run --name database postgres
docker run --link database webapp

# Modern approach: use custom networks
docker network create mynet
docker run --network mynet --name db postgres
docker run --network mynet webapp
# webapp can reach db using hostname "db"
```

## Docker Compose

Docker Compose is a tool for defining and running multi-container Docker applications using YAML files.

### What is Docker Compose?

Docker Compose allows you to:
- Define multi-container applications in a single file
- Start/stop entire application stacks with one command
- Scale services up or down
- Manage container dependencies

### Basic docker-compose.yml Structure

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - db
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/myapp
    volumes:
      - .:/code

  db:
    image: postgres:13
    environment:
      - POSTGRES_DB=myapp
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:

networks:
  default:
    driver: bridge
```

### Docker Compose Commands

```bash
# Start services in background
docker-compose up -d

# Start services in foreground
docker-compose up

# Stop services
docker-compose down

# Build images before starting
docker-compose up --build

# Scale a service
docker-compose up --scale web=3

# View running services
docker-compose ps

# View logs
docker-compose logs
docker-compose logs web

# Execute command in running service
docker-compose exec web bash

# Remove stopped containers
docker-compose rm
```

### Advanced docker-compose.yml Features

```yaml
version: '3.8'

services:
  web:
    build:
      context: .
      dockerfile: Dockerfile.prod
    ports:
      - "80:80"
    environment:
      NODE_ENV: production
    volumes:
      - ./src:/app/src:ro
    depends_on:
      db:
        condition: service_healthy
    networks:
      - frontend
      - backend
    restart: unless-stopped
    deploy:
      replicas: 2
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 256M

  db:
    image: postgres:13-alpine
    environment:
      POSTGRES_DB_FILE: /run/secrets/db_name
      POSTGRES_USER_FILE: /run/secrets/db_user
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    volumes:
      - db_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 30s
      timeout: 10s
      retries: 5
    secrets:
      - db_name
      - db_user
      - db_password

  redis:
    image: redis:6-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      - backend

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge

volumes:
  db_data:
  redis_data:

secrets:
  db_name:
    file: ./secrets/db_name.txt
  db_user:
    file: ./secrets/db_user.txt
  db_password:
    file: ./secrets/db_password.txt
```

## Dockerizing Applications

### Dockerizing a Node.js Application

#### Project Structure
```
my-node-app/
├── package.json
├── package-lock.json
├── server.js
├── Dockerfile
├── .dockerignore
└── docker-compose.yml
```

#### Dockerfile
```dockerfile
FROM node:16-alpine

WORKDIR /usr/src/app

# Copy package files first for better caching
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

USER nodejs

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1

CMD ["node", "server.js"]
```

#### .dockerignore
```
node_modules
npm-debug.log
Dockerfile
.dockerignore
.git
.gitignore
README.md
.env
.nyc_output
coverage
.nyc_output
.coverage
```

### Dockerizing a Python Flask Application

```dockerfile
FROM python:3.9-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements first for better caching
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create non-root user
RUN useradd --create-home --shell /bin/bash app

USER app

EXPOSE 5000

HEALTHCHECK CMD curl --fail http://localhost:5000/health || exit 1

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

## Docker Login and Registry Management

### Docker Hub Authentication

```bash
# Login to Docker Hub
docker login

# Login with username
docker login -u your-username

# Login to specific registry
docker login registry.example.com

# Store credentials in file
docker login --password-stdin < password.txt

# Logout
docker logout

# Logout from specific registry
docker logout registry.example.com
```

### Pushing Images to Registry

```bash
# Tag image for registry
docker tag my-app:latest username/my-app:latest
docker tag my-app:latest username/my-app:v1.0

# Push to Docker Hub
docker push username/my-app:latest
docker push username/my-app:v1.0

# Push all tags
docker push username/my-app --all-tags
```

### Private Registry Setup

```yaml
# docker-compose.yml for private registry
version: '3.8'
services:
  registry:
    image: registry:2
    ports:
      - 5000:5000
    environment:
      REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY: /data
    volumes:
      - registry_data:/data

volumes:
  registry_data:
```

## Troubleshooting Docker

### Container Debugging Commands

```bash
# View container logs
docker logs container_name

# Follow logs in real-time
docker logs -f container_name

# View last N lines
docker logs --tail 50 container_name

# View logs with timestamps
docker logs -t container_name

# Check container resource usage
docker stats container_name

# Inspect container configuration
docker inspect container_name

# View processes inside container
docker exec container_name ps aux

# Check container filesystem changes
docker diff container_name
```

### Common Issues and Solutions

#### Container Won't Start
```bash
# Check container logs
docker logs container_name

# Check if ports are already in use
netstat -tulpn | grep :8080

# Verify image exists
docker images | grep image_name
```

#### Permission Issues
```bash
# Run as specific user
docker run -u $(id -u):$(id -g) image_name

# Fix volume permissions
docker run -v $(pwd):/app -w /app image_name chown -R $(id -u):$(id -g) .
```

#### Network Connectivity Issues
```bash
# Test network connectivity
docker run --rm alpine ping google.com

# Check DNS resolution
docker run --rm alpine nslookup google.com

# Inspect network configuration
docker network inspect bridge
```

### Container Health Checks

```dockerfile
# Dockerfile health check
HEALTHCHECK --interval=5m --timeout=3s \
  CMD curl -f http://localhost:8080/ || exit 1

# Custom health check script
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD /app/health-check.sh
```

```bash
# Check health status
docker ps

# View health check logs
docker inspect --format='{{.State.Health.Log}}' container_name
```

## Development Workflow with Docker

### Development Best Practices

#### Use Multi-Stage Builds
```dockerfile
# Development stage
FROM node:16 AS development
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]

# Production stage
FROM node:16-alpine AS production
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY --from=development /app/dist ./dist
CMD ["npm", "start"]
```

#### Development Compose Override
```yaml
# docker-compose.override.yml
version: '3.8'
services:
  web:
    build:
      target: development
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
    command: npm run dev
```

### Hot Reload Development

```yaml
# docker-compose.dev.yml
version: '3.8'
services:
  web:
    build: .
    volumes:
      - ./src:/app/src
      - /app/node_modules
    ports:
      - "3000:3000"
    environment:
      - CHOKIDAR_USEPOLLING=true
    command: npm run dev
```

## Docker Security Best Practices

### Image Security
- Use official base images when possible
- Keep base images updated
- Use specific image tags, not `latest`
- Scan images for vulnerabilities
- Use minimal base images (Alpine, scratch)

### Runtime Security
```dockerfile
# Don't run as root
RUN adduser -D -s /bin/sh appuser
USER appuser

# Use read-only filesystems
docker run --read-only --tmpfs /tmp image_name

# Limit capabilities
docker run --cap-drop=ALL --cap-add=NET_ADMIN image_name

# Set resource limits
docker run -m 512m --cpus="1.0" image_name
```

### Secrets Management
```bash
# Use Docker secrets (Swarm mode)
echo "mysecret" | docker secret create my_secret -

# Or use external secret management
docker run -e SECRET_KEY_FILE=/run/secrets/secret_key \
  -v /path/to/secret:/run/secrets/secret_key:ro \
  image_name
```

## Advanced Docker Features

### Docker Swarm (Orchestration)
```bash
# Initialize swarm
docker swarm init

# Join worker node
docker swarm join --token TOKEN MANAGER_IP:2377

# Deploy stack
docker stack deploy -c docker-compose.yml myapp

# List services
docker service ls

# Scale service
docker service scale myapp_web=5
```

### Docker Context
```bash
# Create remote context
docker context create remote --docker host=tcp://remote-host:2376

# Use context
docker context use remote

# List contexts
docker context ls
```

### Resource Constraints
```bash
# Memory limits
docker run -m 512m nginx

# CPU limits
docker run --cpus="1.5" nginx

# Storage limits
docker run --storage-opt size=10G nginx
```

## Performance Optimization

### Image Size Optimization
- Use multi-stage builds
- Choose appropriate base images
- Combine RUN commands
- Remove unnecessary packages
- Use .dockerignore

### Build Performance
- Optimize layer caching
- Use BuildKit for parallel builds
- Minimize context size
- Use specific COPY commands

```dockerfile
# Bad: Copies everything first
COPY . .
RUN npm install

# Good: Copies package.json first for better caching
COPY package*.json ./
RUN npm install
COPY . .
```

### Container Performance
- Set appropriate resource limits
- Use health checks
- Monitor container metrics
- Use proper restart policies

## Real-World Examples

### Example 1: WordPress with MySQL

```yaml
version: '3.8'

services:
  wordpress:
    image: wordpress:latest
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html
    depends_on:
      - db
    networks:
      - wordpress_network

  db:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - wordpress_network

volumes:
  wordpress_data:
  mysql_data:

networks:
  wordpress_network:
    driver: bridge
```

### Example 2: React App with Node.js API

```yaml
version: '3.8'

services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.prod
    ports:
      - "80:80"
    depends_on:
      - backend
    networks:
      - app_network

  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://user:pass@db:5432/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    networks:
      - app_network

  db:
    image: postgres:13-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - app_network

  redis:
    image: redis:6-alpine
    networks:
      - app_network

volumes:
  postgres_data:

networks:
  app_network:
    driver: bridge
```

### Example 3: Microservices Architecture

```yaml
version: '3.8'

services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - user-service
      - order-service
      - product-service
    networks:
      - microservices

  user-service:
    build: ./user-service
    environment:
      - DATABASE_URL=postgresql://user:pass@user-db:5432/users
    depends_on:
      - user-db
    networks:
      - microservices

  order-service:
    build: ./order-service
    environment:
      - DATABASE_URL=postgresql://user:pass@order-db:5432/orders
      - USER_SERVICE_URL=http://user-service:3000
    depends_on:
      - order-db
    networks:
      - microservices

  product-service:
    build: ./product-service
    environment:
      - DATABASE_URL=postgresql://user:pass@product-db:5432/products
    depends_on:
      - product-db
    networks:
      - microservices

  user-db:
    image: postgres:13-alpine
    environment:
      POSTGRES_DB: users
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - user_db_data:/var/lib/postgresql/data
    networks:
      - microservices

  order-db:
    image: postgres:13-alpine
    environment:
      POSTGRES_DB: orders
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - order_db_data:/var/lib/postgresql/data
    networks:
      - microservices

  product-db:
    image: postgres:13-alpine
    environment:
      POSTGRES_DB: products
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - product_db_data:/var/lib/postgresql/data
    networks:
      - microservices

volumes:
  user_db_data:
  order_db_data:
  product_db_data:

networks:
  microservices:
    driver: bridge
```

## Docker Commands Quick Reference

### Image Commands
```bash
docker images                    # List images
docker pull image:tag           # Pull image
docker build -t name:tag .      # Build image
docker rmi image:tag            # Remove image
docker image prune              # Remove unused images
docker history image:tag        # Show image layers
docker save -o file.tar image   # Export image
docker load -i file.tar         # Import image
```

### Container Commands
```bash
docker ps                       # List running containers
docker ps -a                    # List all containers
docker run image                # Create and run container
docker start container          # Start stopped container
docker stop container           # Stop running container
docker restart container        # Restart container
docker rm container             # Remove container
docker exec -it container bash  # Execute command in container
docker logs container           # View container logs
docker inspect container        # Inspect container
docker cp file container:/path  # Copy file to container
```

### Volume Commands
```bash
docker volume ls                # List volumes
docker volume create name       # Create volume
docker volume rm name           # Remove volume
docker volume inspect name      # Inspect volume
docker volume prune             # Remove unused volumes
```

### Network Commands
```bash
docker network ls               # List networks
docker network create name      # Create network
docker network rm name          # Remove network
docker network connect net container  # Connect container to network
docker network disconnect net container  # Disconnect container
docker network inspect name     # Inspect network
```

### System Commands
```bash
docker system df                # Show disk usage
docker system prune             # Remove unused data
docker system info              # Show system information
docker version                  # Show Docker version
```

### Compose Commands
```bash
docker-compose up               # Start services
docker-compose up -d            # Start services in background
docker-compose down             # Stop services
docker-compose ps               # List services
docker-compose logs             # View logs
docker-compose build            # Build services
docker-compose pull             # Pull service images
docker-compose restart          # Restart services
docker-compose exec service cmd # Execute command in service
```

## Monitoring and Logging

### Container Monitoring

#### Basic Monitoring Commands
```bash
# Real-time resource usage
docker stats

# Resource usage for specific container
docker stats container_name

# System-wide Docker information
docker system df
docker system events
```

#### Advanced Monitoring with Docker
```yaml
# docker-compose.yml with monitoring stack
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    labels:
      - "prometheus.scrape=true"
      - "prometheus.port=3000"
    networks:
      - monitoring

  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    networks:
      - monitoring

  grafana:
    image: grafana/grafana
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
    networks:
      - monitoring

  cadvisor:
    image: gcr.io/cadvisor/cadvisor
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /dev/disk/:/dev/disk:ro
    networks:
      - monitoring

volumes:
  prometheus_data:
  grafana_data:

networks:
  monitoring:
    driver: bridge
```

### Centralized Logging

#### ELK Stack (Elasticsearch, Logstash, Kibana)
```yaml
version: '3.8'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.14.0
    environment:
      - discovery.type=single-node
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ports:
      - "9200:9200"
    volumes:
      - elasticsearch_data:/usr/share/elasticsearch/data
    networks:
      - elk

  logstash:
    image: docker.elastic.co/logstash/logstash:7.14.0
    ports:
      - "5000:5000"
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf
    networks:
      - elk
    depends_on:
      - elasticsearch

  kibana:
    image: docker.elastic.co/kibana/kibana:7.14.0
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    networks:
      - elk
    depends_on:
      - elasticsearch

  app:
    build: .
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    networks:
      - elk

volumes:
  elasticsearch_data:

networks:
  elk:
    driver: bridge
```

## CI/CD with Docker

### GitHub Actions with Docker

```yaml
# .github/workflows/docker.yml
name: Docker Build and Push

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
    - name: Checkout repository
      uses: actions/checkout@v3

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2

    - name: Log in to Container Registry
      uses: docker/login-action@v2
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    - name: Extract metadata
      id: meta
      uses: docker/metadata-action@v4
      with:
        images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
        tags: |
          type=ref,event=branch
          type=ref,event=pr
          type=sha,prefix={{branch}}-

    - name: Build and push Docker image
      uses: docker/build-push-action@v4
      with:
        context: .
        platforms: linux/amd64,linux/arm64
        push: true
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
```

### Jenkins Pipeline with Docker

```groovy
pipeline {
    agent any
    
    environment {
        DOCKER_IMAGE = "myapp"
        DOCKER_TAG = "${BUILD_NUMBER}"
        REGISTRY = "your-registry.com"
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                script {
                    docker.build("${DOCKER_IMAGE}:${DOCKER_TAG}")
                }
            }
        }
        
        stage('Test') {
            steps {
                script {
                    docker.image("${DOCKER_IMAGE}:${DOCKER_TAG}").inside {
                        sh 'npm test'
                    }
                }
            }
        }
        
        stage('Push') {
            steps {
                script {
                    docker.withRegistry("https://${REGISTRY}", 'registry-credentials') {
                        docker.image("${DOCKER_IMAGE}:${DOCKER_TAG}").push()
                        docker.image("${DOCKER_IMAGE}:${DOCKER_TAG}").push("latest")
                    }
                }
            }
        }
        
        stage('Deploy') {
            steps {
                sh """
                    docker-compose -f docker-compose.prod.yml pull
                    docker-compose -f docker-compose.prod.yml up -d
                """
            }
        }
    }
    
    post {
        always {
            sh "docker system prune -f"
        }
    }
}
```

## Production Deployment Strategies

### Blue-Green Deployment

```yaml
# docker-compose.blue.yml
version: '3.8'
services:
  app-blue:
    image: myapp:blue
    ports:
      - "8001:8000"
    environment:
      - ENVIRONMENT=blue
    networks:
      - production

# docker-compose.green.yml
version: '3.8'
services:
  app-green:
    image: myapp:green
    ports:
      - "8002:8000"
    environment:
      - ENVIRONMENT=green
    networks:
      - production

# Load balancer configuration
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - app-blue
      - app-green
    networks:
      - production

networks:
  production:
    driver: bridge
```

### Rolling Updates

```bash
# Rolling update script
#!/bin/bash

SERVICE_NAME="myapp_web"
NEW_IMAGE="myapp:${1:-latest}"

# Update the service
docker service update --image $NEW_IMAGE $SERVICE_NAME

# Wait for rollout to complete
echo "Waiting for rollout to complete..."
while [ $(docker service ps $SERVICE_NAME --filter desired-state=running -q | wc -l) -lt $(docker service inspect $SERVICE_NAME --format='{{.Spec.Mode.Replicated.Replicas}}') ]; do
    echo "Rolling out..."
    sleep 5
done

echo "Rollout completed successfully!"
```

### Health Checks in Production

```dockerfile
# Production-ready health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:8000/health || exit 1

# Or using curl
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1
```

```yaml
# docker-compose.yml with health checks
version: '3.8'
services:
  web:
    build: .
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    deploy:
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
```

## Docker in Different Environments

### Development Environment

```yaml
# docker-compose.dev.yml
version: '3.8'

services:
  web:
    build:
      context: .
      target: development
    volumes:
      - .:/app
      - /app/node_modules
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DEBUG=*
    command: npm run dev
    
  db:
    image: postgres:13-alpine
    environment:
      POSTGRES_DB: myapp_dev
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: dev
    ports:
      - "5432:5432"
    volumes:
      - postgres_dev_data:/var/lib/postgresql/data

volumes:
  postgres_dev_data:
```

### Testing Environment

```yaml
# docker-compose.test.yml
version: '3.8'

services:
  test:
    build:
      context: .
      target: test
    environment:
      - NODE_ENV=test
      - DATABASE_URL=postgresql://test:test@test-db:5432/test_db
    depends_on:
      test-db:
        condition: service_healthy
    command: npm test
    
  test-db:
    image: postgres:13-alpine
    environment:
      POSTGRES_DB: test_db
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U test"]
      interval: 10s
      timeout: 5s
      retries: 5
    tmpfs:
      - /var/lib/postgresql/data
```

### Production Environment

```yaml
# docker-compose.prod.yml
version: '3.8'

services:
  web:
    image: myapp:${VERSION:-latest}
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
        window: 120s
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M
    environment:
      - NODE_ENV=production
    secrets:
      - db_password
      - api_key
    networks:
      - production
    
  db:
    image: postgres:13-alpine
    deploy:
      placement:
        constraints: [node.role == manager]
    environment:
      POSTGRES_DB: myapp_prod
      POSTGRES_USER: prod
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - postgres_prod_data:/var/lib/postgresql/data
    networks:
      - production

secrets:
  db_password:
    external: true
  api_key:
    external: true

volumes:
  postgres_prod_data:

networks:
  production:
    driver: overlay
    attachable: true
```

## Container Orchestration

### Docker Swarm

#### Initialize Swarm
```bash
# Initialize swarm on manager node
docker swarm init --advertise-addr <MANAGER-IP>

# Join worker node
docker swarm join --token <WORKER-TOKEN> <MANAGER-IP>:2377

# Join manager node
docker swarm join --token <MANAGER-TOKEN> <MANAGER-IP>:2377
```

#### Manage Swarm
```bash
# List nodes
docker node ls

# Promote node to manager
docker node promote <NODE-ID>

# Demote manager to worker
docker node demote <NODE-ID>

# Remove node from swarm
docker swarm leave --force
```

#### Deploy Services
```bash
# Deploy service
docker service create --name web --replicas 3 -p 80:80 nginx

# Update service
docker service update --image nginx:alpine web

# Scale service
docker service scale web=5

# List services
docker service ls

# Inspect service
docker service inspect web

# View service logs
docker service logs web
```

### Kubernetes Integration

```yaml
# kubernetes-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: myapp:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        resources:
          limits:
            memory: "512Mi"
            cpu: "500m"
          requests:
            memory: "256Mi"
            cpu: "250m"
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
  type: LoadBalancer
```

## Docker Security Deep Dive

### Image Security Scanning

```bash
# Scan image with Docker Scout
docker scout cves myapp:latest

# Scan with Trivy
trivy image myapp:latest

# Scan with Clair
docker run -d --name clair-scanner clair-scanner

# Scan during build
docker build --security-opt seccomp=unconfined -t myapp .
```

### Runtime Security

```bash
# Run with security options
docker run --security-opt no-new-privileges \
           --security-opt seccomp=seccomp.json \
           --cap-drop=ALL \
           --cap-add=NET_ADMIN \
           --read-only \
           --tmpfs /tmp \
           myapp

# Use user namespaces
docker run --userns-remap=default myapp

# Run with AppArmor profile
docker run --security-opt apparmor=docker-default myapp
```

### Secure Dockerfile Practices

```dockerfile
# Secure Dockerfile example
FROM node:16-alpine AS base

# Create non-root user first
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

# Set working directory
WORKDIR /app

# Install dependencies as root
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

# Copy application files
COPY --chown=nodejs:nodejs . .

# Switch to non-root user
USER nodejs

# Use specific port
EXPOSE 3000

# Add health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD node healthcheck.js

# Use array form for CMD
CMD ["node", "server.js"]
```

## Troubleshooting Common Docker Issues

### Performance Issues

#### Slow Container Startup
```bash
# Check image size
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"

# Analyze image layers
docker history myapp:latest

# Use multi-stage builds to reduce size
# Optimize Dockerfile layer caching
```

#### High Memory Usage
```bash
# Monitor memory usage
docker stats --no-stream

# Set memory limits
docker run -m 512m myapp

# Use memory-efficient base images
docker run --memory=256m --memory-swap=256m myapp
```

### Network Issues

#### Container Cannot Reach External Services
```bash
# Test DNS resolution
docker run --rm alpine nslookup google.com

# Check network configuration
docker network inspect bridge

# Test connectivity
docker run --rm alpine ping -c 4 8.8.8.8
```

#### Containers Cannot Communicate
```bash
# Create custom network
docker network create mynetwork

# Run containers on same network
docker run --network mynetwork --name app1 myapp
docker run --network mynetwork --name app2 myapp

# Test connectivity between containers
docker exec app1 ping app2
```

### Storage Issues

#### Volume Mounting Problems
```bash
# Check volume permissions
docker run -v /host/path:/container/path myapp ls -la /container/path

# Fix permissions
docker run -v /host/path:/container/path myapp chown -R $(id -u):$(id -g) /container/path

# Use named volumes instead of bind mounts
docker volume create myvolume
docker run -v myvolume:/data myapp
```

### Common Error Messages and Solutions

#### "Port already in use"
```bash
# Find process using the port
netstat -tulpn | grep :8080
lsof -i :8080

# Kill the process or use different port
docker run -p 8081:80 nginx
```

#### "No space left on device"
```bash
# Clean up unused resources
docker system prune -a

# Remove unused volumes
docker volume prune

# Remove unused images
docker image prune -a
```

#### "Permission denied"
```bash
# Run as current user
docker run -u $(id -u):$(id -g) myapp

# Fix Docker socket permissions
sudo usermod -aG docker $USER

# Use rootless Docker
dockerd-rootless-setuptool.sh install
```

## Docker Best Practices Summary

### Dockerfile Best Practices
1. Use official base images
2. Use specific image tags
3. Minimize layers by combining RUN commands
4. Use multi-stage builds
5. Don't run as root user
6. Use .dockerignore file
7. Add health checks
8. Use COPY instead of ADD
9. Leverage build cache
10. Keep images small

### Security Best Practices
1. Scan images for vulnerabilities
2. Use minimal base images
3. Keep base images updated
4. Don't store secrets in images
5. Use non-root users
6. Implement proper access controls
7. Use read-only containers when possible
8. Limit container capabilities
9. Use secrets management
10. Monitor container runtime

### Production Best Practices
1. Use container orchestration
2. Implement proper logging
3. Set up monitoring and alerting
4. Use health checks
5. Implement graceful shutdowns
6. Use proper resource limits
7. Plan for disaster recovery
8. Automate deployments
9. Use blue-green or rolling deployments
10. Document everything

## A Message for Docker Beginners

Welcome to the world of containerization!

Docker might seem overwhelming at first with its many concepts, commands, and configurations, but don't worry—every expert started exactly where you are now. The beauty of Docker lies in its consistency: once you understand the core concepts, you can apply them anywhere.

Start small. Begin with simple commands like `docker run hello-world`, then gradually work your way up to building your own images and orchestrating multi-container applications. Don't try to master everything at once. Focus on understanding containers, images, and volumes first—these are the foundational concepts that everything else builds upon.

Make mistakes and learn from them. Docker's isolation actually makes it safer to experiment. If something goes wrong, you can easily start fresh with a new container. Use this to your advantage and try things out.

The Docker community is incredibly welcoming and helpful. When you get stuck (and you will!), don't hesitate to ask questions on forums like Stack Overflow, Reddit's r/docker, or the Docker Community Forums. Chances are someone else has faced the same challenge.

Remember that containerization is not just a technology—it's a mindset shift toward building more portable, scalable, and maintainable applications. As you progress in your Docker journey, you'll find that thinking in containers improves how you architect and deploy software.

Keep this guide handy as a reference. Docker has many commands and options, and even experienced developers regularly look up syntax and best practices. What matters most is understanding the concepts and knowing where to find the specific commands when you need them.

Most importantly, have fun with it! Docker opens up incredible possibilities for how you develop, test, and deploy applications. Enjoy exploring this powerful technology, and before you know it, you'll be containerizing everything and wondering how you ever developed without it.

Happy containerizing, and may your builds always be successful and your deployments always smooth!

---

*This guide covers the essential Docker concepts and commands you need to get started and grow your containerization skills. Keep learning, keep experimenting, and keep building amazing things with Docker!*
