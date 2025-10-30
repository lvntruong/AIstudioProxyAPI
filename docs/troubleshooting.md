# Troubleshooting Guide

This document provides solutions and debugging methods for common issues in the AI Studio Proxy API project, covering installation, configuration, runtime, API usage, and more.

## Quick Diagnostics

Before diving into specific issues, you can perform a quick diagnosis:

### 1. Check Service Status

```bash
# Check if service is running normally
curl http://127.0.0.1:2048/health

# Check API information
curl http://127.0.0.1:2048/api/info
```

### 2. Check Configuration Files

```bash
# Check if .env file exists
ls -la .env

# Check key configuration items
grep -E "(PORT|SCRIPT_INJECTION|LOG_LEVEL)" .env
```

### 3. View Logs

```bash
# View latest logs
tail -f logs/app.log

# View error logs
grep -i error logs/app.log
```

## Installation Issues

### Python Version Compatibility Issues

**Python version too low**:

- **Minimum requirement**: Python 3.9+
- **Recommended version**: Python 3.10+ or 3.11+
- **Check version**: `python --version`

**Common version issues**:

```bash
# Errors that may occur with Python 3.8 or lower versions
TypeError: 'type' object is not subscriptable
SyntaxError: invalid syntax (type hint related)

# Solution: Upgrade Python version
# macOS (using Homebrew)
brew install python@3.11

# Ubuntu/Debian
sudo apt update && sudo apt install python3.11

# Windows: Download and install from python.org
```

**Virtual environment version issues**:

```bash
# Check Python version in virtual environment
python -c "import sys; print(sys.version)"

# Create virtual environment with specified version
python3.11 -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate  # Windows
```

### `pip install camoufox[geoip]` Failure

- May be due to network issues or missing compilation environment. Try installing without `[geoip]` (`pip install camoufox`).

### `camoufox fetch` Failure

- Common causes are network issues or SSL certificate verification failure.
- You can try running the [`python fetch_camoufox_data.py`](../fetch_camoufox_data.py) script, which will attempt to download with SSL verification disabled (has security risks, only use when you trust the network environment).

### `playwright install-deps` Failure

- Usually due to Linux system missing necessary libraries. Read the error message carefully and install missing system packages as prompted (such as `libgbm-dev`, `libnss3`, etc.).

## Startup Issues

### `launch_camoufox.py` Startup Error

- Check if Camoufox has been correctly downloaded via `camoufox fetch`.
- View terminal output for specific error messages from the Camoufox library.
- Ensure no other conflicting Camoufox or Playwright processes.

### Port Already in Use

If [`server.py`](../server.py) startup indicates port (`2048`) is already in use:

- If using [`gui_launcher.py`](../gui_launcher.py) to start, it will automatically detect and prompt to terminate the occupying process.
- Manually find and terminate the occupying process:

  ```bash
  # Windows
  netstat -ano | findstr 2048

  # Linux/macOS
  lsof -i :2048
  ```

- Or modify the `--server-port` parameter of [`launch_camoufox.py`](../launch_camoufox.py).

### Camoufox Proxy Error at Startup

**Problem symptom**: Camoufox fails to start when proxy environment variables are not configured:

```
Error: proxy: expected object, got null
```

**Cause**: Camoufox 0.4.11's utils.py unconditionally passes the proxy parameter to Playwright, even when the value is None.

**Fix method**: Modify the Camoufox source code file:

```
/usr/local/lib/python3.10/site-packages/camoufox/utils.py
```

In the `launch_options` function, change:

```python
return {
    ...
    "proxy": proxy,
    ...
}
```

to:

```python
result = {
    ...  # Remove "proxy": proxy, keep other configurations
}
if proxy is not None:
    result["proxy"] = proxy
return result
```

## Authentication Issues

### Authentication Failure (Especially in Headless Mode)

**Most common**: `.json` files under `auth_profiles/active/` have expired or are invalid.

**Solution**:

1. Delete files under `active`
2. Re-run [`python launch_camoufox.py --debug`](../launch_camoufox.py) to generate new authentication files
3. Move new files to `active` directory
4. Confirm only one `.json` file exists in the `active` directory

