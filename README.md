# AI Studio Proxy API

This is a Python-based proxy server that converts the Google AI Studio web interface into an OpenAI-compatible API. Through Camoufox (anti-fingerprinting Firefox) and Playwright automation, it provides stable API access.

[![Star History Chart](https://api.star-history.com/svg?repos=CJackHwang/AIstudioProxyAPI&type=Date)](https://www.star-history.com/#CJackHwang/AIstudioProxyAPI&Date)

This project is generously sponsored by ZMTO. Visit their website: [https://zmto.com/](https://zmto.com/)

---

## Acknowledgements

The birth and development of this project would not have been possible without the generous support and wisdom contributions of the following individuals, organizations, and communities:

- **Project Initiation & Primary Development**: @CJackHwang ([https://github.com/CJackHwang](https://github.com/CJackHwang))
- **Feature Enhancement & Page Operation Optimization Ideas**: @ayuayue ([https://github.com/ayuayue](https://github.com/ayuayue))
- **Real-time Streaming Optimization & Enhancement**: @luispater ([https://github.com/luispater](https://github.com/luispater))
- **Great Contribution to 3400+ Line Main File Refactoring**: @yattin (Holt) ([https://github.com/yattin](https://github.com/yattin))
- **High-quality Maintenance in Later Stages**: @Louie ([https://github.com/NikkeTryHard](https://github.com/NikkeTryHard))
- **Community Support & Idea Exchange**: Special thanks to members of the [Linux.do community](https://linux.do/) for their enthusiastic discussions, valuable suggestions, and feedback. Your participation is a vital driving force for this project.

We also sincerely thank all friends who have silently contributed to this project through submitting issues, providing suggestions, sharing experiences, contributing code fixes, and more. It is your collective efforts that make this project better!

---

**This is the currently maintained Python version. For the deprecated Javascript version, see [`deprecated_javascript_version/README.md`](deprecated_javascript_version/README.md).**

## System Requirements

- **Python**: >=3.9, <4.0 (3.10+ recommended for best performance, Docker environment uses 3.10)
- **Dependency Management**: [Poetry](https://python-poetry.org/) (modern Python dependency management tool, replacing traditional requirements.txt)
- **Type Checking**: [Pyright](https://github.com/microsoft/pyright) (optional, for development-time type checking and IDE support)
- **Operating System**: Windows, macOS, Linux (fully cross-platform supported, Docker deployment supports x86_64 and ARM64)
- **Memory**: 2GB+ available memory recommended (required for browser automation)
- **Network**: Stable internet connection to access Google AI Studio (proxy configuration supported)

## Key Features

- **OpenAI Compatible API**: Supports `/v1/chat/completions` endpoint, fully compatible with OpenAI clients and third-party tools
- **Three-tier Streaming Response Mechanism**: Integrated streaming proxy → External Helper service → Playwright page interaction for multiple safeguards
- **Intelligent Model Switching**: Dynamically switch models in AI Studio via the `model` field in API requests
- **Complete Parameter Control**: Supports all major parameters including `temperature`, `max_output_tokens`, `top_p`, `stop`, `reasoning_effort`, etc.
- **Anti-fingerprint Detection**: Uses Camoufox browser to reduce the risk of being detected as an automation script
- **Script Injection Feature v3.0**: Uses Playwright native network interception, supports dynamic userscript mounting, 100% reliable 🆕
- **Modern Web UI**: Built-in test interface supporting real-time chat, status monitoring, tiered API key management
- **Graphical Launcher**: Feature-rich GUI launcher to simplify configuration and process management
- **Flexible Authentication System**: Supports optional API key authentication, fully compatible with OpenAI standard Bearer token format
- **Modular Architecture**: Clean modular separation design with independent modules like api_utils/, browser_utils/, config/
- **Unified Configuration Management**: Unified configuration via `.env` file, supports environment variable override, Docker compatible
- **Modern Development Tools**: Poetry dependency management + Pyright type checking for excellent development experience

## System Architecture

```mermaid
graph TD
    subgraph "User End"
        User["User"]
        WebUI["Web UI (Browser)"]
        API_Client["API Client"]
    end

    subgraph "Launch & Config"
        GUI_Launch["gui_launcher.py (Graphical Launcher)"]
        CLI_Launch["launch_camoufox.py (CLI Launcher)"]
        EnvConfig[".env (Unified Config)"]
        KeyFile["auth_profiles/key.txt (API Keys)"]
        ConfigDir["config/ (Config Module)"]
    end

    subgraph "Core Application"
        FastAPI_App["api_utils/app.py (FastAPI App)"]
        Routes["api_utils/routers/* (Route Handlers)"]
        RequestProcessor["api_utils/request_processor.py (Request Processing)"]
        AuthUtils["api_utils/auth_utils.py (Auth Management)"]
        PageController["browser_utils/page_controller.py (Page Control)"]
        ScriptManager["browser_utils/script_manager.py (Script Injection)"]
        ModelManager["browser_utils/model_management.py (Model Management)"]
        StreamProxy["stream/ (Streaming Proxy Service)"]
    end

    subgraph "External Dependencies"
        CamoufoxInstance["Camoufox Browser (Anti-fingerprint)"]
        AI_Studio["Google AI Studio"]
        UserScript["Userscript (Optional)"]
    end

    User -- "Run" --> GUI_Launch
    User -- "Run" --> CLI_Launch
    User -- "Access" --> WebUI

    GUI_Launch -- "Starts" --> CLI_Launch
    CLI_Launch -- "Starts" --> FastAPI_App
    CLI_Launch -- "Configures" --> StreamProxy

    API_Client -- "API Request" --> FastAPI_App
    WebUI -- "Chat Request" --> FastAPI_App

    FastAPI_App -- "Reads Config" --> EnvConfig
    FastAPI_App -- "Uses Routes" --> Routes
    AuthUtils -- "Validates Key" --> KeyFile
    ConfigDir -- "Provides Settings" --> EnvConfig

    Routes -- "Processes Request" --> RequestProcessor
    Routes -- "Auth Management" --> AuthUtils
    RequestProcessor -- "Controls Browser" --> PageController
    RequestProcessor -- "Uses Proxy" --> StreamProxy

    PageController -- "Model Management" --> ModelManager
    PageController -- "Script Injection" --> ScriptManager
    ScriptManager -- "Loads Script" --> UserScript
    ScriptManager -- "Enhances" --> CamoufoxInstance
    PageController -- "Automates" --> CamoufoxInstance
    CamoufoxInstance -- "Accesses" --> AI_Studio
    StreamProxy -- "Forwards Request" --> AI_Studio

    AI_Studio -- "Response" --> CamoufoxInstance
    AI_Studio -- "Response" --> StreamProxy

    CamoufoxInstance -- "Returns Data" --> PageController
    StreamProxy -- "Returns Data" --> RequestProcessor

    FastAPI_App -- "API Response" --> API_Client
    FastAPI_App -- "UI Response" --> WebUI
```

## Configuration Management ⭐

**New Feature**: The project now supports configuration management via `.env` files, avoiding hardcoded parameters!

### Quick Configuration

```bash
# 1. Copy configuration template
cp .env.example .env

# 2. Edit configuration file
nano .env  # or use another editor

# 3. Start service (automatically reads config)
python gui_launcher.py
# Or direct CLI startup
python launch_camoufox.py --headless
```

### Main Advantages

- ✅ **Worry-free Updates**: A single `git pull` completes the update without reconfiguration
- ✅ **Centralized Config Management**: All configuration items unified in `.env` file
- ✅ **Simplified Start Commands**: No complex command-line parameters, one-click startup
- ✅ **Security**: `.env` file is ignored by `.gitignore`, won't leak configuration
- ✅ **Flexibility**: Supports configuration management for different environments
- ✅ **Docker Compatible**: Docker and local environments use the same configuration method

For detailed configuration instructions, see [Environment Configuration Guide](docs/environment-configuration.md).

## Usage Tutorials

We recommend using [`gui_launcher.py`](gui_launcher.py) (graphical interface) or directly using [`launch_camoufox.py`](launch_camoufox.py) (command line) for daily operation. Debug mode is only needed for initial setup or when authentication expires.

### Quick Start

This project uses a modern Python development toolchain, with [Poetry](https://python-poetry.org/) for dependency management and [Pyright](https://github.com/microsoft/pyright) for type checking.

#### 🚀 One-click Installation Script (Recommended)

```bash
# macOS/Linux users
curl -sSL https://raw.githubusercontent.com/CJackHwang/AIstudioProxyAPI/main/scripts/install.sh | bash

# Windows users (PowerShell)
iwr -useb https://raw.githubusercontent.com/CJackHwang/AIstudioProxyAPI/main/scripts/install.ps1 | iex
```

#### 📋 Manual Installation Steps

1.  **Install Poetry** (if not already installed):

    ```bash
    # macOS/Linux
    curl -sSL https://install.python-poetry.org | python3 -

    # Windows (PowerShell)
    (Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -

    # Or using package managers
    # macOS: brew install poetry
    # Ubuntu/Debian: apt install python3-poetry
    ```

2.  **Clone the project**:

    ```bash
    git clone https://github.com/CJackHwang/AIstudioProxyAPI.git
    cd AIstudioProxyAPI
    ```

3.  **Install dependencies**:
    Poetry will automatically create a virtual environment and install all dependencies:

    ```bash
    poetry install
    ```

4.  **Activate virtual environment**:

    ```bash
    # Method 1: Activate shell (recommended for daily development)
    poetry env activate

    # Method 2: Run commands directly (recommended for automation scripts)
    poetry run python gui_launcher.py
    ```

#### 🔧 Follow-up Configuration Steps

5.  **Environment Configuration**: See [Environment Configuration Guide](docs/environment-configuration.md) - **Recommended to configure first**
6.  **Initial Authentication**: See [Authentication Setup Guide](docs/authentication-setup.md)
7.  **Daily Operation**: See [Daily Usage Guide](docs/daily-usage.md)
8.  **API Usage**: See [API Usage Guide](docs/api-usage.md)
9.  **Web Interface**: See [Web UI Guide](docs/webui-guide.md)

#### 🛠️ Developer Options

If you're a developer, you can also:

```bash
# Install development dependencies (includes type checking, testing tools, etc.)
poetry install --with dev

# Enable type checking (requires pyright installation)
npm install -g pyright
pyright

# View project dependency tree
poetry show --tree

# Update dependencies
poetry update
```

### 📚 Detailed Documentation

#### 🚀 Quick Start

- [Installation Guide](docs/installation-guide.md) - Detailed installation steps and environment configuration
- [Environment Configuration Guide](docs/environment-configuration.md) - **.env file configuration management** ⭐
- [Authentication Setup Guide](docs/authentication-setup.md) - First run and authentication file setup
- [Daily Usage Guide](docs/daily-usage.md) - Daily usage and configuration options

#### 🔧 Feature Usage

- [API Usage Guide](docs/api-usage.md) - API endpoints and client configuration
- [Web UI Guide](docs/webui-guide.md) - Web interface feature description
- [Script Injection Guide](docs/script_injection_guide.md) - Userscript dynamic mounting feature guide (v3.0) 🆕

#### ⚙️ Advanced Configuration

- [Streaming Modes Explained](docs/streaming-modes.md) - Three-tier response acquisition mechanism detailed explanation 🆕
- [Advanced Configuration Guide](docs/advanced-configuration.md) - Advanced features and configuration options
- [Logging Control Guide](docs/logging-control.md) - Log system configuration and debugging
- [Troubleshooting Guide](docs/troubleshooting.md) - Common issue solutions

#### 🛠️ Development Related

- [Project Architecture Guide](docs/architecture-guide.md) - Modular architecture design and component details 🆕
- [Developer Guide](docs/development-guide.md) - Poetry, Pyright, and development workflow
- [Dependency Versions Explained](docs/dependency-versions.md) - Poetry dependency management and version control details

## Client Configuration Example

Using Open WebUI as an example:

1. Open Open WebUI
2. Go to "Settings" -> "Connections"
3. In the "Models" section, click "Add Model"
4. **Model Name**: Enter your desired name, e.g., `aistudio-gemini-py`
5. **API Base URL**: Enter `http://127.0.0.1:2048/v1`
6. **API Key**: Leave blank or enter any character
7. Save settings and start chatting

---

## 🐳 Docker Deployment

This project supports deployment via Docker, using **Poetry** for dependency management, **fully supporting `.env` configuration files**!

> 📁 **Note**: All Docker-related files have been moved to the `docker/` directory to keep the project root directory clean.

### 🚀 Quick Docker Deployment

```bash
# 1. Prepare configuration file
cd docker
cp .env.docker .env
nano .env  # Edit configuration

# 2. Start with Docker Compose
docker compose up -d

# 3. View logs
docker compose logs -f

# 4. Version update (in docker directory)
bash update.sh
```

### 📚 Detailed Documentation

- [Docker Deployment Guide (docker/README-Docker.md)](docker/README-Docker.md) - Complete Poetry + `.env` configuration guide
- [Docker Quick Guide (docker/README.md)](docker/README.md) - Quick start guide

### ✨ Docker Features

- ✅ **Poetry Dependency Management**: Modern Python dependency management tool
- ✅ **Multi-stage Build**: Optimized image size and build speed
- ✅ **Unified Configuration**: Manage all configurations using `.env` files
- ✅ **Version Updates**: `bash update.sh` completes the update
- ✅ **Clean Directory**: Docker files moved to `docker/` directory
- ✅ **Cross-platform Support**: Supports x86_64 and ARM64 architectures
- ⚠️ **Authentication Files**: First run requires obtaining authentication files on the host, then mounting to container

---

## About Camoufox

This project uses [Camoufox](https://camoufox.com/) to provide browser instances with enhanced anti-fingerprinting detection capabilities.

- **Core Goal**: Simulate real user traffic, avoid being identified as automation scripts or bots by websites
- **Implementation**: Camoufox is based on Firefox, modifying the browser's underlying C++ implementation to disguise device fingerprints (screen, OS, WebGL, fonts, etc.), rather than through easily detected JavaScript injection
- **Playwright Compatibility**: Camoufox provides a Playwright-compatible interface
- **Python Interface**: Camoufox provides a Python package that can start its service via `camoufox.server.launch_server()` and control it through WebSocket connections

The main purpose of using Camoufox is to improve stealth when interacting with AI Studio web pages, reducing the likelihood of detection or restrictions. However, note that no anti-fingerprinting technology is absolutely perfect.

## Important Notes

### Three-tier Response Acquisition Mechanism & Parameter Control

- **Response Acquisition Priority**: The project employs a three-tier response acquisition mechanism to ensure high availability:

  1. **Integrated Streaming Proxy Service (Stream Proxy)**: Enabled by default, port 3120, providing best performance and stability
  2. **External Helper Service**: Optional configuration, requires valid authentication files, serves as a backup solution
  3. **Playwright Page Interaction**: Final fallback solution, obtains responses through browser automation

- **Parameter Control Mechanism**:

  - **Streaming Proxy Mode**: Supports basic parameter passing, optimal performance
  - **Helper Service Mode**: Parameter support depends on external service implementation
  - **Playwright Mode**: Full support for all parameters (`temperature`, `max_output_tokens`, `top_p`, `stop`, `reasoning_effort`, etc.)

- **Script Injection Enhancement**: v3.0 version uses Playwright native network interception, ensuring injected models are 100% consistent with native models

### Client Manages History

**Client manages history, proxy does not support in-UI editing**: The client is responsible for maintaining the complete chat history and sending it to the proxy. The proxy server itself does not support editing or forking historical messages within the AI Studio interface.

## Future Plans

Here are some planned improvement directions:

- **Cloud Server Deployment Guide**: Provide more detailed guides for deploying and managing services on mainstream cloud platforms
- **Authentication Update Process Optimization**: Explore more convenient authentication file update mechanisms to reduce manual operations
- **Process Robustness Optimization**: Reduce error probability and approach native experience

## Contributing

Issues and Pull Requests are welcome!

## License

[AGPLv3](LICENSE)

## Development is Not Easy, Support the Author

If you find this project helpful and would like to support the author's continued development, donations are welcome through the following methods. Your support is our greatest encouragement!

![Development is Not Easy, Support the Author](./支持作者.jpg)
