# DOCKER Interview Questions & Answers - Junior DevOps Engineer
## (Containerization, Images, Volumes, Networking, Docker Compose)

---

## SECTION 1: DOCKER FUNDAMENTALS

### Q1: What is Docker? Why do we use it?
**Answer:**
Docker is a **containerization platform** that packages applications and their dependencies into lightweight, portable containers that can run consistently across any environment.

**Why Docker?**
- **"Works on my machine" problem solved** — Same container runs identically on dev, staging, and production
- **Lightweight** — Shares host OS kernel (unlike VMs which need full OS)
- **Fast startup** — Containers start in seconds (VMs take minutes)
- **Isolation** — Each container is isolated from others
- **Portability** — Run anywhere Docker is installed
- **Microservices** — Perfect for running each service in its own container
- **CI/CD** — Build once, deploy everywhere

---

### Q2: What is the difference between a Container and a Virtual Machine?
**Answer:**

```
Virtual Machine:                    Container:
┌──────────────────┐               ┌──────────────────┐
│   App A │ App B  │               │   App A │ App B  │
├─────────┼────────┤               ├─────────┼────────┤
│  Bins/  │ Bins/  │               │  Bins/  │ Bins/  │
│  Libs   │ Libs   │               │  Libs   │ Libs   │
├─────────┼────────┤               ├─────────┴────────┤
│ Guest   │ Guest  │               │  Container Engine │
│   OS    │  OS    │               │    (Docker)       │
├─────────┴────────┤               ├──────────────────┤
│   Hypervisor     │               │    Host OS        │
├──────────────────┤               ├──────────────────┤
│   Host OS        │               │   Infrastructure  │
├──────────────────┤               └──────────────────┘
│   Infrastructure │
└──────────────────┘
```

| Feature | Container | Virtual Machine |
|---------|-----------|-----------------|
| **OS** | Shares host kernel | Full guest OS |
| **Size** | MBs | GBs |
| **Startup** | Seconds | Minutes |
| **Performance** | Near-native | Overhead from hypervisor |
| **Isolation** | Process-level | Hardware-level |
| **Portability** | Very high | Lower |
| **Density** | 100s per host | 10s per host |
| **Use Case** | Microservices, CI/CD | Legacy apps, different OS |

---

### Q3: Explain Docker Architecture.
**Answer:**

```
┌──────────────────────────────────────────────┐
│                Docker Client                  │
│  (docker build, docker run, docker pull)     │
└──────────────────┬───────────────────────────┘
                   │ REST API
┌──────────────────▼───────────────────────────┐
│              Docker Daemon (dockerd)          │
│  ┌─────────────┬──────────────┬────────────┐ │
│  │  Images     │  Containers  │  Networks  │ │
│  │  Manager    │  Manager     │  Manager   │ │
│  └─────────────┴──────────────┴────────────┘ │
└──────────────────┬───────────────────────────┘
                   │
┌──────────────────▼───────────────────────────┐
│            Container Runtime                  │
│         (containerd → runc)                  │
└──────────────────────────────────────────────┘
```

**Components:**
- **Docker Client** — CLI tool, sends commands to daemon
- **Docker Daemon (dockerd)** — Manages images, containers, networks, volumes
- **Docker Registry** — Stores images (Docker Hub, ECR, GCR)
- **containerd** — Container runtime (manages container lifecycle)
- **runc** — Low-level runtime (creates containers using Linux kernel features)

---

### Q4: What is a Docker Image vs a Docker Container?
**Answer:**

| Feature | Docker Image | Docker Container |
|---------|-------------|-----------------|
| **Nature** | Blueprint/template (read-only) | Running instance of an image |
| **State** | Immutable | Mutable (can write data) |
| **Storage** | Layered filesystem | Image layers + writable layer |
| **Analogy** | Class | Object |
| **Created by** | `docker build` / `docker pull` | `docker run` |

```bash
# Image is like a recipe, container is the cooked meal
docker pull nginx:latest      # Download image
docker run -d nginx:latest    # Create running container from image
```

---

### Q5: What are Docker Image Layers?
**Answer:**
Each instruction in a Dockerfile creates a **layer**. Layers are cached and reused.

