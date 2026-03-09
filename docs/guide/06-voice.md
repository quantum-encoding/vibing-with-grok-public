# Voice

The Voice tab lets you have real-time spoken conversations with Grok using xAI's Realtime API. Talk naturally, and the AI responds with a synthesized voice. On desktop, additional sub-tabs provide text-to-speech, transcription, and music generation.

## Live Voice

### Connecting

1. Select a voice persona from the row of buttons at the top.
2. If you want the AI to use agent tools during the conversation, make sure **Tools** is toggled on and a sandbox directory is set.
3. Click the **Connect** button to open a live voice session.

Once connected, your microphone streams audio to Grok and you hear spoken responses in real time.

### Voice Personas

Six voices are available:

- **Vesper** -- A special companion persona with its own personality, persistent memory, and always-on tools. Vesper remembers previous conversations and has a distinct conversational style.
- **Ara, Rex, Sal, Eve, Leo** -- Standard voice personas. Each has a different vocal character. You can customize the system instructions for these voices via the settings panel.

> **Tip:** Vesper's settings (instructions, tool toggle) are locked because it uses a curated personality. Choose one of the other voices if you want full control over the system prompt.

### During a Session

While connected:

- **Mute/Unmute mic** -- Toggle your microphone without disconnecting
- **Mute/Unmute speaker** -- Silence the AI's voice output while still receiving responses
- **Type messages** -- Use the text input to send written messages during a voice session (useful in noisy environments)
- **Cost badge** -- Shows elapsed time and running cost ($0.05/minute)

The transcript area shows a running log of both your speech and the AI's responses, along with any tool calls the AI makes.

### Tool Access

When tools are enabled, the voice AI can:

- Read and write files in your sandbox
- Search your codebase
- Run shell commands
- Generate images and videos
- Search the web
- Save and recall memory facts

Tool calls appear as expandable cards in the transcript. Click to see the arguments and results.

> **Tip:** Set a sandbox directory before connecting if you want the voice agent to work with files. You can pick a directory using the folder icon in the settings panel.

### Disconnecting

Click the disconnect button (phone icon) to end the session. Your transcript is preserved and the final cost is displayed. Use the history icon to review past voice sessions.

## Text-to-Speech (Desktop)

The TTS sub-tab lets you convert written text into spoken audio. Type or paste text, select a voice and provider, and generate an audio file. Useful for creating narration, voiceovers, or audio content.

## Transcribe (Desktop)

The Transcribe sub-tab converts audio files to text. Upload an audio file and get a written transcript back. Supports common audio formats.

## Music Generation (Desktop)

The Music sub-tab generates music from text descriptions. Describe the style, mood, and instrumentation you want, and the AI produces an audio track.

## Voice History

Click the history icon to browse previous voice sessions. Each session shows the full transcript and any media generated during the conversation.

## Settings

Click the gear icon (available for non-Vesper voices) to configure:

- **System instructions** -- Customize how the AI behaves during voice conversations
- **Sandbox directory** -- Set the working directory for file and code tools

Settings persist between sessions.

## Cost

Voice sessions are billed at **$0.05 per minute** by xAI's Realtime API. The cost badge updates in real time during your session. Click it for a breakdown of duration and total cost.
