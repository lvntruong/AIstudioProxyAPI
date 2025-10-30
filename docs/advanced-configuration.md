# Advanced Configuration Guide

This document covers advanced configuration options and features of the project.

## Proxy Configuration Management

### Proxy Configuration Priority

The project uses a unified proxy configuration management system, determining proxy settings in the following priority order:

1. **`--internal-camoufox-proxy` command-line parameter** (highest priority)
   - Explicitly specify proxy: `--internal-camoufox-proxy 'http://127.0.0.1:7890'`
   - Explicitly disable proxy: `--internal-camoufox-proxy ''`
2. **`UNIFIED_PROXY_CONFIG` environment variable** (recommended, .env file configuration)
3. **`HTTP_PROXY` environment variable**
4. **`HTTPS_PROXY` environment variable**
5. **System proxy settings** (gsettings on Linux, lowest priority)

**Recommended configuration method**:
```env
# Unified proxy configuration in .env file
UNIFIED_PROXY_CONFIG=http://127.0.0.1:7890
# Or disable proxy
UNIFIED_PROXY_CONFIG=
```

### Unified Proxy Configuration

This proxy configuration applies simultaneously to both the Camoufox browser and the upstream connections of the streaming proxy service, ensuring consistent proxy behavior across the entire system.

## Response Acquisition Mode Configuration

### Mode 1: Prioritize Integrated Streaming Proxy (Default, Recommended)

**Recommended .env configuration method**:
```env
# .env file configuration
DEFAULT_FASTAPI_PORT=2048
STREAM_PORT=3120
UNIFIED_PROXY_CONFIG=
```

```bash
# Simplified startup command (recommended)
python launch_camoufox.py --headless

# Traditional command-line method (still supported)
python launch_camoufox.py --headless --server-port 2048 --stream-port 3120 --helper '' --internal-camoufox-proxy ''
```

# Enable unified proxy configuration (applies to both browser and streaming proxy)
python launch_camoufox.py --headless --server-port 2048 --stream-port 3120 --helper '' --internal-camoufox-proxy 'http://127.0.0.1:7890'
```

In this mode, the main server will first attempt to obtain responses through the integrated streaming proxy on port `3120` (or the specified `--stream-port`). If that fails, it falls back to Playwright page interaction.

### Mode 2: Prioritize External Helper Service (Disable Integrated Streaming Proxy)

```bash
# Basic external Helper mode, explicitly disable proxy
python launch_camoufox.py --headless --server-port 2048 --stream-port 0 --helper 'http://your-helper-service.com/api/getStreamResponse' --internal-camoufox-proxy ''

