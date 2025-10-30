# First Run and Authentication Setup Guide

To avoid manually logging into AI Studio every time you start, you need to run once in debug mode ([`launch_camoufox.py --debug`](../launch_camoufox.py)) or headful mode via [`gui_launcher.py`](../gui_launcher.py) to generate authentication files.

## Importance of Authentication Files

**Authentication files are key to headless mode**: Headless mode relies on valid `.json` files in the `auth_profiles/active/` directory to maintain login status and access rights. **Files may expire**, requiring periodic manual runs in debug mode ([`launch_camoufox.py --debug`](../launch_camoufox.py)) to log in and save new authentication files for replacement.

## Method 1: Run Debug Mode via Command Line

**Recommended using .env configuration method**:
```env
# .env file configuration
DEFAULT_FASTAPI_PORT=2048
STREAM_PORT=0
LAUNCH_MODE=normal
DEBUG_LOGS_ENABLED=true
```

```bash
# Simplified startup command (recommended)
python launch_camoufox.py --debug

# Traditional command line method (still supported)
python launch_camoufox.py --debug --server-port 2048 --stream-port 0 --helper '' --internal-camoufox-proxy ''
```

**Important Parameter Explanations:**
*   `--debug`: Start in headful mode for initial authentication and debugging
*   `--server-port <port_number>`: Specify the port the FastAPI server listens on (default: 2048)
*   `--stream-port <port_number>`: Start the integrated streaming proxy service port (default: 3120). Set to `0` to disable this service, recommended for first startup
*   `--helper <endpoint_URL>`: Specify the address of the external Helper service. Set to empty string `''` to not use external Helper
*   `--internal-camoufox-proxy <proxy_address>`: Specify proxy for Camoufox browser. Set to empty string `''` to not use proxy
*   **Note**: If enabling streaming proxy service, it's recommended to also configure the `--internal-camoufox-proxy` parameter to ensure normal operation

### Operation Steps

1. The script will start Camoufox (by calling itself internally) and output startup information in the terminal.
2. You will see a **Firefox browser window with interface** pop up.
3. **Key Interaction:** **Complete Google login in the popped-up browser window** until you see the AI Studio chat interface. (The script will automatically handle browser connection, no user manual operation needed).
4. **Login Confirmation Operation**: When the system detects the login page and displays a prompt similar to the following in the terminal:
   ```
   Login may be required. If the browser shows the login page, please complete Google login in the browser window, then press Enter here to continue...
   ```
   **User must press Enter in the terminal to confirm the operation to continue**. This confirmation step is necessary, the system will wait for user confirmation input before proceeding to the next login status check.
5. Return to the terminal and press Enter according to the prompt. If using non-auto-save mode (to be deprecated), enter `y` and press Enter when prompted to save authentication (filename can be default). The file will be saved in `auth_profiles/saved/`.
6. **Move the newly generated `.json` file from `auth_profiles/saved/` to the `auth_profiles/active/` directory.** Ensure there is only one `.json` file in the `active` directory.
7. You can press `Ctrl+C` to stop running in `--debug` mode.

## Method 2: Start Headful Mode via GUI

1. Run `python gui_launcher.py`.
2. In the GUI, enter `FastAPI Service Port` (default is 2048).
3. Click the `Start Headful Mode` button.
4. In the newly popped-up console and browser window, follow the command line method prompts for Google login and authentication file saving operations.
5. Similarly, you need to manually move the authentication file from `auth_profiles/saved/` to `auth_profiles/active/` for normal use in headless mode.

## Activate Authentication File

1. Go to the `auth_profiles/saved/` directory and find the `.json` authentication file you just saved.
2. **Move or copy** this `.json` file to the `auth_profiles/active/` directory.
3. **Important:** Ensure there is **one and only one `.json` file** in the `auth_profiles/active/` directory. Headless mode will automatically load the first `.json` file in this directory on startup.

## Handling Expired Authentication Files

**Authentication files will expire!** Google's login status is not permanently valid. When headless mode fails to start and reports authentication errors or redirects to the login page, it means the authentication file in the `active` directory has expired. You need to:

1. Delete the old file in the `active` directory.
2. Re-execute the above **【Run Debug Mode via Command Line】** or **【Start Headful Mode via GUI】** steps to generate new authentication files.
3. Move the newly generated `.json` file to the `active` directory again.

## Important Notes

*   **First Access to New Host Performance Issue**: When accessing a new HTTPS host for the first time through the streaming proxy, the service needs to dynamically generate and sign a new sub-certificate for that host. This process can be time-consuming, causing the first connection request to that new host to respond slowly, and in some cases may be misjudged by the main program (such as the Playwright interaction logic in [`server.py`](../server.py)) as a browser loading timeout. Once the certificate is generated and cached, subsequent accesses to the same host will be significantly faster.

## Next Steps

After authentication setup is complete, please refer to:
- [Daily Usage Guide](daily-usage.md)
- [API Usage Guide](api-usage.md)
- [Web UI Guide](webui-guide.md)
