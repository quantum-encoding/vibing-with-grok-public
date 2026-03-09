# Computer Use

Computer Use lets an AI agent control a browser to accomplish tasks on the web. It navigates websites, clicks elements, fills forms, scrolls, and extracts information -- all by looking at screenshots of the page and deciding what to do next.

> This feature is desktop only. It requires a Chromium-based browser (Chrome, Edge, Brave, or Vivaldi) installed on your machine.

## How It Works

Computer Use launches a headless Chrome instance in the background and connects to it via the Chrome DevTools Protocol (CDP). The AI model receives a screenshot of the current page, decides on an action (click, type, scroll, navigate), and the app executes that action in the browser. This loop repeats until the task is complete or the iteration limit is reached.

The model powering Computer Use is **Gemini** (specifically the `gemini-2.5-computer-use-preview` model), so a **Google/Gemini API key** is required.

### Supported Actions

The agent can perform these browser actions:

- **Navigate** -- go to a URL
- **Click** -- click at a specific position on the page
- **Type text** -- click a field and type into it, optionally pressing Enter
- **Scroll** -- scroll the page or a specific element up, down, left, or right
- **Hover** -- move the mouse over an element
- **Drag and drop** -- drag from one position to another
- **Go back / forward** -- browser history navigation
- **Key combinations** -- press keyboard shortcuts (Ctrl+A, etc.)
- **Wait** -- pause for content to load
- **Search** -- open Google search

## Starting a Session

1. Open the **Computer Use** view from the sidebar.
2. Enter a **starting URL** (the page the browser should open first).
3. Describe the **task** you want the agent to accomplish (e.g., "Find the pricing page and list all plan names and prices").
4. Click **Start**.

The session begins. You will see:

- **Live screenshots** of what the browser sees, displayed as a filmstrip of thumbnails at the bottom.
- An **action log** showing each step the agent takes.
- A **status bar** with the current iteration count.

## Stopping a Session

Click the **Stop** button at any time to cancel the session. The browser tab will be closed and a summary of actions taken will be displayed.

Sessions also stop automatically when:

- The agent reports the task is complete.
- The maximum iteration limit is reached (50 for standalone sessions, 20 when invoked as an agent tool).

## Using Computer Use from the Agent

The agent can also invoke Computer Use as a tool during an agent session. When you ask the agent to do something on the web that requires interaction (not just fetching a page), it may launch a Computer Use sub-session automatically. These sub-sessions have a limit of 20 iterations.

## Permissions

Each interactive action (clicking, typing) goes through the permission system. The agent must have permission to perform browser modifications. Navigation and screenshots are read-only and auto-approved.

> Computer Use operates in a headless browser that is separate from your personal browser. It cannot access your cookies, saved passwords, or logged-in sessions.

## Requirements

- **Desktop only** -- not available on mobile (iOS/Android).
- **Chromium browser installed** -- Chrome, Edge, Brave, or Vivaldi. The app searches standard installation paths automatically.
- **Gemini API key** -- set in Settings under API Keys.

## Tips

> Computer Use works best with clear, specific task descriptions. Instead of "check my email," try "go to gmail.com, find the most recent email from John, and tell me the subject line."

> If the agent seems stuck or clicking the wrong elements, you can stop the session and try rephrasing the task or starting from a different URL.

> The viewport is fixed at 1280x800 pixels, which matches a standard desktop browser window.
