# Secure Browser Documentation

Welcome to the comprehensive documentation for the Secure Browser project. This documentation provides detailed information about the project architecture, features, API reference, and development guidelines.

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Documentation Sections](#documentation-sections)
- [Project Structure](#project-structure)
- [Features](#features)
- [Browser Implementations](#browser-implementations)
- [Security Features](#security-features)
- [Tools and Utilities](#tools-and-utilities)

## Overview

Secure Browser is a multi-backend web browser implementation with advanced security features. It provides three different browser backends (PyQt5, Tkinter, and WebView) to suit different use cases and system requirements. The project emphasizes security, privacy, and extensibility.

### Key Characteristics

- **Multiple Browser Backends**: Choose from PyQt5, Tkinter, or WebView implementations
- **Security-First Design**: HTTPS enforcement, JavaScript control, proxy support
- **Extensible Architecture**: Modular design for adding new features
- **Privacy-Focused**: Built-in tools for secure browsing
- **Cross-Platform**: Works on Linux, Windows, and macOS

## Quick Start

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd secure_browser

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Running the Browser

```bash
# Run default PyQt5 browser
python main.py

# Run specific browser
python main.py --browser tkinter
python main.py --browser webview
python main.py --browser search
```

## Documentation Sections

### Core Documentation

- [Architecture](architecture.md) - System architecture and design patterns
- [API Reference](api.md) - Complete API documentation
- [Browser Implementations](browsers.md) - Detailed browser backend documentation
- [Security Features](security.md) - Security capabilities and configurations

### Guides

- [Configuration Guide](configuration.md) - Setup and configuration instructions
- [Development Guide](development.md) - Contributing and extending the project
- [Troubleshooting](troubleshooting.md) - Common issues and solutions

## Project Structure

```
secure_browser/
├── src/
│   ├── browsers/              # Browser implementations
│   │   ├── hope.py           # PyQt5 browser with tabs
│   │   ├── secure_browser.py # Tkinter browser
│   │   └── modern_browser.py # WebView browser
│   └── tools/                # Utility tools
│       ├── search.py         # Advanced search operators
│       └── dev_tools_integration.py  # Developer tools
├── assets/
│   ├── html/                 # HTML resources
│   └── extensions/           # Browser extensions
├── config/
│   └── user_settings.json   # User configuration
├── main.py                   # Main entry point
├── requirements.txt          # Python dependencies
└── README.md                # Project overview
```

## Features

### Browser Implementations

#### PyQt5 Browser (hope.py)
- Modern tabbed interface
- Dark theme with advanced styling
- Settings panel with VPN, JavaScript, and proxy options
- Navigation history management
- Responsive UI design

#### Tkinter Browser (secure_browser.py)
- Lightweight implementation
- Security headers enforcement
- Whitelist/blacklist website filtering
- User-Agent customization
- Bookmark management
- Proxy configuration

#### WebView Browser (modern_browser.py)
- Native webview integration
- Cross-platform compatibility
- Modern rendering engine
- Proxy support
- Simple navigation controls

### Security Features

- **HTTPS Enforcement**: Automatic HTTPS prefix for all URLs
- **JavaScript Control**: Toggle JavaScript execution
- **Proxy Support**: HTTP and HTTPS proxy configuration
- **Website Filtering**: Whitelist and blacklist for site access
- **Security Headers**: Content-Security-Policy, X-Frame-Options, etc.
- **User-Agent Customization**: Privacy-focused user agent control

### Tools and Utilities

#### Search Operators Tool
- Advanced search query builder
- Site-specific search (site:)
- Title filtering (intitle:)
- Filetype filtering (filetype:)
- Exclusion operators (-)
- Custom operator support
- Query preview functionality

#### Developer Tools Integration
- Dockable developer tools panel
- Web inspection capabilities
- Console access
- Network monitoring

## Browser Implementations

### Choosing a Browser Backend

| Backend | Use Case | Dependencies | Performance |
|---------|----------|--------------|-------------|
| PyQt5 | Full-featured browser | PyQt5, PyQtWebEngine | High |
| Tkinter | Lightweight, secure | tkinterweb | Medium |
| WebView | Native integration | pywebview | High |

### PyQt5 Browser
- Best for: Feature-rich browsing experience
- Features: Tabs, dark theme, settings panel
- System requirements: PyQt5 libraries

### Tkinter Browser
- Best for: Security-focused, minimal resource usage
- Features: Whitelist/blacklist, security headers
- System requirements: Standard Python library

### WebView Browser
- Best for: Native OS integration
- Features: Modern rendering, cross-platform
- System requirements: pywebview

## Security Features

### Built-in Security Measures

1. **HTTPS Enforcement**
   - Automatic HTTPS prefix for URLs
   - Secure by default approach

2. **JavaScript Control**
   - Toggle JavaScript execution
   - Content filtering capabilities

3. **Proxy Support**
   - HTTP and HTTPS proxy configuration
   - Environment variable integration

4. **Website Filtering**
   - Whitelist for allowed sites
   - Blacklist for blocked sites
   - Real-time filtering

5. **Security Headers**
   - X-Content-Type-Options: nosniff
   - X-Frame-Options: DENY
   - Content-Security-Policy

6. **User-Agent Customization**
   - Custom user agent strings
   - Privacy protection

## Tools and Utilities

### Search Operators Tool

The Search Operators Tool provides a graphical interface for building advanced search queries with operators. It supports:

- Site-specific search
- Title filtering
- Filetype filtering
- Word exclusion
- Custom operators

### Developer Tools Integration

Integrated developer tools provide:
- Web inspection
- Console access
- Network monitoring
- Performance profiling

## Getting Help

- Read the [Troubleshooting Guide](troubleshooting.md) for common issues
- Check the [Development Guide](development.md) for contribution guidelines
- Review the [API Reference](api.md) for detailed API documentation

## License

This project is provided as-is for educational and development purposes.

## Version Information

- Python Version: 3.7+
- PyQt5 Version: 5.15.0+
- PyQtWebEngine Version: 5.15.0+
- tkinterweb Version: 3.0+
- pywebview Version: 4.0+
