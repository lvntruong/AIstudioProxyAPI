# Tampermonkey Script Dynamic Mounting Feature User Guide

## Overview

This feature allows you to dynamically mount Tampermonkey scripts to enhance AI Studio's model list, supporting custom model injection and configuration management. Script updates only require a service restart to take effect, with no need to manually modify code.

**⚠️ Important Update (v3.0)**:
- **Revolutionary Improvement** - Uses Playwright native network interception, completely resolves timing and reliability issues
- **Dual Guarantee** - Playwright route interception + JavaScript script injection, ensuring foolproof operation
- **Complete Working Mechanism Change** - Now directly parses model list from Tampermonkey scripts
- **Removed Configuration File Dependency** - No longer need to manually maintain model configuration files
- **Automatic Synchronization** - Frontend and backend use the same model data source
- **No Adaptation Burden** - No need to manually update configuration when Tampermonkey scripts are updated

## Feature Highlights

- ✅ **Playwright Native Interception** - Uses Playwright route interception, 100% reliable
- ✅ **Dual Guarantee Mechanism** - Network interception + script injection, ensuring foolproof operation
- ✅ **Direct Script Parsing** - Automatically parse model list from Tampermonkey scripts
- ✅ **Frontend-Backend Synchronization** - Frontend and backend use the same model data source
- ✅ **Zero Configuration Maintenance** - No need to manually maintain model configuration files
- ✅ **Automatic Adaptation** - Automatically obtain new model list when scripts are updated
- ✅ **Flexible Configuration** - Support for environment variable configuration
- ✅ **Silent Failure** - Silently skips when script file does not exist, does not affect main functionality

## Configuration Instructions

### Environment Variable Configuration

Add the following configuration to the `.env` file:

```bash
# Whether to enable script injection feature
ENABLE_SCRIPT_INJECTION=true

# Tampermonkey script file path (relative to project root directory)
# Model data is directly parsed from this script file, no additional configuration files needed
USERSCRIPT_PATH=browser_utils/more_modles.js
```

### Working Principle Explanation

**New Working Mechanism (v2.0)**:

```
Tampermonkey Script → Frontend Direct Injection + Backend Parse Model List → API Synchronization
     ↓
Frontend Script Injection → Page Display Enhancement
```

1. **Frontend**: Directly inject original Tampermonkey script into browser page
2. **Backend**: Parse `MODELS_TO_INJECT` array from script
3. **Synchronization**: Add parsed models to API model list

**Advantages**:
- ✅ **Single Data Source** - Model data directly parsed from Tampermonkey script, no configuration files needed
- ✅ **Automatic Synchronization** - Automatically obtain new models when script is updated, keeping frontend and backend consistent
- ✅ **Perfect Adaptation** - 100% consistent with Tampermonkey script display effects (emoji, version numbers, etc.)
- ✅ **Zero Maintenance Cost** - No adaptation work needed for script updates

## Usage Instructions

### 1. Enable Script Injection

Ensure the following is set in the `.env` file:
```bash
ENABLE_SCRIPT_INJECTION=true
```

### 2. Prepare Script File (Required)

Place your Tampermonkey script at `browser_utils/more_modles.js` (or the path you specified in `USERSCRIPT_PATH`).

**⚠️ Script file must exist, otherwise no injection operations will be performed.**

### 3. Start Service

Start the AI Studio Proxy service normally, the system will:

1. **Frontend Injection** - Directly inject Tampermonkey script into browser page
2. **Backend Parsing** - Automatically parse model list from script
3. **API Synchronization** - Add parsed models to API response

**It's that simple!** No configuration file maintenance needed.

### 4. Verify Injection Effect

- **Frontend**: Injected models can be seen on the AI Studio page
- **API**: Complete list including injected models can be obtained through the `/v1/models` endpoint

**Note**: If script file does not exist, the system will silently skip injection operations without displaying error messages.

### 🚀 Revolutionary Improvement (v3.0)

**Problem**: JavaScript script interception has timing issues and browser security limitations, may not reliably intercept network requests.

**Solution**: Use Playwright native network interception functionality (`context.route()`), directly intercept and modify responses at the network layer, completely resolving reliability issues.

**Technical Details**:
- Use `context.route("**/*", handler)` to intercept all requests
- Identify and modify model list responses at the network layer
- Does not depend on browser JavaScript environment
- Also retain script injection as a backup solution

**Core Advantages**:
- 🎯 **100% Reliable** - Not affected by browser security policies
- ⚡ **Earlier Interception** - Intercepts at network layer, earlier than JavaScript
- 🛡️ **Dual Guarantee** - Network interception + script injection, ensuring foolproof operation

## How It Works

