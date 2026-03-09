# Research Pipeline

The Research Pipeline is a 4-phase deep research system that goes far beyond a single search query. It decomposes your question, searches the web in parallel, analyzes sources, and synthesizes everything into a structured report with citations.

> This feature is available on desktop only.

## How It Works

The pipeline runs through four phases automatically:

### Phase 1 -- Planning

The AI reads your research question and breaks it into sub-questions. Each sub-question targets a specific angle of your topic, ensuring broad coverage.

### Phase 2 -- Searching

Multiple workers search the web in parallel. You control how many workers run simultaneously (1 to 10). More workers means faster research but higher cost. Each worker tackles different sub-questions independently.

### Phase 3 -- Synthesizing

The AI analyzes all findings, cross-references sources, identifies agreements and contradictions, and distills the raw search results into coherent insights.

### Phase 4 -- Assembling

Everything is compiled into a structured research document with citations, ready for review and editing.

## Starting a Research Session

1. Navigate to the **Research** page.
2. Enter your research question in the text area. Be specific about the technology, constraints, and desired output.
3. Choose a **Search Model** -- a faster, cheaper model used for the parallel search phase.
4. Choose a **Synthesis Model** -- a more capable model used for analysis and writing.
5. Set the number of **Workers** (1-10) for parallel searching.
6. Click **Start Research**.

> Write detailed, specific prompts. "Compare React Server Components vs Astro Islands for e-commerce sites with 10k+ products" will produce much better results than "React vs Astro".

## Monitoring Progress

Switch to the **Progress** tab to watch the pipeline in real time. A phase progress bar shows which stage is active, and an activity log streams individual events -- tool calls, worker starts, results, and completions.

Session metadata is visible throughout: provider, search model, synthesis model, worker count, running cost, and number of findings collected.

## Editing the Document

Once the pipeline finishes, the **Document** tab opens automatically. This is a split-pane view:

- **Left side** -- A full-text editor with the generated research document. You can edit it directly, save changes, copy to clipboard, or export as Markdown.
- **Right side** -- A chat panel where you can ask the researcher to update sections, add information, search for more details, or restructure the document. The researcher modifies the document based on your instructions.

## Managing Sessions

Previous research sessions are listed on the **New** tab. Each entry shows its status, title, and total cost. Click a session to reload it, or delete sessions you no longer need.

## Model Choices

The pipeline uses two models with different roles:

| Role | Purpose | Good choices |
|------|---------|-------------|
| Search Model | Fast parallel web searches | Claude Haiku 4.5, Grok 4.1 Fast |
| Synthesis Model | Deep analysis and writing | Claude Sonnet 4.5/4.6, Claude Opus, Grok 4.1 Fast Reasoning |

> Using a cheaper model for search and a stronger model for synthesis balances cost and quality effectively.

## Tips

- Start with 3 workers for most research tasks. Scale up to 5-10 for broad topics where you want maximum source coverage.
- The chat-with-researcher feature is powerful for iterating on the document without re-running the entire pipeline.
- Export your finished document as Markdown for use in other tools or publications.
- Research sessions persist, so you can return to previous sessions and continue refining them.
