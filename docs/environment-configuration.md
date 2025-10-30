# Environment Configuration Guide

This document provides detailed instructions on how to use the `.env` file to configure the AI Studio Proxy API project for unified configuration management.

## Overview

The project uses a modern configuration management system based on `.env` files, offering the following advantages:

### Main Advantages

- ✅ **Worry-free Updates**: A single `git pull` completes the update without reconfiguration
- ✅ **Centralized Config Management**: All configuration items unified in the `.env` file, clear and straightforward
- ✅ **Simplified Startup Commands**: No complex command-line parameters, one-click startup
- ✅ **Security**: `.env` file is ignored by `.gitignore`, won't leak sensitive configurations
- ✅ **Flexibility**: Supports configuration management for different environments (development, testing, production)
- ✅ **Docker Compatible**: Docker and local environments use the same configuration method
- ✅ **Modular Design**: Configuration items grouped by function for easy understanding and maintenance

## Quick Start

### 1. Copy Configuration Template

```bash
cp .env.example .env
```

### 2. Edit Configuration File

Modify configuration items in the `.env` file according to your needs:

```bash
# Edit configuration file
nano .env
# Or use another editor
code .env
```

### 3. Start Service

After configuration, startup becomes very simple:

```bash
# Graphical interface startup (recommended for beginners)
python gui_launcher.py

# Command-line startup (recommended for daily use)
python launch_camoufox.py --headless

# Debug mode (initial setup or troubleshooting)
python launch_camoufox.py --debug
```

**That's it!** No complex command-line parameters needed, all configurations are preset in the `.env` file.

## Startup Command Comparison

### Before Using `.env` Configuration (Complex)

```bash
# Previously needed complex commands like this
python launch_camoufox.py --headless --server-port 2048 --stream-port 3120 --helper '' --internal-camoufox-proxy 'http://127.0.0.1:7890'
```

### After Using `.env` Configuration (Simple)

```bash
# Now only need this
python launch_camoufox.py --headless
```

**Configure once, benefit forever!** All complex parameters are preset in the `.env` file, startup commands become extremely concise.

## Main Configuration Items

### Service Port Configuration

```env
# FastAPI service port
PORT=8000
DEFAULT_FASTAPI_PORT=2048
DEFAULT_CAMOUFOX_PORT=9222

# Streaming proxy service configuration
STREAM_PORT=3120
```

### Proxy Configuration

```env
# HTTP/HTTPS proxy settings
HTTP_PROXY=http://127.0.0.1:7890
HTTPS_PROXY=http://127.0.0.1:7890

# Unified proxy configuration (higher priority)
UNIFIED_PROXY_CONFIG=http://127.0.0.1:7890

# Proxy bypass list
NO_PROXY=localhost;127.0.0.1;*.local
```

### Logging Configuration

```env
# Server log level
SERVER_LOG_LEVEL=INFO

# Enable debug logs
DEBUG_LOGS_ENABLED=false
TRACE_LOGS_ENABLED=false

# Whether to redirect print output to logs
SERVER_REDIRECT_PRINT=false
```

### Authentication Configuration

```env
# Auto-save authentication information
AUTO_SAVE_AUTH=false

# Authentication save timeout (seconds)
AUTH_SAVE_TIMEOUT=30

# Auto-confirm login
AUTO_CONFIRM_LOGIN=true
```

### API Default Parameters

```env
# Default temperature value (0.0-2.0)
DEFAULT_TEMPERATURE=1.0

# Default maximum output tokens
DEFAULT_MAX_OUTPUT_TOKENS=65536

# Default Top-P value (0.0-1.0)
DEFAULT_TOP_P=0.95

# Default stop sequences (JSON array format)
DEFAULT_STOP_SEQUENCES=["User:"]

# Whether to automatically open and use the "URL Context" feature when processing requests
# Reference: https://ai.google.dev/gemini-api/docs/url-context
ENABLE_URL_CONTEXT=true

# Whether to enable "Specify Thinking Budget" feature by default (true/false), when not enabled the model generally decides thinking budget itself
# When reasoning_effort parameter is not provided in API requests, this value will be used.
ENABLE_THINKING_BUDGET=false

# Default value for "Specify Thinking Budget Amount" (tokens)
# When reasoning_effort parameter is not provided in API requests, this value will be used.
DEFAULT_THINKING_BUDGET=8192

# Whether to enable "Google Search" feature by default (true/false)
# When tools parameter is not provided in API requests, this setting will be used as the default switch status for Google Search.
ENABLE_GOOGLE_SEARCH=false
```

### Timeout Configuration

```env
# Response completion total timeout (milliseconds)
RESPONSE_COMPLETION_TIMEOUT=300000

# Polling interval (milliseconds)
POLLING_INTERVAL=300
POLLING_INTERVAL_STREAM=180

# Silence timeout (milliseconds)
SILENCE_TIMEOUT_MS=60000
```

### GUI Launcher Configuration

```env
# GUI default proxy address
GUI_DEFAULT_PROXY_ADDRESS=http://127.0.0.1:7890

# GUI default streaming proxy port
GUI_DEFAULT_STREAM_PORT=3120

# GUI default Helper endpoint
GUI_DEFAULT_HELPER_ENDPOINT=
```

