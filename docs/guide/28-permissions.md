# Permissions & Safety

The permission system is the safety layer between the AI agent and your computer. Every tool the agent wants to use is classified into a permission tier, and the app enforces rules about what can run automatically, what needs your approval, and what is always blocked.

## Permission Tiers

### Whitelisted (Auto-Approved)

These tools run without asking. They are read-only or have no side effects:

- **read_file**, **list_directory**, **search_code** -- reading your files
- **generate_image**, **generate_video**, **edit_image** -- creating media
- **save_memory_fact**, **search_memories** -- agent memory operations
- **brave_search**, **google_search** -- web search
- **browser_navigate**, **browser_screenshot** -- fetching web pages (read-only)
- **crypto_prices**, **trading_get_account**, **trading_get_positions** -- reading market data
- **render_visualization** -- creating charts and tables
- Various other read-only tools (list_collections, check_batch_status, graph_search, etc.)

### Graylisted (Needs Approval)

These tools modify files, execute code, or interact with external services. A permission modal appears showing exactly what the agent wants to do:

- **write_file**, **edit_file**, **replace_lines** -- modifying files
- **execute_command** -- running shell commands
- **execute_code** -- executing code snippets
- **move_to_trash** -- deleting files
- **browser_click**, **browser_type**, **browser_evaluate** -- interacting with web pages
- **trading_place_order**, **trading_cancel_order** -- financial transactions
- **upload_to_collection**, **delete_collection** -- modifying document collections
- **joplin_save_note** -- writing to your notes

### Blacklisted (Always Blocked)

Certain dangerous commands are blocked regardless of any setting:

- `rm -rf /` or `rm -rf ~` -- recursive deletion of root or home directory
- Direct device access (`/dev/`)
- Filesystem formatting (`mkfs`)
- Raw disk writes (`dd if=`)
- Fork bombs
- Unsafe permission changes on root

These patterns are checked against shell command arguments and cannot be overridden.

## Blocked Paths

File write operations are blocked for sensitive system directories:

- `/etc/`, `/root/`, `/.ssh/`
- `/usr/bin/`, `/usr/local/bin/`
- Other users' home directories
- System configuration files

The agent can read these locations but cannot write to them.

## Permission Modes

You can adjust the overall permission behavior in Settings under the Access tab:

- **Trust Session** -- when you approve a tool type (e.g., write_file), it is auto-approved for the rest of that session. Recommended for most users.
- **Standard** -- every single tool call shows a permission modal. Most secure but requires frequent interaction.
- **Skip All** -- all graylist tools run automatically. Blacklisted commands and blocked paths are still enforced.

> Even in Skip All mode, the blacklist and blocked path protections remain active. The most dangerous operations are always prevented.

## Permission Modals

When a graylisted tool needs approval, a modal appears showing:

- The **tool name** (e.g., write_file, execute_command)
- The **arguments** -- the exact file path, command, or code the agent wants to run
- **Approve** and **Deny** buttons

You can always deny any action. If you deny, the agent receives a message that the tool was denied and continues its work with that information.

### High-Risk Actions

Some actions trigger a special high-risk warning (shown in red):

- Live trading operations (when not in paper trading mode)
- Shell commands that match known risky patterns

## File System Sandboxing

The agent operates within a **sandbox directory** -- the working directory you set for the session. The agent can:

- Read files anywhere on your system (for context)
- Write files only within the sandbox directory (unless you approve writes elsewhere)

You can set the sandbox path per session or per agent profile.

## Git Checkpoints

When working in a git repository, the agent automatically creates **git checkpoints** after file modifications. This gives you a safety net:

- Each write operation triggers an auto-commit on a session branch.
- You can view the checkpoint history in the agent timeline.
- **Revert** any checkpoint to undo the agent's changes with a single click (uses `git reset --hard` to the selected commit).

> Git checkpoints work automatically in any directory that is a git repository. No setup required.

## Tips

> Start with **Trust Session** mode. It strikes a good balance between safety and convenience -- you review each tool type once per session.

> Always review shell commands carefully before approving. The permission modal shows the full command so you know exactly what will run.

> If you are working on important code, make sure you are in a git repository so checkpoints are created automatically. You can always revert if something goes wrong.
