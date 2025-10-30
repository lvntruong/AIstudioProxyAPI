# Dependency Version Explanation

This document provides detailed explanation of the project's Python version requirements, Poetry dependency management, and version control strategies.

## 📦 Dependency Management Tool

The project uses **Poetry** for modern dependency management, which compared to traditional `requirements.txt` provides:

- ✅ **Dependency Resolution**: Automatically resolves version conflicts
- ✅ **Lock File**: `poetry.lock` ensures environment consistency
- ✅ **Virtual Environment**: Automatically creates and manages virtual environments
- ✅ **Dependency Grouping**: Separates production and development dependencies
- ✅ **Semantic Versioning**: More precise version control
- ✅ **Build System**: Built-in packaging and publishing functionality

## 🐍 Python Version Requirements

### Poetry Configuration

```toml
[tool.poetry.dependencies]
python = ">=3.9,<4.0"
```

### Recommended Configuration
- **Production Environment**: Python 3.10+ or 3.11+ (best performance and stability)
- **Development Environment**: Python 3.11+ or 3.12+ (best development experience)
- **Minimum Requirement**: Python 3.9 (basic functionality support)

### Version Compatibility Matrix

| Python Version | Support Status | Recommendation | Key Features | Notes |
|----------------|----------------|----------------|--------------|-------|
| 3.8 | ❌ Not Supported | Not Recommended | - | Missing necessary type annotation features |
| 3.9 | ✅ Fully Supported | Usable | Basic functionality | Minimum supported version, all features work |
| 3.10 | ✅ Fully Supported | Recommended | Structural pattern matching | Docker default version, stable and reliable |
| 3.11 | ✅ Fully Supported | Highly Recommended | Performance optimizations | Significant performance improvements, enhanced type hints |
| 3.12 | ✅ Fully Supported | Recommended | Faster startup | Faster startup time, latest stable features |
| 3.13 | ✅ Fully Supported | Usable | Latest features | Latest version, recommended for development |

## 📋 Poetry Dependency Configuration

### pyproject.toml Structure

```toml
[tool.poetry]
name = "aistudioproxyapi"
version = "0.1.0"
package-mode = false

[tool.poetry.dependencies]
# Production dependencies
python = ">=3.9,<4.0"
fastapi = "==0.115.12"
# ... other dependencies

[tool.poetry.group.dev.dependencies]
# Development dependencies (optional install)
pytest = "^7.0.0"
black = "^23.0.0"
# ... other development tools
```

### Version Constraint Syntax

Poetry uses semantic version constraints:

- `==1.2.3` - Exact version
- `^1.2.3` - Compatible version (>=1.2.3, <2.0.0)
- `~1.2.3` - Patch version (>=1.2.3, <1.3.0)
- `>=1.2.3,<2.0.0` - Version range
- `*` - Latest version

## 🔧 Core Dependency Versions

### Web Framework Related
```toml
fastapi = "==0.115.12"
pydantic = ">=2.7.1,<3.0.0"
uvicorn = "==0.29.0"
```

**Version Notes**:
- **FastAPI 0.115.12**: Latest stable version with performance optimizations and new features
  - Added Query/Header/Cookie parameter model support
  - Improved type hints and validation
  - Better OpenAPI documentation generation
- **Pydantic 2.7.1+**: Modern data validation library, version range ensures compatibility
- **Uvicorn 0.29.0**: High-performance ASGI server

### Browser Automation
```toml
playwright = "*"
camoufox = {version = "0.4.11", extras = ["geoip"]}
```

**Version Notes**:
- **Playwright**: Uses latest version (`*`), ensures browser compatibility
- **Camoufox 0.4.11**: Anti-fingerprinting browser with geolocation data extension

### Network and Security
```toml
aiohttp = "~=3.9.5"
requests = "==2.31.0"
cryptography = "==42.0.5"
pyjwt = "==2.8.0"
websockets = "==12.0"
aiosocks = "~=0.2.6"
python-socks = "~=2.7.1"
```

**Version Notes**:
- **aiohttp ~3.9.5**: Async HTTP client, allows patch version updates
- **cryptography 42.0.5**: Crypto library, fixed version ensures security
- **websockets 12.0**: WebSocket support
- **requests 2.31.0**: HTTP client library

### System Tools
```toml
python-dotenv = "==1.0.1"
httptools = "==0.6.1"
uvloop = {version = "*", markers = "sys_platform != 'win32'"}
Flask = "==3.0.3"
```