### Script Injection Configuration v3.0 🆕

```env
# Whether to enable userscript injection feature
ENABLE_SCRIPT_INJECTION=true

# Userscript file path (relative to project root directory)
# Model data is parsed directly from this script file, no additional config files needed
USERSCRIPT_PATH=browser_utils/more_modles.js
```

**Script Injection Feature v3.0 Major Upgrade**:
- **🚀 Playwright Native Interception**: Uses Playwright route interception, 100% reliability
- **🔄 Dual Safeguard Mechanism**: Network interception + script injection, ensures no failures
- **📝 Direct Script Parsing**: Automatically parses model list from userscript, no config files needed
- **🔗 Frontend-Backend Sync**: Frontend and backend use the same model data source
- **⚙️ Zero Config Maintenance**: Script updates automatically fetch new model list
- **🔄 Auto-adaptation**: Userscript updates require no manual config updates

**Main Differences from v1.x**:
- Removed `MODEL_CONFIG_PATH` configuration item (deprecated)
- No longer need to manually maintain model configuration files
- Working mechanism changed from "config file + script injection" to "direct script parsing + network interception"

For detailed usage, see [Script Injection Guide](script_injection_guide.md).

## Configuration Priority

Configuration item priority order (from high to low):

1. **Command-line parameters** - Parameters passed directly to the program
2. **Environment variables** - System environment variables or variables in `.env` file
3. **Default values** - Default values defined in code

## Common Configuration Scenarios

### Scenario 1: Using Proxy

```env
# Enable proxy
HTTP_PROXY=http://127.0.0.1:7890
HTTPS_PROXY=http://127.0.0.1:7890

# GUI also uses same proxy
GUI_DEFAULT_PROXY_ADDRESS=http://127.0.0.1:7890
```

### Scenario 2: Debug Mode

```env
# Enable detailed logs
DEBUG_LOGS_ENABLED=true
TRACE_LOGS_ENABLED=true
SERVER_LOG_LEVEL=DEBUG
SERVER_REDIRECT_PRINT=true
```

### Scenario 3: Production Environment

```env
# Production environment configuration
SERVER_LOG_LEVEL=WARNING
DEBUG_LOGS_ENABLED=false
TRACE_LOGS_ENABLED=false

# Longer timeout periods
RESPONSE_COMPLETION_TIMEOUT=600000
SILENCE_TIMEOUT_MS=120000
```

### Scenario 4: Custom Ports

```env
# Avoid port conflicts
DEFAULT_FASTAPI_PORT=3048
DEFAULT_CAMOUFOX_PORT=9223
STREAM_PORT=3121
```

### Scenario 5: Enable Script Injection v3.0 🆕

```env
# Enable script injection feature v3.0
ENABLE_SCRIPT_INJECTION=true

# Use custom script (model data parsed directly from script)
USERSCRIPT_PATH=browser_utils/my_custom_script.js

# Debug mode to view injection effect
DEBUG_LOGS_ENABLED=true

# Streaming proxy configuration (used with script injection)
STREAM_PORT=3120
```

**v3.0 Script Injection Advantages**:
- Uses Playwright native network interception, no timing issues
- 100% synchronized frontend-backend model data
- Zero config maintenance, script updates auto-effective

## Configuration Priority

The project uses a layered configuration system, determining final configuration in the following priority order:

1. **Command-line parameters** (highest priority)
   ```bash
   # Command-line parameters override .env file settings
   python launch_camoufox.py --headless --server-port 3048
   ```

2. **`.env` file configuration** (recommended)
   ```env
   # Configuration in .env file
   DEFAULT_FASTAPI_PORT=2048
   ```

3. **System environment variables** (lowest priority)
   ```bash
   # System environment variables
   export DEFAULT_FASTAPI_PORT=2048
   ```

### Usage Recommendations

- **Daily Use**: Configure all common settings in `.env` file
- **Temporary Adjustments**: Use command-line parameters for temporary overrides without modifying `.env` file
- **CI/CD Environment**: Can configure through system environment variables

## Notes

### 1. File Security

- `.env` file is ignored by `.gitignore`, won't be committed to version control
- Don't include real sensitive information in `.env.example`
- If sharing configuration, copy and clean sensitive information first

### 2. Format Requirements

- Environment variable names are case-sensitive
- Boolean values use `true`/`false`
- Arrays use JSON format: `["item1", "item2"]`
- String values with special characters should use quotes

### 3. Restart Required

Modifications to `.env` file require service restart to take effect.

### 4. Verify Configuration

On service startup, logs will display loaded configuration information for verifying correct configuration.

## Troubleshooting

### Configuration Not Taking Effect

1. Check if `.env` file is in project root directory
2. Check if environment variable name is correct (case-sensitive)
3. Check if value format is correct
4. Restart service

### Proxy Configuration Issues

1. Confirm proxy server address and port are correct
2. Check if proxy server is running normally
3. Verify network connection

### Port Conflicts

1. Check if port is occupied by other programs
2. Use GUI launcher's port check feature
3. Modify to another available port

## More Information

- [Installation Guide](installation-guide.md)
- [Advanced Configuration](advanced-configuration.md)
- [Troubleshooting](troubleshooting.md)