# External Helper mode + unified proxy configuration
python launch_camoufox.py --headless --server-port 2048 --stream-port 0 --helper 'http://your-helper-service.com/api/getStreamResponse' --internal-camoufox-proxy 'http://127.0.0.1:7890'
```

In this mode, the main server will first attempt to obtain responses through the endpoint specified by `--helper` (requires a valid `auth_profiles/active/*.json` to extract `SAPISID`). If that fails, it falls back to Playwright page interaction.

### Mode 3: Use Only Playwright Page Interaction (Disable All Streaming Proxies and Helpers)

```bash
# Pure Playwright mode, explicitly disable proxy
python launch_camoufox.py --headless --server-port 2048 --stream-port 0 --helper '' --internal-camoufox-proxy ''

# Playwright mode + unified proxy configuration
python launch_camoufox.py --headless --server-port 2048 --stream-port 0 --helper '' --internal-camoufox-proxy 'http://127.0.0.1:7890'
```

In this mode, the main server will only interact with the AI Studio page through Playwright (simulating clicks on "Edit" or "Copy" buttons) to obtain responses. This is the traditional fallback method.

## Virtual Display Mode (Linux)

### About `--virtual-display`

- **Why use it**: Compared to standard headless mode, virtual display mode runs the browser through a complete virtual X server environment (Xvfb). This can simulate a more realistic desktop environment, potentially further reducing the risk of being detected as an automation script or bot by websites
- **When to use it**: When you are running in a Linux environment and want to operate in headless mode
- **How to use it**:
  1. Ensure your Linux system has `xvfb` installed
  2. Add the `--virtual-display` flag when running:
     ```bash
     python launch_camoufox.py --virtual-display --server-port 2048 --stream-port 3120 --internal-camoufox-proxy ''
     ```

## Streaming Proxy Service Configuration

### Self-Signed Certificate Management

The integrated streaming proxy service generates self-signed root certificates in the `certs` folder.

#### Certificate Deletion and Regeneration

- You can delete the root certificate (`ca.crt`, `ca.key`) from the `certs` directory, and the code will regenerate them on the next startup
- **Important**: When deleting the root certificate, **it is strongly recommended to also delete all other files in the `certs` directory** to avoid trust chain errors

#### Manual Certificate Generation

If you need to regenerate certificates, you can use the following commands:

```bash
openssl genrsa -out certs/ca.key 2048
openssl req -new -x509 -days 3650 -key certs/ca.key -out certs/ca.crt -subj "/C=CN/ST=Shanghai/L=Shanghai/O=AiStudioProxyHelper/OU=CA/CN=AiStudioProxyHelper CA/emailAddress=ca@example.com"
openssl rsa -in certs/ca.key -out certs/ca.key
```

### How It Works

Features of the streaming proxy service:

- Creates an HTTP proxy server (default port: 3120)
- Intercepts HTTPS requests to Google domains
- Dynamically generates server certificates using self-signed CA certificates
- Parses AIStudio responses into OpenAI-compatible format

## Model Exclusion Configuration

### excluded_models.txt

The `excluded_models.txt` file in the project root can be used to exclude specific model IDs from the list returned by the `/v1/models` endpoint.

One model ID per line, for example:
```
gemini-1.0-pro
gemini-1.0-pro-vision
deprecated-model-id
```

## Advanced Script Injection Configuration 🆕

### Overview

The script injection feature allows you to dynamically mount Tampermonkey scripts to enhance AI Studio's model list. This feature uses Playwright native network interception technology, ensuring 100% reliability.

### How It Works

1. **Dual Interception Mechanism**:
   - **Playwright Route Interception**: Directly intercepts and modifies model list responses at the network layer
   - **JavaScript Script Injection**: Serves as a backup solution, ensuring foolproof operation

2. **Automatic Model Parsing**:
   - Automatically parses the `MODELS_TO_INJECT` array from Tampermonkey scripts
   - Frontend and backend use the same model data source
   - No need to manually maintain model configuration files

### Advanced Configuration Options

#### Custom Script Path

```env
# Use custom script file
USERSCRIPT_PATH=custom_scripts/my_enhanced_script.js
```

#### Custom Script Configuration

```env
# Use custom script file (model data parsed directly from script)
USERSCRIPT_PATH=configs/production_script.js
```

#### Debug Mode

```env
# Enable verbose script injection logs
DEBUG_LOGS_ENABLED=true
ENABLE_SCRIPT_INJECTION=true
```

### Custom Script Development

#### Script Format Requirements

Your custom script must contain a `MODELS_TO_INJECT` array:

```javascript
const MODELS_TO_INJECT = [
    {
        name: 'models/your-custom-model',
        displayName: '🚀 Your Custom Model',
        description: 'Custom model description'
    },
    // More models...
];
```

#### Script Model Array Format

```javascript
const MODELS_TO_INJECT = [
    {
        name: 'models/custom-model-1',
        displayName: `🎯 Custom Model 1 (Script ${SCRIPT_VERSION})`,
        description: `First custom model injected by script ${SCRIPT_VERSION}`
    },
    {
        name: 'models/custom-model-2',
        displayName: `⚡ Custom Model 2 (Script ${SCRIPT_VERSION})`,
        description: `Second custom model injected by script ${SCRIPT_VERSION}`
    }
];
```
```

### Network Interception Technical Details

#### Playwright Route Interception

```javascript
// The system automatically sets up route interception similar to the following
await context.route("**/*", async (route) => {
    const request = route.request();
    if (request.url().includes('alkalimakersuite') &&
        request.url().includes('ListModels')) {
        // Intercept and modify model list response
        const response = await route.fetch();
        const modifiedBody = await modifyModelListResponse(response);
        await route.fulfill({ response, body: modifiedBody });
    } else {
        await route.continue_();
    }
});
```

#### Response Modification Process

1. **Request Identification**: Detect requests containing `alkalimakersuite` and `ListModels`
2. **Response Retrieval**: Obtain the original model list response
3. **Data Parsing**: Parse JSON response and handle anti-hijacking prefixes
4. **Model Injection**: Inject custom models into the response
5. **Response Return**: Return the modified response to the browser

### Troubleshooting

#### Script Injection Failure

1. **Check script file**:
   ```bash
   # Verify script file exists and is readable
   ls -la browser_utils/more_modles.js
   cat browser_utils/more_modles.js | head -20
   ```

2. **Check log output**:
   ```bash
   # View script injection related logs
   python launch_camoufox.py --debug | grep -i "script\|inject"
   ```

3. **Verify configuration**:
   ```bash
   # Check environment variable configuration
   grep SCRIPT .env
   ```

#### Models Not Displayed

1. **Frontend check**: Check for JavaScript errors in browser developer tools
2. **Backend check**: Check if API response includes injected models
3. **Network check**: Verify network interception is working properly

### Performance Optimization

#### Script Caching

The system automatically caches the parsed model list to avoid repeated parsing:

```python
# Internal system caching mechanism
if not hasattr(self, '_cached_models'):
    self._cached_models = parse_userscript_models(script_content)
