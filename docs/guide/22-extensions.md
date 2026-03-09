# Extensions Hub

The Extensions Hub lets you browse and enable app extensions that add new capabilities to Vibing with Grok. Extensions can provide agent tools, dashboard routes, and UI components.

## Accessing Extensions

Navigate to the **Extensions** page from the sidebar. The hub displays available extensions as cards, each showing the extension name, description, version, and a toggle to enable or disable it.

## Built-in Extensions

Built-in extensions ship with the app and are ready to use once their API keys are configured.

### Trading (Alpaca Markets)

Stock and crypto trading via Alpaca Markets. See the [Trading Extension](23-trading.md) guide for full details.

Each extension card shows whether the required API keys are configured:

- A green checkmark means keys are set and the extension is ready.
- An amber warning means you need to configure API keys in Settings first.

## Enabling an Extension

1. Find the extension card in the hub.
2. Click the toggle switch to enable it.
3. If the extension requires API keys, go to **Settings** and add them.
4. Once enabled, click **Open Dashboard** to access the extension's UI.

Disabling an extension hides its dashboard and removes its tools from the agent's toolkit.

## User-Created Extensions

Below the built-in extensions, a **Your Extensions** section shows any custom extensions you have created. These extensions display their panel and widget counts, and can be toggled on/off or deleted.

User extensions have the same enable/disable toggle and "Open Dashboard" button as built-in extensions.

## Creating Extensions with Grok

At the bottom of the hub, a **Create with Grok** card links to the Agent view. Describe the dashboard you want -- the agent can generate a custom extension with panels, widgets (charts, tables, stats, key-value lists, markdown), and tools. Created extensions appear in the "Your Extensions" section.

## How Extensions Work

An extension can provide:

- **Tools** -- New capabilities the agent can use during sessions (e.g., placing trades, fetching market data).
- **Routes** -- New pages accessible from the sidebar or extension dashboard.
- **Widgets** -- UI components like charts, tables, stat cards, and markdown panels that compose into dashboards.

> Extensions only have access to the APIs and permissions they declare. Enabling an extension does not automatically grant it access to your data beyond what its tools require.
