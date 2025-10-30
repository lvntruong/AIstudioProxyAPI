# Daily Usage Guide

This guide describes how to perform daily operations after completing the initial authentication setup. The project provides multiple startup methods, with a simplified startup method based on `.env` configuration files recommended.

## Overview

After completing the initial authentication setup, you can choose from the following methods for daily operation:

- **Graphical Interface Startup**: Using the modern GUI interface provided by [`gui_launcher.py`](../gui_launcher.py)
- **Command Line Startup**: Using the [`launch_camoufox.py`](../launch_camoufox.py) command-line tool directly
- **Docker Deployment**: Using containerized deployment method

## ⭐ Simplified Startup Method (Recommended)

**Unified configuration management based on `.env` configuration file makes startup extremely simple!**

### Configuration Advantages

- ✅ **Configure Once, Benefit Forever**: After configuring the `.env` file, startup commands are extremely concise
- ✅ **Worry-free Updates**: No need to reconfigure after `git pull`, start directly
- ✅ **Centralized Parameter Management**: All configuration items unified in `.env` file
- ✅ **Environment Isolation**: Different environments can use different configuration files

### Basic Startup (Recommended)

```bash
# Graphical interface startup (recommended for beginners)
python gui_launcher.py

# Command line startup (recommended for daily use)
python launch_camoufox.py --headless

# Debug mode (initial setup or troubleshooting)
python launch_camoufox.py --debug
```

**That's it!** All configurations are preset in the `.env` file, no complex command-line parameters needed.

## Launcher Instructions

### About `--virtual-display` (Linux Virtual Display Headless Mode)

*   **Why use it?** Compared to standard headless mode, virtual display mode runs the browser by creating a complete virtual X server environment (Xvfb). This can simulate a more realistic desktop environment, potentially further reducing the risk of being detected as an automation script or bot by websites, especially suitable for scenarios with higher anti-fingerprinting and anti-detection requirements, while ensuring normal service operation in headless environments
*   **When to use?** When running in a Linux environment and wanting to operate in headless mode.
*   **How to use?**
    1. Ensure `xvfb` is installed on your Linux system (see installation instructions in [Installation Guide](installation-guide.md)).
    2. Add the `--virtual-display` flag when running [`launch_camoufox.py`](../launch_camoufox.py). For example:
        ```bash
        python launch_camoufox.py --virtual-display --server-port 2048 --stream-port 3120 --internal-camoufox-proxy ''
        ```

## Proxy Configuration Priority

The project uses a unified proxy configuration management system, determining proxy settings in the following priority order:

1. **`--internal-camoufox-proxy` command-line parameter** (highest priority)
   - Explicitly specify proxy: `--internal-camoufox-proxy 'http://127.0.0.1:7890'`
   - Explicitly disable proxy: `--internal-camoufox-proxy ''`
2. **`UNIFIED_PROXY_CONFIG` environment variable** (recommended, .env file configuration)
3. **`HTTP_PROXY` environment variable**
4. **`HTTPS_PROXY` environment variable**
5. **System proxy settings** (gsettings under Linux, lowest priority)

**Recommended configuration method**:
```env
# Unified proxy configuration in .env file
UNIFIED_PROXY_CONFIG=http://127.0.0.1:7890
# Or disable proxy
UNIFIED_PROXY_CONFIG=
```

**Important Note**: This proxy configuration applies to both the Camoufox browser and the streaming proxy service's upstream connection, ensuring consistent proxy behavior across the entire system.

## Three-tier Response Acquisition Mechanism Configuration

The project employs a three-tier response acquisition mechanism to ensure high availability and best performance. For detailed explanation, see [Streaming Modes Explained](streaming-modes.md).

### Mode 1: Prioritize Integrated Streaming Proxy (Default Recommended)

**Using .env configuration (recommended):**

```env
# Configure in .env file
STREAM_PORT=3120
UNIFIED_PROXY_CONFIG=http://127.0.0.1:7890  # If proxy needed
```

```bash
# Then simple startup
python launch_camoufox.py --headless
```

**Command-line override (advanced users):**