```dockerfile
FROM ubuntu:22.04           # Layer 1: Base OS
RUN apt-get update          # Layer 2: Package index
RUN apt-get install -y nginx # Layer 3: Install nginx
COPY index.html /var/www/   # Layer 4: Copy file
CMD ["nginx", "-g", "daemon off;"] # Layer 5: Command
```

```
┌──────────────────────┐
│   Writable Layer     │ ← Container layer (read-write)
├──────────────────────┤
│   CMD instruction    │ ← Layer 5 (read-only)
├──────────────────────┤
│   COPY index.html    │ ← Layer 4 (read-only)
├──────────────────────┤
│   RUN install nginx  │ ← Layer 3 (read-only)
├──────────────────────┤
│   RUN apt-get update │ ← Layer 2 (read-only)
├──────────────────────┤
│   ubuntu:22.04       │ ← Layer 1 (read-only)
└──────────────────────┘
```

**Why layers matter:**
- **Caching** — Unchanged layers are reused (faster builds)
- **Sharing** — Multiple images can share base layers
- **Efficient** — Only changed layers are pushed/pulled

---

## SECTION 2: DOCKERFILE

### Q6: What is a Dockerfile? Explain common instructions.
**Answer:**
A Dockerfile is a text file with instructions to build a Docker image.

```dockerfile
# Every Dockerfile starts with FROM
FROM node:18-alpine          # Base image

# Set working directory inside container
WORKDIR /app

# Copy dependency files first (for layer caching)
COPY package*.json ./

# Run commands during build
RUN npm install --production

# Copy application code
COPY . .

# Expose port (documentation, doesn't actually publish)
EXPOSE 3000

# Set environment variable
ENV NODE_ENV=production

# Create a non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:3000/health || exit 1

# Command to run when container starts
CMD ["node", "server.js"]
```

**Key Instructions:**

| Instruction | Purpose |
|-------------|---------|
| `FROM` | Base image (required, first instruction) |
| `WORKDIR` | Set working directory |
| `COPY` | Copy files from host to image |
| `ADD` | Like COPY but can handle URLs and tar extraction |
| `RUN` | Execute command during build (creates layer) |
| `CMD` | Default command when container starts (can be overridden) |
| `ENTRYPOINT` | Main command (harder to override) |
| `EXPOSE` | Document which port the container listens on |
| `ENV` | Set environment variable |
| `ARG` | Build-time variable |
| `VOLUME` | Create mount point for external storage |
| `USER` | Set user for subsequent instructions |
| `HEALTHCHECK` | Define health check command |

---

### Q7: What is the difference between CMD and ENTRYPOINT?
**Answer:**

| Feature | CMD | ENTRYPOINT |
|---------|-----|------------|
| **Purpose** | Default command/arguments | Main executable |
| **Override** | Easily overridden with `docker run` args | Need `--entrypoint` flag |
| **Multiple** | Last one wins | Last one wins |
| **Combined** | CMD provides default args to ENTRYPOINT | ENTRYPOINT is the command |

```dockerfile
# CMD only — can be fully overridden
CMD ["python", "app.py"]
# docker run myimage              → python app.py
# docker run myimage bash         → bash (CMD overridden)

# ENTRYPOINT only — always runs
ENTRYPOINT ["python"]
# docker run myimage              → python
# docker run myimage app.py       → python app.py

# ENTRYPOINT + CMD (Best Practice)
ENTRYPOINT ["python"]
CMD ["app.py"]
# docker run myimage              → python app.py
# docker run myimage test.py      → python test.py (only CMD overridden)
```

---

### Q8: What is the difference between COPY and ADD?
**Answer:**
| Feature | COPY | ADD |
|---------|------|-----|
| **Copy files** | Yes | Yes |
| **Extract .tar** | No | Yes (auto-extracts) |
| **URL download** | No | Yes (but not recommended) |
| **Best Practice** | ✅ Preferred | Only for tar extraction |

```dockerfile
COPY app.py /app/           # Simple copy (preferred)
ADD archive.tar.gz /app/     # Auto-extracts tar
ADD https://example.com/file /app/  # Works but avoid (use curl in RUN)
```

