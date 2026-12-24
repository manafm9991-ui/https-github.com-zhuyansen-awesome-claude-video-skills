---
name: ffmpeg-export-qc
description: Check and package a finished MP4 for delivery, including aspect ratio, playback, audio, duration, motion and seek behavior.
---

# FFmpeg export QC

Write down the target requirements before changing an output: aspect ratio, size, frame rate, codec, expected audio, and whether a caption track is part of the deliverable. Keep the editable master.

1. Inspect the actual export with local `ffprobe`. Record duration, width/height, sample aspect ratio, audio stream presence, codec and frame rate. Where the target supports it, H.264 video and AAC audio in MP4 are a common delivery combination. Prefer the source timeline rate unless the delivery brief says otherwise.
2. Decode the full file locally to catch corrupt frames and audio errors. Include spot checks at the start, a fast move, a transition and the end. Replay the actual export at normal speed, not the editor preview.
3. Check that the viewer can seek near a transition, speech is in sync, captions and text fit, and the result has no unintended black frames or long silent gaps. For compatible progressive MP4 delivery, put metadata before media when needed; FFmpeg's MP4 muxer calls that `+faststart`.
4. Report the measured properties, observed checks and any untested device or platform. Do not claim the file was uploaded or playback tested elsewhere unless it was.

Dependencies: local FFmpeg and ffprobe with the target encoders. FFmpeg build licensing depends on enabled components; no binaries are bundled. References: [ffprobe](https://ffmpeg.org/ffprobe.html), [FFmpeg formats](https://ffmpeg.org/ffmpeg-formats.html), [YouTube upload encoding](https://support.google.com/youtube/answer/1722171?hl=en).
