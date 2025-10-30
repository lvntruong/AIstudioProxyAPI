# API Usage Guide

This guide provides detailed information on how to use various features and endpoints of the AI Studio Proxy API.

## Server Configuration

The proxy server listens on `http://127.0.0.1:2048` by default. The port can be configured via:

- **Environment Variables**: Set `PORT=2048` or `DEFAULT_FASTAPI_PORT=2048` in the `.env` file
- **Command-line Parameters**: Use the `--server-port` parameter
- **GUI Launcher**: Configure the port directly in the graphical interface

It's recommended to use the `.env` file for configuration management. See [Environment Configuration Guide](environment-configuration.md) for details.

## API Key Configuration

### key.txt File Configuration

The project uses the `auth_profiles/key.txt` file to manage API keys:

**File Location**: `key.txt` file in the project root directory

**File Format**: One API key per line, supports blank lines and comments

```
your-api-key-1
your-api-key-2
# This is a comment line, will be ignored

another-api-key
```

**Auto-creation**: If the `key.txt` file doesn't exist, the system will automatically create an empty file

### Key Management Methods

#### Manual File Editing

Directly edit the `key.txt` file to add or remove keys:

```bash
# Add key
echo "your-new-api-key" >> key.txt

# View current keys (be careful with security)
cat key.txt
```

#### Web UI Management

In the "Settings" tab of the Web UI, you can:

- Validate key validity
- View the list of keys configured on the server (requires prior validation)
- Test specific keys

### Key Validation Mechanism

**Validation Logic**:

- If `key.txt` is empty or doesn't exist, API key validation is not required
- If keys are configured, all API requests require a valid key
- Key validation supports two authentication header formats

**Security Features**:

- Keys are masked in logs (e.g., `abcd****efgh`)
- Key list in Web UI is also masked for display
- Supports minimum length validation (at least 8 characters)

## API Authentication Flow

### Bearer Token Authentication

The project supports standard OpenAI-compatible authentication methods:

**Primary Authentication Method** (recommended):

```bash
Authorization: Bearer your-api-key
```

**Alternative Authentication Method** (backward compatible):

```bash
X-API-Key: your-api-key
```

### Authentication Behavior

**When No Keys Configured**:

- All API requests don't require authentication
- `/api/info` endpoint displays `"api_key_required": false`

**When Keys Configured**:

- All `/v1/*` path API requests require a valid key
- Excluded paths: `/v1/models`, `/health`, `/docs`, etc. (public endpoints)
- Authentication failure returns `401 Unauthorized` error

### Client Configuration Examples

#### curl Example

```bash
# Using Bearer token
curl -X POST http://127.0.0.1:2048/v1/chat/completions \
  -H "Authorization: Bearer your-api-key" \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Hello"}]}'

# Using X-API-Key header
curl -X POST http://127.0.0.1:2048/v1/chat/completions \
  -H "X-API-Key: your-api-key" \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Hello"}]}'
```

#### Python requests Example

```python
import requests

headers = {
    "Authorization": "Bearer your-api-key",
    "Content-Type": "application/json"
}

data = {
    "messages": [{"role": "user", "content": "Hello"}]
}

response = requests.post(
    "http://127.0.0.1:2048/v1/chat/completions",
    headers=headers,
    json=data
)
```

## API Endpoints

### Chat Interface

**Endpoint**: `POST /v1/chat/completions`

- Request body is compatible with OpenAI API, requires `messages` array.
- `model` field is now used to specify the target model, the proxy will attempt to switch to that model in the AI Studio page. If empty or the proxy's default model name, uses the currently active model in AI Studio.
- `stream` field controls streaming (`true`) or non-streaming (`false`) output.
- Now supports parameters like `temperature`, `max_output_tokens`, `top_p`, `stop`, `reasoning_effort`, etc. The proxy will attempt to apply them in the AI Studio page.
- **Requires Authentication**: If API keys are configured, this endpoint requires valid authentication headers.

#### Thinking Mode Control (reasoning_effort parameter)

The `reasoning_effort` parameter controls AI Studio's thinking mode and budget. Supports three usage scenarios:

**Scenario 1: Disable Thinking Mode**

```json
{
  "reasoning_effort": 0     // Integer 0
}
```
or
```json
{
  "reasoning_effort": "0"   // String "0"
}
```

Behavior:
- Turns off main thinking switch, completely disables thinking mode
- If main switch unavailable (some model versions), sets budget to 0 as fallback, web page automatically sets to lowest budget

**Scenario 2: Enable Thinking with Budget Limit**

Using preset values:
```json
{
  "reasoning_effort": "low"      // 1000 tokens
  // or "medium"   (8000 tokens)
  // or "high"     (24000 tokens)
}
```

Using specific values:
```json
{
  "reasoning_effort": 5000       // Integer, sets specific token budget
}
```
or
```json
{
  "reasoning_effort": "3000"     // String numeric also supported
}
```

Behavior:
- Enables main thinking switch
- Enables manual budget limit
- Sets specific budget value

