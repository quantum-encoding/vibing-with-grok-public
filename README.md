# Vibing with Grok

A full-featured AI development environment built on Tauri 2.0. Desktop-first (macOS, Windows, Linux) with mobile support (iOS, Android).

**Rust backend + React/TypeScript frontend. 170K+ lines across Rust + TypeScript. 80+ agent tools. 500+ Tauri commands. 9 AI providers. Real-time voice. SurrealDB data hub. Code graph analysis. Mission orchestration. Multi-agent research. Worktree arena. Agent benchmarking. Video editor. Computer use browser automation. Vector word explorer. ESLint + TypeScript strict mode. Zero lint errors.**

https://github.com/quantum-encoding/vibing-with-grok

---

## Features

### Agent

Autonomous AI agent with streaming SSE, tool calling, and a three-tier permission system. The agent can read and write files, execute shell commands, run code, search codebases, generate media, manage git checkpoints, spawn sub-agents, and more.

- **Models**: Multi-provider — Grok (xAI), Claude (Anthropic), GPT (OpenAI), Gemini (Google). Model groups filtered in the TopBar dropdown based on which API keys are configured. Grok is the default; sub-agents always run on `grok-4-1-fast-non-reasoning`
- **Sub-agents**: Up to 6 per session with 4 profiles — code analysis, web research, reasoning coder, verifier
- **Permission system**: Whitelist (auto-execute) / Graylist (modal approval) / Blacklist (hard block)
- **Git checkpoints**: Auto-commit after file writes and command execution, session branches, one-click revert
- **Session logging**: JSONL transcripts with per-tool summaries
- **Persistent memory**: Save and recall facts across sessions (global + per-session scopes)
- **Knowledge store**: SQLite-backed conversation history with category/project scoping
- **MCP integration**: Connect external Model Context Protocol servers for custom tools
- **Hooks**: Pre/post tool-use hooks for custom automation
- **Data visualization**: Inline Recharts rendering (line, bar, area, pie, table, candlestick)
- **Parallel tool execution**: Concurrent execution when all pending tools are whitelisted
- **Planning mode**: Restricted read-only tool set for approach design
- **Incognito mode**: Session without memory fact extraction
- **Agent profiles & skills**: Custom system prompts, tool presets, linked collections
- **User toolkit**: External CLI tool integration
- **Task queue**: Queue multiple tasks with priority, retries, and parallel execution

### Voice Agent

Real-time voice conversations via xAI's Realtime WebSocket API with full tool calling support. Session persists across navigation — transcripts and connection survive page changes.

- 6 voice personas: Vesper (premium companion), Ara, Rex, Sal, Eve, Leo
- Server-side VAD (voice activity detection)
- Live transcription (input + output)
- Agent tool calling during voice (file ops, shell, code search, memory)
- Sandboxed command execution with binary allowlist and environment hygiene
- Voice session history with searchable transcripts
- Text-only fallback mode
- Voice cost tracking ($0.05/min)
- **TTS panel**: Multi-provider text-to-speech (OpenAI, Google)
- **STT panel**: Speech-to-text via Whisper
- **Music generation panel**: Multi-provider music creation (Suno, Google Lyria)

### Mission Control (Desktop)

Visual multi-agent workflow orchestration system. Design task DAGs, assign models per task, and execute with parallel workers.

- **Architect mode**: AI plans task DAG from a goal description
- **Direct mode**: Import tasks from CSV/JSON or build manually, skip the architect
- **Per-task model assignment**: Different AI models for different tasks (xAI, Anthropic, OpenAI, Google, DeepSeek)
- **DAG graph view**: Interactive canvas with zoom/pan, node dragging, bezier edges with status-colored animations, minimap, and keyboard shortcuts
- **Canvas editor**: Drag-and-drop visual DAG with connection ports for dependency creation
- **Plan editor**: Structured text editor for task instructions
- **Inspector panel**: Edit instructions, model, dependencies for each task
- **Parallel execution**: Up to 8 concurrent workers with cost guardrails
- **Git isolation**: Per-mission branch with auto-checkpoints
- **Real-time monitoring**: Live status updates, cost tracking, pause/cancel
- **AI review**: Post-completion review agent scores mission quality across categories with strengths/improvements

