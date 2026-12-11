# Speech-led editing

## Build the timing from the audio

- Inspect a frame and a short audio sample from each distinct recording or layout. Identify the face, screen, existing captions, and any change in framing before planning overlays.
- For overlay-only work, place graphics against the original recording's playback clock and use its audio. For a cleanup edit, finish the dialogue cut first and schedule graphics and captions on that cut. At normal speed, map a kept word to `timelineStart + (wordTime - sourceIn)`. Use the actual timeline mapping for retimed clips.
- Use the transcript to locate retakes, pauses, and cues. Use the waveform and nearby playback or forced alignment to place a cut close to a word. Listen to both sides of each changed join for clipped syllables and unnatural gaps. A picture cut can happen earlier or later than the audio cut when a gesture, glance, or screen change calls for it.

## Choose what the viewer sees

| Treatment | When it serves the beat |
| --- | --- |
| Speaker on screen | Delivery, expression, or a personal moment carries the point. |
| Graphic over footage | A short label, highlight, or number clarifies the line while leaving room for the subject and captions. |
| Full-frame insert | A process, comparison, chart, or interface needs space. Carry the dialogue audio through the insert. |

Anchor each visual to the phrase it explains. For “revenue grew 30%,” bring in the chart structure as context and make the final value readable on “30%.” Give negations, answers, and punchlines their own reveal cue. Check adjacent inserts at their shared boundary for a flash of the underlying shot.

Generate requested captions from the edited dialogue and verify names, numbers, and approved copy against the source. Inspect the crop and caption clearance in every delivery aspect ratio. For an isolated graphics handoff, match the target editor's codec and alpha support, and check the layer composited over the footage at its intended start time.

## Sources

- [Cole Medin’s Edit Video](https://github.com/coleam00/skills/blob/main/.claude/skills/edit-video/SKILL.md)
- [iart.ai’s Talking-head B-roll](https://github.com/iart-ai/motion-skills/blob/master/skills/talking-head-b-roll/SKILL.md)
