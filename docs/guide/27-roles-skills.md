# Roles & Skills

The Roles & Skills page lets you create reusable agent configurations and skill libraries. Open it from the sidebar.

The page has two tabs: **Agent Profiles** and **Skills Library**.

## Agent Profiles

An agent profile is a saved configuration that defines how the AI behaves in a session. Think of it as a specialized persona you can switch between.

### What a Profile Includes

- **Name and description** -- identify the profile at a glance.
- **Avatar** -- optional custom image for the profile.
- **Model and provider** -- which AI model to use (e.g., `grok-4-1-fast-reasoning`, `claude-sonnet-4-6`).
- **System prompt** -- instructions that shape the agent's behavior, tone, and focus area.
- **Tool preset** -- which tools the agent can access. Options include all tools, read-only tools, code-only tools, or a custom selection.
- **Enabled tools** -- when using a custom tool preset, pick exactly which tools are available.
- **Linked collections** -- attach document collections (xAI Collections or Vertex RAG corpora) for the agent to search automatically.
- **Default sandbox path** -- the working directory the agent starts in.
- **Git branch prefix** -- auto-name git checkpoint branches with this prefix.
- **Memory scope** -- whether the agent uses global memory, session-scoped memory, or profile-scoped memory.
- **Voice config** -- voice persona settings for real-time voice sessions.
- **MCP servers** -- external Model Context Protocol servers to connect.
- **Daily budget** -- optional spending cap in USD per day.

### Creating a Profile

1. Click the **+** button in the Agent Profiles panel.
2. Fill in the profile wizard: name, model, system prompt, tool preset, and any optional settings.
3. Save. The profile appears in the list.

### Using a Profile

In the Agent view, select a profile from the profile picker dropdown. The session will use that profile's model, system prompt, tools, and other settings.

### Editing and Deleting

Click a profile card to edit it. Use the delete button to remove a profile permanently.

## Skills Library

Skills are reusable knowledge snippets -- code patterns, instructions, templates, or reference material -- that can be injected into agent sessions as context.

### Creating a Skill

1. Click **New Skill** in the Skills Library tab.
2. Give it a name, description, and content (the actual text/code).
3. Add tags for organization (e.g., `rust`, `react`, `deployment`).
4. Save.

### Using Skills

Skills serve as context that the agent can reference. You can filter skills by tag or search by name. Skills tagged with programming languages can be filtered by language.

### Syncing to Collections

Click the **Sync** button to upload all skills to an xAI Collection, making them searchable by the agent during sessions.

## Context Files (Markdown Profiles & Skills)

In addition to the built-in profile and skill editors, you can point the app at folders of Markdown files on disk:

1. Click the **folder icon** in either the Profiles or Skills tab.
2. Select a directory containing `.md` or `.mdx` files.
3. The files appear in a sidebar list. Click one to open it in the built-in editor.
4. Check the box next to files you want to inject as context in agent sessions.

This is useful if you maintain your own library of prompts, coding guidelines, or reference documents as Markdown files.

## Anthropic Skills (Claude Models)

When using Claude models, you can attach **Anthropic Skills** to conversations. These are specialized capabilities hosted by Anthropic:

- **PDF** -- generate PDF documents
- **Word (docx)** -- generate Word documents
- **PowerPoint** -- generate presentations
- **Excel (xlsx)** -- generate spreadsheets

You can also create and manage **custom Anthropic Skills** through the Anthropic Skills API.

The Skills Picker appears in the Chat and Agent toolbars when a Claude model is selected. Click it to toggle skills on or off for the current session.