**Best Practice:** Always use COPY unless you need tar extraction.

---

### Q9: How do you write an optimized Dockerfile? (Multi-stage build)
**Answer:**

```dockerfile
# Stage 1: Build
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production (slim image)
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./
EXPOSE 3000
USER node
CMD ["node", "dist/server.js"]
```

**Optimization Best Practices:**
1. **Use multi-stage builds** — Small final image
2. **Use alpine/slim base images** — Smaller base
3. **Order instructions by change frequency** — Dependencies before code
4. **Combine RUN statements** — Fewer layers
5. **Use .dockerignore** — Exclude unnecessary files
6. **Don't run as root** — Security
7. **Use specific tags** — Not `latest`

**.dockerignore example:**
```
node_modules
.git
.env
Dockerfile
docker-compose.yml
*.md
.DS_Store
```

---

## SECTION 3: DOCKER COMMANDS

### Q10: Essential Docker commands.
**Answer:**

```bash
# === IMAGE MANAGEMENT ===
docker build -t myapp:1.0 .              # Build image from Dockerfile
docker build -t myapp:1.0 -f Dockerfile.prod .  # Specific Dockerfile
docker images                              # List images
docker pull nginx:latest                   # Download image
docker push myregistry/myapp:1.0          # Push to registry
docker tag myapp:1.0 myregistry/myapp:1.0 # Tag image
docker rmi image_name                      # Remove image
docker image prune -a                      # Remove unused images
docker history myapp:1.0                   # Show image layers

# === CONTAINER LIFECYCLE ===
docker run -d --name web -p 80:80 nginx   # Run detached, map port, named
docker run -it ubuntu bash                 # Interactive terminal
docker run --rm alpine echo "hello"        # Auto-remove after exit
docker run -d --restart=always nginx       # Auto-restart policy
docker ps                                  # List running containers
docker ps -a                               # All containers (including stopped)
docker stop container_name                 # Graceful stop
docker start container_name                # Start stopped container
docker restart container_name              # Restart
docker rm container_name                   # Remove stopped container
docker rm -f container_name                # Force remove running container

# === INSPECTION & DEBUGGING ===
docker logs container_name                 # View logs
docker logs -f container_name              # Follow logs (tail)
docker logs --tail 100 container_name      # Last 100 lines
docker exec -it container_name bash        # Shell into running container
docker exec container_name ls /app         # Run command in container
docker inspect container_name              # Detailed container info
docker stats                               # Real-time resource usage
docker top container_name                  # Running processes

# === VOLUMES ===
docker volume create mydata                # Create volume
docker volume ls                           # List volumes
docker run -v mydata:/app/data nginx       # Named volume
docker run -v $(pwd):/app nginx            # Bind mount (host → container)
docker run -v /app/node_modules nginx      # Anonymous volume

# === NETWORK ===
docker network create mynet                # Create network
docker network ls                          # List networks
docker run --network mynet nginx           # Attach to network
docker network inspect mynet               # Network details

# === CLEANUP ===
docker system prune                        # Remove unused data
docker system prune -a --volumes           # Remove EVERYTHING unused
docker container prune                     # Remove stopped containers
docker image prune -a                      # Remove unused images
docker volume prune                        # Remove unused volumes
```

---

### Q11: What is the `-p` flag in `docker run`?
**Answer:**
`-p` maps a port from the host to the container.

```bash
# Format: -p HOST_PORT:CONTAINER_PORT
docker run -p 8080:80 nginx
# Access on host:  http://localhost:8080
# Container runs:  port 80 internally

# Multiple ports
docker run -p 8080:80 -p 8443:443 nginx

# Bind to specific interface
docker run -p 127.0.0.1:8080:80 nginx   # Only localhost

# Random host port
docker run -p 80 nginx                   # Docker assigns random host port
docker port container_name               # See assigned port
```

---

## SECTION 4: DOCKER NETWORKING

### Q12: Explain Docker networking types.
**Answer:**

