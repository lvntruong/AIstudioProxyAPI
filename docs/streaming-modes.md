# Streaming Modes Detailed Explanation

This document provides a detailed explanation of the AI Studio Proxy API's three-tier streaming response acquisition mechanism, including the working principles, configuration methods, and applicable scenarios for various modes.

## 🔄 Three-tier Response Acquisition Mechanism Overview

The project implements a three-tier response acquisition mechanism to ensure high availability and optimal performance:

```
Request → Tier 1: Integrated Streaming Proxy → Tier 2: External Helper Service → Tier 3: Playwright Page Interaction
```

### Working Principle

1. **Priority Processing**: Attempts to obtain responses in hierarchical order
2. **Automatic Degradation**: Automatically degrades to lower tier when upper tier fails
3. **Performance Optimization**: Prioritizes high-performance solutions
4. **Complete Fallback**: Ensures responses can be obtained in any situation

## 🚀 Tier 1: Integrated Streaming Proxy (Stream Proxy)

### Overview
The integrated streaming proxy is the default-enabled high-performance response acquisition solution, providing the best performance and stability.

### Technical Features
- **Independent Process**: Runs in an independent process, doesn't affect main service
- **Direct Forwarding**: Directly forwards requests to AI Studio, reducing intermediate steps
- **Streaming Processing**: Native support for streaming responses, real-time data transmission
- **High Performance**: Minimizes latency, maximizes throughput

### Configuration Method

#### .env File Configuration (Recommended)
```env
# Enable integrated streaming proxy
STREAM_PORT=3120

# Disable integrated streaming proxy
STREAM_PORT=0
```

#### Command Line Configuration
```bash
# Enable (default port 3120)
python launch_camoufox.py --headless --stream-port 3120

# Custom port
python launch_camoufox.py --headless --stream-port 3125

# Disable
python launch_camoufox.py --headless --stream-port 0
```

### Workflow
1. Main service receives API request
2. Forwards request to integrated streaming proxy (port 3120)
3. Streaming proxy directly communicates with AI Studio
4. Returns streaming response data in real-time
5. Main service forwards response to client

### Applicable Scenarios
- **Daily Use**: Provides best performance experience
- **Production Environment**: Stable and reliable production deployment
- **High Concurrency**: Supports multiple users using simultaneously
- **Streaming Applications**: Applications requiring real-time responses

## 🔧 Tier 2: External Helper Service

### Overview
External Helper service is an optional backup solution, enabled when integrated streaming proxy is unavailable.

### Technical Features
- **External Service**: Independently deployed external service
- **Authentication Dependency**: Requires valid authentication files
- **Flexible Configuration**: Supports custom endpoints
- **Backup Solution**: Serves as streaming proxy backup

### Configuration Method

#### .env File Configuration
```env
# Configure Helper service endpoint
GUI_DEFAULT_HELPER_ENDPOINT=http://your-helper-service:port

# Or leave empty to disable
GUI_DEFAULT_HELPER_ENDPOINT=
```

#### Command Line Configuration
```bash
# Enable Helper service
python launch_camoufox.py --headless --helper 'http://your-helper-service:port'

# Disable Helper service
python launch_camoufox.py --headless --helper ''
```

### Authentication Requirements
- **Authentication File**: Requires `auth_profiles/active/*.json` file
- **SAPISID Cookie**: Extracts necessary authentication information from authentication file
- **Validity Check**: Automatically validates authentication file validity

### Workflow
1. Checks if integrated streaming proxy is available
2. If unavailable, checks Helper service configuration
3. Validates authentication file validity
4. Forwards request to external Helper service
5. Helper service processes request and returns response

### Applicable Scenarios
- **Special Environments**: Deployments requiring specific network environments
- **Custom Services**: Using self-developed Helper services
- **Backup Solution**: Alternative when integrated proxy is unavailable
- **Distributed Deployment**: Scenarios where Helper service is independently deployed

## 🎭 Tier 3: Playwright Page Interaction

### Overview
Playwright page interaction is the final fallback solution, obtaining responses through browser automation.

