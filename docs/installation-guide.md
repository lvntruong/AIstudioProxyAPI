# Installation Guide

This document provides detailed installation steps and environment configuration instructions based on Poetry.

## 🔧 System Requirements

### Basic Requirements

- **Python**: 3.9+ (3.10+ or 3.11+ recommended)
  - **Recommended Version**: Python 3.11+ for best performance and compatibility
  - **Minimum Requirement**: Python 3.9 (supports all current dependency versions)
  - **Fully Supported**: Python 3.9, 3.10, 3.11, 3.12, 3.13
- **Poetry**: 1.4+ (modern Python dependency management tool)
- **Git**: For cloning the repository (recommended)
- **Google AI Studio Account**: With normal access and usage
- **Node.js**: 16+ (optional, for Pyright type checking)

### System Dependencies

- **Linux**: `xvfb` (virtual display, optional)
  - Debian/Ubuntu: `sudo apt-get update && sudo apt-get install -y xvfb`
  - Fedora: `sudo dnf install -y xorg-x11-server-Xvfb`
- **macOS**: Usually no additional dependencies required
- **Windows**: Usually no additional dependencies required

## 🚀 Quick Installation (Recommended)

### One-click Installation Script

```bash
# macOS/Linux users
curl -sSL https://raw.githubusercontent.com/CJackHwang/AIstudioProxyAPI/main/scripts/install.sh | bash

# Windows users (PowerShell)
iwr -useb https://raw.githubusercontent.com/CJackHwang/AIstudioProxyAPI/main/scripts/install.ps1 | iex
```

## 📋 Manual Installation Steps

### 1. Install Poetry

If you haven't installed Poetry yet, please install it first:

```bash
# macOS/Linux
curl -sSL https://install.python-poetry.org | python3 -

# Windows (PowerShell)
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -

# Or using package managers
# macOS: brew install poetry
# Ubuntu/Debian: apt install python3-poetry
# Windows: winget install Python.Poetry
```

### 2. Clone Repository

```bash
git clone https://github.com/CJackHwang/AIstudioProxyAPI.git
cd AIstudioProxyAPI
```

### 3. Install Dependencies

Poetry will automatically create a virtual environment and install all dependencies:

```bash
# Install production dependencies
poetry install

# Install including development dependencies (recommended for developers)
poetry install --with dev
```

**Poetry Advantages**:

- ✅ Automatically creates and manages virtual environments
- ✅ Dependency resolution and version locking (`poetry.lock`)
- ✅ Separates production and development dependencies
- ✅ Semantic version control

### 4. Activate Virtual Environment

```bash
# Activate Poetry-created virtual environment
poetry env activate

# Or prefix each command with poetry run
poetry run python --version
```

### 5. Download Camoufox Browser

```bash
# Download Camoufox browser in Poetry environment
poetry run camoufox fetch

# Or in activated environment
camoufox fetch
```

**Dependency Version Notes** (managed by Poetry):

- **FastAPI 0.115.12**: Latest stable version with performance optimizations and new features
  - Added Query/Header/Cookie parameter model support
  - Improved type hints and validation mechanism
  - Better OpenAPI documentation generation and async performance
- **Pydantic >=2.7.1,<3.0.0**: Modern data validation library, version range ensures compatibility
- **Uvicorn 0.29.0**: High-performance ASGI server supporting async processing and HTTP/2
- **Playwright**: Latest version for browser automation, page interaction, and network interception
- **Camoufox 0.4.11**: Anti-fingerprinting browser with geoip data and enhanced stealth
- **WebSockets 12.0**: For real-time log transmission, status monitoring, and Web UI communication
- **aiohttp ~3.9.5**: Async HTTP client supporting proxy and streaming
- **python-dotenv 1.0.1**: Environment variable management, supports .env file configuration

### 6. Install Playwright Browser Dependencies (Optional)

Although Camoufox uses its own Firefox, some basic dependencies may be required for first run:

```bash
# Install Playwright dependencies in Poetry environment
poetry run playwright install-deps firefox

# Or in activated environment
playwright install-deps firefox
```

If `camoufox fetch` fails due to network issues, you can try running the [`fetch_camoufox_data.py`](../fetch_camoufox_data.py) script in the project (see [Troubleshooting Guide](troubleshooting.md) for details).

## 🔍 Verify Installation

### Check Poetry Environment

```bash
# View Poetry environment info
poetry env info

# View installed dependencies
poetry show

# View dependency tree
poetry show --tree

# Check Python version
poetry run python --version
```

### Check Key Components

```bash
# Check Camoufox
poetry run camoufox --version

# Check FastAPI
poetry run python -c "import fastapi; print(f'FastAPI: {fastapi.__version__}')"

# Check Playwright
poetry run python -c "import playwright; print('Playwright: OK')"
```

## 🚀 How to Start the Service

After completing installation and environment configuration, it's highly recommended that you copy the `.env.example` file to `.env` and modify it according to your needs. This will greatly simplify subsequent startup commands.

```bash
# Copy configuration template
cp .env.example .env

# Edit configuration file
nano .env  # or use another editor
```

After completing configuration, you can choose from the following startup methods:

### 1. GUI Startup (Most Recommended)

For most users, especially beginners, we strongly recommend using the graphical interface (GUI) launcher. This is the simplest and most intuitive method.

```bash
# Run in Poetry environment
poetry run python gui_launcher.py

# Or, if you've activated the virtual environment
python gui_launcher.py
```

The GUI launcher will automatically handle background processes and provide a simple interface to control service startup and shutdown, as well as view logs.

### 2. Command Line Startup (Advanced)

