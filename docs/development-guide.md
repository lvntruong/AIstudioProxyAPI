# Developer Guide

This document is for developers who wish to participate in project development, contribute code, or deeply customize functionality.

## 🛠️ Development Environment Setup

### Prerequisites

- **Python**: >=3.9, <4.0 (3.10+ recommended for best performance)
- **Poetry**: Modern Python dependency management tool
- **Node.js**: >=16.0 (for Pyright type checking, optional)
- **Git**: Version control

### Quick Start

```bash
# 1. Clone project
git clone https://github.com/CJackHwang/AIstudioProxyAPI.git
cd AIstudioProxyAPI

# 2. Install Poetry (if not already installed)
curl -sSL https://install.python-poetry.org | python3 -

# 3. Install project dependencies (including dev dependencies)
poetry install --with dev

# 4. Activate virtual environment
poetry env activate

# 5. Install Pyright (optional, for type checking)
npm install -g pyright
```

## 📁 Project Structure

```
AIstudioProxyAPI/
├── api_utils/              # FastAPI application core module
│   ├── app.py             # FastAPI application entry
│   ├── routers/           # API routes (separated by responsibility)
│   ├── routers/           # Endpoints maintained here by responsibility (routes.py deprecated)
│   ├── request_processor.py # Request processing logic
│   ├── queue_worker.py    # Queue worker
│   └── auth_utils.py      # Authentication utilities
├── browser_utils/          # Browser automation module
│   ├── page_controller.py # Page controller
│   ├── model_management.py # Model management
│   ├── script_manager.py  # Script injection management
│   └── operations.py      # Browser operations
├── config/                 # Configuration management module
│   ├── settings.py        # Main settings
│   ├── constants.py       # Constant definitions
│   ├── timeouts.py        # Timeout configuration
│   └── selectors.py       # CSS selectors
├── models/                 # Data models
│   ├── chat.py           # Chat-related models
│   ├── exceptions.py     # Exception definitions
│   └── logging.py        # Logging models
├── stream/                 # Streaming proxy service
│   ├── main.py           # Proxy service entry
│   ├── proxy_server.py   # Proxy server
│   └── interceptors.py   # Request interceptors
├── logging_utils/          # Logging utilities
├── docs/                   # Documentation directory
├── docker/                 # Docker-related files
├── pyproject.toml         # Poetry configuration file
├── pyrightconfig.json     # Pyright type checking configuration
├── .env.example           # Environment variable template
└── README.md              # Project description
```

## 🔧 Dependency Management (Poetry)

### Poetry Basic Commands

```bash
# View project info
poetry show

# View dependency tree
poetry show --tree

# Add new dependency
poetry add package_name

# Add development dependency
poetry add --group dev package_name

# Remove dependency
poetry remove package_name

# Update dependencies
poetry update

# Update specific dependency
poetry update package_name

# Export requirements.txt (compatibility)
poetry export -f requirements.txt --output requirements.txt
```

### Dependency Grouping

Project uses Poetry's dependency grouping feature:

```toml
[tool.poetry.dependencies]
# Production dependencies
python = ">=3.9,<4.0"
fastapi = "==0.115.12"
# ... other production dependencies

[tool.poetry.group.dev.dependencies]
# Development dependencies (optional install)
pytest = "^7.0.0"
black = "^23.0.0"
isort = "^5.12.0"
```

### Virtual Environment Management

```bash
# View virtual environment info
poetry env info

# View virtual environment path
poetry env info --path

# Activate virtual environment
poetry env activate

# Run commands in virtual environment
poetry run python script.py

# Remove virtual environment
poetry env remove python
```

## 🔍 Type Checking (Pyright)

### Pyright Configuration

Project uses `pyrightconfig.json` for type checking configuration:

```json
{
    "pythonVersion": "3.13",
    "pythonPlatform": "Darwin",
    "typeCheckingMode": "off",
    "extraPaths": [
        "./api_utils",
        "./browser_utils",
        "./config",
        "./models",
        "./logging_utils",
        "./stream"
    ]
}
```

### Using Pyright

```bash
# Install Pyright
npm install -g pyright

# Check entire project
pyright

# Check specific file
pyright api_utils/app.py

# Watch mode (auto-check on file changes)
pyright --watch
```

