---
name: caption-timing
description: Turn an approved Arabic transcript into timed, readable captions and check how they appear in the delivery video.
---

# Caption timing

Start from the final edited audio and approved transcript, not an early script. Keep a UTF-8 SRT as an editable caption file. Use ASS only when styling or precise layout is required. Do not silently transcribe guesses as final words: mark unclear speech for review.

1. Time each cue against actual speech. Group by meaning and cut at natural pauses. Keep cues short enough to read on the target screen; adjust timing or split the phrase rather than squeezing its font.
2. Check the first and last cue, joins, overlaps, numbers and names. Reject negative or reversed times, overlaps that were not designed, and cues that extend past the picture.
3. For hard captions, test the installed FFmpeg subtitle filter and libass. Keep a compatible local Arabic font and inspect shaping and mixed direction in the actual output. Position captions above service controls and away from other text.
4. Preview at normal speed without audio once, then with the narration. Deliver the timed caption file alongside the video when requested.

Dependency for burn-in: a local FFmpeg build with the subtitle filter and libass (ISC). No paid service is required. References: [FFmpeg filters](https://ffmpeg.org/ffmpeg-filters.html#subtitles), [libass](https://github.com/libass/libass).
