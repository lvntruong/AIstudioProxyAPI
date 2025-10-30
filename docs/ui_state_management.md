# UI State Force Setting Feature

## Overview

In `browser_utils/model_management.py`, a feature is implemented to force set UI state, ensuring `isAdvancedOpen` is always `true` and `areToolsOpen` is always `false`.

## Implemented Features

### 1. State Verification Function

#### `_verify_ui_state_settings(page, req_id)`
- **Function**: Verifies current UI state settings in localStorage
- **Returns**: Dictionary containing verification results
  - `exists`: Whether localStorage exists
  - `isAdvancedOpen`: Current value of isAdvancedOpen
  - `areToolsOpen`: Current value of areToolsOpen
  - `needsUpdate`: Whether update is needed
  - `prefs`: Current preferences object (if exists)
  - `error`: Error message (if any)

### 2. Force Setting Function

#### `_force_ui_state_settings(page, req_id)`
- **Function**: Forces UI state to correct values
- **Settings**: `isAdvancedOpen = true`, `areToolsOpen = false`
- **Returns**: Boolean indicating if setting was successful
- **Feature**: Automatically verifies if settings took effect

#### `_force_ui_state_with_retry(page, req_id, max_retries=3, retry_delay=1.0)`
- **Function**: UI state force setting with retry mechanism
- **Parameters**: 
  - `max_retries`: Maximum retry count (default 3)
  - `retry_delay`: Retry delay in seconds (default 1)
- **Returns**: Whether final setting was successful

### 3. Complete Flow Function

#### `_verify_and_apply_ui_state(page, req_id)`
- **Function**: Complete flow for verifying and applying UI state settings
- **Flow**: 
  1. First verifies current state
  2. If update needed, calls force setting function
  3. Returns whether operation was successful
- **Feature**: This is the recommended main interface to use

## Integration Points

### 1. Model Switching Flow
In `switch_ai_studio_model()` function at key points:
- After setting localStorage
- After page navigation completes
- In recovery flow

### 2. Page Initialization Flow
In `_handle_initial_model_state_and_storage()` function:
- When checking localStorage state
- After page reload

### 3. Model Display Setting Flow
In `_set_model_from_page_display()` function:
- When updating localStorage

## Verification and Retry Mechanism

### Verification Mechanism
- Verifies if settings took effect after each setting
- Supports detection of JSON parsing errors
- Provides detailed status information

### Retry Mechanism
- Maximum 3 retries by default
- 1 second interval between each retry
- Records detailed retry logs
- Records error information after failure

### Verification After Key Operations
System automatically verifies UI state after the following operations:
1. **After web page switches model**
2. **After page initialization completes**
3. **After page reload**
4. **After any operation requiring page reload**

If verification finds incorrect settings, system will:
1. Continue executing refresh operation
2. Reapply settings
3. Until verification succeeds

## Logging

All operations have detailed logging:
- `[req_id] Starting UI state settings verification...`
- `[req_id] UI state verification result: isAdvancedOpen=true, areToolsOpen=false, needsUpdate=false`
- `[req_id] ✅ UI state setting succeeded on attempt 1`
- `[req_id] ⚠️ UI state setting verification failed, may need retry`

## Error Handling

- Catches and handles JSON parsing errors
- Catches and handles page operation exceptions
- Provides detailed error information
- Doesn't interrupt main flow on failure

## Usage Examples

```python
# Basic verification
result = await _verify_ui_state_settings(page, req_id)
if result['needsUpdate']:
    print("UI state needs updating")

# Force setting
success = await _force_ui_state_settings(page, req_id)
if success:
    print("UI state setting successful")

# Complete flow (recommended)
success = await _verify_and_apply_ui_state(page, req_id)
if success:
    print("UI state verification and application successful")
```

## Configuration Requirements

Ensure the following settings are always in effect:
- `isAdvancedOpen: true` - Advanced options panel always open
- `areToolsOpen: false` - Tools panel always closed

These settings are critical for system normal operation, especially `areToolsOpen` must be `false`.
