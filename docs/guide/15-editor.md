# Code Editor

A built-in code editor with syntax highlighting, file management, and integrated tools. Review and edit files without switching to an external editor.

> This feature is desktop only.

## Overview

The Code Editor provides a VS Code-like editing experience inside Vibing with Grok. It is built on CodeMirror and supports syntax highlighting for over 20 languages. Use it to review code changes the Agent has made, make quick edits, or browse your project files.

## Opening Files

### File Tree

The left sidebar shows a file tree rooted at your sandbox path. Click any file to open it in an editor tab. The tree shows the directory structure of your project with standard expand/collapse controls.

### Quick Open

Press **Cmd+P** (or **Ctrl+P**) to open the Quick Open palette. Start typing a filename to search across your project and open it instantly.

### Command Palette

Press **Cmd+Shift+P** (or **Ctrl+Shift+P**) to open the Command Palette with available editor commands.

## Editor Tabs

Open files appear as tabs across the top of the editor area. Click tabs to switch between files. Close a tab by clicking its **X** button.

A breadcrumb trail below the tabs shows the full path to the currently open file.

## Syntax Highlighting

The editor automatically detects the file type and applies syntax highlighting. Supported languages include:

- **Web** -- JavaScript, TypeScript, JSX, TSX, HTML, CSS, Sass, Vue, PHP
- **Systems** -- Rust, Go, C, C++, Java, Swift
- **Scripting** -- Python, Ruby, Shell/Bash
- **Data** -- JSON, YAML, TOML, XML, SQL
- **Documentation** -- Markdown (with a dedicated Markdown editor mode)

## Editing and Saving

Edit files directly in the editor. Changes are saved when you explicitly save. The editor supports standard keyboard shortcuts for undo, redo, copy, paste, and selection.

### Git Diff Gutter

When your sandbox path is a git repository, the editor shows a diff gutter in the left margin. Added lines are marked green, modified lines are marked blue, and deleted lines are marked red. This gives you an at-a-glance view of what has changed compared to the last commit.

### AI Code Completion

The editor includes an AI-powered code completion feature that can suggest completions as you type.

## Find in Files

Press **Cmd+Shift+F** (or **Ctrl+Shift+F**) to open the search panel. Search across all files in your project with regex support.

## Integrated Terminal

Press **Ctrl+`** (backtick) to toggle the integrated terminal at the bottom of the editor. This is the same terminal described in the Terminal guide -- you can run commands, start servers, and interact with your project without leaving the editor view.

Drag the divider between the editor and terminal to resize the terminal panel.

## AI Chat Sidebar

Press **Cmd+Shift+L** (or **Ctrl+Shift+L**) to toggle the AI chat sidebar. This opens a chat panel alongside your code where you can ask questions about the file you are editing or request code suggestions in context.

## Image Viewer

When you open an image file (PNG, JPG, etc.) from the file tree, the editor displays it in an image viewer instead of showing raw binary data.

> Tip: Use the Code Editor alongside the Agent. After the Agent modifies files, open them in the editor to review the changes, check the git diff gutter, and make any manual adjustments before committing.
