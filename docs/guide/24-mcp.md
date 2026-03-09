# MCP Servers

MCP (Model Context Protocol) lets you connect external tool servers that extend the agent's capabilities. Instead of being limited to built-in tools, the agent can discover and use tools provided by any MCP-compatible server.

## How MCP Works

An MCP server is an external service that exposes tools the AI agent can call. When you add an MCP server, the agent discovers its available tools and can use them during sessions -- searching databases, interacting with APIs, managing infrastructure, or anything else the server provides.

Vibing with Grok supports two types of MCP servers:

- **Remote servers** -- Hosted externally, accessed via URL. The AI provider connects to them on your behalf.
- **Local servers** -- Run on your machine as child processes. Managed directly by the app.

## Remote MCP Servers

### Adding a Remote Server

1. Navigate to the **MCP** page and select the **Remote** tab.
2. Click **Add Server**.
3. Fill in the form:
   - **Server URL** (required) -- The MCP server endpoint (e.g., `https://your-server.com/mcp`).
   - **Label** -- A friendly name for the server.
   - **Auth Token** -- A bearer token if the server requires authentication.
   - **Description** -- What the server provides.
   - **Allowed Tool Names** -- Comma-separated list of tools to permit. Leave empty to allow all tools the server offers.
4. Click **Add Server**.

### Health Checks

After adding a server, click the lightning bolt icon to test the connection. A successful health check shows:

- A green status dot and latency in milliseconds.
- The number of discovered tools.
- Expand the server card to see the full list of available tools.

Click **Check All** to test every configured server at once.

### Managing Remote Servers

- Click the chevron on a server card to expand details (URL, allowed tools, auth status).
- Click the trash icon to remove a server.

## Local MCP Servers

Local servers run as processes on your machine. This is useful for tools that need local filesystem access, database connections, or other resources that should not be exposed over the network.

### Preset Browser

The **Local** tab includes a preset browser with popular MCP servers organized by category:

- **Framework** -- Web frameworks and platform integrations.
- **Language** -- Language-specific tools and runtimes.
- **Database** -- Database connectors and query tools.
- **Utility** -- General-purpose tools.

Click the **+** button on a preset to add it. Some presets require setup (environment variables, API keys) -- these open a configuration form where you can customize the command, arguments, and environment variables before adding.

> Check the install hint shown for each preset. Most require installing a package first (e.g., via npm or pip).

### Adding a Custom Local Server

If your server is not in the presets, click **Add Custom** and provide:

- **Name** (required) -- An identifier for the server.
- **Command** (required) -- The executable to run (e.g., `npx`, `python`, `node`).
- **Arguments** -- Command-line arguments, space-separated.
- **Environment Variables** -- KEY=VALUE pairs, comma-separated.

### Managing Local Servers

Each local server card shows its status (running, stopped, error) and provides controls to:

- **Start/Stop** the server process.
- **Restart** a running server.
- **View logs** from the server's stdout/stderr.
- **Remove** the server.

## Security

### High-Risk Server Detection

The app automatically detects servers that handle email or messaging (based on keywords like "email", "slack", "gmail", "discord"). These are flagged as **HIGH RISK** because they are vulnerable to prompt injection -- a malicious message could trick the AI into performing unintended actions.

When adding a high-risk server, you must explicitly acknowledge the security warning before proceeding.

### Tool Filtering

Use the **Allowed Tool Names** field to restrict which tools the agent can use from a server. This is good practice for servers that expose many tools when you only need a few.

## Tips

- Start by adding one server and testing it with a health check before adding more.
- Use the allowed tools filter to limit the agent's access to only the tools you need, especially for servers with broad capabilities.
- Local servers are ideal for development workflows -- connect your database, file system tools, or custom APIs without exposing them externally.
- Check the Security tab for an overview of your MCP configuration and any flagged high-risk connections.