For users familiar with the command line, you can directly use the `launch_camoufox.py` script to start the service.

```bash
# Start headless mode, common for server deployment
poetry run python launch_camoufox.py --headless

# Start debug mode, shows browser interface
poetry run python launch_camoufox.py --debug
```

You can control startup behavior by adding different parameters, for example:
- `--headless`: Run browser in background, no interface display.
- `--debug`: Show browser interface on startup for debugging.
- For more parameters, see [Advanced Configuration Guide](advanced-configuration.md).

### 3. Docker Startup

If you're familiar with Docker, you can also deploy the service using containerization. This method provides better environment isolation.

For detailed Docker startup guide, see:
- **[Docker Deployment Guide](../docker/README-Docker.md)**

## Multi-platform Guide

### macOS / Linux

- Installation usually goes smoothly. Ensure Python and pip are correctly installed and configured in system PATH.
- Use `source venv/bin/activate` to activate the virtual environment.
- `playwright install-deps firefox` may require system package managers (like `apt` for Debian/Ubuntu, `yum`/`dnf` for Fedora/CentOS, `brew` for macOS) to install some dependency libraries. If the command fails, carefully read the error output and install missing system packages according to prompts. Sometimes `sudo` privileges may be needed to execute `playwright install-deps`.
- Firewalls usually don't block local access, but if accessing from other machines, ensure the port (default 2048) is open.
- For Linux users, consider using the `--virtual-display` flag to start (requires pre-installing `xvfb`), which uses Xvfb to create a virtual display environment to run the browser. This may help further reduce detection risk and ensure normal web page interaction.

### Windows

#### Native Windows

- Ensure you checked "Add Python to PATH" when installing Python.
- Use `venv\\Scripts\\activate` to activate the virtual environment.
- Windows Firewall may block Uvicorn/FastAPI from listening on ports. If connection issues occur (especially when accessing from other devices), check Windows Firewall settings and allow inbound connections for Python or specific ports.
- `playwright install-deps` command has limited effect on native Windows (mainly for Linux), but running `camoufox fetch` (which internally calls Playwright) will ensure the correct browser is downloaded.
- **Recommended to use [`gui_launcher.py`](../gui_launcher.py) to start**, which automatically handles background processes and user interaction. If running [`launch_camoufox.py`](../launch_camoufox.py) directly, the terminal window needs to stay open.

#### WSL (Windows Subsystem for Linux)

- **Recommended**: For users familiar with Linux environment, WSL (especially WSL2) provides a better experience.
- Within the WSL environment, follow the **macOS / Linux** steps for installation and dependency handling (usually using `apt` commands).
- Network access considerations:
  - Accessing WSL-running services from Windows: Usually accessible via `localhost` or the IP address assigned to WSL.
  - Accessing WSL-running services from other LAN devices: May require configuring Windows Firewall and WSL network settings (WSL2 network is usually easier to access externally).
- All commands (`git clone`, `pip install`, `camoufox fetch`, `python launch_camoufox.py`, etc.) should be executed within the WSL terminal.
- Running `--debug` mode in WSL: [`launch_camoufox.py --debug`](../launch_camoufox.py) will attempt to start Camoufox. If your WSL is configured with GUI application support (like WSLg or third-party X Server), you can see the browser interface. Otherwise, it may not display the interface, but the service itself will still attempt to start. Headless mode (started via [`gui_launcher.py`](../gui_launcher.py)) is unaffected.

## Configure Environment Variables (Recommended)

After installation, it's highly recommended to configure the `.env` file to simplify subsequent usage:

### Create Configuration File

```bash
# Copy configuration template
cp .env.example .env

# Edit configuration file
nano .env  # or use another editor
```

### Basic Configuration Example

```env
# Service port configuration
DEFAULT_FASTAPI_PORT=2048
STREAM_PORT=3120

# Proxy configuration (if needed)
# HTTP_PROXY=http://127.0.0.1:7890

# Logging configuration
SERVER_LOG_LEVEL=INFO
DEBUG_LOGS_ENABLED=false
```

After configuration, the startup command becomes very simple:

```bash
# Simple startup, no complex parameters needed
python launch_camoufox.py --headless
```

For detailed configuration instructions, see [Environment Configuration Guide](environment-configuration.md).

## Optional: Configure API Keys

You can also choose to configure API keys to protect your service:

### Create Key File

Create a `key.txt` file in the `auth_profiles` directory (if it doesn't exist):

```bash
# Create directory and key file
mkdir -p auth_profiles && touch auth_profiles/key.txt

# Add keys (one per line)
echo "your-first-api-key" >> key.txt
echo "your-second-api-key" >> key.txt
```

### Key Format Requirements

- One key per line
- At least 8 characters
- Supports blank lines and comment lines (starting with `#`)
- Use UTF-8 encoding

### Example Key File

```
# API key configuration file
# One key per line

sk-1234567890abcdef
my-secure-api-key-2024
admin-key-for-testing

# This is a comment line, will be ignored
```

### Security Notes

- **No Key File**: Service doesn't require authentication, anyone can access the API
- **With Key File**: All API requests require a valid key
- **Key Protection**: Keep the key file secure, don't commit to version control

## Next Steps

After installation, please refer to:

- **[Environment Configuration Guide](environment-configuration.md)** - ⭐ Recommended to configure first to simplify subsequent usage
- [First Run and Authentication Guide](authentication-setup.md)
- [Daily Usage Guide](daily-usage.md)
- [API Usage Guide](api-usage.md) - Includes detailed key management instructions
- [Troubleshooting Guide](troubleshooting.md)
