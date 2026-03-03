# Terminal Browser

A custom, hacker-esque minimalist browser built with Electron.

## Features

- **Minimalist Design**: Clean, terminal-inspired interface with green-on-black color scheme
- **Custom Title Bar**: Frameless window with custom controls
- **Basic Navigation**: Back, forward, reload functionality
- **URL Bar**: Simple address bar with auto-HTTPS
- **Status Bar**: Real-time loading and status information
- **Keyboard Shortcuts**:
  - `Ctrl+L`: Focus URL bar
  - `F5`: Reload page
  - `Alt+←`: Go back
  - `Alt+→`: Go forward
  - `Ctrl+N`: New window
  - `F12`: Toggle DevTools

## Installation

1. Install dependencies:
```bash
npm install
```

2. Run the browser:
```bash
npm start
```

For development with DevTools open:
```bash
npm run dev
```

## Theme

The browser features a hacker-inspired terminal aesthetic:
- Black background with green text (#00ff00)
- Monospace font (Courier New)
- Glowing effects on hover
- Terminal-style status messages
- Minimalist, distraction-free interface

## Architecture

- **main.js**: Electron main process handling window management
- **index.html**: Browser UI with webview for content rendering
- **package.json**: Project configuration and dependencies

Built with Electron for cross-platform desktop compatibility.
