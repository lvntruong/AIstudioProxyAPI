# Docker Deployment Files

This directory contains all Docker-related files for the AI Studio Proxy API project.

## 📁 File Description

- **`Dockerfile`** - Docker image build file
- **`docker-compose.yml`** - Docker Compose configuration file
- **`.env.docker`** - Docker environment configuration template
- **`README-Docker.md`** - Detailed Docker deployment guide

## 🚀 Quick Start

### 1. Prepare Configuration File

```bash
# Enter docker directory
cp .env.docker .env
nano .env  # Edit configuration file
```

### 2. Start Service

```bash
# Enter docker directory
cd docker

# Build and start service
docker compose up -d

# View logs
docker compose logs -f
```

### 3. Version Update

```bash
# In docker directory
bash update.sh
```

## 📖 Detailed Documentation

For complete Docker deployment guide, please see: [README-Docker.md](README-Docker.md)

## 🔧 Common Commands

```bash
# View service status
docker compose ps

# View logs
docker compose logs -f

# Stop service
docker compose down

# Restart service
docker compose restart

# Enter container
docker compose exec ai-studio-proxy /bin/bash
```

## 🌟 Main Advantages

- ✅ **Unified Configuration**: Manage all configurations using `.env` file
- ✅ **Worry-free Updates**: `bash update.sh` completes update
- ✅ **Environment Isolation**: Containerized deployment avoids environment conflicts
- ✅ **Persistent Configuration**: Persistent storage for authentication files and logs

## ⚠️ Notes

1. **Authentication Files**: First run requires obtaining authentication files on host
2. **Port Configuration**: Ensure host ports are not occupied
3. **Configuration File**: `.env` file needs to be in `docker/` directory to ensure environment variables are correctly obtained
4. **Directory Structure**: Docker files moved to `docker/` directory to keep project root clean
