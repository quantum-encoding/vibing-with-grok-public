# Security Policy

## Supported Versions

| Version | Supported          |
|---------|--------------------|
| 0.1.x   | :white_check_mark: |

## Reporting a Vulnerability

If you discover a security vulnerability in Vibing with Grok, please report it responsibly:

1. **Do not** open a public GitHub issue for security vulnerabilities
2. Email **security@quantumencoding.io** with details
3. Include steps to reproduce, impact assessment, and any suggested fixes
4. We will acknowledge receipt within 48 hours and provide an initial assessment within 7 days

## Security Architecture

### Permission System

All agent tool calls pass through a three-tier permission model:

- **Whitelist** — Read-only and generative tools execute immediately
- **Graylist** — Write/execute tools require user approval via a frontend modal
- **Blacklist** — Dangerous operations are hard-blocked with no override

### Blocked Operations

The following are always rejected regardless of context:

- Recursive deletion of root or home directories (`rm -rf /`, `rm -rf ~`)
- Direct device access (`/dev/`)
- Filesystem formatting (`mkfs`)
- Raw disk writes (`dd if=`)
- Fork bombs
- Writes to system paths (`/etc/`, `/root/`, `/.ssh/`)
- Credential file modifications (`.env`, `*_key*`, `*credentials*`)

### Voice Agent Sandboxing

The voice agent's command execution uses a hardened executor:

- Binary allowlist (34 approved binaries only)
- Path sandboxing with workspace containment verification
- Shell injection pattern blocking
- Environment variable hygiene (API keys and SSH agents stripped)
- Direct process execution (no `sh -c` wrapping)

### Container Sandbox

Optional Docker/Podman sandbox mode:

- `--cap-drop=ALL` with minimal capability additions
- `--security-opt=no-new-privileges`
- Path containment checks prevent `../../` escapes
- Graylist tools auto-approved when sandbox is active (blacklist still enforced)

### Data Handling

- All data stored locally on-device
- API keys stored via `tauri_plugin_store` (OS keychain where available)
- No telemetry, analytics, or data collection
- API calls go directly to providers using your keys

## Dependencies

We regularly update dependencies. Key security-relevant crates:

- `rustls` for TLS (no OpenSSL dependency)
- `reqwest` with rustls backend for HTTP
- `surrealdb` for local database
- `trash` crate for safe file deletion (system recycle bin)
