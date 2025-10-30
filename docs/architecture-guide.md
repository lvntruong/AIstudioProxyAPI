# Project Architecture Guide

This document provides detailed information about the AI Studio Proxy API project's modular architecture design, component responsibilities, and interaction relationships.

## 🏗️ Overall Architecture Overview

The project adopts a modern modular architecture design, following the single responsibility principle to ensure code maintainability and extensibility.

### Core Design Principles

- **Modular Separation**: Modules divided by functional domains, avoiding circular dependencies
- **Single Responsibility**: Each module focuses on a specific functional domain
- **Unified Configuration**: Uses `.env` files and `config/` module for unified configuration management
- **Dependency Injection**: Manages component dependencies through `dependencies.py`
- **Async Priority**: Fully adopts async programming patterns to improve performance

## 📁 Module Structure Details

```
AIstudioProxyAPI/
├── api_utils/              # FastAPI application core module
│   ├── app.py             # FastAPI application entry and lifecycle management
│   ├── routers/           # API route definitions (separated by responsibility)
│   ├── routes.py          # Compatibility layer: re-exports routers/* endpoints
│   ├── request_processor.py # Request processing core logic
│   ├── queue_worker.py    # Async queue worker
│   ├── auth_utils.py      # API key authentication management
│   └── dependencies.py   # FastAPI dependency injection
├── browser_utils/          # Browser automation module
│   ├── page_controller.py # Page controller and lifecycle management
│   ├── model_management.py # AI Studio model management
│   ├── script_manager.py  # Script injection management (v3.0)
│   ├── operations.py      # Browser operations encapsulation
│   └── initialization.py # Browser initialization logic
├── config/                 # Configuration management module
│   ├── settings.py        # Main settings and environment variables
│   ├── constants.py       # System constant definitions
│   ├── timeouts.py        # Timeout configuration management
│   └── selectors.py       # CSS selector definitions
├── models/                 # Data model definitions
│   ├── chat.py           # Chat-related data models
│   ├── exceptions.py     # Custom exception classes
│   └── logging.py        # Logging-related models
├── stream/                 # Streaming proxy service module
│   ├── main.py           # Streaming proxy service entry
│   ├── proxy_server.py   # Proxy server implementation
│   ├── interceptors.py   # Request interceptors
│   └── utils.py          # Streaming processing tools
├── logging_utils/          # Logging management module
│   └── setup.py          # Logging system configuration
└── node_stream/            # Node streaming processing module
```

## 🔧 Core Module Details

### 1. api_utils/ - FastAPI Application Core

**Responsibility**: Core logic of FastAPI application, including routing, authentication, request processing, etc.

#### app.py - Application Entry

- FastAPI application creation and configuration
- Lifecycle management (startup/shutdown)
- Middleware configuration (API key authentication)
- Global state initialization

#### routers/* - API Routes (Separated by Responsibility)

- static.py: `/`, `/webui.css`, `/webui.js`
- info.py: `/api/info`
- health.py: `/health`
- models.py: `/v1/models`
- chat.py: `/v1/chat/completions`
- queue.py: `/v1/queue`, `/v1/cancel/{req_id}`
- logs_ws.py: `/ws/logs`
- api_keys.py: `/api/keys*`

The application layer imports from `api_utils.routers` for registration, the old centralized `routes.py` file has been removed.

#### request_processor.py - Request Processing Core

- Three-tier response acquisition mechanism implementation
- Streaming and non-streaming response processing
- Client disconnect detection
- Error handling and retry logic

#### queue_worker.py - Queue Worker

- Async request queue processing
- Concurrency control and resource management
- Request priority handling

### 2. browser_utils/ - Browser Automation

**Responsibility**: Browser automation, page control, script injection, and other functionality.

#### page_controller.py - Page Controller

- Camoufox browser lifecycle management
- Page navigation and status monitoring
- Authentication file management

#### script_manager.py - Script Injection Management (v3.0)

- Playwright native network interception
- Userscript parsing and injection
- Model data synchronization

#### model_management.py - Model Management

- AI Studio model list retrieval
- Model switching and validation
- Excluded model handling

### 3. config/ - Configuration Management

**Responsibility**: Unified configuration management, including environment variables, constants, timeouts, etc.

#### settings.py - Main Settings

- `.env` file loading
- Environment variable parsing
- Configuration validation and default values

#### constants.py - System Constants

- API endpoint constants
- Error code definitions
- System identifiers

