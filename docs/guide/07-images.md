# Image Generation

Vibing with Grok lets you generate images from text prompts using multiple AI providers, then edit the results without leaving the app.

## Generating Images

Navigate to **Images** in the sidebar. Type a prompt describing what you want to see, then press **Generate**.

### Available Models

Core models (included with your xAI key):

- **Imagine** -- xAI's standard image model
- **Imagine Pro** -- higher-quality variant

Extension pack models (enable in Settings, requires the provider's API key):

- **DALL-E 3** and **GPT-Image 1/1.5** (OpenAI)
- **Nano Banana / Nano Banana Pro** (Google Gemini)
- **Imagen 4** (Google AI or Vertex AI)

Select your model from the dropdown at the top of the Generate tab.

### Settings and Options

Each model exposes different controls. The settings panel shows only the options the selected model supports:

| Setting | Available on |
|---------|-------------|
| **Aspect ratio** (1:1, 16:9, 9:16, 4:3, 3:4) | Gemini, Imagen |
| **Quality** (standard, hd / low, medium, high) | DALL-E 3, GPT-Image |
| **Style** (vivid, natural) | DALL-E 3 |
| **Size** (1024x1024, 1792x1024, etc.) | DALL-E 3, GPT-Image |
| **Output format** (png, jpeg, webp) | GPT-Image |
| **Background** (auto, transparent, opaque) | GPT-Image |
| **Count** (1-4 images per prompt) | GPT-Image, Imagen |

Leave any setting on **Auto** to let the model choose a sensible default.

### Templates

Click the **Templates** button to browse built-in prompt templates organized by category. Templates pre-fill the prompt field with a structured starting point you can customize. You can also save your own templates from the **My Templates** tab.

### Prompt Ideas

Stuck for inspiration? Click the dice icon to have AI generate a random prompt idea.

## Editing Images

Switch to the **Edit** tab to modify any image -- either one you just generated or one opened from a file.

### AI Editing

1. Load a source image (from generation results, the Gallery, or the **Open File** button).
2. Type an instruction describing the change you want (for example, "make the sky sunset orange" or "remove the person on the left").
3. Press **Edit**. The AI returns a modified version.

Multiple edit providers are available when extension packs are enabled: xAI (Grok), GPT-Image Edit (OpenAI), and Nano Banana Edit (Google Gemini).

### Text Overlay

Add text layers to any image:

- **Add Text** -- places a new draggable text layer on the canvas.
- **Meme Preset** -- adds classic top/bottom Impact-font text in one click.
- Adjust font size, position, color, stroke, alignment, and font family per layer.
- Drag layers directly on the canvas to reposition them.

### AI Background Removal

Under the **Local AI** section of the toolbar, click **Remove BG** to strip the background using on-device machine learning (Apple Vision framework on macOS, ML Kit on Android). No API call or internet connection required.

### Saving and Exporting

- **Save to Gallery** -- stores the edited image (including text overlays) in the app's Gallery.
- **Download** -- saves a PNG to your computer via a file dialog.
- **Copy** -- copies the result to the clipboard.

> **Tip:** You can jump straight from the Gallery lightbox to the Image Editor. Open any image in the Gallery, then click **Edit** in the lightbox toolbar.