### Technical Features
- **Browser Automation**: Uses Camoufox browser to simulate user operations
- **Complete Parameter Support**: Supports all AI Studio parameters
- **Anti-fingerprint Detection**: Uses Camoufox to reduce detection risk
- **Final Fallback**: Ensures operation in any situation

### Configuration Method

#### .env File Configuration
```env
# Disable first two tiers, force use of Playwright
STREAM_PORT=0
GUI_DEFAULT_HELPER_ENDPOINT=

# Browser configuration
LAUNCH_MODE=headless
DEFAULT_CAMOUFOX_PORT=9222
```

#### Command Line Configuration
```bash
# Pure Playwright mode
python launch_camoufox.py --headless --stream-port 0 --helper ''

# Debug mode (headful browser)
python launch_camoufox.py --debug
```

### Parameter Support
Playwright mode supports complete AI Studio parameter control:

- **Basic Parameters**: `temperature`, `max_output_tokens`, `top_p`
- **Stop Sequences**: `stop` parameter
- **Thinking Budget**: `reasoning_effort` parameter
- **Tool Calling**: `tools` parameter (Google Search, etc.)
- **URL Context**: `ENABLE_URL_CONTEXT` configuration

### Workflow
1. Checks if first two tiers are available
2. If both unavailable, enables Playwright mode
3. Sets parameters in AI Studio page
4. Sends messages to chat interface
5. Obtains responses through edit/copy buttons
6. Parses and returns response data

### Applicable Scenarios
- **Debug Mode**: For use during development and debugging
- **Precise Parameter Control**: When precise control of all parameters is needed
- **Initial Authentication**: Used when obtaining authentication files
- **Troubleshooting**: Final solution when other methods fail

## ⚙️ Mode Selection and Configuration

### Recommended Configurations

#### Production Environment
```env
# Prioritize integrated streaming proxy
STREAM_PORT=3120
GUI_DEFAULT_HELPER_ENDPOINT=
LAUNCH_MODE=headless
```

#### Development Environment
```env
# Enable debug logs
DEBUG_LOGS_ENABLED=true
STREAM_PORT=3120
LAUNCH_MODE=normal
```

#### Debug Mode
```env
# Force use of Playwright, enable detailed logs
STREAM_PORT=0
GUI_DEFAULT_HELPER_ENDPOINT=
DEBUG_LOGS_ENABLED=true
TRACE_LOGS_ENABLED=true
LAUNCH_MODE=normal
```

### Performance Comparison

| Mode | Latency | Throughput | Parameter Support | Stability | Applicable Scenarios |
|------|---------|------------|-------------------|-----------|---------------------|
| Integrated Streaming Proxy | Lowest | Highest | Basic | Highest | Production Environment |
| Helper Service | Medium | Medium | Depends on Implementation | Medium | Special Environments |
| Playwright | Highest | Lowest | Complete | Medium | Debug Development |

### Troubleshooting

#### Integrated Streaming Proxy Issues
- Check if port is occupied
- Validate proxy configuration
- View streaming proxy logs

#### Helper Service Issues
- Validate authentication file validity
- Check Helper service accessibility
- Confirm SAPISID Cookie

#### Playwright Issues
- Check browser connection status
- Validate page load status
- View browser console errors

## 🔍 Monitoring and Debugging

### Log Configuration
```env
# Enable detailed logs
DEBUG_LOGS_ENABLED=true
TRACE_LOGS_ENABLED=true
SERVER_LOG_LEVEL=DEBUG
```

### Health Check
Access `/health` endpoint to view tier status:
```json
{
  "status": "healthy",
  "playwright_ready": true,
  "browser_connected": true,
  "page_ready": true,
  "worker_running": true,
  "queue_length": 0,
  "stream_proxy_status": "running"
}
```

### Real-time Monitoring
- "Server Information" tab in Web UI
- WebSocket log stream (`/ws/logs`)
- Queue status endpoint (`/v1/queue`)

This three-tier mechanism ensures system high availability and optimal performance, providing flexible configuration options for different usage scenarios.
