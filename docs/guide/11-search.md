# Search and Deep Research

Vibing with Grok includes AI-powered web search and multi-step deep research capabilities. Navigate to **Search** in the sidebar.

## Search Modes

Five tabs are available across the top of the Search view:

### Web Search (xAI)

Uses Grok's live search to answer questions grounded in current web content. Type a query and press **Search** to get an AI-synthesized answer with source citations.

- **Web** -- searches the open web
- **X (Twitter)** -- searches posts on X/Twitter
- **Both** -- combines web and X results

Results include a rendered markdown answer, a list of source URLs, and token usage stats. You can follow up with additional queries that build on the conversation context.

### Brave Search

A direct web search powered by the Brave Search API. Returns traditional web results with titles, URLs, descriptions, and extra snippets. If Brave provides an AI-generated answer, it appears at the top of the results.

> Requires a `BRAVE_API_KEY` environment variable. Get one free at [brave.com/search/api](https://brave.com/search/api/).

### Research (Local)

Multi-step research that uses Grok to iteratively search, read sources, and synthesize a report. You provide:

- **Query** -- the research question
- **Goal** (optional) -- specific angle or focus
- **Depth** -- Quick (up to 4 steps), Standard (up to 10), or Deep (up to 20)

The research agent runs in real time. A step-by-step panel on the left shows each action (searching, reading, analyzing), while the report streams into a preview pane on the right. When complete, the full report is available as rendered markdown.

### Deep Research (Cloud)

Cloud-based deep research using OpenAI or Google Gemini models designed for extended research tasks:

- **o4-mini** and **o3** (OpenAI) -- Deep Research models
- **Gemini Pro** (Google) -- Deep Research Pro Preview

Choose a depth level (Quick, Standard, or Thorough) and submit your query. The task runs server-side and streams status updates. Completed reports include full citations and can be copied to the clipboard.

## Search History

Toggle **History on** to automatically save every search result. Click the history icon to browse past searches, expand any entry to review its full answer and sources, or delete individual entries.

## Exporting Results

Click **Save as Markdown** on any search result to export the answer, citations, model info, and token counts as a `.md` file. Research reports can also be exported via the download button.

> **Tip:** Use the Research tab when you need a thorough answer that draws from many sources. The agent will search multiple times, cross-reference findings, and produce a structured report -- much more comprehensive than a single search query.
