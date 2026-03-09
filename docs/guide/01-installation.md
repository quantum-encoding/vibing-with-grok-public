# Installation & Setup

## Download

Download the latest version for your platform:

| Platform | Download |
|----------|----------|
| macOS (Apple Silicon) | [Vibing with Grok_1.0.0_aarch64.dmg](../../bin/macos/Vibing%20with%20Grok_1.0.0_aarch64.dmg) |
| Windows | Coming soon |
| Linux | Coming soon |
| iOS | TestFlight (contact us) |
| Android | APK available (contact us) |

## macOS Installation

1. Open the `.dmg` file
2. Drag **Vibing with Grok** to your Applications folder
3. On first launch, macOS may warn about an unidentified developer — right-click the app and choose **Open**, then click **Open** again in the dialog
4. The app is code-signed and notarized by Apple

## Adding API Keys

Vibing with Grok connects to multiple AI providers. You need at least one API key to get started.

### Required (pick one)

- **xAI (Grok)** — The default provider. Get a key at [console.x.ai](https://console.x.ai)
- **VwG Managed Subscription** — No API key needed. A monthly subscription that proxies all requests through our servers

### Optional Providers

Add these in **Settings** to unlock additional models and features:

| Provider | What it unlocks | Where to get a key |
|----------|-----------------|--------------------|
| OpenAI | GPT-5.4, DALL-E 3, Sora, Whisper, TTS | [platform.openai.com](https://platform.openai.com) |
| Anthropic | Claude Opus 4.6, Claude Sonnet 4.6 | [console.anthropic.com](https://console.anthropic.com) |
| Google (Gemini) | Gemini 2.5 Pro/Flash, Imagen 3, Veo | [aistudio.google.com](https://aistudio.google.com) |
| DeepSeek | DeepSeek Chat | [platform.deepseek.com](https://platform.deepseek.com) |
| Brave Search | Enhanced web search | [brave.com/search/api](https://brave.com/search/api) |

### How to Add a Key

1. Open the app and go to **Settings** (gear icon in the sidebar)
2. Find the provider section (e.g., "xAI API Key")
3. Paste your key and press Enter
4. A green checkmark confirms the key is valid

All keys are stored locally on your device and are never sent anywhere except the provider's API.

## Licensing (Optional)

The app works with your own API keys for free. Optional license bundles unlock additional provider support in the agent:

- **Anthropic Bundle** ($12.50) — Claude models in agent, batch, and mission
- **OpenAI Bundle** ($12.50) — GPT models in agent, batch, and mission
- **Google Bundle** ($12.50) — Gemini models in agent, batch, and mission
- **All Access** ($39.99) — Everything

Purchase at [vibingwithgrok.com](https://vibingwithgrok.com) and activate via the deep link or paste the code in Settings.

## System Requirements

- **macOS**: 12.0+ (Monterey or later), Apple Silicon or Intel
- **Windows**: 10 or later (64-bit)
- **Linux**: Ubuntu 20.04+ or equivalent
- **Disk space**: ~100MB for the app, plus space for generated media
- **Internet**: Required for AI features (all processing is cloud-based)

### Optional: FFmpeg

The Video Editor requires FFmpeg for exporting. Install it with:

```bash
# macOS
brew install ffmpeg

# Windows
winget install ffmpeg

# Linux
sudo apt install ffmpeg
```

The app detects FFmpeg automatically. If it's not found, the Video Editor will show a notice and disable export.
