# Agent

The Agent tab is the power feature of Vibing with Grok. It gives an AI model autonomous access to your filesystem, shell, code execution, media generation, and more -- with a permission system that keeps you in control.

## Getting Started

1. **Set a sandbox directory.** Click the folder icon to choose a working directory. The agent operates within this directory for file and git operations.
2. **Pick a model.** The model selector supports Grok, Claude, GPT, Gemini, and DeepSeek models. Reasoning models (like grok-4-1-fast-reasoning) are the default and tend to work best for complex tasks.
3. **Type your request** and press Enter. The agent will plan, execute tools, and report back.

## Tool Categories

The agent has access to 80+ tools organized into categories:

### File Operations
- **read_file / read_full_file** -- Read file contents
- **write_file** -- Create or overwrite files
- **edit_file / search_and_replace_in_file** -- Make targeted edits
- **list_directory** -- Browse directory structure
- **search_code** -- Regex search across files
- **move_to_trash** -- Safely delete files

### Shell and Code
- **execute_command** -- Run shell commands in the sandbox
- **execute_code** -- Run Python, JavaScript, or other code snippets

### Media Generation
- **generate_image** -- Create images from prompts
- **generate_video** -- Produce video clips
- **generate_tts_audio** -- Text-to-speech narration
- **assemble_video** -- Combine images, audio, and captions into a video

### Web and Research
- **web_search / x_search** -- Search the web or X (Twitter)
- **fetch_page** -- Retrieve and read web pages
- **search_collection** -- Search your document collections

### Memory
- **save_memory_fact** -- Store persistent facts the agent remembers across sessions
- **search_memories** -- Recall previously saved facts

### Browser Automation
- **browser_navigate, browser_click, browser_type** -- Automate web interactions
- **browser_screenshot** -- Capture screenshots of pages
- **browser_get_text / browser_get_html** -- Extract page content

### Data and Visualization
- **render_visualization** -- Generate charts (line, bar, area, pie, candlestick, table)

### Batch API
- **create_batch_job, check_batch_status, retrieve_batch_results** -- Run large-scale API jobs

### Self-Creation
- **create_agent_profile** -- The agent can create new Assistant profiles
- **create_skill** -- Build reusable Claude skills

## Permission System

Not every tool runs automatically. The agent uses a three-tier permission model:

- **Allowed** -- Safe, read-only tools (read_file, list_directory, search_code) run without asking.
- **Needs Approval** -- Tools that modify your system (write_file, execute_command) show a permission modal. You see exactly what the agent wants to do and can **Approve**, **Deny**, or **Always Allow** for the session.
- **High Risk** -- Destructive or sensitive operations (like live trading) show a red-accented warning modal.

> **Tip:** Click "Always Allow" on a tool to stop being asked for that specific tool during the current session. The permission resets when you start a new session.

### Permission Modes

From the session config menu you can set the overall permission mode:

- **Default** -- Normal permission checks
- **Auto-approve** -- Automatically approve all tool calls (use with caution)
- **Locked** -- Deny all tool calls that need approval

## Sub-Agents

For complex tasks, the agent can spawn **sub-agents** -- lightweight AI workers that handle specific subtasks in parallel. Sub-agents have their own tool access (read-only by default) and report back to the main agent.

Sub-agent cards appear in the timeline showing their mission, tool calls, and final report. You can expand them to see full details.

## Git Checkpoints

When you set a sandbox directory that contains a git repository, the agent automatically:

1. Creates a session branch when you start
2. Auto-commits after file writes and command execution
3. Shows a checkpoint timeline in the sidebar

You can **revert** to any checkpoint if the agent makes unwanted changes. The checkpoint timeline shows each commit with its changes.

## Session Management

### Multiple Sessions
The agent supports multiple concurrent sessions via tabs at the top. Each session has its own:
- Conversation history and timeline
- Sandbox directory
- Git branch
- Model selection
- Tool permissions

Double-click a tab to rename it. Right-click for options like delete and pin.

### Session Config
Click the gear icon to access session configuration:
- **Plan Mode** -- Agent plans before acting
- **Incognito** -- Disable memory saving for the session
- **Hide Memory Tools** -- Remove memory tools from the agent's toolkit
- **Permission Mode** -- Set the approval policy

## Terminal Pane

Toggle the terminal pane to see a live terminal connected to your sandbox. The agent's shell commands execute here, and you can also type commands directly. The terminal uses a full PTY with color support.

## Browser Pane

When the agent uses browser automation tools, a browser pane appears showing the current page state alongside screenshots the agent captures.

## Activity Timeline

The main area shows a chronological timeline of:
- **Your messages** -- What you asked
- **Agent reasoning** -- The model's thinking process (for reasoning models)
- **Tool calls** -- Each tool invocation with arguments, status, and results
- **Sub-agent cards** -- Delegated tasks with their own tool history
- **Media** -- Generated images and videos displayed inline
- **Visualizations** -- Charts and data renders

Click any tool call card to expand it and see the full arguments and result. File edits show a color-coded diff.

## Context Files

Attach files from your filesystem as additional context. The agent reads them before responding, useful for providing reference code or documentation.

## Hooks and Workflows

- **Hooks** -- Automated actions that run at specific points (e.g., after every tool call)
- **Workflows** -- Multi-step sequences you can define and replay

## Cost Tracking

The cost badge in the header tracks token usage and estimated cost for the session. Click it for a per-model breakdown including input tokens, output tokens, and media generation costs.

## Tips for Effective Agent Use

- Be specific about what you want. "Refactor the auth module to use JWT" works better than "improve the code."
- Set the sandbox to the root of your project so the agent can navigate the full codebase.
- Use reasoning models for multi-step tasks -- they plan before acting.
- Review permission requests carefully. The preview shows exactly what will change.
- Use git checkpoints as a safety net. You can always revert.
