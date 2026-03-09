# Video Generation

Generate short videos from text prompts using multiple AI providers. Navigate to **Video** in the sidebar to get started.

## Creating a Video

1. Type a prompt describing the scene or action you want.
2. Select a model from the dropdown.
3. Adjust settings (duration, resolution, etc.) if available.
4. Press **Generate**.

Video generation can take longer than image generation -- typically 30 seconds to several minutes depending on the provider. A progress skeleton card shows elapsed time while the job runs. You can queue multiple jobs and they will process in the background.

## Available Models

Core model (included with your xAI key):

- **Grok Video** -- xAI's text-to-video model (4, 8, or 12 second clips)

Extension pack models (enable in Settings):

- **Sora 2 / Sora Pro** (OpenAI) -- supports custom sizes (720p, 1080p, 480x480)
- **Veo 3.1 / Veo 3.1 Fast** (Google AI) -- 4-8 second clips, 720p or 1080p, supports audio generation and negative prompts, up to 4 samples per request
- **Veo 3.1 (Vertex) / Veo 3.1 Fast (Vertex)** (Google Cloud) -- same capabilities via Vertex AI

## Settings

Settings vary by model. The controls panel only shows options the selected model supports:

- **Duration** -- clip length in seconds (typically 4, 6, 8, or 12)
- **Aspect ratio** -- 16:9 or 9:16 (Veo models)
- **Resolution** -- 720p or 1080p (Veo models)
- **Size** -- pixel dimensions (Sora models)
- **Audio** -- generate audio alongside video (Veo models)
- **Negative prompt** -- describe what to avoid (Veo via Google AI)

## Image-to-Video

You can generate video from an existing image. In the Gallery lightbox, click **Make Video** on any image to navigate to the Video tab with that image as a starting frame.

## Results

Generated videos appear as cards in the results area. Hover to see the prompt, model, and processing time. All results are automatically saved to the Gallery. From there you can download, delete, or send clips to the Video Editor for assembly.

> **Tip:** Use the dice icon next to the prompt field to generate a random video prompt idea.