### Research Pipeline (Desktop)

Multi-agent research system with a 4-phase pipeline for deep investigation and document assembly.

- **Phase 0 — Plan**: AI generates a numbered research checklist from a topic
- **Phase 1 — Search**: Agent loop with deep search tools (Brave Search) to gather findings
- **Phase 2 — Synthesize**: Parallel workers summarize findings chunks (configurable 1-10 workers)
- **Phase 3 — Assemble**: Agent assembles final document with section-writing tools
- Real-time progress monitoring with activity timeline
- Persistence: findings, synthesis, and final document saved per session
- Export to Markdown with metadata frontmatter
- Multi-provider support (Anthropic + xAI)

### Worktree Arena (Desktop)

Parallel agent races in isolated git worktrees. Pit multiple models against each other on the same task to compare approaches and outputs.

- **Race mode**: Same prompt, different models — compare side by side
- **Isolation mode**: Different prompts/agents in isolated worktrees
- **Verification**: Automated test execution with retry logic after each agent completes
- **AI review**: Post-completion review scoring for each agent's output
- **Diff comparison**: Compare agent outputs across worktrees
- **Accept winner**: Merge winning agent's worktree, optionally squash commits
- Real-time activity tracking per agent

### Benchmark (Desktop)

Agent benchmarking system for evaluating model performance on code tasks.

- **Task bank**: Built-in Go code completion tasks with templates and tests
- **Custom tasks**: Create your own benchmark tasks with test cases
- **Multi-model**: Run benchmarks across multiple models in parallel
- **Metrics**: Pass rate, cost, duration tracking per model
- **Leaderboard**: Model rankings sorted by pass rate, cost, or custom ratings
- **Work stealing**: Load-balanced task queue across benchmark agents
- **Results dashboard**: Recharts visualizations of benchmark metrics
- **Run history**: Save, load, and compare benchmark runs

### Assistant

The onramp for the 90% of users who aren't developers. The Assistant tab is built around **profiles** — named personas that each carry their own system prompt, model selection, tool preset, and conversation history. Pick a profile, start talking, and the AI behaves exactly as configured. No setup beyond choosing what you want it to be.

**Per-role model routing** is the core idea: every profile has three independent model slots — one for text/reasoning, one for image generation, one for video generation. A "Blog Writer" profile can use Grok for prose, Aurora for header images, and skip video entirely. A "Social Content Creator" can use the fastest reasoning model for captions, Aurora Pro for visuals, and Grok Video for reels — all in the same conversation, switching automatically based on what's needed. You're not locked into one provider per session.

**Profile anatomy:**
- `textModel` — reasoning and conversation (Grok 4.1 Fast, Grok 4.1 Reasoning, etc.)
- `imageModel` — image generation triggered by the assistant (`xai_imagine`, `xai_imagine_pro`, DALL-E, Imagen, etc.)
- `videoModel` — video generation (`grok_video`, Sora, Veo, etc.)
- `systemPrompt` — plain-English role description, no prompt engineering required
- `enabledTools` — per-profile tool allowlist across 7 categories (Research, Memory, Media, Files, Tasks, Data, Advanced)
- `icon` + `accent` — visual identity for the profile card

