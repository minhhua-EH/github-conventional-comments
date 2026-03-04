# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run build    # Production build (minified output to extension/)
npm run dev      # Development mode with auto-rebuild on file changes
npm run clean    # Remove extension/ build directory
```

No test suite exists in this project.

## Architecture

This is a **Chrome Extension (Manifest v3)** that injects a comment-type picker UI into GitHub PR review pages. It helps users write conventional comments by selecting a label (e.g., "Issue", "Suggestion") and optional decorator (e.g., "blocking", "non-blocking").

### Build pipeline

Gulp + esbuild compiles TypeScript sources to `extension/` (gitignored):

- `src/main.ts` + `src/settings.ts` → bundled IIFE JS via esbuild
- `src/styles/*.scss` → compiled CSS via dart-sass + clean-css
- `manifest.json`, HTML, and icons are copied as-is

### Two UI interaction modes

Controlled by `chrome.storage.sync` setting `triggerMode` ("buttons" | "trigger" | "both"):

1. **Input handler** (`src/inputHandler.ts`): User types `!` in a GitHub textarea → popup appears with filtered comment type suggestions. Navigated with arrow keys / Ctrl+J/K, confirmed with Enter. Implements a state machine (`Stage` enum: `INACTIVE` → `SELECTING_LABEL` → `SELECTING_DECORATION`).

2. **Button handler** (`src/buttonHandler.ts`): When a textarea is focused, a button bar appears above it with all comment types as clickable buttons. Clicking a label shows decorator options via breadcrumb navigation.

### Key files

| File                   | Role                                                                         |
| ---------------------- | ---------------------------------------------------------------------------- |
| `src/main.ts`          | Entry point — reads settings and initializes the appropriate handler(s)      |
| `src/inputHandler.ts`  | "!" trigger popup logic                                                      |
| `src/buttonHandler.ts` | Button bar UI logic                                                          |
| `src/common.ts`        | Shared utilities: snippet generation, text insertion, GitHub page validation |
| `src/constants.ts`     | All 9 comment types and 4 decorator definitions                              |
| `src/types.ts`         | TypeScript interfaces and enums                                              |
| `src/position.ts`      | Caret position calculation for popup placement                               |
| `src/settings.ts`      | Settings dialog form (extension action popup)                                |

### Styling

CSS custom properties use `--c-` prefix to avoid collisions with GitHub's own variables. Dark/light mode is driven by `html[data-color-mode="dark"]`. Variables in `src/styles/global.scss` fall back to GitHub design tokens where possible.

### Text insertion

`insertSnippet()` in `common.ts` uses `document.execCommand('insertText')` with a fallback to direct `.value` assignment, to work with both plain textareas and GitHub's CodeMirror/contenteditable editors.