**Version Notes**:
- **uvloop**: Only installed on non-Windows systems, significantly improves performance
- **httptools**: HTTP parsing optimization
- **python-dotenv**: Environment variable management
- **Flask**: Lightweight web framework for specific functionality

## 🔄 Poetry Dependency Management Commands

### Basic Commands

```bash
# Install all dependencies
poetry install

# Install including development dependencies
poetry install --with dev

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

# View dependency tree
poetry show --tree

# Export requirements.txt (compatibility)
poetry export -f requirements.txt --output requirements.txt
```

### Lock File Management

```bash
# Update lock file
poetry lock

# Install without updating lock file
poetry install --no-update

# Check if lock file is up to date
poetry check
```

## 📊 Dependency Update Strategy

### Auto-update (using ~ version range)
- `aiohttp~=3.9.5` - Allows patch version updates (3.9.5 → 3.9.x)
- `aiosocks~=0.2.6` - Allows patch version updates (0.2.6 → 0.2.x)
- `python-socks~=2.7.1` - Allows patch version updates (2.7.1 → 2.7.x)

### Fixed Version (using == exact version)
- Core framework components (FastAPI, Uvicorn, python-dotenv)
- Security-related libraries (cryptography, pyjwt, requests)
- Components requiring high stability (websockets, httptools)

### Compatible Version (using version range)
- `pydantic>=2.7.1,<3.0.0` - Compatible updates within major version

### Latest Version (using * or unrestricted)
- `playwright = "*"` - Browser automation, needs latest features
- `uvloop = "*"` - Performance optimization library, continuous updates

## Version Upgrade Recommendations

### Completed Dependency Upgrades
1. **FastAPI**: 0.111.0 → 0.115.12 ✅
   - Added Query/Header/Cookie parameter model functionality
   - Improved type hints and validation mechanism
   - Better OpenAPI documentation generation and async performance
   - Backward compatible, no breaking changes
   - Enhanced middleware support and error handling

2. **Pydantic**: Fixed version → Version range ✅
   - Updated from `pydantic==2.7.1` to `pydantic>=2.7.1,<3.0.0`
   - Ensures perfect compatibility with FastAPI 0.115.12
   - Allows automatic patch version updates and security fixes
   - Supports latest data validation features

3. **Modern Development Toolchain**: ✅
   - Poetry dependency management replacing traditional requirements.txt
   - Pyright type checking support, improving development experience
   - Modular configuration management, supports .env files

### Optional Minor Dependency Updates
- `charset-normalizer`: 3.4.1 → 3.4.2
- `click`: 8.1.8 → 8.2.1
- `frozenlist`: 1.6.0 → 1.6.2

### Upgrade Notes
- Test compatibility in test environment first
- Watch for breaking changes in FastAPI version updates
- Regularly check for security vulnerability updates

## Environment-specific Configuration

### Docker Environment
- **Base Image**: `python:3.10-slim-bookworm`
- **System Dependencies**: Automatically installs browser runtime dependencies
- **Python Version**: Fixed at 3.10 (within container)

### Development Environment
- **Recommended**: Python 3.11+ 
- **Virtual Environment**: Strongly recommend using venv or conda
- **IDE Support**: Configured pyrightconfig.json (Python 3.13)

### Production Environment
- **Recommended**: Python 3.10 or 3.11
- **Stability**: Use fixed version dependencies
- **Monitoring**: Regularly check dependency security updates

## Troubleshooting

### Common Version Conflicts
1. **Python 3.8 Compatibility Issues**
   - Upgrade to Python 3.9+
   - Check type hint syntax compatibility

2. **Dependency Version Conflicts**
   - Use virtual environment isolation
   - Clear pip cache: `pip cache purge`

3. **Missing System Dependencies**
   - Linux: Install `xvfb` for virtual display
   - Run `playwright install-deps`

### Version Check Commands
```bash
# Check Python version
python --version

# Check installed packages version
pip list

# Check outdated packages
pip list --outdated

# Check specific package info
pip show fastapi
```

## Changelog

### 2025-01-25
- **Major Update**: FastAPI upgraded from 0.111.0 to 0.115.12
- **Major Update**: Pydantic version strategy changed from fixed version to version range (>=2.7.1,<3.0.0)
- Updated Python version requirement notes (recommended 3.9+, strongly suggest 3.10+)
- Added detailed dependency version compatibility matrix
- Improved Docker environment version notes (Python 3.10)
- Added version upgrade recommendations and troubleshooting guide
- Updated all related documentation to reflect new dependency version requirements