### Check Authentication Status

- View [`server.py`](../server.py) logs (can be viewed through Web UI log sidebar, or `logs/app.log`)
- Check if login redirect is explicitly mentioned

## Streaming Proxy Service Issues

### Port Conflict

Ensure the port used by the streaming proxy service (`3120` or custom `--stream-port`) is not occupied by other applications.

### Proxy Configuration Issues

**Recommended .env configuration method**:

```env
# Unified proxy configuration
UNIFIED_PROXY_CONFIG=http://127.0.0.1:7890
# Or disable proxy
UNIFIED_PROXY_CONFIG=
```

**Common issues**:

- **Proxy not effective**: Ensure `UNIFIED_PROXY_CONFIG` is set in `.env` file or use the `--internal-camoufox-proxy` parameter
- **Proxy conflict**: Use `UNIFIED_PROXY_CONFIG=` or `--internal-camoufox-proxy ''` to explicitly disable proxy
- **Proxy connection failure**: Check if proxy server is available and if proxy address format is correct

### Three-Layer Response Acquisition Mechanism Issues

**Streaming response interruption**:

- Check integrated streaming proxy status (port 3120)
- Try disabling streaming proxy for testing: set `STREAM_PORT=0` in `.env`
- Check `/health` endpoint to understand each layer's status

**Response acquisition failure**:

1. **First layer failure**: Check if streaming proxy service is running normally
2. **Second layer failure**: Verify Helper service configuration and authentication files
3. **Third layer failure**: Check Playwright browser connection status

See [Detailed Streaming Processing Modes](streaming-modes.md) for details.

### Self-Signed Certificate Management

The integrated streaming proxy service generates self-signed root certificates in the `certs` folder.

**Certificate deletion and regeneration**:

- You can delete the root certificate (`ca.crt`, `ca.key`) from the `certs` directory, and the code will regenerate them on next startup
- **Important**: When deleting the root certificate, **it is strongly recommended to also delete all other files in the `certs` directory** to avoid trust chain errors

## API Request Issues

### 5xx / 499 Errors

- **503 Service Unavailable**: [`server.py`](../server.py) not fully ready
- **504 Gateway Timeout**: AI Studio response is slow or processing timeout
- **502 Bad Gateway**: AI Studio page returned an error. Check `errors_py/` snapshots
- **500 Internal Server Error**: [`server.py`](../server.py) internal error. Check logs and `errors_py/` snapshots
- **499 Client Closed Request**: Client disconnected prematurely

### Client Cannot Connect

- Confirm API base URL is configured correctly (`http://<server_IP_or_localhost>:port/v1`, default port 2048)
- Check [`server.py`](../server.py) logs for errors

### AI Response Incomplete/Format Error

- AI Studio Web UI output is unstable. Check `errors_py/` snapshots

## Page Interaction Issues

### Automatic Context Clearing Failure

- Check warnings in main server logs
- Likely due to AI Studio page updates causing CSS selectors in [`config/selectors.py`](../config/selectors.py) to become invalid
- Check `errors_py/` snapshots, compare with actual page elements to update selector constants

### AI Studio Page Update Causes Feature Failure

If AI Studio updates its webpage structure or CSS class names:

1. Check warnings or errors in main server logs
2. Check error snapshots in the `errors_py/` directory
3. Compare with actual page elements, update corresponding CSS selector constants in [`config/selectors.py`](../config/selectors.py)

### Model Parameter Settings Not Effective

This may be because `isAdvancedOpen` in the AI Studio page's `localStorage` is not correctly set to `true`:

- The proxy service will attempt to automatically correct these settings and reload the page at startup
- If the problem persists, try clearing browser cache and `localStorage` and then restart the proxy service

## Web UI Issues

### Cannot Display Logs or Server Information

- Check browser developer tools (F12) console and network tabs for errors
- Confirm WebSocket connection (`/ws/logs`) is successfully established
- Confirm `/health` and `/api/info` endpoints are accessible