| Network Type | Description | Use Case |
|-------------|-------------|----------|
| **bridge** | Default. Containers on same bridge can communicate | Single-host apps |
| **host** | Container uses host's network directly | Performance, no isolation |
| **none** | No networking | Isolated processing |
| **overlay** | Multi-host networking (Swarm) | Multi-host / Swarm |
| **macvlan** | Container gets its own MAC address | Legacy apps needing direct LAN |

```bash
# Default bridge — containers communicate via IP (not name)
docker run -d --name web nginx
docker run -d --name api node

# Custom bridge — containers communicate via NAME (DNS)
docker network create mynet
docker run -d --name web --network mynet nginx
docker run -d --name api --network mynet node
# api container can reach nginx at: http://web:80  ← DNS resolution!
```

**Key Interview Point:** Always use a **custom bridge network** for container-to-container communication because it provides automatic DNS resolution by container name.

---

## SECTION 5: DOCKER VOLUMES

### Q13: What are Docker volumes and why do we need them?
**Answer:**
Containers are **ephemeral** — data is lost when a container is removed. Volumes provide persistent storage.

**Three Types:**

```bash
# 1. Named Volume (recommended for production)
docker volume create dbdata
docker run -v dbdata:/var/lib/mysql mysql
# Data persists in Docker-managed location

# 2. Bind Mount (for development)
docker run -v $(pwd)/src:/app/src nginx
# Mounts host directory into container (live code changes!)

# 3. Anonymous Volume
docker run -v /var/lib/mysql mysql
# Docker creates unnamed volume (harder to manage)
```

| Type | Managed by | Portable | Use Case |
|------|-----------|----------|----------|
| Named Volume | Docker | Yes | Production data |
| Bind Mount | Host | No | Development |
| Anonymous Volume | Docker | No | Temporary data |

---

## SECTION 6: DOCKER COMPOSE

### Q14: What is Docker Compose? Write an example.
**Answer:**
Docker Compose is a tool for defining and running **multi-container** applications using a YAML file.

```yaml
# docker-compose.yml
version: '3.8'

services:
  # Web Application
  web:
    build: ./app
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DB_HOST=db
      - REDIS_HOST=cache
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
    volumes:
      - ./app:/app          # Bind mount (dev)
      - /app/node_modules   # Anonymous volume (preserve)
    networks:
      - frontend
      - backend
    restart: unless-stopped

  # Database
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret123
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Cache
  cache:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - backend

  # Nginx Reverse Proxy
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - web
    networks:
      - frontend

volumes:
  pgdata:    # Named volume for persistent DB data

networks:
  frontend:
  backend:
```

**Docker Compose Commands:**
```bash
docker compose up -d                  # Start all services (detached)
docker compose down                   # Stop and remove all
docker compose down -v                # Also remove volumes
docker compose ps                     # List running services
docker compose logs -f web            # Follow logs for 'web' service
docker compose build                  # Build/rebuild images
docker compose exec web bash          # Shell into 'web' container
docker compose restart web            # Restart specific service
docker compose pull                   # Pull latest images
docker compose up -d --scale web=3    # Scale web to 3 instances
```

---

## SECTION 7: DOCKER SECURITY

### Q15: What are Docker security best practices?
**Answer:**
1. **Don't run as root:**
   ```dockerfile
   RUN addgroup -S app && adduser -S app -G app
   USER app
   ```

2. **Use minimal base images:**
   ```dockerfile
   FROM node:18-alpine    # NOT node:18 (much smaller)
   ```

3. **Scan for vulnerabilities:**
   ```bash
   docker scout cves myimage:latest
   # Or use: Trivy, Snyk, Grype
   ```

4. **Don't store secrets in images:**
   ```bash
   # BAD: ENV PASSWORD=secret
   # GOOD: Use Docker secrets or environment variables at runtime
   docker run -e PASSWORD=secret myapp
   ```

5. **Use specific image tags:**
   ```dockerfile
   FROM nginx:1.25.3-alpine    # NOT nginx:latest
   ```

6. **Use read-only filesystem:**
   ```bash
   docker run --read-only --tmpfs /tmp nginx
   ```

7. **Limit resources:**
   ```bash
   docker run --memory=512m --cpus=1.0 myapp
   ```