**Scenario 3: Enable Thinking Without Budget Limit**

```json
{
  "reasoning_effort": "none"     // String "none"
}
```
or
```json
{
  "reasoning_effort": -1         // Integer -1
}
```
or
```json
{
  "reasoning_effort": "-1"       // String "-1"
}
```

Behavior:
- Enables main thinking switch
- Disables manual budget limit, lets model think freely

**Default Behavior**

If `reasoning_effort` parameter is not specified, will use server default configuration (controlled by environment variables `ENABLE_THINKING_BUDGET` and `DEFAULT_THINKING_BUDGET`).

**Parameter Format Notes**

- Case insensitive: `"low"`, `"Low"`, `"LOW"` have same effect
- Supports spaces: `" medium "`, `" 3000 "` will automatically trim spaces
- Type flexible: Numeric can be integer or string format

#### Example (curl, non-streaming, with parameters)

```bash
curl -X POST http://127.0.0.1:2048/v1/chat/completions \
-H "Content-Type: application/json" \
-d '{
  "model": "gemini-2.5-pro",
  "messages": [
    {"role": "system", "content": "Be concise."},
    {"role": "user", "content": "What is the capital of France?"}
  ],
  "stream": false,
  "temperature": 0.7,
  "max_output_tokens": 150,
  "top_p": 0.9,
  "stop": ["\n\nUser:"],
  "reasoning_effort": "medium"
}'
```

#### Example (curl, using thinking mode, no budget limit)

```bash
curl -X POST http://127.0.0.1:2048/v1/chat/completions \
-H "Content-Type: application/json" \
-d '{
  "model": "gemini-flash-latest",
  "messages": [
    {"role": "user", "content": "Explain the principles of quantum entanglement and consider its applications in quantum computing"}
  ],
  "stream": false,
  "reasoning_effort": "none"
}'
```

#### Example (curl, streaming, with parameters)

```bash
curl -X POST http://127.0.0.1:2048/v1/chat/completions \
-H "Content-Type: application/json" \
-d '{
  "model": "gemini-2.5-pro",
  "messages": [
    {"role": "user", "content": "Write a short story about a cat."}
  ],
  "stream": true,
  "temperature": 0.9,
  "top_p": 0.95,
  "stop": []
}' --no-buffer
```

#### Example (Python requests)

```python
import requests
import json

API_URL = "http://127.0.0.1:2048/v1/chat/completions"
headers = {"Content-Type": "application/json"}
data = {
    "model": "gemini-2.5-flash-latest",
    "messages": [
        {"role": "user", "content": "Translate 'hello' to Spanish."}
    ],
    "stream": False, # or True for streaming
    "temperature": 0.5,
    "max_output_tokens": 100,
    "top_p": 0.9,
    "stop": ["\n\nHuman:"]
}

response = requests.post(API_URL, headers=headers, json=data, stream=data["stream"])

if data["stream"]:
    for line in response.iter_lines():
        if line:
            decoded_line = line.decode('utf-8')
            if decoded_line.startswith('data: '):
                content = decoded_line[len('data: '):]
                if content.strip() == '[DONE]':
                    print("\nStream finished.")
                    break
                try:
                    chunk = json.loads(content)
                    delta = chunk.get('choices', [{}])[0].get('delta', {})
                    print(delta.get('content', ''), end='', flush=True)
                except json.JSONDecodeError:
                    print(f"\nError decoding JSON: {content}")
            elif decoded_line.startswith('data: {'): # Handle potential error JSON
                try:
                    error_data = json.loads(decoded_line[len('data: '):])
                    if 'error' in error_data:
                        print(f"\nError from server: {error_data['error']}")
                        break
                except json.JSONDecodeError:
                     print(f"\nError decoding error JSON: {decoded_line}")
else:
    if response.status_code == 200:
        print(json.dumps(response.json(), indent=2))
    else:
        print(f"Error: {response.status_code}\n{response.text}")
```

### Model List

**Endpoint**: `GET /v1/models`

- Returns the list of available models detected on the AI Studio page, as well as a default model entry for the proxy itself.
- Now attempts to dynamically fetch the model list from AI Studio. If fetching fails, returns a fallback model.
- Supports [`excluded_models.txt`](../excluded_models.txt) file to exclude specific model IDs from the list.
- Injected model feature is no longer supported

### API Information

**Endpoint**: `GET /api/info`

- Returns API configuration information such as Base URL and model name.

### Health Check

**Endpoint**: `GET /health`

- Returns server running status (Playwright, browser connection, page status, Worker status, queue length).

### Queue Status

**Endpoint**: `GET /v1/queue`

- Returns detailed information about the current request queue.

### Cancel Request

**Endpoint**: `POST /v1/cancel/{req_id}`

- Attempts to cancel requests still waiting in the queue for processing.

### API Key Management Endpoints

#### Get Key List

**Endpoint**: `GET /api/keys`

