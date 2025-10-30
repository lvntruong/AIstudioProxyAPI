# Docker Deployment Guide (AI Studio Proxy API)

> 📁 **Note**: All Docker-related files are now located in the `docker/` directory, keeping the project root directory clean.

This document provides a complete guide for building and running the AI Studio Proxy API project using Docker, including Poetry dependency management, `.env` configuration management, and script injection features.

## 🐳 Overview

Docker deployment provides the following advantages:
- ✅ **Environment Isolation**: Containerized deployment, avoiding environment conflicts
- ✅ **Poetry Dependency Management**: Uses modern Python dependency management tools
- ✅ **Unified Configuration**: Configuration management based on `.env` files
- ✅ **Worry-Free Version Updates**: `bash update.sh` completes updates
- ✅ **Cross-Platform Support**: Supports x86_64 and ARM64 architectures
- ✅ **Configuration Persistence**: Authentication files and logs persistent storage
- ✅ **Multi-Stage Build**: Optimizes image size and build speed

## Prerequisites

*   **Docker**: Ensure Docker is properly installed and running on your system. You can download and install Docker Desktop (for Windows and macOS) or Docker Engine (for Linux) from the [Docker official website](https://www.docker.com/get-started).
*   **Project Code**: Project code has been downloaded locally.
*   **Authentication Files**: First run requires obtaining authentication files on the host machine; Docker environment currently only supports daily operation.

## 🔧 Docker Environment Specifications

*   **Base Image**: Python 3.10-slim-bookworm (stable and lightweight)
*   **Python Version**: 3.10 (runs in container, independent of host Python version)
*   **Dependency Management**: Poetry (modern Python dependency management)
*   **Build Method**: Multi-stage build (builder + runtime)
*   **Architecture Support**: x86_64 and ARM64 (Apple Silicon)
*   **Modular Design**: Fully supports project's modular architecture
*   **Virtual Environment**: Poetry automatically manages virtual environment

## 1. Understanding Docker-Related Files in the Project

In the project root directory, you will find the following Docker configuration-related files:

*   **[`Dockerfile`](./Dockerfile:1):** This is the blueprint for building the Docker image. It defines the base image, dependency installation, code copying, port exposure, and commands to execute when the container starts.
*   **[`.dockerignore`](./.dockerignore:1):** This file lists files and directories that should be ignored when building the Docker image. This helps reduce image size and speed up the build process, for example excluding the `.git` directory, local development environment files, etc.
*   **[`supervisord.conf`](./supervisord.conf:1):** (If the project uses Supervisor) Supervisor is a process control system that allows users to monitor and control multiple processes on UNIX-like operating systems. This configuration file defines how Supervisor should manage application processes (for example, main service and streaming service).

## 2. Building the Docker Image

To build the Docker image, open a terminal or command line interface in the project root directory and execute the following command:

```bash
# Method 1: Using docker compose (recommended)
cd docker
docker compose build

# Method 2: Using docker build directly (execute in project root directory)
docker build -f docker/Dockerfile -t ai-studio-proxy:latest .
```

**Command Explanation:**

*   `docker build`: This is the command in Docker CLI for building images.
*   `-t ai-studio-proxy:latest`: The `-t` parameter is used to specify a name and optional tag for the image, in the format `name:tag`.
    *   `ai-studio-proxy`: The name you choose for the image.
    *   `latest`: The tag, usually indicating this is the latest version of the image. You can choose other tags based on version control strategy, such as `ai-studio-proxy:1.0`.
*   `.`: (The dot at the end) Specifies the path to the Docker build context. The build context refers to the local filesystem path containing the [`Dockerfile`](./Dockerfile:1) and all other files and directories needed to build the image. The dot represents the current directory. The Docker daemon will access files under this path to perform the build.

The build process may take some time, depending on your network speed and the number of project dependencies. After successful build, you can use the `docker images` command to view the list of local images, which should include `ai-studio-proxy:latest`.

## 3. Running the Docker Container

After the image is built, you can choose one of the following two methods to run the container:

### Method A: Using Docker Compose (Recommended)

Docker Compose provides a more concise configuration management method, especially suitable for using `.env` files:

```bash
# 1. Prepare configuration file (enter docker directory)
cd docker
cp .env.docker .env
# Edit .env file to suit your needs

# 2. Start using Docker Compose (in docker directory)
docker compose up -d

# 3. View logs
docker compose logs -f

# 4. Stop service
docker compose down
```

### Method B: Using Docker Commands

You can also use traditional Docker commands to create and run containers:

### Method 1: Using .env File (Recommended)

```bash
docker run -d \
    -p <host_service_port>:2048 \
    -p <host_stream_port>:3120 \
    -v "$(pwd)/../auth_profiles":/app/auth_profiles \
    -v "$(pwd)/.env":/app/.env \
    # Optional: If you want to use your own SSL/TLS certificates, uncomment the line below.
    # Make sure the 'certs/' directory exists on the host and contains the certificate files required by the application.
    # -v "$(pwd)/../certs":/app/certs \
    --name ai-studio-proxy-container \
    ai-studio-proxy:latest
```

### Method 2: Using Environment Variables (Traditional Method)

```bash
docker run -d \
    -p <host_service_port>:2048 \
    -p <host_stream_port>:3120 \
    -v "$(pwd)/../auth_profiles":/app/auth_profiles \
    # Optional: If you want to use your own SSL/TLS certificates, uncomment the line below.
    # Make sure the 'certs/' directory exists on the host and contains the certificate files required by the application.
    # -v "$(pwd)/../certs":/app/certs \
    -e PORT=8000 \
    -e DEFAULT_FASTAPI_PORT=2048 \
    -e DEFAULT_CAMOUFOX_PORT=9222 \
    -e STREAM_PORT=3120 \
    -e SERVER_LOG_LEVEL=INFO \
    -e DEBUG_LOGS_ENABLED=false \
    -e AUTO_CONFIRM_LOGIN=true \
    # Optional: If you need to set a proxy, uncomment below
    # -e HTTP_PROXY="http://your_proxy_address:port" \
    # -e HTTPS_PROXY="http://your_proxy_address:port" \
    # -e UNIFIED_PROXY_CONFIG="http://your_proxy_address:port" \
    --name ai-studio-proxy-container \
    ai-studio-proxy:latest
```

**Command Explanation:**

*   `docker run`: This is the command in Docker CLI for creating and starting a container from an image.
*   `-d`: Run container in "detached mode". This means the container will run in the background, and your terminal prompt will be available immediately without being occupied by container log output.
*   `-p <host_service_port>:2048`: Port mapping.
    *   This parameter maps a port on the host to port `2048` inside the container. `2048` is the port the application's main service listens on inside the container.
    *   You need to replace `<host_service_port>` with the actual port number you want to use on the host to access this service (for example, if you want to access the service through port `8080` on the host, use `-p 8080:2048`).
*   `-p <host_stream_port>:3120`: Similarly, this parameter maps a port on the host to port `3120` inside the container, which is the port the application's streaming service listens on inside the container.
    *   You need to replace `<host_stream_port>` with the actual port number you want to use on the host to access the streaming service (for example `-p 8081:3120`).
*   `-v "$(pwd)/../auth_profiles":/app/auth_profiles`: Volume mounting.
    *   This parameter mounts the `auth_profiles/` directory under the current working directory (`$(pwd)`) on the host to the `/app/auth_profiles/` directory inside the container.
    *   Benefits of doing this:
        *   **Persist Data:** Even if the container is deleted, data in `auth_profiles/` remains on the host.
        *   **Convenient Configuration:** You can directly modify files in `auth_profiles/` on the host, and changes will be reflected in the container in real-time (depending on how the application reads these files).
    *   **Important:** Before running the command, ensure the `auth_profiles/` directory exists on the host. If the application expects to find specific configuration files in this directory, prepare them in advance.
*   `# -v "$(pwd)/../certs":/app/certs` (optional, commented): Mount custom certificates.
    *   If you want the application to use your own SSL/TLS certificates instead of automatically generated ones, you can uncomment this line.
    *   It will mount the `certs/` directory under the current working directory on the host to the `/app/certs/` directory inside the container.
    *   **Important:** If you enable this option, ensure the `certs/` directory exists on the host and contains the certificate files required by the application (usually files like `server.crt` and `server.key` or similar names). The application also needs to be configured to read these certificates from `/app/certs/`.
*   `-e SERVER_PORT=2048`: Set environment variables.
    *   The `-e` parameter is used to set environment variables inside the container.
    *   Here, we set the `SERVER_PORT` environment variable to `2048`. The application inside the container will read this variable to determine which port its main service should listen on. This should match the `EXPOSE` directive in [`Dockerfile`](./Dockerfile:1) and the configuration in [`supervisord.conf`](./supervisord.conf:1) (if used).
*   `-e STREAM_PORT=3120`: Similarly, set the `STREAM_PORT` environment variable to `3120` for the application's streaming service to use.
*   `# -e INTERNAL_CAMOUFOX_PROXY="http://your_proxy_address:port"` (optional, commented): Set internal Camoufox proxy.
    *   If your application needs to access Camoufox or other external services through a specific internal proxy server, you can uncomment this line and replace `"http://your_proxy_address:port"` with the actual proxy server address and port (for example `http://10.0.0.5:7890` or `socks5://proxy-user:proxy-pass@10.0.0.10:1080`).
*   `--name ai-studio-proxy-container`: Specify a name for the running container.
    *   This makes container management more convenient. For example, you can use `docker stop ai-studio-proxy-container` to stop this container, or use `docker logs ai-studio-proxy-container` to view its logs.
    *   If you don't specify a name, Docker will automatically generate a random name for the container.
*   `ai-studio-proxy:latest`: Specify the name and tag of the image to run. This must match the name and tag you used in the `docker build` command.

**Important Preparation Before First Run:**

### Configuration File Preparation

1. **Create `.env` configuration file (recommended):**
   ```bash
   # Copy configuration template (execute in project docker directory)
   cp .env.docker .env

   # Edit configuration file
   nano .env  # Or use other editor
   ```

   **Advantages of `.env` file:**
   - ✅ **Worry-Free Version Updates**: One `git pull` completes the update, no need to reconfigure
   - ✅ **Centralized Configuration Management**: All configuration items unified in `.env` file
   - ✅ **Docker Compatible**: Container automatically reads mounted `.env` file
   - ✅ **Security**: `.env` file is ignored by `.gitignore`, configuration won't leak

2. **Create `auth_profiles/` directory:** In the project root directory (same level as [`Dockerfile`](./Dockerfile:1)), manually create a directory named `auth_profiles`. If your application needs initial authentication configuration files, place them in this directory.

3. **(Optional) Create `certs/` directory:** If you plan to use your own certificates and have uncommented the related volume mount line, create a directory named `certs` in the project root directory and place your certificate files (for example `server.crt`, `server.key`) in it.

## 4. Environment Variable Configuration Explained

### Using .env File Configuration (Recommended)

The project now supports configuration management through `.env` files. In the Docker environment, you only need to mount the `.env` file to the container:

```bash
# Mount .env file to container
-v "$(pwd)/.env":/app/.env
```

### Common Configuration Items

The following are commonly used configuration items in the Docker environment:

```env
# Service port configuration
PORT=8000
DEFAULT_FASTAPI_PORT=2048
DEFAULT_CAMOUFOX_PORT=9222
STREAM_PORT=3120

# Proxy configuration
HTTP_PROXY=http://127.0.0.1:7890
HTTPS_PROXY=http://127.0.0.1:7890
UNIFIED_PROXY_CONFIG=http://127.0.0.1:7890

# Log configuration
SERVER_LOG_LEVEL=INFO
DEBUG_LOGS_ENABLED=false
TRACE_LOGS_ENABLED=false

# Authentication configuration
AUTO_CONFIRM_LOGIN=true
AUTO_SAVE_AUTH=false
AUTH_SAVE_TIMEOUT=30

# Script injection configuration v3.0 (major upgrade)
ENABLE_SCRIPT_INJECTION=true
USERSCRIPT_PATH=browser_utils/more_modles.js
# Note: MODEL_CONFIG_PATH is deprecated, model data is now parsed directly from Tampermonkey scripts
# v3.0 uses Playwright native network interception, 100% reliable

# API default parameters
DEFAULT_TEMPERATURE=1.0
DEFAULT_MAX_OUTPUT_TOKENS=65536
DEFAULT_TOP_P=0.95
```

### Configuration Priority

In the Docker environment, configuration priority order is:

1. **Docker runtime environment variables** (`-e` parameter) - Highest priority
2. **Mounted .env file** - Medium priority
3. **ENV in Dockerfile** - Lowest priority

### Example: Complete Docker Run Command

```bash
# Complete example using .env file
docker run -d \
    -p 8080:2048 \
    -p 8081:3120 \
    -v "$(pwd)/../auth_profiles":/app/auth_profiles \
    -v "$(pwd)/.env":/app/.env \
    --name ai-studio-proxy-container \
    ai-studio-proxy:latest
```

## 5. Managing Running Containers

Once the container is started, you can use the following Docker commands to manage it:

*   **View running containers:**
    ```bash
    docker ps
    ```
    (If you want to view all containers, including stopped ones, use `docker ps -a`)

*   **View container logs:**
    ```bash
    docker logs ai-studio-proxy-container
    ```
    (If you want to continuously track log output, use the `-f` parameter: `docker logs -f ai-studio-proxy-container`)

*   **Stop container:**
    ```bash
    docker stop ai-studio-proxy-container
    ```

*   **Start stopped container:**
    ```bash
    docker start ai-studio-proxy-container
    ```

*   **Restart container:**
    ```bash
    docker restart ai-studio-proxy-container
    ```

*   **Enter container (get an interactive shell):**
    ```bash
    docker exec -it ai-studio-proxy-container /bin/bash
    ```
    (Or `/bin/sh`, depending on the shell available in the container base image. This is very useful for debugging.)

*   **Delete container:**
    First need to stop the container, then you can delete it.
    ```bash
    docker stop ai-studio-proxy-container
    docker rm ai-studio-proxy-container
    ```
    (If you want to force delete a running container, you can use `docker rm -f ai-studio-proxy-container`, but this is not recommended unless you know what you're doing.)

## 5. Updating the Application

When you update the application code and want to deploy a new version, you typically need to perform the following steps:

1.  **Stop and delete the old container** (if it is using the same port or name):
    ```bash
    docker stop ai-studio-proxy-container
    docker rm ai-studio-proxy-container
    ```
2.  **Rebuild the Docker image** (ensure you are in the directory containing the latest code and [`Dockerfile`](./Dockerfile:1)):
    ```bash
    docker build -t ai-studio-proxy:latest .
    ```
3.  **Run a new container using the new image** (use the same `docker run` command as before, or adjust as needed):
    ```bash
    docker run -d \
        -p <host_service_port>:2048 \
        # ... (other parameters same as before) ...
        --name ai-studio-proxy-container \
        ai-studio-proxy:latest
    ```

## 6. Cleanup

*   **Delete specified Docker image:**
    ```bash
    docker rmi ai-studio-proxy:latest
    ```
    (Note: If there are containers based on this image, you need to delete these containers first.)

*   **Delete all unused (dangling) images, containers, networks, and volumes:**
    ```bash
    docker system prune
    ```
    (If you want to delete all unused images, not just dangling ones, use `docker system prune -a`)
    **Warning:** The `prune` command will delete data, use with caution.

Hope this tutorial helps you successfully deploy and run the AI Studio Proxy API project through Docker!

## Script Injection Configuration (v3.0 New Feature) 🆕

### Overview

Docker environment fully supports the latest script injection feature v3.0, providing revolutionary improvements:

- **🚀 Playwright Native Interception**: Uses Playwright route interception, 100% reliability
- **🔄 Dual Guarantee Mechanism**: Network interception + script injection, ensuring foolproof operation
- **📝 Direct Script Parsing**: Automatically parses model list from Tampermonkey scripts, no configuration files needed
- **🔗 Frontend-Backend Synchronization**: Frontend and backend use the same model data source, 100% consistent
- **⚙️ Zero Configuration Maintenance**: No need to manually maintain model configuration files, script updates take effect automatically
- **🔄 Automatic Adaptation**: No need to manually update configuration when Tampermonkey scripts are updated

### Configuration Options

Configure the following options in the `.env` file:

```env
# Whether to enable script injection feature
ENABLE_SCRIPT_INJECTION=true

# Tampermonkey script file path (container internal path)
# Model data is directly parsed from this script file, no additional configuration files needed
USERSCRIPT_PATH=browser_utils/more_modles.js
```

### Custom Scripts and Model Configuration

If you want to use custom scripts or model configuration:

1. **Custom script configuration**:
   ```bash
   # Create custom script file on host
   cp browser_utils/more_modles.js browser_utils/my_script.js
   # Edit MODELS_TO_INJECT array in my_script.js

   # Uncomment and modify mount line in docker-compose.yml:
   # - ../browser_utils/my_script.js:/app/browser_utils/more_modles.js:ro

   # Or modify path in .env:
   # USERSCRIPT_PATH=browser_utils/my_script.js
   ```

2. **Custom script**:
   ```bash
   # Place custom script in browser_utils/ directory
   cp your_custom_script.js browser_utils/custom_script.js

   # Modify path in .env:
   # USERSCRIPT_PATH=browser_utils/custom_script.js
   ```

### Docker Compose Mount Configuration

In `docker-compose.yml`, you can uncomment the following lines to mount custom files:

```yaml
volumes:
  # Mount custom model configuration
  - ../browser_utils/model_configs.json:/app/browser_utils/model_configs.json:ro
  # Mount custom script directory
  - ../browser_utils/custom_scripts:/app/browser_utils/custom_scripts:ro
```

### Considerations

- Container needs to be restarted after script or configuration file updates
- Script injection failure will not affect main functionality
- Script injection status can be viewed through container logs

## Important Notes

1. **Authentication Files**: Docker deployment requires valid authentication files to be obtained on the host in advance and placed in the `auth_profiles/active/` directory.
2. **Modular Architecture**: Project uses modular design, all configurations and code have been optimized, no manual modification needed.
3. **Port Configuration**: Ensure ports on the host are not occupied, defaults to 2048 (main service) and 3120 (streaming proxy).
4. **Log Viewing**: Container runtime logs can be viewed via `docker logs` command, convenient for debugging and monitoring.
5. **Script Injection**: Newly added script injection feature is enabled by default, can be disabled via `ENABLE_SCRIPT_INJECTION=false`.

## Configuration Management Summary ⭐

### New Feature: Unified .env Configuration

Docker deployment now fully supports `.env` file configuration management:

✅ **Unified Configuration**: Manage all configurations using `.env` file
✅ **Worry-Free Version Updates**: `git pull` + `docker compose up -d` completes the update
✅ **Configuration Isolation**: Development, testing, production environments can use different `.env` files
✅ **Security**: `.env` files are not committed to version control

### Recommended Docker Workflow

```bash
# 1. Initial setup
git clone <repository>
cd <project>/docker
cp .env.docker .env
# Edit .env file

# 2. Start service
docker compose up -d

# 3. Version update
bash update.sh

# 4. View status
docker compose ps
docker compose logs -f
```

### Configuration File Description

- **`.env`**: Your actual configuration file (copied and modified from `.env.docker`)
- **`.env.docker`**: Docker environment configuration template
- **`.env.example`**: General configuration template (suitable for all environments)
- **`docker-compose.yml`**: Docker Compose configuration file

This configuration management approach ensures consistency between Docker deployment and local development, while simplifying the configuration and update process.
