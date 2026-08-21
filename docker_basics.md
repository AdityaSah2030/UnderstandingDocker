# Learning Containerization - Docker Basics

## Table of Contents

- [Docker Images](#docker-images)
  - [Understanding Images](#understanding-images)
  - [Image Commands](#image-commands)
- [Docker Containers](#docker-containers)
  - [Understanding Containers](#understanding-containers)
  - [Container Lifecycle](#container-lifecycle)
  - [Basic Container Commands](#basic-container-commands)
  - [Port Binding](#port-binding)
  - [Environment Variables](#environment-variables)
  - [Executing Commands in Running Containers](#executing-commands-in-running-containers)
- [Docker Layers and Image Architecture](#docker-layers-and-image-architecture)
  - [How Layers Work](#how-layers-work)
  - [Benefits of Layered Architecture](#benefits-of-layered-architecture)
  - [Layer Best Practices](#layer-best-practices)
- [Dockerfile: Building Custom Images](#dockerfile-building-custom-images)
  - [Essential Dockerfile Instructions](#essential-dockerfile-instructions)
  - [Sample Dockerfile for Node.js Application](#sample-dockerfile-for-nodejs-application)
  - [Multi-Stage Builds](#multi-stage-builds)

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

