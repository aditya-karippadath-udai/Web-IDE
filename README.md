<div align="center">

![PyLite IDE Banner](./docs/images/pylite-banner.svg)

# PyLite IDE

**A production-ready, VS Code-inspired offline Python IDE built as a Manifest V3 browser extension powered by React, TypeScript, Monaco Editor, IndexedDB, and Pyodide WebAssembly.**

[![Manifest V3](https://img.shields.io/badge/Manifest-V3-38BDF8?style=flat-square&logo=googlechrome&logoColor=white)](./manifest.json)
[![Python 3.11](https://img.shields.io/badge/Python-3.11.8%20(Pyodide)-34D399?style=flat-square&logo=python&logoColor=white)](./src/services/python/PyodideService.ts)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)](./tsconfig.json)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](./package.json)
[![Zustand](https://img.shields.io/badge/State-Zustand%205-FBBF24?style=flat-square)](./src/store/useIDEStore.ts)

</div>

---

## Live Interactive Preview

The animated diagram below illustrates PyLite IDE's real-time workflow — editing Python inside Monaco, syncing to the Virtual Filesystem, executing inside a non-blocking Pyodide Web Worker, and streaming `stdout`/`stderr` & telemetry to the integrated terminal, output panel, toast system, and status bar:

<div align="center">

![PyLite IDE Live Execution Demo](./docs/images/pylite-live-demo.svg)

</div>

---

## Architecture & Execution Pipeline

PyLite runs **100% client-side** without a backend server. All Python code runs inside an isolated Web Worker using **Pyodide WebAssembly**, keeping the Monaco editor and UI thread completely responsive.

<div align="center">

![PyLite IDE Architecture & Execution Pipeline](./docs/images/pylite-architecture.svg)

</div>

### How Execution Works (`Editor → VFS → Web Worker → Output`)

1. **Workspace Sync (`src/services/python/Filesystem.ts`)**: `VirtualFilesystemSync` walks the Zustand file tree (`FileNode[]`) and maps every file and nested folder into a flat `/workspace/...` path dictionary.
2. **Runtime Management (`src/services/python/Runtime.ts` & `PyodideService.ts`)**: Initializes `PythonWorker.ts` once, caches the Pyodide v0.25.1 WebAssembly runtime, and adds `/workspace` to `sys.path` so multi-file imports (`from utils import ...`) work seamlessly.
3. **Off-Main-Thread Worker (`src/services/python/PythonWorker.ts`)**: Writes the synced files into Pyodide's in-memory filesystem (`MEMFS`), executes the active script via `pyodide.runPythonAsync(code)`, and streams `STDOUT` / `STDERR` events back to the UI.
4. **Telemetry & Reporting (`src/store/useIDEStore.ts`)**: Captures `exitCode`, `executionTimeMs`, and estimated JS heap usage (`memoryUsedMb`), updating the **Output Panel**, **Integrated Terminal**, **Status Bar**, and **Toast Notifications**.

---

## Key Features

### Workbench & Editor
- **Monaco Editor (`@monaco-editor/react`)**: Full Python syntax highlighting, line numbers, auto-indentation, bracket matching, and Jump-to-Line highlighting from Global Search results.
- **File Explorer & Per-File Run**: Create, rename, and delete files or nested folders, with a hover **Run (`▶`)** button on every file node, context menu **Run** action, and breadcrumb **Run** trigger.
- **Global Search & Replace (`src/components/sidebar/SearchPanel.tsx`)**: Case-sensitive, whole-word, and RegEx search across all workspace files with one-click jump-to-line navigation and batch Replace All.
- **12 Built-in Themes (`src/constants/themes.ts`)**:
  - `VS Dark`, `VS Light`, `GitHub Dark`, `GitHub Light`, `One Dark Pro`, `Dracula`, `Nord Frost`, `Tokyo Night`, `Cyber Blue`, `Glass Black`, `Glass Emerald`, and `Glass Cyber Purple`.
- **Command Palette & Keyboard Shortcuts**: Quick command execution, pinned commands, and global IDE hotkeys via `useKeyboardShortcuts`.
- **Resilient UX**: `GlobalErrorBoundary`, `ErrorBoundary`, animated loading skeletons (`EditorSkeleton`, `ExplorerSkeleton`, `TerminalSkeleton`, `OutputSkeleton`, etc.), polished empty states, and a queue-backed **Toast Notification System** (`useToast()`) with progress bars and undo actions.

### Integrated Terminal & Python Runtime
- **Integrated Shell (`src/components/terminal/Terminal.tsx`)**:
  - `python <file.py>` / `python3 <file.py>` — Executes workspace Python files directly in the Pyodide worker and prints `stdout`, `stderr`, and exit status.
  - `pip install <pkg>` / `pip list` — Installs and lists Python packages via `micropip` and the store package manager.
  - `ls`, `cat <file>`, `pwd`, `echo`, `date`, `whoami`, `version`, `history`, `clear`, `help`.
- **Multi-File Imports**: Workspace folders and modules are mounted under `/workspace` in Pyodide MEMFS and added to `sys.path`.
- **Package Management (`src/services/python/PackageManager.ts`)**: Track installed modules and install pure-Python/Pyodide wheels using `micropip`.

### Browser Extension (Manifest V3) & Offline Persistence
- **Extension Entry Points**:
  - **Popup (`popup.html` / `extension/popup/Popup.tsx`)**: Compact `380×580` launcher showing Pyodide 3.11 status, recent files, theme toggle, storage usage meter, and one-click launch into the full IDE.
  - **New Tab Full-Page IDE (`index.html`)**: Overrides the browser New Tab (`chrome_url_overrides.newtab`) for a full-screen VS Code-like Python environment.
  - **Background Service Worker (`extension/background/background.ts`)**: Handles lifecycle (`install`, `activate`), context menu registration (`Open in PyLite Python IDE`), and typed message routing.
- **Unified Storage & Backup**:
  - `storageService` (`src/services/browser/storageService.ts`) abstracts `chrome.storage.local` with automatic fallback to **Dexie IndexedDB** (`src/services/db.ts`).
  - **JSON Import / Export (`src/components/dialogs/ExportImportDialog.tsx`)**: Export the full workspace (`files` + `settings`) as a validated `.json` backup and restore it offline anytime.

---

## Project Structure

```text
pylite-ide/
├── manifest.json                  # Manifest V3 extension configuration
├── index.html                     # Full-page IDE / New Tab entry point
├── popup.html                     # Extension action popup entry point (380x580)
├── vite.config.ts                 # Multi-entry Vite build (main + popup)
├── docs/
│   └── images/
│       ├── pylite-banner.svg      # Animated project banner SVG
│       ├── pylite-live-demo.svg   # Live animated IDE workflow demo SVG
│       └── pylite-architecture.svg# Animated architecture & pipeline SVG
├── extension/
│   ├── background/
│   │   └── background.ts          # MV3 background service worker & context menus
│   └── popup/
│       └── Popup.tsx              # Extension popup UI
└── src/
    ├── App.tsx                    # Root hydration (IndexedDB files, theme, settings)
    ├── main.tsx                   # Full IDE React entry point
    ├── popup-main.tsx             # Popup React entry point
    ├── commands/                  # Shell command parsers (help, python, clear, etc.)
    ├── components/
    │   ├── bottom/                # Resizable BottomPanel, ProblemsPanel, DebugConsole
    │   ├── commandPalette/        # Searchable Command Palette & footer
    │   ├── debug/                 # Interactive Debugger Console tabs
    │   ├── dialogs/               # Create, Rename, Delete, About, ExportImportDialog
    │   ├── editor/                # MonacoEditor with Jump-to-Line & theme sync
    │   ├── explorer/              # File tree, TreeNode (per-file Run), ContextMenu
    │   ├── output/                # Execution stdout/stderr output viewer
    │   ├── settings/              # Editor & runtime settings modal
    │   ├── sidebar/               # ActivityBar, SearchPanel, Packages, Snippets, History
    │   ├── statusbar/             # Live Pyodide status, package count, heap & offline badge
    │   ├── tabs/                  # Editor tab bar & workspace breadcrumbs
    │   ├── terminal/              # Integrated Terminal with real Pyodide execution
    │   ├── toast/                 # ToastProvider, ToastContainer, Toast, ToastProgress
    │   └── ui/                    # ErrorBoundary, GlobalErrorBoundary, Skeletons, EmptyState
    ├── constants/
    │   └── themes.ts              # 12 VS Code / Glassmorphism theme definitions
    ├── hooks/                     # useToast, useTheme, useExplorer, useKeyboardShortcuts, etc.
    ├── layouts/
    │   └── IDELayout.tsx          # Main workbench shell + GlobalErrorBoundary
    ├── services/
    │   ├── db.ts                  # Dexie IndexedDB schema & persistence helpers
    │   ├── browser/               # storageService, messageService, runtimeService
    │   └── python/                # PyodideService, PythonWorker, Runtime, Filesystem, PackageManager, ExecutionQueue
    └── store/
        ├── useIDEStore.ts         # Central Zustand workbench & execution state
        └── useCommandStore.ts     # Command palette registry & pinned commands
```

---

## Getting Started

### Prerequisites
- **Node.js** `18+` and **npm** (or `bun`)

### 1. Install Dependencies
```bash
npm install
```

### 2. Run in Web Development Mode
```bash
npm run dev
```
Open `http://localhost:3000` to use the full IDE workbench in your browser.

### 3. Type-Check & Build Production Bundle
```bash
npm run lint
npm run build
```
The multi-entry Vite build outputs both `index.html` (full IDE) and `popup.html` (extension popup) into `dist/`.

### 4. Load as a Browser Extension (Chrome / Edge / Firefox)
1. Build the project with `npm run build` and ensure `manifest.json` and extension assets are placed in your extension output folder.
2. **Chrome / Edge**:
   - Navigate to `chrome://extensions` (or `edge://extensions`).
   - Enable **Developer mode**.
   - Click **Load unpacked** and select the built extension directory.
3. **Firefox**:
   - Navigate to `about:debugging#/runtime/this-firefox`.
   - Click **Load Temporary Add-on...** and select `manifest.json`.

---

## Keyboard Shortcuts & Terminal Commands

| Shortcut / Command | Action |
| --- | --- |
| `Ctrl + Enter` | Run the active Python file in Pyodide |
| `Ctrl + P` / `Ctrl + Shift + P` | Open Command Palette |
| `Ctrl + Shift + E` | Focus File Explorer |
| `Ctrl + Shift + F` | Focus Global Search & Replace |
| `Ctrl + ,` | Open Settings Dialog |
| `python <filename.py>` | Execute a workspace file in the integrated terminal |
| `pip install <package>` | Install a Python package via `micropip` |
| `pip list` | List installed packages |
| `ls` / `cat <file>` / `pwd` | Inspect workspace files and directory |
| `clear` / `history` / `help` | Manage terminal output and command history |

---

## Permissions Explained (`manifest.json`)

- **`storage` & `unlimitedStorage`**: Persist workspace files, editor settings, and offline caches locally without hitting restrictive quota limits.
- **`activeTab`, `tabs`, `scripting`**: Launch the full-page IDE in a new tab from the extension popup or context menu.
- **`downloads`**: Export workspace backups as `.json` files via `ExportImportDialog`.
- **`clipboardRead`, `clipboardWrite` *(optional)***: Support copy/paste workflows inside the editor and output panels.

---

<div align="center">
Built with React, TypeScript, Monaco Editor, Zustand, Tailwind CSS, and Pyodide WebAssembly.
</div>