- Returns the list of all API keys configured on the server
- **Note**: Server returns complete keys, masking is handled by Web UI frontend
- **No Authentication Required**: This endpoint doesn't require API key authentication

#### Test Key

**Endpoint**: `POST /api/keys/test`

- Validates whether a specified API key is valid
- Request body: `{"key": "your-api-key"}`
- Returns: `{"success": true, "valid": true/false, "message": "..."}`
- **No Authentication Required**: This endpoint doesn't require API key authentication

#### Add Key

**Endpoint**: `POST /api/keys`

- Adds a new API key to the server
- Request body: `{"key": "your-new-api-key"}`
- Key requirements: At least 8 characters, cannot duplicate
- **No Authentication Required**: This endpoint doesn't require API key authentication

#### Delete Key

**Endpoint**: `DELETE /api/keys`

- Deletes a specified API key from the server
- Request body: `{"key": "key-to-delete"}`
- **No Authentication Required**: This endpoint doesn't require API key authentication

## Configure Client (Open WebUI Example)

1. Open Open WebUI.
2. Go to "Settings" -> "Connections".
3. In the "Models" section, click "Add Model".
4. **Model Name**: Enter your desired name, e.g., `aistudio-gemini-py`.
5. **API Base URL**: Enter the proxy server address, e.g., `http://127.0.0.1:2048/v1` (if server is on another machine, replace `127.0.0.1` with its IP and ensure the port is accessible).
6. **API Key**: Leave blank or enter any character (server doesn't validate).
7. Save settings.
8. Now you should be able to select the model you configured in step 1 in Open WebUI and start chatting. If previously configured, may need to refresh or reselect the model to apply the new API base address.

## Important Notes

### Three-tier Response Acquisition Mechanism & Parameter Control

- **Response Acquisition Priority**: The project uses a three-tier response acquisition mechanism to ensure high availability and best performance:

  1. **Integrated Streaming Proxy Service (Stream Proxy)**:
     - Enabled by default, listens on port `3120` (configurable via `STREAM_PORT` in `.env` file)
     - Provides best performance and stability, directly processes AI Studio requests
     - Supports basic parameter passing, no browser interaction needed
  2. **External Helper Service**:
     - Optional configuration, enabled via `--helper <endpoint_url>` parameter or `.env` configuration
     - Requires valid authentication file (`auth_profiles/active/*.json`) to extract `SAPISID` Cookie
     - Serves as backup for streaming proxy
  3. **Playwright Page Interaction**:
     - Final fallback, obtains responses through browser automation
     - Supports complete parameter control and model switching
     - Obtains responses by simulating user operations (edit/copy buttons)

- **Parameter Control Details**:

  - **Streaming Proxy Mode**: Supports basic parameters (`model`, `temperature`, `max_tokens`, etc.), optimal performance
  - **Helper Service Mode**: Parameter support depends on specific implementation of external Helper service
  - **Playwright Mode**: Full support for all parameters, including `temperature`, `max_output_tokens`, `top_p`, `stop`, `reasoning_effort`, `tools`, etc.

- **Model Management**:

  - `model` field in API requests is used to switch models in AI Studio page
  - Supports dynamic model list fetching and model ID validation
  - [`excluded_models.txt`](../excluded_models.txt) file can exclude specific model IDs

- **🆕 Script Injection Feature v3.0**:
  - Uses Playwright native network interception, 100% reliability
  - Directly parses model data from userscript, no config file maintenance needed
  - Frontend-backend model data completely synchronized, injected models marked as `"injected": true`
  - See [Script Injection Guide](script_injection_guide.md) for details

### Client Manages History

**Client manages history, proxy doesn't support in-UI editing**: The client is responsible for maintaining the complete chat history and sending it to the proxy. The proxy server itself doesn't support editing or forking historical messages within the AI Studio interface; it always processes the complete message list sent by the client and then sends it to the AI Studio page.

## Compatibility Notes

### Python Version Compatibility

- **Recommended Version**: Python 3.10+ or 3.11+ (recommended for production)
- **Minimum Requirement**: Python 3.9 (all features fully supported)
- **Docker Environment**: Python 3.10 (default version in container)
- **Fully Supported**: Python 3.9, 3.10, 3.11, 3.12, 3.13
- **Dependency Management**: Managed via Poetry, ensures version consistency

### API Compatibility

- **OpenAI API**: Fully compatible with OpenAI v1 API standard, supports all mainstream clients
- **FastAPI**: Based on version 0.115.12, includes latest performance optimizations and feature enhancements
- **HTTP Protocol**: Supports HTTP/1.1 and HTTP/2, complete async processing
- **Authentication Method**: Supports Bearer Token and X-API-Key header authentication, OpenAI standard compatible
- **Streaming Response**: Full support for Server-Sent Events (SSE) streaming output

## Next Steps

After API usage configuration is complete, please refer to:

- [Web UI Guide](webui-guide.md)
- [Troubleshooting Guide](troubleshooting.md)
- [Logging Control Guide](logging-control.md)
