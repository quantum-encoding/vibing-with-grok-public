# Troubleshooting

Common issues and how to resolve them.

## API Key Not Working

### Symptoms

- "API key required" error messages
- Responses fail immediately after sending

### Solutions

1. **Check the key format.** Each provider expects a specific prefix:
   - xAI: starts with `xai-`
   - OpenAI: starts with `sk-`
   - Anthropic: starts with `sk-ant-`
   - Gemini: starts with `AI`
   - Brave Search: starts with `BSA`

2. **Check your billing.** Most providers require an active billing account with credits. A valid key with no credits will still fail.

3. **Re-enter the key.** Clear the key (trash icon in Settings) and paste it again. A green checkmark confirms the key was accepted.

4. **Check the provider's status page.** Occasional outages happen. Try again in a few minutes.

> If you are using the managed subscription (vwg_ key), make sure the proxy toggle is enabled in Settings under the Plan tab.

## FFmpeg Not Found

### Symptoms

- Amber banner in the Video Editor saying FFmpeg is not available
- Export button is disabled

### Solutions

FFmpeg is required for video rendering and is not bundled with the app.

**macOS (Homebrew):**
```
brew install ffmpeg
```

**Windows (Chocolatey):**
```
choco install ffmpeg
```

**Linux (apt):**
```
sudo apt install ffmpeg
```

After installing, restart the app. It searches your system PATH for the `ffmpeg` binary.

## Agent Stuck or Not Responding

### Symptoms

- The agent spinner keeps spinning with no new tool calls or output
- No progress for over a minute

### Solutions

1. **Cancel the session.** Click the stop button in the agent toolbar. This cancels the current request.
2. **Start a new message.** After canceling, send a follow-up message to continue the conversation.
3. **Try a different model.** Some tasks work better with certain models. Switch to a faster model like `grok-4-1-fast-non-reasoning` for simpler tasks, or a more capable model for complex reasoning.
4. **Check the Activity Log.** Navigate to the Activity Log view to see if there are error entries with more details.

## Voice Not Connecting

### Symptoms

- Voice session fails to start
- No audio input detected
- "Microphone permission denied" errors

### Solutions

1. **Check microphone permissions.** On macOS, go to System Settings, then Privacy & Security, then Microphone, and make sure the app has permission.
2. **Check your audio input device.** Make sure the correct microphone is selected in your system sound settings.
3. **Try a different browser engine.** The voice feature uses the WebView's WebRTC implementation. On macOS this is WKWebView (Safari engine).
4. **Verify your xAI API key.** Voice requires an active xAI key for the real-time Grok voice API.

## Slow Responses

### Symptoms

- Long wait times before the agent starts responding
- Responses stream very slowly

### Solutions

1. **Try a faster model.** Reasoning models (those with "reasoning" in the name) are more capable but slower. Switch to a non-reasoning variant for faster responses.
2. **Reduce context size.** Large sandbox directories, many linked collections, or long conversation histories increase processing time.
3. **Check your internet connection.** All AI models are cloud-hosted and require a stable connection.
4. **Check the Usage dashboard.** If you are hitting rate limits, the provider may throttle your requests.

## Computer Use Not Working

### Symptoms

- "Chrome/Chromium not found" error
- Browser fails to launch

### Solutions

1. **Install a Chromium-based browser.** Chrome, Edge, Brave, or Vivaldi. The app checks standard installation paths.
2. **Check if port 9222 is available.** Computer Use connects to Chrome on port 9222. If another process is using that port, it will fail.
3. **Desktop only.** Computer Use is not available on mobile.

## SurrealDB Connection Issues

### Symptoms

- Database section shows disconnected
- Code graph, activity log, or memory features not working

### Solutions

1. **Check the connection URL.** The default is usually `ws://127.0.0.1:8000`. Make sure SurrealDB is running.
2. **Verify credentials.** The namespace and database must match what is configured in SurrealDB.
3. **Restart SurrealDB.** If the connection was lost, restarting the database server often resolves it.

## Reporting Bugs

If you encounter a bug that is not covered here:

1. **Enable Developer Mode.** In Settings under the Profile tab, toggle Developer Mode on.
2. **Check the log viewer.** Error and warning entries often contain useful details. You can copy individual log entries.
3. **Note the steps to reproduce.** What were you doing when the issue occurred? Which model and tools were involved?
4. **Report the issue.** Use the Support section in Settings, or open an issue on the project's GitHub repository. Include the relevant log entries and reproduction steps.

## Log Locations

The app stores logs and data in platform-specific directories:

- **macOS:** `~/Library/Application Support/com.vibing-with-grok.app/`
- **Linux:** `~/.local/share/com.vibing-with-grok.app/`
- **Windows:** `%APPDATA%\com.vibing-with-grok.app\`

Within this directory:

- `logs/agent-sessions/` -- JSONL session logs
- `.vibing/usage/records.jsonl` -- usage tracking data
- `.vibing/activity/` -- activity log database

> Developer Mode logs are displayed in-app only and are not written to disk. Enable Developer Mode in Settings and use the log viewer to see real-time diagnostic information.