### 4. stream/ - Streaming Proxy Service

**Responsibility**: Independent streaming proxy service providing high-performance request forwarding.

#### proxy_server.py - Proxy Server

- HTTP/HTTPS proxy implementation
- Request interception and modification
- Upstream proxy support

#### interceptors.py - Request Interceptors

- AI Studio request interception
- Response data parsing
- Streaming data processing

## 🔄 Three-tier Response Acquisition Mechanism

The project implements a three-tier response acquisition mechanism to ensure high availability and optimal performance:

### Tier 1: Integrated Streaming Proxy (Stream Proxy)

- **Location**: `stream/` module
- **Port**: 3120 (configurable)
- **Advantages**: Best performance, direct request processing
- **Applicable**: Daily use, production environment

### Tier 2: External Helper Service

- **Configuration**: Via `--helper` parameter or environment variable
- **Dependencies**: Requires valid authentication files
- **Applicable**: Backup solution, special environments

### Tier 3: Playwright Page Interaction

- **Location**: `browser_utils/` module
- **Method**: Browser automation operations
- **Advantages**: Complete parameter support, final fallback
- **Applicable**: Debug mode, precise parameter control

## 🧭 Request Processing Path (Auxiliary Stream/Playwright)

- Auxiliary stream path (STREAM):
  - Entry: `_handle_auxiliary_stream_response`
  - Generator: `_gen_sse_from_aux_stream` (consumes from `STREAM_QUEUE`, produces OpenAI-compatible SSE with tool_calls and usage)
  - Suitable for: High-performance scenarios, SSE preferred

- Playwright path (Page):
  - Entry: `_handle_playwright_response`
  - Generator: `_gen_sse_from_playwright` (pulls final text via `PageController.get_response`, outputs in chunks by line/character, includes usage)
  - Suitable for: Fallback path, ensures feature completeness

Both paths maintain:
- Client disconnect detection and early termination
- Final usage statistics `usage` output
- OpenAI-compatible SSE/JSON format

## 🔐 Authentication System Architecture

### API Key Management

- **Storage**: `auth_profiles/key.txt` file
- **Format**: One key per line
- **Validation**: Dual support for Bearer Token and X-API-Key
- **Management**: Web UI tiered permission viewing

### Browser Authentication

- **Files**: `auth_profiles/active/*.json`
- **Content**: Browser sessions and cookies
- **Update**: Re-obtain through debug mode

## 📊 Configuration Management Architecture

### Configuration Priority

1. **Command-line Parameters** (highest priority)
2. **Environment Variables** (`.env` file)
3. **Default Values** (defined in code)

### Configuration Categories

- **Service Configuration**: Ports, proxies, logs, etc.
- **Feature Configuration**: Script injection, authentication, timeouts, etc.
- **API Configuration**: Default parameters, model settings, etc.

## 🚀 Script Injection Architecture v3.0

### Working Mechanism

1. **Script Parsing**: Parses `MODELS_TO_INJECT` array from userscript
2. **Network Interception**: Playwright intercepts `/api/models` requests
3. **Data Merging**: Merges injected models with original models
4. **Response Modification**: Returns complete list including injected models
5. **Frontend Injection**: Simultaneously injects script to ensure display consistency

### Technical Advantages

- **100% Reliable**: Playwright native interception, no timing issues
- **Zero Maintenance**: Script updates auto-effective
- **Complete Synchronization**: Frontend and backend use same data source

## 🔧 Development and Deployment

### Development Environment

- **Dependency Management**: Poetry
- **Type Checking**: Pyright
- **Code Formatting**: Black + isort
- **Testing Framework**: pytest

### Deployment Methods

- **Local Deployment**: Poetry virtual environment
- **Docker Deployment**: Multi-stage build, supports multiple architectures
- **Configuration Management**: Unified `.env` files

## 📈 Performance Optimization

### Async Processing

- Fully adopts `async/await`
- Async queue request processing
- Concurrency control and resource management

### Caching Mechanisms

- Model list caching
- Authentication status caching
- Configuration hot reload

### Resource Management

- Browser instance reuse
- Connection pool management
- Memory optimization

## 🔍 Monitoring and Debugging

### Logging System

- Tiered logging
- WebSocket real-time logs
- Error tracking and reporting

### Health Checks

- Component status monitoring
- Queue length monitoring
- Performance metrics collection

This modular architecture ensures project maintainability, extensibility, and high performance, providing users with stable and reliable AI Studio proxy services.