8. **Use multi-stage builds** — Don't ship build tools in production

9. **Keep images updated** — Regularly rebuild with latest patches

10. **Use .dockerignore** — Prevent copying sensitive files

---

## SECTION 8: DOCKER REGISTRY

### Q16: How do you work with Docker registries?
**Answer:**
```bash
# Docker Hub
docker login                                      # Login
docker tag myapp:1.0 username/myapp:1.0          # Tag for push
docker push username/myapp:1.0                    # Push
docker pull username/myapp:1.0                    # Pull

# AWS ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com
docker tag myapp:1.0 123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0

# Private Registry
docker run -d -p 5000:5000 --name registry registry:2
docker tag myapp:1.0 localhost:5000/myapp:1.0
docker push localhost:5000/myapp:1.0
```

---

## SECTION 9: SCENARIO-BASED QUESTIONS

### Q17: A Docker container keeps crashing. How do you debug it?
**Answer:**
```bash
# Step 1: Check container status
docker ps -a                       # See exit code

# Step 2: Check logs
docker logs container_name
docker logs --tail 50 container_name

# Step 3: Inspect the container
docker inspect container_name      # See config, state, mounts

# Step 4: Run interactively to debug
docker run -it myimage bash        # Start fresh with shell
docker run -it myimage sh          # Alpine (no bash)

# Step 5: Check resources
docker stats                       # CPU, memory usage
# Container might be OOM killed

# Step 6: Override entrypoint for debugging
docker run -it --entrypoint sh myimage

# Step 7: Check health
docker inspect --format='{{.State.Health.Status}}' container_name

# Common causes:
# - Application error (check logs)
# - Missing environment variables
# - Port conflict
# - OOM (out of memory) — increase memory limit
# - Missing config files/volumes
# - Permission issues (user can't access files)
```

### Q18: How do you reduce Docker image size?
**Answer:**
```
Technique                          | Impact
──────────────────────────────────┼────────
Use alpine base images             | 5MB vs 900MB
Multi-stage builds                 | Remove build tools
Combine RUN commands               | Fewer layers
Clean in same layer as install     | No cache in layer
Use .dockerignore                  | Exclude junk files
Remove package manager cache       | Save space
Use specific COPY (not COPY .)    | Only what's needed
```

```dockerfile
# Before: ~900MB
FROM node:18
COPY . .
RUN npm install
CMD ["node", "app.js"]

# After: ~150MB
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --production
COPY . .

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app .
USER node
CMD ["node", "app.js"]
```

---

### Q19: What is the difference between `docker stop` and `docker kill`?
**Answer:**
- `docker stop` — Sends **SIGTERM** (graceful), waits 10s, then SIGKILL
- `docker kill` — Sends **SIGKILL** immediately (forceful)

```bash
docker stop my_container     # Graceful shutdown (cleanup time)
docker kill my_container     # Immediate termination
```

---

### Q20: What happens when you run `docker run nginx`?
**Answer:**
```
1. Docker client sends request to Docker daemon
2. Daemon checks if 'nginx:latest' image exists locally
3. If not found → pulls from Docker Hub
4. Creates a new container from the image
5. Allocates a read-write filesystem layer
6. Creates a network interface (bridge network)
7. Starts the container
8. Executes the CMD/ENTRYPOINT (nginx process)
9. Container output streams to terminal (foreground)
```

---

## QUICK REVISION CHEAT SHEET

| Concept | Key Point |
|---------|-----------|
| Image vs Container | Image = template, Container = running instance |
| Dockerfile | Instructions to build an image |
| Layers | Each instruction = 1 layer, cached for speed |
| CMD vs ENTRYPOINT | CMD = default args, ENTRYPOINT = main command |
| COPY vs ADD | COPY preferred, ADD for tar extraction |
| Bridge Network | Default, use custom for DNS resolution |
| Named Volume | Persistent data, Docker-managed |
| Bind Mount | Host path → container, for development |
| Multi-stage | Build in one stage, run in another (smaller image) |
| docker compose | Multi-container apps with YAML |
| .dockerignore | Exclude files from build context |
| Alpine | Minimal Linux base (~5MB) |

---