return self._cached_models
```

#### Network Interception Optimization

- Only intercept necessary requests, other requests pass through directly
- Use efficient JSON parsing and serialization
- Minimize response modification overhead

### Security Considerations

#### Script Security

- Scripts execute in a controlled browser environment
- Does not affect host system security
- Only use scripts from trusted sources

#### Network Security

- Network interception is limited to specific model list requests
- Does not intercept or modify other sensitive requests
- All modifications are performed locally and not sent to external servers

## GUI Launcher Advanced Features

### Local LLM Simulation Service

The GUI integrates functionality to launch and manage a local LLM simulation service:

- **Function**: Listens on port `11434`, simulating partial Ollama API endpoints and OpenAI-compatible `/v1/chat/completions` endpoints
- **Launch**: In the GUI's "Launch Options" area, click the "Launch Local LLM Simulation Service" button
- **Dependency Detection**: Automatically detects if `localhost:2048` port is available before launching
- **Use Case**: Primarily used for testing client integration with Ollama or OpenAI-compatible APIs

### Port Process Management

The GUI provides port process management features:

- Query currently running processes on specified ports
- Select and attempt to stop processes found on specified ports
- Manually enter PID to terminate processes

## Environment Variable Configuration

### Proxy Configuration

```bash
# Configure proxy using environment variables (not recommended, prefer explicit specification)
export HTTP_PROXY=http://127.0.0.1:7890
export HTTPS_PROXY=http://127.0.0.1:7890
python launch_camoufox.py --headless --server-port 2048 --stream-port 3120 --helper ''
```

### Log Control

See [Logging Control Guide](logging-control.md).

## Important Notes

### Proxy Configuration Recommendations

**It is strongly recommended to explicitly specify the `--internal-camoufox-proxy` parameter in all `launch_camoufox.py` commands, even if its value is an empty string (`''`), to avoid accidentally using proxy settings from system environment variables.**

### Parameter Control Limitations

Model parameters in API requests (such as `temperature`, `max_output_tokens`, `top_p`, `stop`) **only take effect when obtaining responses through Playwright page interaction**. When using the integrated streaming proxy or external Helper service, the transmission and application of these parameters depends on the implementation of these services.

### First Access Performance

When accessing a new HTTPS host for the first time through the streaming proxy, the service needs to dynamically generate and sign a new sub-certificate for that host. This process can be time-consuming, resulting in slower response times for the first connection request to that new host. Once the certificate is generated and cached, subsequent accesses to the same host will be significantly faster.

## Next Steps

After completing advanced configuration, please refer to:
- [Script Injection Guide](script_injection_guide.md) - Detailed script injection feature usage instructions
- [Logging Control Guide](logging-control.md)
- [Troubleshooting Guide](troubleshooting.md)
## Toolcall / MCP Compatibility Usage Instructions (OpenAI Completions Protocol)

- Request structure must follow OpenAI Completions compatible format:
  - `messages`: Standard message array containing `role` and `content`
  - `tools`: Tool declaration array, elements like `{ "type": "function", "function": { "name": "sum", "parameters": { ... } } }`
  - `tool_choice`: Can be a specific function name or `{ "type": "function", "function": { "name": "sum" } }`; automatically executes when set to `"auto"` and only one tool is declared
- Tool execution behavior:
  - Built-in tools (`get_current_time`, `echo`, `sum`) execute directly; results injected as JSON strings
  - Non-built-in tools declared in the current request's `tools`, if MCP endpoint is provided (request field `mcp_endpoint` or environment variable `MCP_HTTP_ENDPOINT`), will call MCP service and return results
  - Returns `Unknown tool` when undeclared or endpoint is missing
- Response compatibility:
  - Both streaming and non-streaming output OpenAI-compatible `tool_calls` structure and `finish_reason: "tool_calls"`; final response includes `usage` statistics and `[DONE]`

### Request Example (Python requests)

```python
import requests

API_URL = "http://localhost:2048/v1/chat/completions"

data = {
  "model": "AI-Studio_Proxy_API",
  "stream": True,
  "messages": [
    {"role": "user", "content": "Please calculate the sum of this set of numbers: {\"values\": [1, 2.5, 3]}"}
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "sum",
        "parameters": {
          "type": "object",
          "properties": {
            "values": {"type": "array", "items": {"type": "number"}}
          },
          "required": ["values"]
        }
      }
    }
  ],
  "tool_choice": {"type": "function", "function": {"name": "sum"}},
  # Optional: MCP endpoint for this request (enables non-built-in tools)
  # "mcp_endpoint": "http://127.0.0.1:7000"
}

resp = requests.post(API_URL, json=data, stream=data["stream"])
for line in resp.iter_lines():
  if not line:
    continue
  print(line.decode("utf-8"))
```

### Behavior Description
- When tool execution occurs, the response will contain `tool_calls` fragments and `finish_reason: "tool_calls"`; clients need to parse according to OpenAI Completions parsing methods.
- If non-built-in tools are declared and `mcp_endpoint` is provided (or environment `MCP_HTTP_ENDPOINT` is set), the server will forward the call to the MCP service and return its results.
