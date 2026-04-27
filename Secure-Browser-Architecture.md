This document describes the architectural design, components, and data flow of the Secure Browser project.

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Component Design](#component-design)
- [Data Flow](#data-flow)
- [Design Patterns](#design-patterns)
- [Technology Stack](#technology-stack)
- [Module Dependencies](#module-dependencies)
- [Extension Points](#extension-points)

## Overview

Secure Browser follows a modular architecture with three distinct browser implementations sharing a common entry point. The system is designed to be:

- **Modular**: Each browser backend is independent and self-contained
- **Extensible**: New browser implementations can be added without modifying existing code
- **Secure**: Security features are built into each implementation
- **Flexible**: Multiple backends support different use cases and system requirements

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        main.py                              │
│                   (Entry Point)                             │
│  - Argument parsing                                          │
│  - Browser selection                                        │
│  - Module initialization                                    │
└──────────────┬──────────────────────────────────────────────┘
               │
               ├──────────────────────────────────────────────┐
               │                                              │
               ▼                                              ▼
┌──────────────────────────┐                    ┌──────────────────────────┐
│   PyQt5 Browser         │                    │   Tkinter Browser        │
│   (hope.py)             │                    │   (secure_browser.py)    │
│  - Tab management       │                    │  - Security filtering    │
│  - Dark theme UI        │                    │  - Whitelist/blacklist    │
│  - Settings panel       │                    │  - User-Agent control     │
└──────────────────────────┘                    └──────────────────────────┘
               │                                              │
               └──────────────────────────────────────────────┘
                              │
                              ▼
                    ┌──────────────────────┐
                    │   WebView Browser    │
                    │  (modern_browser.py) │
                    │  - Native integration │
                    │  - Cross-platform    │
                    └──────────────────────┘
                              │
                              ▼
                    ┌──────────────────────┐
                    │   Tools              │
                    │  - search.py         │
                    │  - dev_tools.py      │
                    └──────────────────────┘
```

### Layered Architecture

The project follows a three-layer architecture:

1. **Presentation Layer**
   - GUI components (PyQt5, Tkinter)
   - User interface elements
   - Event handling

2. **Business Logic Layer**
   - Browser navigation logic
   - Security enforcement
   - Settings management
   - History management

3. **Data Layer**
   - Configuration storage (JSON)
   - Bookmark storage
   - Cache management

## Component Design

### Main Entry Point (main.py)

**Responsibilities:**
- Command-line argument parsing
- Browser backend selection
- Module initialization and delegation

**Key Functions:**
```python
def main()
    - Parse command-line arguments
    - Select browser implementation
    - Initialize and launch selected browser
```

### PyQt5 Browser (hope.py)

**Components:**

#### Browser Class
- **Purpose**: Main browser window with tabbed interface
- **Key Features**:
  - Tab management (add, close, switch)
  - Navigation controls (back, forward, reload, home)
  - URL bar with HTTPS enforcement
  - Settings dialog integration

#### SettingsDialog Class
- **Purpose**: Configuration interface
- **Settings Managed**:
  - VPN toggle
  - JavaScript enable/disable
  - Proxy configuration

**Architecture Pattern:** Model-View-Controller (MVC)
- **Model**: Browser state (history, settings)
- **View**: PyQt5 widgets and layouts
- **Controller**: Event handlers and business logic

### Tkinter Browser (secure_browser.py)

**Components:**

#### SimpleBrowser Class
- **Purpose**: Lightweight secure browser
- **Key Features**:
  - Navigation history management
  - Security headers enforcement
  - Whitelist/blacklist filtering
  - User-Agent customization
  - Bookmark management
  - Proxy configuration

**Architecture Pattern:** Event-Driven
- Event handlers for user actions
- Callback-based navigation
- State management through instance variables

### WebView Browser (modern_browser.py)

**Components:**

#### SimpleBrowser Class
- **Purpose**: Native webview integration
- **Key Features**:
  - Native OS webview
  - Navigation history
  - Proxy support
  - Cross-platform compatibility

**Architecture Pattern:** Wrapper Pattern
- Wraps native webview API
- Provides consistent interface
- Abstracts platform differences

### Tools Module

#### Search Operators Tool (search.py)
- **Purpose**: Advanced search query builder
- **Components**:
  - Query input interface
  - Operator selection
  - Query preview
  - Search execution

#### Developer Tools Integration (dev_tools_integration.py)
- **Purpose**: Browser developer tools
- **Components**:
  - Dockable widget
  - WebEngineView for tools
  - Integration with main browser

## Data Flow

### Navigation Flow

```
User Input (URL)
    │
    ▼
URL Validation
    │
    ▼
HTTPS Enforcement
    │
    ▼
Security Checks (whitelist/blacklist)
    │
    ▼
Load URL into Browser Engine
    │
    ▼
Update UI (title, URL bar)
    │
    ▼
Update History
```

### Settings Application Flow

```
User Opens Settings
    │
    ▼
Display Current Settings
    │
    ▼
User Modifies Settings
    │
    ▼
Validate Settings
    │
    ▼
Apply Settings
    │
    ▼
Reload Current Page (if needed)
```

### Search Query Flow

```
User Enters Query
    │
    ▼
Select Operators
    │
    ▼
Generate Query String
    │
    ▼
Preview Query
    │
    ▼
Execute Search (external browser)
```

## Design Patterns

### 1. Strategy Pattern

**Context**: Multiple browser implementations

**Implementation**: Each browser backend is a strategy for rendering web content.

```python
# Strategy interface
class BrowserBackend:
    def load_url(self, url): pass
    def navigate_back(self): pass
    def navigate_forward(self): pass

# Concrete strategies
class PyQt5Browser(BrowserBackend): ...
class TkinterBrowser(BrowserBackend): ...
class WebViewBrowser(BrowserBackend): ...
```

### 2. Factory Pattern

**Context**: Browser instantiation

**Implementation**: main.py acts as a factory, selecting and creating the appropriate browser instance.

```python
def create_browser(browser_type):
    if browser_type == "pyqt5":
        return PyQt5Browser()
    elif browser_type == "tkinter":
        return TkinterBrowser()
    # ...
```

### 3. Observer Pattern

**Context**: URL and title changes

**Implementation**: PyQt5 browser uses signals/slots to observe changes.

```python
browser_tab.urlChanged.connect(self.update_tab_url)
browser_tab.titleChanged.connect(self.update_tab_title)
```

### 4. Template Method Pattern

**Context**: Common browser operations

**Implementation**: Each browser implements common operations (load_url, go_back, go_forward) with backend-specific implementations.

### 5. Decorator Pattern

**Context**: Security features

**Implementation**: Security features (HTTPS enforcement, filtering) decorate the basic URL loading functionality.

## Technology Stack

### Core Technologies

| Component | Technology | Purpose |
|-----------|-----------|---------|
| GUI Framework | PyQt5 | Modern browser interface |
| GUI Framework | Tkinter | Lightweight browser interface |
| Web Rendering | PyQtWebEngine | Chromium-based rendering |
| Web Rendering | tkinterweb | HTML rendering for Tkinter |
| Web Rendering | pywebview | Native OS webview |
| Language | Python 3.7+ | Core implementation |

### Supporting Libraries

- **webbrowser**: Default browser integration for search tool
- **os**: Environment variable management for proxies
- **json**: Configuration file parsing
- **sys**: System-level operations

## Module Dependencies

### Dependency Graph

```
main.py
├── src.browsers
│   ├── hope.py
│   │   └── PyQt5, PyQtWebEngine
│   ├── secure_browser.py
│   │   └── tkinterweb
│   └── modern_browser.py
│       └── pywebview
└── src.tools
    ├── search.py
    │   └── PyQt5, webbrowser
    └── dev_tools_integration.py
        └── PyQt5, PyQtWebEngine
```

### Import Structure

```
src/
├── __init__.py
│   └── Exports: Browser, SecureBrowser, ModernBrowser
├── browsers/
│   ├── __init__.py
│   │   └── Exports: Browser, SecureBrowser, ModernBrowser
│   ├── hope.py
│   ├── secure_browser.py
│   └── modern_browser.py
└── tools/
    ├── __init__.py
    │   └── Exports: SearchOperatorsTool
    ├── search.py
    └── dev_tools_integration.py
```

## Extension Points

### Adding New Browser Implementations

To add a new browser backend:

1. Create new file in `src/browsers/`
2. Implement browser class with required methods:
   - `__init__()`: Initialize browser
   - `load_url(url)`: Load a URL
   - Navigation methods (back, forward, reload, home)
3. Export class in `src/browsers/__init__.py`
4. Add option in `main.py` argument parser
5. Add initialization logic in `main.py`

### Adding New Tools

To add a new tool:

1. Create new file in `src/tools/`
2. Implement tool class/functionality
3. Export in `src/tools/__init__.py`
4. Add command-line option in `main.py`
5. Add initialization logic in `main.py`

### Adding Security Features

To add new security features:

1. Implement feature in relevant browser class
2. Add UI controls in settings panel
3. Implement validation logic
4. Apply feature during URL loading
5. Document feature in security documentation

### Customizing UI Themes

To customize UI themes:

- **PyQt5 Browser**: Modify `setStyleSheet()` in `hope.py`
- **Tkinter Browser**: Use Tkinter styling options
- **WebView Browser**: WebView inherits OS theme

## Performance Considerations

### Resource Usage

| Browser | Memory Usage | CPU Usage | Startup Time |
|---------|--------------|-----------|--------------|
| PyQt5 | High | Medium | Medium |
| Tkinter | Low | Low | Fast |
| WebView | Medium | Medium | Fast |

### Optimization Strategies

1. **Tab Management**: PyQt5 browser limits active tabs
2. **History Management**: Truncates forward history on navigation
3. **Caching**: Leverages browser engine caching
4. **Lazy Loading**: WebView browser initializes on demand

## Security Architecture

### Security Layers

1. **Network Layer**
   - HTTPS enforcement
   - Proxy support
   - Certificate validation

2. **Application Layer**
   - JavaScript control
   - Content filtering
   - Security headers

3. **Data Layer**
   - Local storage isolation
   - Configuration encryption (future)
   - Secure bookmark storage

### Threat Model

The project addresses:
- **Man-in-the-middle attacks**: HTTPS enforcement
- **Cross-site scripting**: JavaScript control, CSP headers
- **Tracking**: User-Agent customization
- **Malicious sites**: Whitelist/blacklist filtering
- **Data leakage**: Local storage isolation

## Future Architecture Improvements

### Planned Enhancements

1. **Plugin System**: Dynamic loading of browser extensions
2. **Profile Management**: Multiple user profiles with isolated settings
3. **Sync Backend**: Cloud synchronization of settings and bookmarks
4. **Extension API**: Standardized interface for browser extensions
5. **Sandboxing**: Process isolation for enhanced security

### Refactoring Opportunities

1. **Abstract Base Classes**: Define common browser interface
2. **Dependency Injection**: Reduce coupling between components
3. **Configuration Management**: Centralized configuration system
4. **Event Bus**: Decoupled event handling
5. **State Management**: Centralized state management
