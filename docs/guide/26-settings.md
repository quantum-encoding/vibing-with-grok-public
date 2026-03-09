# Settings & API Keys

The Settings page is your central hub for configuring the app. It is organized into four tabs: **Access**, **Plan**, **API Keys**, and **Profile**.

## Access Tab

### Permission Mode

Controls how the agent asks for approval before using tools. Three modes are available:

- **Trust Session** -- approve a tool type once, and it is auto-allowed for the rest of the session. This is the recommended default.
- **Standard** -- every individual tool call requires your approval.
- **Skip All** -- auto-approve all tool calls. Blocked paths and blacklisted commands are still enforced regardless of this setting.

> Skip All mode is only recommended for sandboxed or disposable environments where you are comfortable with the agent making changes without asking.

### Appearance

Choose between **Dark**, **Light**, and **System** themes. System follows your OS preference.

### Editor AI Completion

Toggle ghost-text code completion in the built-in editor. Powered by Codestral via Vertex AI. Requires a managed proxy subscription. You can adjust the completion delay (200ms to 2000ms).

## Plan Tab

### Managed Subscription

If you have a Vibing with Grok subscription, enter your `vwg_` API key here. The subscription routes all API calls through the managed proxy, so you do not need to set up individual provider keys.

You can view your credit balance, plan details, and subscription status. The toggle switches between using the proxy and using your own API keys.

### Provider Credits

View credit balances for providers that support balance checking.

## API Keys Tab

### Adding API Keys

Each AI provider has its own key field. Supported providers:

| Provider | Key prefix | What it unlocks |
|----------|-----------|-----------------|
| xAI (Grok) | `xai-` | Chat, Agent, Voice, Image/Video generation, Search |
| OpenAI | `sk-` | GPT and o-series models in Chat and Agent |
| Anthropic | `sk-ant-` | Claude models in Chat and Agent, Skills |
| Google (Gemini) | `AI...` | Gemini models, Computer Use, Knowledge Base |
| DeepSeek | `sk-` | DeepSeek models in Chat and Agent |
| Brave Search | `BSA...` | Web search tool for the agent |

To add a key:

1. Paste it into the corresponding field.
2. The app validates the key format and shows a green checkmark when the key is accepted.
3. Keys are stored locally on your device and are never sent anywhere except to the provider's own API.

To remove a key, click the trash icon next to it.

> You only need keys for the providers you want to use. At minimum, one provider key (or a managed subscription) is needed to start chatting.

### Extensions

Enable or disable optional extensions (like the Trading extension). Extensions may require their own API keys.

### Licenses

Manage license keys for premium features.

## Profile Tab

### Avatars

Set custom avatars for your messages and the default AI responses in chat bubbles. Click the avatar circle to upload an image.

### About You

Write a short bio about yourself -- your role, preferences, tech stack. This text is included in every agent session so the AI understands your context. Maximum 2000 characters.

### Database (Desktop Only)

Connect to a SurrealDB instance for features like code graph, activity logging, and cloud sync. Enter the connection URL and credentials.

### Cloud Connection

Connect to SurrealDB Cloud for cross-device file sync. Enter your cloud token to enable pushing and pulling files between devices. Pending transfers are shown when connected.

### Developer Mode

Toggle developer mode to access in-app logs. The log viewer shows error, warning, info, and debug messages with filtering and copy support. Useful for debugging issues.

### Tool Test Panel (Desktop Only)

Run individual agent tools in isolation for testing. Select a tool, provide arguments, and see the raw output.