## API Key Related Issues

### key.txt File Issues

**File does not exist or is empty**:

- System will automatically create an empty `auth_profiles/key.txt` file
- Empty file means no API key verification required
- If verification is needed, manually add keys to the file

**File permission issues**:

```bash
# Check file permissions
ls -la key.txt

# Fix permission issues
chmod 644 key.txt
```

**File format issues**:

- Ensure one key per line, no extra spaces
- Supports blank lines and comment lines starting with `#`
- Save file using UTF-8 encoding

### API Authentication Failure

**401 Unauthorized error**:

- Check if request header includes correct authentication information
- Verify key exists in `key.txt` file
- Confirm using correct authentication header format:
  ```bash
  Authorization: Bearer your-api-key
  # or
  X-API-Key: your-api-key
  ```

**Key verification logic**:

- If `key.txt` is empty, all requests do not require authentication
- If `key.txt` has content, all `/v1/*` requests require authentication
- Excluded paths: `/v1/models`, `/health`, `/docs`, etc.

### Web UI Key Management Issues

**Cannot verify key**:

- Check input key format, ensure at least 8 characters
- Confirm the key is included in the `key.txt` file on the server
- Check network connection, confirm `/api/keys/test` endpoint is accessible

**Verification successful but cannot view key list**:

- Check browser console for JavaScript errors
- Confirm `/api/keys` endpoint returns correct JSON format data
- Try refreshing the page and re-verifying

**Verification status lost**:

- Verification status is only valid in the current browser session
- Closing browser or tab will lose verification status
- Need to re-verify to view key list

**Key display abnormal**:

- Confirm server returned key data format is correct
- Check if key masking display function is working normally
- Verify `maskApiKey` function is executing correctly

### Client Configuration Issues

**Open WebUI configuration**:

- API Base URL: `http://127.0.0.1:2048/v1`
- API Key: Enter a valid key or leave blank (if server does not require authentication)
- Confirm port number matches the actual server listening port

**Other client configuration**:

- Check if client supports `Authorization: Bearer` authentication header
- Confirm client correctly handles 401 authentication errors
- Verify client timeout settings are reasonable

### Key Management Best Practices

**Security recommendations**:

- Regularly rotate API keys
- Do not expose complete keys in logs or public places
- Use sufficiently complex keys (recommended 16+ characters)
- Limit key usage scope and permissions

**Backup recommendations**:

- Regularly backup `key.txt` file
- Record key creation time and purpose
- Establish key rotation mechanism

### Chat Function Issues

- **Receive 401 error after sending message**: API key authentication failed, need to re-verify key
- **Cannot send empty message**: This is a normal security mechanism
- **Chat request failed**: Check network connection, confirm server is running normally

## Script Injection Issues 🆕

### Script Injection Feature Not Enabled

**Check configuration**:

```bash
# Check configuration in .env file
grep SCRIPT_INJECTION .env
grep USERSCRIPT_PATH .env
```

**Common issues**:

- `ENABLE_SCRIPT_INJECTION=false` - Feature is disabled
- Script file path is incorrect
- Script file does not exist or cannot be read

**Solution**:

```bash
# Enable script injection
echo "ENABLE_SCRIPT_INJECTION=true" >> .env

# Check if script file exists
ls -la browser_utils/more_modles.js

# Check file permissions
chmod 644 browser_utils/more_modles.js
```

### Models Not Displayed in List

**Frontend check**:

1. Open browser developer tools (F12)
2. Check console for JavaScript errors
3. Check model list requests in network tab

**Backend check**:

```bash
# View script injection related logs
python launch_camoufox.py --debug | grep -i "script\|inject\|model"

# Check API response
curl http://localhost:2048/v1/models | jq '.data[] | select(.injected == true)'
```

**Common causes**:

- Script format error, cannot parse `MODELS_TO_INJECT` array
- Network interception failure, script injection not effective
- Model name format is incorrect

### Script Parsing Failure

**Check script format**:

```javascript
// Ensure script contains correct model array format
const MODELS_TO_INJECT = [
  {
    name: "models/your-model-name",
    displayName: "Your Model Display Name",
    description: "Model description",
  },
];
```

