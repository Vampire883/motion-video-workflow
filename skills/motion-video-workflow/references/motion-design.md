# Motion design

## Make each beat show something

- Choose a recurring easing, a range of movement durations, and a transition style that fit the brief. Reuse them for comparable actions. Hold the focal element still while the viewer reads it, and keep supporting motion quieter than the main action.
- For a software or release video, use the README, manifest, relevant release notes, and real demo or sample output as evidence. Keep commands, flags, features, and metrics traceable to a source. Show one real action and its result. Carry a recognizable element across related shots, such as the command that produces the output shown in the next beat.
- For charts, keep the scale stable across comparisons and leave the final labels readable. Set up axes or comparison groups before the spoken value when helpful. On a fixed frame-rate timeline, a reveal that must wait for a cue belongs at the first frame at or after it, `ceil(cueSeconds * fps)`.

## Apply this to the chosen engine

For Remotion, derive motion from the render frame and composition frame rate. `useCurrentFrame()` inside a `Sequence` starts at zero for that sequence. Translate composition-level cues to the local frame before interpolating. Use bounded interpolation for properties that should settle and make fonts available to the render before inspecting layout.

For any engine, preview the opening and final frames, one readable frame inside each beat, and the frame on either side of key transitions. Run these checks with the actual inputs, dimensions, and crops. A new layout or a different data set can change the fit even when the animation timing is identical.

## Sources

- [iart.ai’s Motion Art Direction](https://github.com/iart-ai/motion-skills/blob/master/skills/motion-art-direction/SKILL.md)
- [iart.ai’s Repository Launch Video](https://github.com/iart-ai/motion-skills/blob/master/skills/repo-launch-video/SKILL.md)
- [iart.ai’s Remotion Video](https://github.com/iart-ai/motion-skills/blob/master/skills/remotion-video/SKILL.md)
