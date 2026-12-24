---
name: voiceover-audio-mix
description: Balance narration, music and sound effects for an Arabic short or explainer using local audio tools.
---

# Voiceover audio mix

Use the approved voice take and media assets cleared for the intended publication. Keep stems separate: narration, music bed and effects. Fix intelligibility before pursuing loudness.

1. Trim unwanted gaps and obvious clicks without changing the message. Place short fades at edits. Listen for overloaded input or aggressive noise reduction before adding effects.
2. Set speech first. Lower music under dense passages and leave space for emphasis. Test a short sample on speaker and headphones; sparse sound effects are preferable to effects that mask a hard consonant or important name.
3. If a delivery specification gives a loudness and true-peak target, measure the assembled mix before adjusting it and measure again afterward. A local FFmpeg build's `loudnorm` filter can measure and normalize; `sidechaincompress` can duck a bed when the project actually needs it. Do not invent a platform target or normalize each stem to the output target.
4. Check silence, clipping, transitions, mono playback and audio-picture sync at the start and end. Keep clean stems until the edit is approved.

Dependency for measurement: local FFmpeg with the needed filters. No paid service or external upload required. Reference: [FFmpeg audio filters](https://ffmpeg.org/ffmpeg-filters.html#Audio-Filters).
