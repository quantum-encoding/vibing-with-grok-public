# Collections (RAG)

Collections let you upload your own documents so that AI responses can be grounded in your data. This is called retrieval-augmented generation (RAG). Navigate to **Collections** in the sidebar.

## Overview

The Collections view has two tabs:

- **xAI Collections** -- document collections hosted on xAI's platform
- **Vertex AI RAG** -- Google Vertex AI-based retrieval (requires GCP project)

## xAI Collections

### Creating a Collection

1. Click **New Collection**.
2. Enter a name (for example, "Project Docs" or "Research Papers").
3. Click **Create**.

The collection appears in the list, ready to receive documents.

### Uploading Files

Expand a collection to see its actions. You have two upload options:

- **Upload File** -- select a single file from your computer.
- **Upload Folder** -- select a folder. The app scans it recursively and shows all uploadable files in a checklist. Select or deselect individual files, then click Upload. Files are uploaded in parallel batches of 6 for speed.

#### Supported File Types

Collections accept a wide range of text-based formats:

- **Documents:** `.txt`, `.md`, `.rst`, `.csv`, `.tsv`, `.html`, `.xml`, `.json`, `.yaml`, `.toml`
- **Code:** `.rs`, `.py`, `.js`, `.ts`, `.tsx`, `.go`, `.java`, `.c`, `.cpp`, `.swift`, `.rb`, `.php`, `.sql`, and many more
- **Config:** `.env`, `.ini`, `.cfg`, `.dockerfile`, `.makefile`, `.gitignore`

Binary files (images, PDFs, compiled binaries) are filtered out automatically.

### Document Status

After upload, each document shows a processing status:

- **Processing** -- the document is being indexed
- **Complete** -- processing finished
- **Indexed** -- fully indexed and ready for search
- **Skipped** -- the document could not be processed

### Searching Collections

Use the search bar at the top to run a semantic search across your collections. You can scope the search to a single collection (click **Search This** on an expanded collection) or search all collections at once.

Results show matching text passages with relevance scores and file IDs.

### Using Collections in Chat

Once documents are indexed, they can be referenced during Chat conversations. When you attach a collection to a chat, the AI retrieves relevant passages from your documents to inform its answers. This is especially useful for:

- Asking questions about your codebase
- Querying internal documentation
- Searching through research notes or papers
- Grounding responses in specific source material

### Deleting a Collection

Expand a collection and click **Delete**. You will be prompted to confirm. Deletion is permanent and removes all documents in the collection.

## API Key Requirement

xAI Collections require an xAI Management API key, which is separate from the standard xAI API key. Set it in **Settings** under API Keys (only available in Bring Your Own Key mode). If you see an authentication error, check that this key is configured.

> **Tip:** Use the folder upload feature to index an entire project directory at once. The app filters to only text-based files and lets you cherry-pick which ones to include before uploading.