### 🔄 Dual Interception Mechanism

1. **Enable Check** - Check `ENABLE_SCRIPT_INJECTION` environment variable
2. **Script Existence Verification** - Check if Tampermonkey script file exists
3. **Playwright Route Interception** - Use `context.route()` to intercept all network requests
4. **Model List Request Identification** - Detect requests containing `alkalimakersuite` and `ListModels`
5. **Response Modification** - Directly modify model list response, inject custom models
6. **Script Injection Backup** - Simultaneously inject JavaScript script as backup solution
7. **Backend Parsing** - Use JSON parsing techniques to parse `MODELS_TO_INJECT` array from script
8. **API Integration** - Add parsed models (retaining original emoji and version information) to backend model list

### 🎯 Technical Advantages

- ✅ **Playwright Native Interception** - Not subject to browser security limitations, 100% reliable
- ✅ **Earlier Interception Timing** - Intercepts at network layer, earlier than JavaScript
- ✅ **Dual Guarantee** - JavaScript script serves as backup when network interception fails
- ✅ **Single Data Source** - Tampermonkey script is the only model definition source
- ✅ **Automatic Synchronization** - Frontend and backend automatically stay consistent
- ✅ **Zero Maintenance** - No manual operations needed when scripts are updated
- ✅ **Backward Compatible** - Supports existing Tampermonkey script formats

## Important Notes ⚠️

### Frontend and Backend Dual Injection

This feature implements **dual model injection for frontend and backend**:

1. **Frontend Injection** - Tampermonkey script displays injected models on browser page
2. **Backend Injection** - API server's model list also includes injected models

This ensures:
- ✅ Injected models can be seen on AI Studio page
- ✅ Injected models can be used when calling through API
- ✅ Frontend display and backend API remain consistent

### Model Calling Instructions

Injected models can be called normally through the API, for example:

```bash
curl -X POST http://localhost:2048/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-api-key" \
  -d '{
    "model": "kingfall-ab-test",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

## Log Output

After enabling script injection, you will see similar output in the logs:

```
# Network interception related logs
Setting up network interception and script injection...
Successfully set up model list network interception
Successfully parsed 6 models from Tampermonkey script

# Logs when processing model list response
Captured potential model list response from: https://alkalimakersuite.googleapis.com/...
Added 6 injected models to API model list
Successfully parsed and updated model list. Total models parsed: 12

# Examples of parsed models
👑 Kingfall (Script v1.6)
✨ Gemini 2.5 Pro 03-25 (Script v1.6)
🦁 Goldmane (Script v1.6)
```

## Troubleshooting

### Script Injection Failure

1. **Check file path** - Ensure the file pointed to by `USERSCRIPT_PATH` exists
2. **Check file permissions** - Ensure script file is readable
3. **View logs** - Check detailed error information

### Model Parsing Failure

1. **Script format** - Ensure `MODELS_TO_INJECT` array in Tampermonkey script has correct format
2. **Required fields** - Ensure each model has `name` and `displayName` fields
3. **JavaScript syntax** - Ensure script file is in valid JavaScript format

### Disable Script Injection

If you encounter problems, you can temporarily disable script injection:

```bash
ENABLE_SCRIPT_INJECTION=false
```

## Advanced Usage

### Custom Script Path

You can use different script files:

```bash
USERSCRIPT_PATH=custom_scripts/my_script.js
```

### Multiple Script Sets

You can use different Tampermonkey scripts by modifying `USERSCRIPT_PATH`:

```bash
USERSCRIPT_PATH=custom_scripts/production_models.js
```

### Version Management

The system will automatically parse version information from scripts, maintaining display effects completely consistent with Tampermonkey scripts, including emoji and version identifiers.

## Considerations

1. **Restart to Take Effect** - Service needs to be restarted after script file updates
2. **Browser Cache** - If model list does not update, try refreshing the page or clearing browser cache
3. **Compatibility** - Ensure your Tampermonkey script is compatible with the current AI Studio page structure
4. **Performance Impact** - Injecting large numbers of models may affect page loading performance
5. **Display Consistency** - System ensures frontend display is 100% consistent with Tampermonkey script effects

## Example Configuration

Complete `.env` configuration example:

```bash
# Basic configuration
PORT=2048
ENABLE_SCRIPT_INJECTION=true

# Script configuration
USERSCRIPT_PATH=browser_utils/more_modles.js

# Other configurations...
```

## Technical Details

- **Script Manager Class** - `ScriptManager` is responsible for all script-related operations
- **Configuration Integration** - Seamlessly integrates with existing configuration system
- **Error Recovery** - Script injection failure does not affect main functionality
- **Logging** - Detailed operation logs for easy debugging
