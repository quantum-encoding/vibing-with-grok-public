# Terminal

A built-in terminal with full PTY support, available on desktop. Run shell commands, monitor processes, and work alongside the AI Agent without leaving the app.

> This feature is desktop only.

## Overview

The Terminal provides a native shell experience inside Vibing with Grok. It uses a real pseudo-terminal (PTY) under the hood, so everything works exactly as it would in your system terminal -- interactive programs, colored output, tab completion, and shell configuration files like `.zshrc` are all loaded normally.

The terminal is powered by xterm.js and supports 256-color output and truecolor.

## Opening a Terminal

There are two places where terminals appear:

- **Agent view** -- each agent session can have a paired terminal. Click the terminal icon in the session tabs area to open it. The terminal opens in your sandbox directory.
- **Code Editor** -- press `Ctrl+`` ` (backtick) or click the terminal icon to toggle the integrated terminal panel at the bottom of the editor.

## Managing Sessions

You can run multiple terminal sessions simultaneously, each in its own tab.

### Creating Sessions

Click the **+** button in the terminal tab bar to spawn a new terminal session. Each session gets its own independent shell process.

### Renaming Sessions

Double-click a terminal tab to rename it. This helps you keep track of what each terminal is being used for -- for example, "dev server", "tests", or "build".

When you rename an agent session tab, the paired terminal is also renamed automatically to stay in sync.

### Closing Sessions

Click the **X** on a terminal tab to close that session. The shell process is terminated gracefully (SIGINT followed by EOF).

## Working with the Agent

The Agent and Terminal are designed to work together. When the Agent runs shell commands using the `execute_command` tool, it executes them in the sandbox directory. You can use the terminal to:

- Watch the output of long-running processes the Agent started.
- Manually run commands to verify the Agent's work.
- Start development servers or build processes that the Agent can then interact with.

The Agent can also read recent terminal output to understand what happened in a running process.

## Environment

The terminal starts with a clean environment. System-level variables (`HOME`, `PATH`, `SHELL`, `LANG`, etc.) are preserved, but build-time and application variables are stripped out. Your shell startup files (`.zshrc`, `.bashrc`) are sourced normally, so any environment variables you define there will be available.

The `TERM` variable is set to `xterm-256color` and `COLORTERM` is set to `truecolor`, so color-aware programs display correctly.

## Resizing

The terminal automatically resizes when you resize the pane. In the editor view, you can drag the divider between the editor and terminal to adjust the terminal height.

> Tip: If you see garbled output after resizing, try running `clear` or pressing `Ctrl+L` to redraw the screen.
