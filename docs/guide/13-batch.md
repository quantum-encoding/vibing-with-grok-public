# Batch Processing

Send multiple prompts to AI models at once. Batch jobs run asynchronously at reduced API rates, making them ideal for bulk content generation, data processing, and repetitive tasks where you do not need instant responses.

## How It Works

Instead of sending one prompt at a time and waiting for each response, batch processing lets you submit dozens or hundreds of prompts in a single job. The AI provider queues them and processes them in the background. You can check back later to see the results.

Batch API pricing is typically 50% cheaper than real-time requests, so this is a cost-effective way to handle large workloads.

## Supported Providers

Batch processing works with multiple AI providers, each using their own batch API under the hood:

- **xAI (Grok)** -- Grok 4.1 Fast, Grok 4.1 Fast Reasoning, Grok Code Fast
- **OpenAI** -- GPT-5 series, GPT-4.1 series, o4-mini, and GPT Image models
- **Anthropic (Claude)** -- Claude Opus 4.6, Claude Sonnet 4.5, Claude Haiku 4.5
- **Google (Gemini)** -- Gemini 3.1 Pro Preview, Gemini 3 Flash Preview, Gemini 2.5 Flash Lite
- **Vertex AI** -- Claude and Gemini models via Google Cloud

You need an API key configured for the provider you want to use. Check your key status in Settings.

## Creating a Batch Job

1. **Navigate to Batch** in the sidebar.

2. **Select a provider and model** from the dropdown at the top of the submission form.

3. **Add prompts** using one of these methods:

   - **Manual entry** -- type prompts directly into the text area, one per line.
   - **CSV file** -- click "Load File" to import a CSV with columns: `prompt`, `system_prompt` (optional), `custom_id` (optional). Each row becomes one request.
   - **Text file** -- load a plain text file where each line is treated as a separate prompt.

4. **Set an optional system prompt** that applies to all requests in the batch.

5. **Click Submit** to create and start the batch job.

### Image Batch Jobs

When using OpenAI's GPT Image models, each prompt generates an image instead of text. You can set per-prompt overrides for size, quality, style, and background in the CSV file.

> Tip: Give each prompt a meaningful `custom_id` in your CSV so you can easily match results to their inputs later.

## Monitoring Progress

After submission, your batch appears in the job list with a status indicator:

- **Processing** (amber) -- the provider is still working through your prompts
- **Completed** (green) -- all prompts have been processed
- **Failed** (red) -- the batch encountered errors

Click the refresh button to check for updated status. The job card shows counts for pending, successful, and failed requests.

## Viewing Results

Click on a completed batch to expand it and view results. Each result shows the original prompt ID and the model's response.

- **Expand/collapse** individual results to read the full response text.
- **Copy** a single result to your clipboard.
- **Export** all results to a JSON file on disk using the export button.

Failed requests show error messages explaining why they did not complete.

## Managing Batches

- **Cancel** a running batch to stop processing remaining prompts. Already-completed prompts keep their results.
- **Refresh** the batch list to pick up status changes.
- Batches are listed with their creation date, provider badge, and request counts.

> Tip: Batch jobs can take minutes to hours depending on the provider and the number of prompts. You can close the app and check back later -- the jobs run on the provider's servers, not locally.

## Use Cases

- **Bulk content generation** -- generate product descriptions, email templates, or summaries for hundreds of items.
- **Data extraction** -- process a list of text snippets to extract structured information.
- **Translation** -- translate a batch of strings into another language.
- **Image generation** -- create a set of images from a list of descriptions using GPT Image models.
- **Testing prompts** -- compare how different phrasings perform by batching variations.
