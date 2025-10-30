# Web UI Usage Guide

This project includes a feature-rich modern Web user interface, providing complete functionality including chat testing, status monitoring, and API key management.

## Access Method

Open the server's root address in a browser, default is `http://127.0.0.1:2048/`.

**Port Configuration**:

- Default port: 2048
- Configuration method: Set `PORT=2048` or `DEFAULT_FASTAPI_PORT=2048` in `.env` file
- Command-line override: Use `--server-port` parameter
- GUI configuration: Set directly through graphical launcher

## Main Features

### Chat Interface

- **Basic Chat**: Send messages and receive responses from AI Studio, supports three-tier response acquisition mechanism
- **Markdown Support**: Supports Markdown formatting, code block highlighting, and math formula rendering
- **Automatic API Key Authentication**: Conversation requests automatically include Bearer token authentication, supports local storage
- **Smart Error Handling**: Provides specialized Chinese prompts for 401 authentication errors, quota exceeded, etc.
- **Input Validation**: Prevents sending empty messages, double-checks to ensure content validity
- **Streaming Response**: Supports real-time streaming output, providing ChatGPT-like typewriter effect
- **Client Disconnect Detection**: Intelligently detects client connection status, optimizes resource usage

### Server Information

Switch to the "Server Information" tab to view:

- **API Call Information**: Base URL, model name, authentication status, etc.
- **Service Health Check**: Detailed status from `/health` endpoint, including:
  - Playwright connection status
  - Browser connection status
  - Page ready status
  - Queue worker status
  - Current queue length
- **System Status**: Three-tier response acquisition mechanism status
- **Real-time Updates**: Provides "Refresh" button for manual information updates

### Secure API Key Management System

The "Settings" tab provides complete key management functionality:

#### Tiered Permission Viewing System

**How it Works**:

- **Unverified State**: Only displays basic key input interface and prompts
- **After Successful Verification**: Displays complete key management interface, including server key list

**Verification Process**:

1. Enter a valid API key in the key input box
2. Click "Verify Key" button to verify
3. After successful verification, the interface automatically refreshes to display complete functionality
4. Verification status remains valid during browser session

#### Key Management Functions

**Key Verification**:

- Supports validation of any API key's validity
- Successfully verified keys are automatically saved to browser local storage
- Verification failure displays specific error messages

**Key List Viewing**:

- Displays all API keys configured on the server
- All keys are masked for display (format: `xxxx****xxxx`)
- Shows key addition time and status information
- Provides individual key verification buttons

**Security Mechanisms**:

- **Masked Display**: All keys are securely masked to protect sensitive information
- **Session Persistence**: Verification status is only valid in current browser session
- **Local Storage**: Successfully verified keys are saved in browser local storage
- **Reset Function**: Can reset verification status and re-verify keys at any time

#### Key Input Interface

**Auto-save**: Input box content is automatically saved to browser local storage
**Quick Operations**: Supports Enter key for quick verification
**Visibility Toggle**: Provides key visibility toggle button
**Status Indication**: Real-time display of current verification status and key configuration

### Model Settings

The "Model Settings" tab allows users to configure and save (to browser local storage) the following parameters:

- **System Prompt**: Customize model behavior and role guidance
- **Temperature**: Controls randomness of generated text
- **Max Output Tokens**: Limits model single response length
- **Top-P**: Controls core sampling probability threshold
- **Stop Sequences**: Specify one or more sequences that will stop output when model generates them
- Provides "Save Settings" and "Reset to Defaults" buttons

### Model Selector

In the main chat interface, you can select the desired model, which will attempt to switch on the AI Studio backend after selection.

### System Logs

There's an expandable/collapsible sidebar on the right that displays backend logs in real-time via WebSocket (`/ws/logs`):

- Includes log level, timestamp, and message content
- Provides log cleanup button
- For debugging and monitoring

### Theme Toggle

Upper right corner provides "Light"/"Dark" buttons for switching interface theme, preference settings are saved in browser local storage.

### Responsive Design

Interface automatically adjusts layout based on screen size.

## Usage Instructions

### First Use

1. After starting the service, access `http://127.0.0.1:2048/` in browser

2. **API Key Configuration Check**:

   - Visit "Settings" tab to view API key status
   - If displays "API key not required", can use directly
   - If displays "API key required", need to verify key

3. **API Key Verification Process** (if needed):

   - Enter valid API key in "API Key Management" area
   - Click "Verify Key" button to verify
   - After successful verification, interface will automatically refresh, displaying:
     - Successful verification status indication
     - Server's configured key list (masked display)
     - Complete key management functionality

4. **How to Get Keys**:
   - If admin: Can directly view `key.txt` file in `auth_profiles/` directory
   - If user: Need to contact admin for valid API key
   - Key format: String with at least 8 characters

### Daily Use

3. Enter messages in chat interface for conversation testing (will automatically use verified key for authentication)
4. View service status through "Server Information" tab
5. Adjust conversation parameters in "Model Settings" tab
6. Sidebar displays real-time system logs for debugging and monitoring

## Security Mechanism Explanation

- **Tiered Permissions**: Unverified state only shows basic information, complete key management interface displayed after successful verification
- **Session Persistence**: Verification status persists during browser session, no repeated verification needed
- **Secure Display**: All keys are masked to protect sensitive information
- **Reset Function**: Can reset verification status and re-verify keys at any time
- **Auto Authentication**: Conversation requests automatically include authentication header to ensure API call security

## Usage

This Web UI is mainly used for:

- Simple chat testing
- Development debugging
- Quickly verify if proxy is working normally
- Monitor server status
- Securely manage API keys
- Conveniently adjust and test model parameters

## Troubleshooting

### Cannot Display Logs or Server Information

- Check browser developer tools (F12) console and network tab for errors
- Confirm WebSocket connection (`/ws/logs`) is successfully established
- Confirm `/health` and `/api/info` endpoints can be accessed normally and return data

### API Key Management Issues

- **Cannot Verify Key**: Check input key format, confirm server's `auth_profiles/key.txt` file contains valid keys
- **Successful Verification But Cannot View Key List**: Check browser console for JavaScript errors, try refreshing page
- **Verification Status Lost**: Verification status only valid in current browser session, closing browser or tab will lose status
- **Key Display Abnormal**: Confirm `/api/keys` endpoint returns correct JSON format data

### Conversation Function Issues

- **Receive 401 Error After Sending Message**: API key authentication failed, need to re-verify key in settings page
- **Cannot Send Empty Message**: This is normal security mechanism, ensure valid content input before sending
- **Conversation Request Failed**: Check network connection, confirm server is running normally, view browser console and server logs

## Next Steps

After completing Web UI usage, please refer to:

- [API Usage Guide](api-usage.md)
- [Troubleshooting Guide](troubleshooting.md)