```bash
# Use custom streaming proxy port
python launch_camoufox.py --headless --stream-port 3125

# Enable proxy configuration
python launch_camoufox.py --headless --internal-camoufox-proxy 'http://127.0.0.1:7890'

# Explicitly disable proxy (overrides .env settings)
python launch_camoufox.py --headless --internal-camoufox-proxy ''
```

In this mode, the main server will first attempt to obtain responses through the integrated streaming proxy on port `3120` (or `STREAM_PORT` configured in `.env`). If it fails, it falls back to Playwright page interaction.

### Mode 2: Prioritize External Helper Service (Disable Integrated Streaming Proxy)

**Using .env configuration (recommended):**

```bash
# Configure in .env file
STREAM_PORT=0  # Disable integrated streaming proxy
GUI_DEFAULT_HELPER_ENDPOINT=http://your-helper-service.com/api/getStreamResponse

# Then simple startup
python launch_camoufox.py --headless
```

**Command-line override (advanced users):**

```bash
# External Helper mode
python launch_camoufox.py --headless --stream-port 0 --helper 'http://your-helper-service.com/api/getStreamResponse'
```

In this mode, the main server will first attempt to obtain responses through the Helper endpoint (requires valid `auth_profiles/active/*.json` to extract `SAPISID`). If it fails, it falls back to Playwright page interaction.

### Mode 3: Use Only Playwright Page Interaction (Disable All Streaming Proxies and Helper)

**Using .env configuration (recommended):**

```bash
# Configure in .env file
STREAM_PORT=0  # Disable integrated streaming proxy
GUI_DEFAULT_HELPER_ENDPOINT=  # Disable Helper service

# Then simple startup
python launch_camoufox.py --headless
```

**Command-line override (advanced users):**

```bash
# Pure Playwright mode
python launch_camoufox.py --headless --stream-port 0 --helper ''
```

In this mode, the main server will only obtain responses through Playwright interaction with the AI Studio page (simulating clicks on "Edit" or "Copy" buttons). This is the traditional fallback method.

## Using Graphical Launcher

The project provides a Tkinter-based graphical user interface (GUI) launcher: [`gui_launcher.py`](../gui_launcher.py).

### Start GUI

```bash
python gui_launcher.py
```

### GUI Features

*   **Service Port Configuration**: Specify the port number the FastAPI server listens on (default is 2048).
*   **Port Process Management**: Query and stop processes on specified ports.
*   **Launch Options**:
    1. **Start Headful Mode (Debug, Interactive)**: Corresponds to `python launch_camoufox.py --debug`
    2. **Start Headless Mode (Background Independent Run)**: Corresponds to `python launch_camoufox.py --headless`
*   **Local LLM Simulation Service**: Start and manage local LLM simulation service (based on [`llm.py`](../llm.py))
*   **Status & Logs**: Display service status and real-time logs

### Usage Recommendations

*   First run or need to update authentication file: Use "Start Headful Mode"
*   Daily background operation: Use "Start Headless Mode"
*   Need detailed logs or debugging: Use command-line [`launch_camoufox.py`](../launch_camoufox.py) directly

## Important Notes

### Configuration Priority

1. **`.env` file configuration** - Recommended configuration method, one-time setup for long-term use
2. **Command-line parameters** - Can override `.env` file settings, suitable for temporary adjustments
3. **Environment variables** - Lowest priority, mainly for system-level configuration

### Usage Recommendations

- **Daily Use**: After configuring the `.env` file well, use simple `python launch_camoufox.py --headless`
- **Temporary Adjustments**: Use command-line parameters to override when temporarily modifying configuration, no need to modify `.env` file
- **Initial Setup**: Use `python launch_camoufox.py --debug` for authentication setup

**Only after confirming debug mode runs normally (especially in-browser login and authentication saving), and there are valid authentication files in the `auth_profiles/active/` directory, is headless mode recommended as the standard way for daily background operation.**

## Next Steps

After daily operation setup is complete, please refer to:
- [API Usage Guide](api-usage.md)
- [Web UI Guide](webui-guide.md)
- [Troubleshooting Guide](troubleshooting.md)
