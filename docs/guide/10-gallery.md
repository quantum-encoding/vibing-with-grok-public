# Gallery

The Gallery is the central hub for all media you have generated or imported. Navigate to **Gallery** in the sidebar to browse your collection.

## Browsing Media

All generated images, videos, audio, and documents are automatically saved here. Items display as a grid of thumbnails with lazy loading -- media data is fetched only when a thumbnail scrolls into view.

### Filtering

Use the filter pills at the top to narrow the view:

- **All** -- everything
- **Images** -- generated and edited images
- **Videos** -- generated video clips and editor exports
- **Audio** -- music, TTS output, and other audio
- **Documents** -- skill-generated files and other documents

Each filter shows a count badge so you can see how many items of each type you have.

### Searching

Type in the search bar to filter items by prompt text. Results update in real time as you type.

### Provider Grouping

Items display their provider family (xAI, OpenAI, Google) in the metadata overlay, automatically detected from the model and provider strings.

## Lightbox View

Click any thumbnail to open it in the lightbox -- a full-screen overlay for viewing media at full resolution.

### Navigation

- **Arrow keys** or **swipe** (mobile) to move between items
- **Escape** to close
- **Click the image** to zoom to full resolution; click again to exit zoom

### Lightbox Actions

The toolbar at the bottom of the lightbox provides:

- **Download** -- save the file to your computer
- **Edit** (images only) -- open the image in the Image Editor
- **Extract Text** (images only) -- run OCR to extract text from the image
- **Make Video** (images only) -- use the image as a starting frame for video generation
- **Delete** -- remove the item from the Gallery

## OCR Text Extraction

For any image in the lightbox, click **Extract Text** to run OCR (powered by DeepSeek OCR via Vertex AI). The extracted text appears in a modal where you can:

- Read and review the extracted content
- Copy the full text to your clipboard

This works well for screenshots, photos of documents, whiteboards, and handwritten notes.

## Bulk Operations

Toggle selection mode to select multiple items at once. With items selected, you can:

- **Delete Selected** -- remove multiple items in one action
- **Export** -- download selected items as a ZIP archive

## Importing Media

Click the **Import** button to add an external image or file to the Gallery. This is useful for bringing in media you want to edit or use as a starting point for generation.

> **Tip:** The Gallery supports keyboard navigation in the lightbox. Use the left and right arrow keys to quickly scan through your generated media.
