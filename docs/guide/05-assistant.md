# Assistant

The Assistant tab provides a profile-based AI experience. Instead of configuring tools and prompts yourself, you pick a pre-built profile and start chatting. This is the best starting point for non-developers who want useful AI without the complexity of the Agent tab.

## Choosing a Profile

When you open the Assistant tab, you see a grid of profile cards. Each profile has a name, description, accent color, and icon that tells you what it does. Click a card to start a conversation with that profile.

### Built-in Profiles

Five profiles ship with the app:

- **General Assistant** -- A well-rounded helper with web search, memory, image generation, task management, and chart rendering. Good for everyday questions and tasks.

- **Blog Writer** -- Researches topics via web search, writes structured blog posts, generates header images, and saves drafts as markdown files. Give it a topic and it produces a publish-ready article.

- **Research Helper** -- Uses a reasoning model for deeper analysis. Searches multiple sources, cross-references information, creates data visualizations, and saves research notes to memory. Best for thorough investigation of a topic.

- **Social Content Creator** -- Generates social media content with eye-catching images and video. Give it a topic or product and it produces captions, hashtags, and matching visuals.

- **Video Creator** -- A full video production assistant. Describe the video you want, and it plans scenes, generates images, creates narration audio, and assembles everything into a finished video with captions and crossfades.

> **Tip:** Built-in profiles are marked with a "template" badge. You cannot delete them, but you can clone and customize them.

## Conversations

After selecting a profile, you enter a conversation view that works similarly to Chat. The AI responds according to its profile's system prompt and has access only to the tools enabled for that profile.

Key differences from the Chat tab:
- The system prompt is pre-configured by the profile
- Only profile-specific tools are available (no full agent toolkit)
- The model is set by the profile (though you can change it)
- Media generated during the conversation appears inline

Use the back arrow to return to the profile selector. Your conversation history is preserved.

## Tool Categories

Profiles can include tools from these categories:

| Category | Tools | What They Do |
|----------|-------|-------------|
| Research | Web Search, Web Answer, Search Collections | Find information online or in your documents |
| Memory | Save Memory, Search Memories, Recall Conversation | Remember and retrieve facts across sessions |
| Media | Generate Image, Generate Video, Edit Image, Generate TTS, Assemble Video | Create and edit visual and audio content |
| Files | Read File, List Directory, Write File | Read and write files on your system |
| Tasks | Create/List/Get/Update Task | Manage a simple task list |
| Data | Render Chart, Prepare Document | Visualize data and prepare documents |
| Advanced | Execute Command, Execute Code, Edit File, Move to Trash | Power tools (require approval) |

Tools marked as needing approval will prompt you before executing, just like in the Agent tab.

## Creating Custom Profiles

Click the **+** button on the profile selector to create a new profile. The editor lets you configure:

- **Name and description** -- What the profile is called and what it does
- **System prompt** -- Instructions that shape the AI's behavior and expertise
- **Text model** -- Which AI model to use for responses
- **Image/Video model** -- Which models to use for media generation
- **Enabled tools** -- Pick exactly which tools this profile can access
- **Icon and accent color** -- Visual identity on the profile card

### Cloning Profiles

Click the copy icon on any profile card to clone it. This creates an editable copy that you can customize. Cloning a built-in profile is the fastest way to create a tailored assistant.

## Session Management

Each profile maintains its own conversation sessions. When you select a profile, it resumes your most recent session or creates a new one. Conversations persist across app restarts.
