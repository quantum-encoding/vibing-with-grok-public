# Changelog

All notable changes to Vibing with Grok will be documented in this file.

## [0.1.0] - 2026-02-18

### Initial Release

#### Agent
- Autonomous AI agent with streaming SSE and 60+ tool calls
- Three-tier permission system (whitelist/graylist/blacklist)
- Sub-agent spawning (up to 6 read-only explorers per session)
- Git checkpoint system with auto-commit and one-click revert
- Persistent memory (global and per-session facts)
- Session logging with per-tool summaries
- Data visualization (line, bar, area, pie, table, candlestick charts)

#### Mission Control
- Multi-agent DAG orchestration with architect-worker model
- Interactive SVG canvas with pan/zoom/drag
- Bezier edge rendering with status-driven animations
- Interactive port connections (drag to create dependencies)
- Inspector sidebar with editable instructions and dependency management
- Node Library with categorized task templates
- Minimap and keyboard shortcuts (R, Cmd+Z)

#### Voice Agent
- Real-time voice via xAI Realtime WebSocket API
- 5 voice personas with server-side VAD
- Live transcription and tool calling during voice
- Sandboxed command execution with binary allowlist

#### Workspace
- Split-screen dual-agent mode (planning + execution)
- Shared task board coordination

#### Code Graph
- SurrealDB v3.0.0 with Tree-sitter parsing pipeline
- CoreML embeddings (768-dim) with HNSW indexing
- GraphRAG: semantic search + graph expansion + RRF scoring
- Per-project isolation with cloud sync to SurrealDB Cloud
- Concurrent embedding pipeline with backpressure

#### Additional Features
- Chat mode (non-agentic conversations)
- AI-powered web and X search
- Multi-model image generation (xAI Aurora, DALL-E 3, Gemini)
- Multi-model video generation (Grok Video, Sora, Veo)
- Media gallery with persistent library
- Collections (RAG) with semantic/hybrid/keyword search
- Multi-provider batch processing (xAI, OpenAI, Anthropic, Gemini)
- Interactive PTY terminal (xterm.js)
- Built-in code editor (CodeMirror)
- Full git dashboard (status, diff, commit, branch, stash, rebase, blame)
- Trading extension (Alpaca Markets, paper + live)
- Extensions hub with custom widgets
- Usage dashboard with cost tracking
- Crypto prices (CoinGecko)
- Roles & Skills system
- Build script templates (Android, iOS, macOS)
- Container sandbox (Docker/Podman)
- Light/dark theme
- Mobile support (iOS/Android) with cloud-backed code graph