**Debugging steps**:

1. Verify JavaScript syntax of script file
2. Check if model array format is correct
3. Confirm model names start with `models/`

### Network Interception Failure

**Check Playwright status**:

- Confirm browser context is created normally
- Check if network routes are set correctly
- Verify request URL matching rules

**Debugging method**:

```bash
# Enable verbose logs to view network interception status
export DEBUG_LOGS_ENABLED=true
python launch_camoufox.py --debug
```

**Common errors**:

- Browser context creation failure
- Network route setup abnormal
- Request URL does not match interception rules

### Model Parsing Issues

**Script format error**:

```bash
# Check script file syntax
node -c browser_utils/more_modles.js
```

**File permission issues**:

```bash
# Check file permissions
ls -la browser_utils/more_modles.js

# Fix permissions
chmod 644 browser_utils/more_modles.js
```

**Script file does not exist**:

- System will silently skip non-existent script files
- Check `USERSCRIPT_PATH` environment variable setting
- Ensure script file contains valid `MODELS_TO_INJECT` array

### Performance Issues

**Script injection delay**:

- Network interception may add slight delay
- Large number of model injections may affect page loading
- Recommend limiting injected model count (< 20)

**Memory usage**:

- Script content is cached in memory
- Large script files may increase memory usage
- Regularly restart service to free memory

### Debugging Tips

**Enable verbose logs**:

```bash
# Add to .env file
DEBUG_LOGS_ENABLED=true
TRACE_LOGS_ENABLED=true
SERVER_LOG_LEVEL=DEBUG
```

**Check injection status**:

```bash
# View script injection related log output
tail -f logs/app.log | grep -i "script\|inject"
```

**Verify model injection**:

```bash
# Check model list returned by API
curl -s http://localhost:2048/v1/models | jq '.data[] | select(.injected == true) | {id, display_name}'
```

### Disable Script Injection

If you encounter serious issues, you can temporarily disable script injection:

```bash
# Method 1: Modify .env file
echo "ENABLE_SCRIPT_INJECTION=false" >> .env

# Method 2: Use environment variable
export ENABLE_SCRIPT_INJECTION=false
python launch_camoufox.py --headless

# Method 3: Delete script file (temporary)
mv browser_utils/more_modles.js browser_utils/more_modles.js.bak
```

## Logs and Debugging

### View Detailed Logs

- `logs/app.log`: Detailed FastAPI server logs
- `logs/launch_app.log`: Launcher logs
- Web UI right sidebar: Displays real-time logs at `INFO` level and above

### Environment Variable Control

You can control log verbosity through environment variables:

```bash
# Set log level
export SERVER_LOG_LEVEL=DEBUG

# Enable detailed debug logs
export DEBUG_LOGS_ENABLED=true

# Enable trace logs (usually not needed)
export TRACE_LOGS_ENABLED=true
```

### Error Snapshots

When errors occur, screenshots and HTML will be automatically saved in the `errors_py/` directory, which are very helpful for debugging.

## Performance Issues

### Asyncio Related Errors

You may see some error messages related to `asyncio` in the logs, especially when network connection is unstable. If core proxy functionality is still available, these errors may not directly affect main functionality.

### First Access to New Host Performance Issues

When accessing a new HTTPS host for the first time through the streaming proxy, the service needs to dynamically generate certificates, which can be time-consuming. Once the certificate is generated and cached, subsequent accesses will be significantly faster.

## Getting Help

If the issue remains unresolved:

1. Check the project's [GitHub Issues](https://github.com/CJackHwang/AIstudioProxyAPI/issues)
2. Submit a new Issue including:
   - Detailed error description
   - Relevant log file contents
   - System environment information
   - Steps to reproduce

## Next Steps

After completing troubleshooting, please refer to:

- [Script Injection Guide](script_injection_guide.md) - Detailed script injection feature instructions
- [Logging Control Guide](logging-control.md)
- [Advanced Configuration Guide](advanced-configuration.md)