### Type Annotation Best Practices

```python
from typing import Optional, List, Dict, Any
from pydantic import BaseModel

# Function type annotations
def process_request(data: Dict[str, Any]) -> Optional[str]:
    """Process request data"""
    return data.get("message")

# Type aliases
ModelConfig = Dict[str, Any]
ResponseData = Dict[str, str]

# Pydantic models
class ChatRequest(BaseModel):
    message: str
    model: Optional[str] = None
    temperature: float = 0.7

## 🧭 New Endpoint Specification (Routers)

- For new endpoints, create corresponding modules under `api_utils/routers/` to maintain single responsibility.
- Re-export endpoints in `api_utils/routers/__init__.py` for centralized registration in `app.py`.
- Follow unified error handling: prioritize using `api_utils.error_utils` to construct HTTPException.
- Environment variable reading uniformly uses `config.get_environment_variable`.

## ❗ Error Handling Specification

- 499: Client disconnect/cancel (`client_disconnected`/`client_cancelled`)
- 502: Upstream/Playwright failure (`upstream_error`)
- 503: Service unavailable (`service_unavailable`)
- 504: Processing timeout (`processing_timeout`)
- 4xx/5xx: Others use `bad_request`/`server_error` or `http_error` to specify
```

## 🧪 Testing

### Running Tests

```bash
# Run all tests
poetry run pytest

# Run specific test file
poetry run pytest tests/test_api.py

# Run tests and generate coverage report
poetry run pytest --cov=api_utils --cov-report=html
```

### Test Structure

```
tests/
├── conftest.py           # Test configuration
├── test_api.py          # API tests
├── test_browser.py      # Browser functionality tests
└── test_config.py       # Configuration tests
```

## 🔄 Development Workflow

### 1. Code Formatting

```bash
# Use Black to format code
poetry run black .

# Use isort to organize imports
poetry run isort .

# Check code style
poetry run flake8 .
```

### 2. Type Checking

```bash
# Run type checking
pyright

# Or use mypy (if installed)
poetry run mypy .
```

### 3. Testing

```bash
# Run tests
poetry run pytest

# Run tests and check coverage
poetry run pytest --cov
```

### 4. Committing Code

```bash
# Add files
git add .

# Commit (recommend using conventional commit messages)
git commit -m "feat: add new feature"

# Push
git push origin feature-branch
```

## 📝 Code Standards

### Naming Conventions

- **File names**: Use underscore separation (`snake_case`)
- **Class names**: Use camel case (`PascalCase`)
- **Function names**: Use underscore separation (`snake_case`)
- **Constants**: Use uppercase letters and underscores (`UPPER_CASE`)

### Docstrings

```python
def process_chat_request(request: ChatRequest) -> ChatResponse:
    """
    Process chat request
    
    Args:
        request: Chat request object
        
    Returns:
        ChatResponse: Chat response object
        
    Raises:
        ValidationError: When request data is invalid
        ProcessingError: When processing fails
    """
    pass
```

## 🚀 Deployment and Release

### Building Project

```bash
# Build distribution package
poetry build

# Check build results
ls dist/
```

### Docker Development

```bash
# Build development image
docker build -f docker/Dockerfile.dev -t aistudio-dev .

# Run development container
docker run -it --rm -v $(pwd):/app aistudio-dev bash
```

## 🤝 Contribution Guidelines

### Submitting Pull Requests

1. Fork the project
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'feat: add amazing feature'`
4. Push branch: `git push origin feature/amazing-feature`
5. Create Pull Request

### Code Review Checklist

- [ ] Code follows project conventions
- [ ] Added necessary tests
- [ ] Tests pass
- [ ] Type checking passes
- [ ] Documentation updated
- [ ] Changelog updated

## 📞 Getting Help

- **GitHub Issues**: Report bugs or request features
- **GitHub Discussions**: Technical discussions and Q&A
- **Developer Documentation**: View detailed API documentation

## 🔗 Related Resources

- [Poetry Official Documentation](https://python-poetry.org/docs/)
- [Pyright Official Documentation](https://github.com/microsoft/pyright)
- [FastAPI Official Documentation](https://fastapi.tiangolo.com/)
- [Playwright Official Documentation](https://playwright.dev/python/)
