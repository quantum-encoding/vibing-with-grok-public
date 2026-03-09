# Video Editor

The Video Editor lets you assemble generated clips, images, and audio into a finished video with transitions and subtitles. Navigate to **Video Editor** in the sidebar.

> **Note:** The Video Editor is a desktop-only feature. FFmpeg must be installed on your system for export to work.

## Adding Clips

Click **Add Clips** to open the clip picker. This shows media from your Gallery -- select one or more images or video clips to add to the timeline. Clips appear in order and can be rearranged using the up/down buttons.

Each clip has configurable settings:

- **Duration** -- how long the clip appears on screen (500ms to 15 seconds, adjustable via slider)
- **Transition** -- crossfade duration to the next clip (uses FFmpeg's xfade filter)
- **Caption** -- subtitle text displayed over the clip during playback and export

### Default Duration

Set a default duration for all new clips. You can also apply the default to all existing clips at once with the **Apply to All** button.

## Audio Track

Click **Add Audio** to attach a background audio track from your Gallery (music, voiceover, etc.).

Once audio is attached, you can:

- **Transcribe** -- uses Whisper STT to automatically generate subtitle segments from the audio. The transcribed text is split into timed segments and applied to clips.
- **Distribute by Audio** -- automatically adjusts clip durations so they evenly span the length of the audio track.
- Remove the audio track by clicking the X button.

## Subtitles

Subtitles can be added manually per-clip or auto-generated via transcription.

- **Size** -- choose Small (32px), Medium (52px), or Large (80px) subtitle font
- **Apply** -- push subtitle segments onto the matching clips based on timing
- **Clear** -- remove all subtitles
- Individual subtitle segments can be edited inline (text, start time, end time)

## Preview

The preview canvas shows a real-time preview of your timeline. Use the transport controls to:

- Play / Pause
- Skip to start or end
- Scrub the timeline by clicking the progress bar

The preview displays clips with their captions at the configured subtitle size.

## Project Settings

- **Aspect Ratio** -- 16:9, 9:16, 1:1, or 4:5
- **FPS** -- frames per second for the exported video
- **Quality** -- Fast (CRF 28), Good (CRF 23), or Best (CRF 18)

## Exporting

Click **Export** to render the final video. FFmpeg assembles all clips with transitions, overlays subtitles, and mixes in the audio track.

- A progress bar shows render progress (parsed from FFmpeg's stderr output).
- On success, the finished video is saved to the Gallery and you are navigated there automatically.

### FFmpeg Requirement

If FFmpeg is not found in your system PATH, the editor shows an amber warning banner and the Export button is disabled. Install FFmpeg via your package manager:

- **macOS:** `brew install ffmpeg`
- **Linux:** `sudo apt install ffmpeg` or equivalent
- **Windows:** download from [ffmpeg.org](https://ffmpeg.org/download.html) and add to PATH

> **Tip:** Generate several short clips in the Video tab, then combine them in the Video Editor with music and auto-transcribed subtitles for a polished result.