**Built-in starter profiles** (clone-and-customize, can't be deleted):
- **General Assistant** — research + memory + image generation, all-purpose
- **Blog Writer** — researches topics, writes articles, generates header images, saves drafts to disk
- **Research Helper** — multi-source search, cross-reference, data visualization, cites everything
- **Social Content Creator** — hooks, captions, hashtags, high-quality images, video scripts

**How it works for a non-coder:** open the Assistant tab → pick a profile card → type naturally → the AI uses the right tools automatically. Need it to remember something? It saves to memory. Need an image? It generates one inline. Need to research a topic? It searches the web. The user never configures a model or writes a prompt.

**For power users:** clone any built-in profile, edit the system prompt, swap models, toggle tools on/off, save. Create as many profiles as you need — each maintains its own session history with full multi-turn context continuity via `previous_response_id`. Tools that write files or execute code show an approval modal before running.

- Multi-turn conversation with streaming responses and timeline view
- Inline media rendering — generated images and videos appear directly in the conversation
- Session persistence per profile — switch profiles without losing history
- Base64 media stripped from persistence (conversation text survives restarts, media re-generates)
- Mobile-compatible — the only tab in VwG designed for phone screens

### Chat

Non-agentic AI conversation with Grok. No file system access — safe for brainstorming, creative writing, and general questions. Supports conversation history, message search, structured output, and media insertion from gallery.

### Code Graph (Desktop)

Codebase analysis powered by SurrealDB v3.0.0 with Tree-sitter parsing.

- **Ingest**: Parse any codebase into a function call graph (Rust, TypeScript, Python, Go, C, C++, Swift, Zig)
- **Semantic search**: CoreML embeddings (768-dim) with HNSW indexing
- **GraphRAG**: Semantic search + graph expansion + RRF scoring
- **Explore**: Navigate function relationships, callers, callees, and file structure
- **Per-project isolation**: Each project gets its own database namespace
- **Cloud sync**: Desktop (RocksDB) syncs to SurrealDB Cloud for mobile read access
- **Concurrent embedding pipeline**: Producer-consumer architecture with backpressure
- **Stats dashboard**: Recharts visualizations of codebase metrics
- **Code Scanner**: Static analysis (regex patterns) + AI-powered scan with cost estimation, concatenation engine for token counting

### SurrealDB Panel (Desktop)

Top-level data hub showcasing SurrealDB as a first-class feature. General-purpose database management, not code-specific (Code Graph has its own page).

- **Dashboard tab**: Connection banner (Embedded/External/In-Memory), 5 stat cards (databases, tables, records, memory facts, embedding coverage), Recharts bar + pie charts, registered projects table, recent memory facts, "Powered by SurrealDB" badge
- **Explorer tab**: Database selector + table list with record count badges, paginated record browser (20/page) with expandable inline JSON detail
- **Query tab**: SurrealQL console with Cmd+Enter execution, database selector, template dropdown (INFO FOR DB, recent facts, call graph sample, etc.), table + JSON result views, persistent query history (last 50)
- **Memory tab**: Stats row (facts, categories, sessions, projects, relations), category pie chart, text search with category/scope filters, fact cards with click-to-detail showing related facts, sessions, and projects via graph traversal
- **Safety**: Query console blocks destructive operations (REMOVE, DROP, DEFINE, DELETE)
- **External DB support**: Connect to remote SurrealDB instances via WebSocket with JWT or username/password authentication — configured in Settings

### Search & Deep Research

AI-powered web and X (Twitter) search with grounded answers and source citations via Grok's real-time search engine. Deep research mode with multi-iteration investigation and report generation. Brave Search integration for quick answers and deep search with history.

- **Deep Research**: Multi-provider deep research tasks (OpenAI, Gemini) with background processing, status polling, and rich result rendering
- **OpenAI Deep Research**: `o3-deep-research` model with citation extraction and source linking
- **Gemini Deep Research**: `gemini-2.5-flash-deep-research` with grounding metadata and search suggestions

### Image Generation

Multi-model AI image generation with batch support and editing.

- **Generators**: xAI Aurora, OpenAI DALL-E 3/GPT-Image, Google Gemini/Imagen
- **Edit tab**: Canvas-based inpainting and prompt-based editing
- **Templates**: Built-in + user-created templates with PDF extraction
- Batch generation, aspect ratios, quality levels, style controls
- Prompt idea generator, gallery integration

### Video Generation

Generate and edit short video clips from text prompts.

- **Generators**: Grok Video, OpenAI Sora, Google Veo
- **Edit tab**: Frame-precise trimming, speed control, text overlays
- Style controls, duration settings, gallery integration

### Video Editor

Multi-track timeline editor for assembling clips into finished videos.

- Multi-track timeline with drag-to-reorder clips and audio
- Trim, adjust timing, and preview with playback controls
- Aspect ratio presets (16:9, 9:16, 1:1, 4:5)
- Quality settings (Fast/Good/Best) and FPS configuration
- FFmpeg-based rendering pipeline
- Add clips from gallery or **import any image from anywhere on disk**
- Default duration per photo with "Apply to all" and audio-fit distribution
- Audio preview playback in clip picker, persistent project state

### Gallery

Browse, manage, export, and delete all generated images and videos. Persistent media library with filtering, batch operations, and provider/model labeling.

### Collections (RAG)

Upload documents for retrieval-augmented generation. 70+ supported file types.

- Semantic, hybrid, and keyword search modes
- Powered by xAI Collections API
- Link collections to agent profiles for automatic context injection

### Batch Processing

Multi-provider batch processing at reduced pricing.

- **Providers**: xAI, OpenAI, Anthropic, Gemini, DeepSeek
- **Pricing**: 50% off standard rates, ~24 hour turnaround
- CSV/TXT file loading for bulk prompts
- Job management: create, status, results, cancel

### Terminal (Desktop)

Interactive PTY terminal with xterm.js.

- Multiple named terminal sessions
- Paired with agent sessions for direct shell access
- Full terminal emulation with fit, web-links, and search addons

### Editor (Desktop)

Built-in code editor with CodeMirror syntax highlighting.

- File tree browser with directory navigation
- Command palette (`Ctrl+P`), breadcrumb navigation
- Multiple editor tabs, find/replace
- Image viewer, embedded terminal

### Git (Desktop)

Full version control dashboard with 35+ operations.

- Status, diff, commit, branch management
- Stash, interactive rebase, cherry-pick, blame, tagging
- Repository scanning, multi-repo support, GitHub integration
- Agent checkpoint history visualization, git log graph

### Trading Extension

Alpaca Markets integration for stock and crypto trading.

- Paper and live trading modes
- Account overview, positions, orders, market data
- 11 agent tools (8 whitelisted, 3 graylist for order/cancel/close)
- Live trading requires explicit high-risk approval

### Extensions Hub

Browse and enable app extensions. User-created extensions with custom widgets (stat, chart, table, markdown, key-value list). Built-in extensions: Trading Dashboard, PDF Pro.

### PDF Pro Extension

Professional PDF generation via zigpdf FFI.

- **Free**: Template cards (shareable templates)
- **Premium**: Invoices, contracts, crypto receipts, share certificates
- QR code and identicon generation
- Schema-based document editor, user template management

### Usage Dashboard

Token consumption and cost tracking with Recharts visualizations.

- Daily, per-model, per-provider, per-session breakdowns
- Area, bar, and pie charts
- Multi-provider cost aggregation

### Roles & Skills

Create custom agent profiles with system prompts, model selection, tool presets, voice configuration, daily budgets, and linked document collections. Define reusable skills with tags and example prompts. AI-guided creation.

### MCP Servers (Desktop)

Model Context Protocol server management. Add, configure, and monitor external tool servers with health checking, tool allowlists, and authorization support.

### Sandbox (Desktop)

Container-based sandboxing for agent tool execution.

- Docker/Podman support with `--cap-drop=ALL` and minimal capabilities
- Path translation for tool calls
- Promotes graylist tools to auto-approved when sandbox is active
- Firecracker VM support (planned)

### Remote / P2P

Device pairing via qe-warp P2P layer. QR code pairing, relay server configuration, connection state management.

### Vector Word Explorer (Desktop)

Interactive semantic word exploration with 768-dimensional embeddings.

- Explore word relationships via PCA-projected 2D visualization (Plotly)
- Search words, expand neighbors, view cosine similarity scores
- Sticky words mode to combine and compare multiple words
- Generate coherent sentences from word combinations
- Save, load, export, and import exploration profiles as JSON
- Integrated image/video generation from word clusters

### Computer Use (Desktop)

AI-controlled browser automation via Gemini Computer Use + Chrome DevTools Protocol. Available as a standalone view and as an agent tool.

- **Gemini vision loop**: Screenshot → Gemini analyzes → executes CDP action → screenshot → repeat
- **12 browser actions**: click, type, navigate, scroll, hover, drag-and-drop, key combos, back/forward, wait, search
- **Safety**: Gemini `require_confirmation` flow mapped to existing permission modal
- **Agent tool**: Main agent can delegate web tasks via `computer_use(url, task)` tool
- **Live screenshots**: Real-time screenshot viewer with thumbnail strip and action log
- **Session control**: Start/stop with cancel token, max 50 iterations standalone / 20 as tool
- Uses existing CDP infrastructure (no additional browser dependency)

### Crypto Prices

Real-time cryptocurrency prices via CoinGecko (no API key required). Historical price data for charting.

### Build Script Templates

Generate platform-specific build scripts from templates (Android, iOS Tauri, iOS Native, macOS).

---

## Agent Tools (80+)

### Always Allowed (Whitelist)

| Tool | Description |
|------|-------------|
| `read_file` | Read file contents (smart truncation for large files) |
| `read_full_file` | Read complete file without truncation |
| `list_directory` | List files/directories with smart exclusion |
| `search_code` | Regex search across files via ripgrep |
| `generate_image` | Generate images (multi-model) |
| `generate_video` | Generate video clips |
| `spawn_sub_agent` | Spawn read-only explorer sub-agents |
| `start_research` | Deep multi-iteration web research |
| `save_memory_fact` | Save facts to persistent memory |
| `search_memories` | Search saved memory facts |
| `save_knowledge` | Save to SQLite knowledge store |
| `search_knowledge` | Search knowledge by category/project |
| `recall_conversation` | Retrieve past conversation context |
| `create_collection` | Create document collection |
| `upload_to_collection` | Upload files to collection |
| `search_collection` | Search across collections |
| `list_collections` | List all collections |
| `create_batch_job` | Submit batch requests |
| `check_batch_status` | Check batch job progress |
| `retrieve_batch_results` | Download batch results |
| `list_batch_jobs` | List all batch jobs |
| `graph_search` | Search functions by name |
| `graph_context` | Explore function call graph |
| `graph_file` | List functions in a file |
| `graph_stats` | Get graph statistics |
| `graph_semantic_search` | Search by meaning/concept |
| `graph_find_similar` | Find similar functions |
| `render_visualization` | Render charts in timeline |
| `preview_edit` | Preview file edits (diff only) |
| `create_build_script` | Generate build scripts |
| `prepare_document_data` | Structured output for PDF generation |
| `crypto_prices` | Current crypto prices |
| `crypto_price_history` | Historical price data |
| `take_screenshot` | Capture webpage screenshots |
| `task_list` / `task_get` | Read task board |
| `create_agent_profile` | Create custom agent profile |
| `create_skill` | Create reusable skill |
| `browser_*` | Headless Chromium browser control (8 tools) |
| `trading_get_*` | Trading read operations (7 tools) |
| `joplin_search` | Search Joplin notes |
| `cloud_sync_file` | Push files to SurrealDB Cloud |

### Needs Approval (Graylist)

| Tool | Description |
|------|-------------|
| `write_file` | Write content to files |
| `edit_file` | Unified find/replace with dry-run support |
| `execute_command` | Run shell commands (with timeout) |
| `execute_code` | Execute code (Python, JS, Bash, Rust, Go, Zig) |
| `request_pseudo` | Elevated multi-command batch |
| `move_to_trash` | Delete files (recoverable via system trash) |
| `delete_collection` | Delete document collection |
| `cancel_batch_job` | Cancel batch job |
| `graph_ingest` / `graph_embed` / `graph_update` | Modify code graph |
| `trading_place_order` / `trading_cancel_order` / `trading_close_position` | Trading operations |
| `computer_use` | AI browser automation (Gemini CU) |
| `joplin_save_note` | Save notes to Joplin |
| `generate_extension` | Create user extensions |
| `task_create` / `task_update` / `task_add_note` | Modify task board |

### Hard Blocked (Blacklist)

- `rm -rf /` and similar root/home recursive deletes
- Direct device access (`/dev/`)
- Filesystem formatting (`mkfs`)
- Raw disk writes (`dd if=`)
- Fork bombs
- Writes to `/etc/`, `/root/`, `/.ssh/`, sensitive key files

---

## Safe Execution (Voice Agent)

The voice agent's `execute_command` runs through a hardened executor (`safe_exec.rs`):

- **Binary allowlist**: Only 34 approved binaries (ls, cargo, git, node, python, etc.)
- **Path sandboxing**: All path arguments verified to stay within the workspace directory
- **Shell injection blocking**: Patterns like `; && || | \` $(` are rejected
- **Environment hygiene**: `env_clear()` + only safe vars (PATH, HOME, TERM). API keys and SSH agents are stripped.
- **Dangerous ops**: `rm` always requires approval; `mv`/`cp` require approval when targeting outside sandbox
- **No shell wrapping**: Commands run directly via `tokio::process::Command`, never `sh -c`

---

## Permission System

Three-tier permission model for all agent tool calls:

1. **Whitelist** — Read-only and generative tools execute immediately
2. **Graylist** — Write/execute tools show a frontend modal for approval (with "Always approve" per session)
3. **Blacklist** — Dangerous patterns are hard-blocked, no override possible

Additional safeguards:
- High-risk commands (`rm -rf`, `git push`, `sudo`, `pip install -g`) get red-styled warning modals
- Blocked write paths prevent writes to `/etc/`, `/.ssh/`, `.env`, credential files
- Trading in live mode triggers high-risk approval flow
- Sandbox promotion: Graylist tools auto-approved when container sandbox is active

---

## Architecture

```
src-tauri/              Rust backend (Tauri 2.0)
  src/
    commands/           500+ Tauri commands
      sandbox/          Container/Firecracker sandbox abstraction
      worktree/         Worktree arena orchestration
      swarm_bench/      Agent benchmarking system
      mission_control/  Multi-agent mission execution
    db/                 SurrealDB (code graph, memory, embeddings, GraphRAG, cloud sync, external DB)
    ingest/             Tree-sitter parsing pipeline (multi-language)
    safe_exec.rs        Sandboxed command executor
    state.rs            AppState (API keys, permission channel, sandbox)
    lib.rs              App entry point (500+ registered commands)
  templates/            Build script templates (Android, iOS, macOS)

src/                    React/TypeScript frontend
  components/           UI components (33 pages, 41 directories)
  stores/               Zustand state management (43 stores)
  hooks/                Custom React hooks
  lib/                  Utilities, Tauri wrappers, types, constants

agent-toolkit-library/  External Rust crates
  crates/
    tool-file-ops       File read/write/search
    tool-shell-exec     Shell command execution
    tool-code-search    Code search via ripgrep
    tool-code-exec      Code execution (multi-language)
    tool-image-gen      Image generation (multi-provider)
    tool-image-edit     Image editing (multi-provider)
    tool-video-gen      Video generation (multi-provider)
    tool-browser        Headless Chromium automation
    tool-ai-search      AI-powered web search
    tool-tts            Text-to-speech (multi-provider)
    tool-stt            Speech-to-text
    tool-music-gen      Music generation
    tool-embeddings     Embedding generation
    tool-structured-output  Structured data extraction
    task-queue          Persistent task queue with retries
```

### Key Patterns

- **Streaming SSE**: Agent loop streams responses via Server-Sent Events
- **Multi-provider agent routing**: Grok uses the xAI Responses API; Claude routes through `providers::anthropic::agent`; GPT through `providers::openai::agent` (Responses API); Gemini through `providers::google::agent` (OpenAI-compatible Chat Completions at `/v1beta/openai/chat/completions`). All non-Grok providers share the same tool dispatch and Tauri event stream.
- **Multi-turn context**: `previous_response_id` chains Grok turns; other providers accumulate a `messages` conversation array within the single `run_agent_loop` invocation
- **Smart file reading**: Files <60KB sent in full; larger files get head+tail truncation
- **Token efficiency**: Tool results use compact text format (not JSON)
- **Concurrent pipelines**: Embedding generation uses producer-consumer with bounded channel backpressure
- **Event-driven orchestration**: Tauri events drive store updates for real-time mission/arena/benchmark monitoring
- **Trait-based sandbox**: `dyn Sandbox` abstraction for Container and future Firecracker backends

---

## State Management

43 Zustand stores with `persist` middleware:

`activityStore` `agentStore` `appStore` `artifactStore` `assistantStore` `benchmarkStore` `chatStore` `cloudStore` `contextFileStore` `dbStore` `deepResearchStore` `editorStore` `extensionStore` `gitStore` `graphStore` `localMcpStore` `logStore` `mcMissionStore` `mcResearchStore` `missionStore` `mobileInputStore` `pdfStore` `planningStore` `priceStore` `profileStore` `remoteStore` `researchPipelineStore` `researchStore` `sandboxStore` `scannerStore` `skillStore` `surrealStore` `taskQueueStore` `terminalStore` `toolkitStore` `tradingStore` `usageStore` `userTemplateStore` `vectorExplorerStore` `videoEditorStore` `voiceStore` `workflowStore` `worktreeStore`

---

## Routes

| Route | Name | Desktop Only |
|-------|------|:---:|
| `/` | Chat | |
| `/agent` | Agent | |
| `/assistant` | Assistant | |
| `/surreal` | SurrealDB | Yes |
| `/voice` | Voice Agent | |
| `/roles-skills` | Roles & Skills | |
| `/search` | Search | |
| `/image` | Image Generation | |
| `/video` | Video Generation | |
| `/video-editor` | Video Editor | |
| `/gallery` | Gallery | |
| `/collections` | Collections (RAG) | |
| `/batch` | Batch Processing | |
| `/extensions` | Extensions Hub | |
| `/usage` | Usage Dashboard | |
| `/remote` | Remote / P2P | |
| `/about` | About | |
| `/terminal` | Terminal | Yes |
| `/editor` | Editor | Yes |
| `/git` | Git | Yes |
| `/graph` | Code Graph | Yes |
| `/vectors` | Vector Word Explorer | Yes |
| `/mcp` | MCP Servers | Yes |
| `/sandbox` | Sandbox | Yes |
| `/mission` | Mission Control | Yes |
| `/research-pipeline` | Research Pipeline | Yes |
| `/benchmark` | Benchmark | Yes |
| `/arena` | Worktree Arena | Yes |
| `/computer-use` | Computer Use | Yes |
| `/settings` | Settings | |

---

## Multi-Provider Support

### AI Models

| Provider | Models | Use |
|----------|--------|-----|
| xAI | Grok 4.1 Reasoning, Grok 4.1 Fast, Grok Code | Agent (default), chat, voice, architect, workers |
| OpenAI | GPT-5.4, GPT-5, o3-deep-research, o4-mini, DALL-E 3, GPT-Image, Sora, Whisper, TTS | Agent, batch, deep research, image, video, TTS, STT |
| Anthropic | Claude Opus 4.6, Claude Sonnet 4.6 | Agent, batch, mission workers |
| Google | Gemini 2.5 Pro, Gemini 2.5 Flash, Gemini CU, Imagen 3, Veo, Lyria, Cloud TTS | Agent, batch, image, video, computer use, music, TTS |
| DeepSeek | DeepSeek Chat | Batch, mission workers |
| Alpaca | Markets API | Stock/crypto trading |
| CoinGecko | Price API | Crypto prices (no key) |
| SurrealDB | Cloud WebSocket | Code graph sync |

### API Key Providers

| Provider | Purpose |
|----------|---------|
| xAI (Grok) | Primary agent and chat model |
| xAI Management | Collections API (separate endpoint) |
| OpenAI | Agent (GPT-5.4/GPT-5), batch, deep research, image generation, TTS, STT |
| Anthropic | Agent (Claude Opus/Sonnet), batch, mission workers |
| Google (Gemini) | Agent (Gemini 2.5 Pro/Flash), batch, image, video, music, TTS |
| DeepSeek | Batch processing, mission workers |
| Alpaca | Stock trading (paper + live) |
| GitHub | Repository operations |
| Brave Search | Deep search, quick answers |
| Joplin | Local note-taking integration (desktop only) |
| VwG Proxy | Managed subscription — proxies all xAI, Anthropic, and OpenAI requests |

All keys stored locally via `tauri_plugin_store`, never sent outside direct API calls.

---

## Licensing

Feature gating via HMAC-SHA256 license codes.

| Bundle | Price | Unlocks |
|--------|-------|---------|
| Anthropic | $12.50 | Claude models in agent, batch, and mission |
| OpenAI | $12.50 | GPT models in agent, batch, and mission |
| Google | $12.50 | Gemini models in agent, batch, and mission |
| PDF Pro | $12.50 | Premium PDF templates |
| All Access | $39.99 | Everything |

Deep link activation: `vibingwithgrok://activate?code=QE-...`

---

## Platform Support

| Platform | Status | Notes |
|----------|--------|-------|
| macOS | Full | All features including CoreML embeddings |
| Windows | Full | Desktop features |
| Linux | Full | Desktop features |
| iOS | Partial | Mobile UI, cloud-backed code graph (read-only) |
| Android | Partial | Mobile UI, cloud-backed code graph (read-only) |

Desktop-only features: SurrealDB Panel, Terminal, Editor, Git, Code Graph (local), Vector Word Explorer, MCP Servers, Mission Control, Sandbox, Research Pipeline, Benchmark, Worktree Arena, Computer Use.

---

## Tech Stack

**Frontend**: React 19, TypeScript (strict), Vite, Tailwind CSS, Zustand, React Router, Recharts, Framer Motion, xterm.js, CodeMirror, Lucide icons, ESLint (typescript-eslint + react-hooks)

**Backend**: Rust, Tauri 2.0, tokio, reqwest, serde, SurrealDB v3.0.0, portable-pty, Tree-sitter, rustls, hmac+sha2, zigpdf FFI

**APIs**: xAI Responses API (SSE), xAI Realtime API (WebSocket voice), xAI Collections API, xAI Batch API, OpenAI API, Anthropic API, Gemini API, Alpaca Markets API, CoinGecko API, Brave Search API, SurrealDB Cloud (WebSocket)

**Package manager**: pnpm

---

## Getting Started

### Prerequisites

- Rust (1.75+)
- Node.js 20+
- pnpm

### Install & Run

```bash
git clone https://github.com/quantum-encoding/vibing-with-grok.git
cd vibing-with-grok
pnpm install

# Development (full app with hot reload)
cargo tauri dev

# Type checking
npx tsc --noEmit

# Lint
npx eslint src/

# Rust checking
cargo check --manifest-path src-tauri/Cargo.toml

# Build release
cargo tauri build --release
```

### Configuration

Add your xAI API key in the app's Settings page, or set environment variables:

```
XAI_API_KEY=your_key_here
XAI_MANAGEMENT_KEY=your_management_key       # optional, for Collections
SURREALDB_CLOUD_URL=wss://your-instance       # optional, for cloud sync
SURREALDB_CLOUD_TOKEN=your_token              # optional, for cloud sync
ALPACA_API_KEY=your_key                       # optional, for trading
ALPACA_API_SECRET=your_secret                 # optional, for trading
BRAVE_SEARCH_API_KEY=your_key                 # optional, for Brave Search
JOPLIN_API_TOKEN=your_token                   # optional, for Joplin notes
```

---

## License

Proprietary — Copyright (c) 2025-2026 Quantum Encoding Europe Limited. All rights reserved. See [LICENSE](LICENSE) file.

Made with care by Quantum Encoding Europe Limited
GitHub: [quantum-encoding](https://github.com/quantum-encoding)
Email: info@quantumencoding.io
Powered by Grok (xAI) + Built by Claude (Anthropic) + SurrealDB
