# Chat

The Chat tab is a straightforward way to have AI conversations. Type a message, pick a model, and get a response with full markdown rendering, code highlighting, and inline media.

## Choosing a Model

Use the model selector at the top of the chat to switch between providers:

- **Grok** models (grok-3, grok-4, etc.)
- **Claude** (Sonnet, Opus)
- **GPT** (GPT-4o, o3)
- **Gemini** (Pro, Flash)
- **DeepSeek** (Chat, Reasoner)

Each provider requires its own API key, configured in Settings. If you are on the managed subscription plan, all models route through the proxy and you only need your subscription key.

> **Tip:** The model you select is saved per conversation, so you can have one conversation using Grok and another using Claude.

## Sending Messages

Type your message in the input bar and press Enter (or click Send). Responses stream in token by token, with a stop button to cancel mid-generation.

### Image Attachments

Click the paperclip icon to attach images to your message. The AI will analyze the image content as part of its response (vision capability depends on the model).

### URL Auto-Fetch

When you paste a URL into your message, Chat can automatically fetch and include the page content for context. Toggle this with the link icon in the toolbar.

## Built-in Tools

Chat has a lightweight set of tools that the AI can use during conversation:

- **Web Search** -- searches the web and returns results inline
- **Fetch Page** -- retrieves the full content of a URL you reference
- **Generate Image** -- creates images from text descriptions
- **Generate Video** -- produces short video clips from prompts
- **Batch Images** -- generates multiple images at once
- **Search/Save Notes** -- Joplin notebook integration (if configured)

Toggle individual tools on or off using the tools menu in the input bar.

### Image and Video Settings

When image or video generation tools are enabled, model-specific settings appear in the toolbar. You can configure aspect ratio, quality, style, and other parameters depending on the selected media model.

## Collections

Click the **Collections** button in the toolbar to attach one or more document collections to your conversation. When a collection is active, the AI searches it alongside your message to find relevant context from your uploaded documents.

> **Tip:** Create and manage collections from the Collections tab before using them in Chat.

## Structured Output

Toggle structured output mode to request responses in a specific JSON schema. This is useful for extracting structured data or getting consistently formatted results.

## Conversation History

Click the history icon to open the conversation drawer. From there you can:

- Switch between conversations
- Pin important conversations
- Rename conversations
- Delete old conversations
- Start a new conversation

Conversations persist across app restarts.

## Context Files

Use the file selector to attach local files as context for your message. The AI will read the file contents and factor them into its response.

## Skills (Claude Only)

When using a Claude model, a Skills picker appears in the toolbar. Skills give Claude access to a server-side code execution environment for tasks like data analysis, file processing, and running Python code. See [Settings](02-settings.md) for managing custom skills.

## Cost Tracking

A cost badge in the header shows the running cost of your conversation, broken down by input tokens, output tokens, and media generation costs. Click it for a detailed breakdown.

## Copying and Exporting

- Hover over any AI message and click the copy icon to copy the raw markdown
- Right-click on a message for the AI context menu with additional options
