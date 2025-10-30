# AI Studio Proxy Server (Javascript Version - DEPRECATED)

**⚠️ Warning: This Javascript version (`server.cjs`, `auto_connect_aistudio.cjs`) has been deprecated and is no longer maintained. We recommend using the Python version in the project root directory, which adopts a modular architecture design with better stability and maintainability.**

**📖 View Latest Documentation**: Please refer to [`README.md`](../README.md) in the project root directory for complete usage instructions for the current Python version.

---

[Click to view project demonstration video](https://drive.google.com/file/d/1efR-cNG2CNboNpogHA1ASzmx45wO579p/view?usp=drive_link)

This is a Node.js + Playwright server that accesses the Google AI Studio web version by simulating the OpenAI API, with seamless interaction forwarding Gemini conversations. This allows OpenAI API-compatible clients (such as Open WebUI, NextChat, etc.) to use AI Studio's unlimited quota and capabilities.

## ✨ Features (Javascript Version)

*   **OpenAI API Compatible**: Provides `/v1/chat/completions` and `/v1/models` endpoints, compatible with most OpenAI clients.
*   **Streaming Response**: Supports `stream=true` for typewriter effect.
*   **Non-streaming Response**: Supports `stream=false` for one-time complete JSON response.
*   **System Prompt**: Supports passing system prompts through the `system` role in the `messages` array or an additional `system_prompt` field in the request body.
*   **Internal Prompt Optimization**: Automatically wraps user input, guiding AI Studio to output specific formats (Markdown code blocks for streaming, JSON for non-streaming), including start marker `<<<START_RESPONSE>>>` for parsing.
*   **Auto-connect Script (`auto_connect_aistudio.cjs`)**:
    *   Automatically finds and launches Chrome/Chromium browser with debug port enabled, **and sets specific window width (460px)** to optimize layout, ensuring "Clear chat" button visibility.
    *   Automatically detects and attempts to connect to existing Chrome debug instances.
    *   Provides interactive options allowing users to choose connecting to existing instance or auto-terminating conflicting processes.
    *   Automatically finds or opens AI Studio's `New chat` page.
    *   Automatically starts `server.cjs`.
*   **Server (`server.cjs`)**:
    *   Connects to Chrome instance managed by `auto_connect_aistudio.cjs`.
    *   **Auto-clear Context**: When detecting a request from client might be a "new conversation" (based on message history length), automatically simulates clicking "Clear chat" button and its confirmation dialog on AI Studio page, and verifies clearing effect for better session isolation.
    *   Handles API requests through Playwright operations on AI Studio page.
    *   Parses AI Studio responses and extracts valid content.
    *   Provides simple Web UI (`/`) for basic testing.
    *   Provides health check endpoint (`/health`).
*   **Error Snapshots**: Automatically saves page screenshots and HTML in `errors/` directory in project root when Playwright operations, response parsing, or **clear chat** errors occur for debugging. (Note: Python version error snapshots in `errors_py/`)
*   **Dependency Detection**: Both scripts check required dependencies on startup and provide installation guidance.
*   **Cross-platform Design**: Designed to support macOS, Linux, and Windows (WSL recommended).

## ⚠️ Important Notes (Javascript Version)

*   **Unofficial Project**: This project is unrelated to Google, relies on automating the AI Studio Web interface, and may break if AI Studio page updates.
*   **Auto-clear Functionality Fragility**: Auto-clear context functionality relies on precise UI element selectors (`CLEAR_CHAT_BUTTON_SELECTOR`, `CLEAR_CHAT_CONFIRM_BUTTON_SELECTOR` in `server.cjs`). If AI Studio page structure changes, this functionality may fail and require updating these selectors.
*   **No Support for History Editing/Forking**: Even with new conversation context clearing implemented, this proxy still cannot support clients editing historical messages and regenerating conversations from that point. AI Studio's internal conversation history is linear.
*   **Fixed Window Width**: `auto_connect_aistudio.cjs` launches Chrome window with fixed width (460px) to ensure clear button visibility.
*   **Security**: Chrome is launched with remote debugging port enabled (default `8848`). Ensure this port is only used in trusted network environments, or restrict access through firewall rules. Never expose this port to public networks.
*   **Stability**: Due to reliance on browser automation, stability is not as good as official APIs. Long-running or frequent requests may cause page unresponsiveness or connection interruption, possibly requiring browser or server restart.
*   **AI Studio Limitations**: AI Studio itself may have request rate limits, content policy restrictions, etc. The proxy server cannot bypass these limitations.
*   **Parameter Configuration**: **Parameters like model selection, temperature, output length, etc., need to be adjusted directly in the right-side settings panel of the AI Studio page. This proxy server currently does not process or forward these parameters passed through API requests.** You need to pre-configure desired models and parameters in AI Studio Web UI.

## 🛠️ Configuration (Javascript Version)

Although frequent modifications are not recommended, understanding the following constants may help understand script behavior or make adjustments in special cases:

**`auto_connect_aistudio.cjs`:**

*   `DEBUGGING_PORT`: (default `8848`) Remote debugging port used when Chrome browser starts.
*   `TARGET_URL`: (default `'https://aistudio.google.com/prompts/new_chat'`) AI Studio page the script tries to open or navigate to.
*   `SERVER_SCRIPT_FILENAME`: (default `'server.cjs'`) API server filename automatically started by this script.
*   `CONNECT_TIMEOUT_MS`: (default `20000`) Timeout for connecting to Chrome debug port (milliseconds).
*   `NAVIGATION_TIMEOUT_MS`: (default `35000`) Timeout for Playwright waiting for page navigation completion (milliseconds).
*   `--window-size=460,...`: Parameter passed when launching Chrome, fixed width to ensure UI element (like clear button) position is relatively stable.

**`server.cjs`:**

*   `SERVER_PORT`: (default `2048`) Port the API server listens on.
*   `AI_STUDIO_URL_PATTERN`: (default `'aistudio.google.com/'`) URL fragment to identify AI Studio pages.
*   `RESPONSE_COMPLETION_TIMEOUT`: (default `300000`) Total timeout waiting for AI Studio response completion (milliseconds, 5 minutes).
*   `POLLING_INTERVAL`: (default `300`) Interval for polling AI Studio page status (milliseconds).
*   `SILENCE_TIMEOUT_MS`: (default `3000`) Silence timeout to determine if AI Studio stopped outputting (milliseconds).
*   `CLEAR_CHAT_VERIFY_TIMEOUT_MS`: (default `5000`) Timeout waiting and verifying clear chat operation completion (milliseconds).
*   **CSS Selectors**: (`INPUT_SELECTOR`, `SUBMIT_BUTTON_SELECTOR`, `RESPONSE_CONTAINER_SELECTOR`, `LOADING_SPINNER_SELECTOR`, `ERROR_TOAST_SELECTOR`, `CLEAR_CHAT_BUTTON_SELECTOR`, `CLEAR_CHAT_CONFIRM_BUTTON_SELECTOR`) These constants define selectors used to find page elements. **Modifying these values requires frontend knowledge, and if AI Studio page updates, these are most likely parts needing adjustment.**

## ⚙️ Internal Prompt Processing (Javascript Version)

To enable the proxy to parse AI Studio output, `server.cjs` wraps your Prompt before sending to AI Studio, adding specific instructions requiring AI to:

1.  **For non-streaming requests (`stream=false`)**: Wrap entire reply in a JSON object, formatted as `{"response": "<<<START_RESPONSE>>>[AI's actual reply]"}`.
2.  **For streaming requests (`stream=true`)**: Wrap entire reply (including start and end) in a Markdown code block (```), and add marker `<<<START_RESPONSE>>>` before actual reply, like:
    ```markdown
    ```
    <<<START_RESPONSE>>>[AI's actual reply part 1]
    [AI's actual reply part 2]
    ...
    ```
    ```

`server.cjs` looks for `<<<START_RESPONSE>>>` marker to extract real reply content. This means the reply you get through API has gone through this internal processing flow, and AI Studio page's original output format will be changed.

## 🚀 Getting Started (Javascript Version)

### 1. Prerequisites

*   **Node.js**: v16 or higher.
*   **NPM / Yarn / PNPM**: For installing dependencies.
*   **Google Chrome / Chromium**: Need browser installed.
*   **Google AI Studio Account**: With normal access and usage.

### 2. Installation

1.  **Enter deprecated version directory**:
    ```bash
    cd deprecated_javascript_version
    ```

2.  **Install dependencies**:
    According to `package.json` file, scripts need the following core dependencies:
    *   `express`: Web framework for building API server.
    *   `cors`: Handles Cross-Origin Resource Sharing.
    *   `playwright`: Browser automation library.
    *   `@playwright/test`: Playwright's testing library, `server.cjs` uses its `expect` functionality for assertions.

    Install using your package manager:
    ```bash
    npm install
    # or
    yarn install
    # or
    pnpm install
    ```

### 3. Running

Just run the `auto_connect_aistudio.cjs` script to start all services:

```bash
node auto_connect_aistudio.cjs
```

This script will perform the following operations:

1.  **Check Dependencies**: Confirms above Node.js modules are installed and `server.cjs` file exists.
2.  **Check Chrome Debug Port (`8848`)**:
    *   If port is free, tries to automatically find and launch a new Chrome instance (window width fixed at 460px) with remote debugging port open.
    *   If port is occupied, asks user whether to connect to existing instance or try cleaning port then start new instance.
3.  **Connect Playwright**: Attempts to connect to Chrome's debug port (`http://127.0.0.1:8848`).
4.  **Manage AI Studio Page**: Finds or opens AI Studio's `New chat` page (`https://aistudio.google.com/prompts/new_chat`) and tries to bring to front.
5.  **Start API Server**: If above steps succeed, script automatically starts `node server.cjs` in background.

When `server.cjs` successfully starts and connects to Playwright, you'll see similar output in terminal (from `server.cjs`):

```
=============================================================
          🚀 AI Studio Proxy Server (vX.XX - Queue & Auto Clear) 🚀
=============================================================
🔗 Listening at: http://localhost:2048
   - Web UI (test): http://localhost:2048/
   - API endpoint:   http://localhost:2048/v1/chat/completions
   - Models interface:   http://localhost:2048/v1/models
   - Health check:   http://localhost:2048/health
-------------------------------------------------------------
✅ Playwright connected successfully, service ready!
-------------------------------------------------------------
```
*(Version number may differ)*

At this point, proxy service is ready, listening at `http://localhost:2048`.

### 4. Configure Client (Open WebUI Example)

1.  Open Open WebUI.
2.  Go to "Settings" -> "Connections".
3.  In "Models" section, click "Add Model".
4.  **Model Name**: Enter your desired name, e.g., `aistudio-gemini-cjs`.
5.  **API Base URL**: Enter proxy server address, e.g., `http://localhost:2048/v1` (note including `/v1`).
6.  **API Key**: Leave blank or enter any character (server doesn't validate).
7.  Save settings.
8.  Now you should be able to select `aistudio-gemini-cjs` model in Open WebUI and start chatting.

### 5. Using Test Script (Optional)

This directory provides a `test.js` script for interactive chatting with proxy directly from command line.

1.  **Install Extra Dependencies**: `test.js` uses OpenAI's official Node.js SDK.
    ```bash
    npm install openai
    # or yarn add openai / pnpm add openai
    ```
2.  **Check Configuration**: Open `test.js`, confirm `LOCAL_PROXY_URL` points to your proxy server address (`http://127.0.0.1:2048/v1/`). `DUMMY_API_KEY` can stay unchanged.
3.  **Run Test**: In `deprecated_javascript_version` directory, run:
    ```bash
    node test.js
    ```
    Then you can input questions for testing in command line. Input `exit` to quit.

## 💻 Multi-platform Guide (Javascript Version)

*   **macOS**:
    *   `auto_connect_aistudio.cjs` usually automatically finds Chrome.
    *   Firewall may prompt whether to allow Node.js to accept network connections, please allow.
*   **Linux**:
    *   Ensure `google-chrome-stable` or `chromium-browser` is installed.
    *   If script can't find Chrome, you may need to modify `getChromePath` function in `auto_connect_aistudio.cjs` to manually specify path, or create symbolic link (`/usr/bin/google-chrome`) pointing to actual Chrome executable.
    *   Some Linux distributions may need additional Playwright dependency libraries, see [Playwright Linux Documentation](https://playwright.dev/docs/intro#system-requirements). Running `npx playwright install-deps` may help with installation.
*   **Windows**:
    *   **Strongly recommend using WSL (Windows Subsystem for Linux)**. Following Linux guide in WSL usually works more smoothly.
    *   **Running directly on Windows (not recommended)**:
        *   `auto_connect_aistudio.cjs` may need manual modification of `getChromePath` function to specify Chrome's full path (e.g., `C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe`). Note backslashes in path need escaping (`\\`).
        *   Firewall settings need to allow Node.js and Chrome to listen and connect to ports (`8848` and `2048`).
        *   Due to filesystem and permission differences, may encounter unknown issues, such as port checking or process termination operations (`taskkill`) failing.

## 🔧 Troubleshooting (Javascript Version)

*   **`auto_connect_aistudio.cjs` startup failure or errors**:
    *   **Dependencies not found**: Confirm you ran `npm install` etc.
    *   **Chrome path not found**: Confirm Chrome/Chromium is installed, modify `getChromePath` function or create symbolic link (Linux) as needed.
    *   **Port (`8848`) occupied and cannot auto-clean**: Per script prompt, use system tools (like `lsof -i :8848` / `tasklist | findstr "8848"`) to manually find and terminate process occupying port.
    *   **Playwright connection timeout**: Confirm if Chrome successfully started and listening on `8848` port, whether firewall blocks local connection `127.0.0.1:8848`. Check if `CONNECT_TIMEOUT_MS` in `auto_connect_aistudio.cjs` is sufficient.
    *   **Opening/navigating AI Studio page failed**: Check network connection, try manually opening `https://aistudio.google.com/prompts/new_chat` in browser and completing login. Check if `NAVIGATION_TIMEOUT_MS` is sufficient.
    *   **Window size issues**: If 460px width causes problems, try modifying `--window-size` parameter in `auto_connect_aistudio.cjs`, but this may affect auto-clear functionality.
*   **`server.cjs` startup shows port occupied (`EADDRINUSE`)**:
    *   Check if other programs (including old server instances) are using `2048` port. Close conflicting programs or modify `SERVER_PORT` in `server.cjs`.
*   **Server logs show Playwright not ready or connection failed (after `server.cjs` starts)**:
    *   Usually means Chrome instance started by `auto_connect_aistudio.cjs` unexpectedly closed or unresponsive. Check if Chrome window is still there, if AI Studio page crashed.
    *   Try closing all related processes (`node` and `chrome`), then rerun `node auto_connect_aistudio.cjs`.
    *   Check root directory `errors/` for screenshots and HTML files, they may contain AI Studio page error messages or status.
*   **Client (like Open WebUI) cannot connect or requests fail**: 
    *   Confirm API base URL configured correctly (`http://localhost:2048/v1`).
    *   Check `server.cjs` running terminal for error output.
    *   Ensure client and server on same network, and firewall not blocking connections from client to server `2048` port.
*   **API requests return 5xx errors**: 
    *   **503 Service Unavailable / Playwright not ready**: `server.cjs` cannot connect to Chrome.
    *   **504 Gateway Timeout**: Request processing time exceeded `RESPONSE_COMPLETION_TIMEOUT`. Possibly AI Studio responding slowly or stuck.
    *   **502 Bad Gateway / AI Studio Error**: `server.cjs` detected error prompt (`toast` message) on AI Studio page, or cannot correctly parse AI's response. Check `errors/` snapshots.
    *   **500 Internal Server Error**: `server.cjs` internal uncaught error occurred. Check server logs and `errors/` snapshots.
*   **AI reply incomplete, format error, or contains `<<<START_RESPONSE>>>` marker**: 
    *   AI Studio's Web UI output unstable. Server tries to parse but may fail.
    *   Non-streaming requests: If returned JSON missing `response` field or cannot parse, server may return empty content or raw JSON string. Check `errors/` snapshots to confirm AI Studio page actual output.
    *   Streaming requests: If AI doesn't output Markdown code block or start marker as expected, streaming may interrupt early or contain unexpected content.
    *   Try adjusting Prompt or retrying later.
*   **Auto-clear context failed**:
    *   Server log shows "Error clearing chat or verifying" or "Verify timeout" warnings.
    *   **Reason**: AI Studio webpage updates caused `CLEAR_CHAT_BUTTON_SELECTOR` or `CLEAR_CHAT_CONFIRM_BUTTON_SELECTOR` in `server.cjs` to fail.
    *   **Solution**: Check `errors/` snapshots, use browser developer tools to inspect actual page elements, and update selector constants at top of `server.cjs` file.
    *   **Reason**: Clear operation itself took longer than `CLEAR_CHAT_VERIFY_TIMEOUT_MS`.
    *   **Solution**: If network or machine slow, try appropriately increasing this timeout in `server.cjs`.
