---
name: illustrated-workplace-story
description: Use when creating vertical illustrated workplace stories, 2D cutout/cartoon characters over detailed office or factory environments, comedic reactions, clue-driven narration, or bold editorial labels and captions in Remotion.
---

# Illustrated Workplace Story Animation

## Overview

Create a vertical narrative short that pairs expressive, inked 2D characters with carefully designed workplace environments. Animate it as 2D/cutout artwork, layered 2.5D, or a hybrid scene as the project requires; use Remotion for frame timing, camera moves, captions, callouts, audio, and final edit. Three.js can add dimensional environments or controlled parallax when it serves the scene, but it is optional for this style.

The analyzed reference is about 70.37 seconds, 1080×1920, approximately 29.97 fps, H.264/AAC. Its visual language combines simplified round-headed cartoon employees with heavy dark outlines and expressive faces, against more dimensional, densely dressed factory and office spaces. Black rounded labels at the top use bold italic white text with yellow emphasis; large character dialogue/reaction words appear over the action. The storytelling uses a mystery/guessing structure with numbered guesses, clues, reactions, and a reveal. Apply these traits as broad style guidance, not as a script or permission to reproduce the creator's exact artwork, branding, or assets.

## When to Use

- A user asks for an illustrated workplace story, animated office/factory comedy, or clue-driven explainer in a vertical short format.
- The target look combines flat or cutout cartoon characters with a detailed, dimensional background.
- The edit needs readable labels, chapter/guess markers, clue callouts, reaction text, or dialogue captions.

## Production Workflow

1. **Inspect the brief and assets.** Identify script, narration, character designs, environment art, prop/clue assets, voice/audio, runtime, and aspect ratio. Preserve existing project structure. Decide if the scenes are drawn/vector, layered images, Three.js/R3F, or a hybrid.
2. **Map the mystery or story beats.** Create a beat sheet: hook/question, setup, guess or hypothesis, clue, reaction, next guess/escalation, reveal, payoff. For each beat, define the spoken line, visible clue, character intention/reaction, location, framing, label/caption, and timeline range. Every guess should add information or change audience expectations.
3. **Choose output timing.** Use 1080×1920 and 30 fps by default unless the brief or supplied source calls for another rate. The reference is close to 29.97 fps; match a source timeline when frame-accurate sync matters. Base total duration on the narration and story beats.
4. **Design characters for performance.** Use clean, consistent silhouettes, thick controlled outlines, a limited palette, and a reusable character sheet. Provide separate face controls or art layers for brows, eyes/pupils, eyelids, mouth, and blush/marks. Define clear expression poses before animating: neutral, smug, confused, skeptical, nervous, startled, embarrassed, delighted, and knowing. Give supporting characters distinct shape language and reaction styles.
5. **Design the workplace as a real place.** Establish a perspective grid and a few readable zones: production line/workbench, office corner, meeting area, storage, or corridor. Dress the hero area with specific equipment, signage, control panels, tools, shelves, pipes, warning stripes, floor markings, cables, vents, windows, and small narrative props. Use varied scale, overlap, shadows, texture, light pools, and atmospheric depth. The background should feel inhabited and functional, not like blank boxes behind the characters. Avoid evenly scattering detail everywhere; concentrate it around story-relevant zones.
6. **Create scene units.** Build one independently editable scene component per location or shot. For drawn work, separate foreground characters, props/clues, and background layers. For R3F/Three.js scenes, keep each shot's scene, camera, and props explicit. Reuse assets for continuity, but vary staging and framing. Use original, user-provided, or properly licensed assets.
7. **Animate with graphic timing.** Use clear poses and short holds so facial expressions read at phone size. Lead with eye direction, then head/body reaction. Use anticipation, a decisive action, a reaction hold, and settle. Favor limited but purposeful motion: blink, brow change, head turn, lean, shoulder shift, hand gesture, prop nudge, and occasional squash/stretch where it matches the drawing style. Avoid constant bobbing or identical idle loops.
8. **Keep all motion deterministic.** Derive transforms and face poses from the Remotion frame. For Three.js, set the complete pose, camera, and prop state from frame/time rather than integrating uncontrolled real-time state. Avoid wall-clock time, unseeded randomness, and physics that depend on render history.
9. **Edit and stage graphic overlays.** Use Remotion `<Sequence>` for story timing. Keep a compact top label for the current question, numbered guess, or clue; use a dark pill, bold condensed/italic white text, and one yellow highlight accent when appropriate. Put reaction/dialogue words near the reacting character when useful. Keep labels distinct from subtitle text. Reserve safe areas and make small typography test frames before completing the full edit.
10. **Add narration, captions, and sound.** Keep narration clear. Use explicit timestamps for word-level captions; otherwise use short phrase captions and mark inferred timing as approximate. Build a sparse sound vocabulary for clue reveals, wrong guesses, surprise, and payoff. Keep music below dialogue and use brief fades.
11. **Review as a phone-sized short.** Scrub the hook, every clue and guess, expression changes, captions, reveal, and final frame. View at small scale. Check that faces remain legible, clue and label hierarchy is obvious, backgrounds support rather than overpower the acting, no text is clipped, and the story can be followed with audio on or captions readable.

## Division of Responsibilities

| Need | Use |
|---|---|
| Character design and face poses | Layered vector/illustration assets, shape layers, or rigged 2D art |
| Workplace backgrounds | Illustrated layers, textured geometry, or authored 3D/R3F sets |
| Simple parallax and camera reframing | Layer transforms or Remotion camera/scale movement |
| Story timing and scene changes | Remotion composition and `<Sequence>` |
| Top labels, clues, captions, graphic accents | React/Remotion overlays, separated by purpose |
| Narration, music, sound effects | Remotion audio components and frame-based volume/fades |
| Final preview and render | Remotion Studio/CLI |

Use the simplest representation that meets the required look. A 3D environment does not need 3D characters; a layered 2D background can be more efficient than modeling a complete factory.

## Reference Style Guide

| Element | Reference observation | Production treatment |
|---|---|---|
| Canvas | 9:16, 1080×1920, about 29.97 fps | Use portrait; match the supplied source rate when sync requires it |
| Characters | Round, simplified cartoon heads, heavy outlines, minimal bodies | Use graphic silhouettes with a reusable face/expression system |
| Acting | Clear face changes, comic surprise, neutral/knowing reactions | Stage readable poses with eye leads, head turns, and reaction holds |
| Background | Busy production/factory interiors with perspective and props | Use layered depth, functional details, signage, equipment, and story clues |
| Graphics | Dark pill labels with italic white and yellow highlighted words | Keep labels compact, high contrast, and distinct from dialogue captions |
| Story shape | Question/guess/clue/reaction/reveal | Make every clue visible and let reactions advance the explanation |
| Palette | Cool industrial surfaces with bright safety colors and warm accents | Maintain separation between character, clue, and environment layers |

## Deterministic Motion Pattern

Use local frame values inside a shot and calculate the pose directly. Keep face state and gesture as explicit keyed values; do not let a blink or head movement depend on the previous rendered frame.

```tsx
const frame = useCurrentFrame();
const {fps} = useVideoConfig();
const t = frame / fps;
const headTurn = interpolate(frame, [0, 8, 18], [0, 0.18, 0.08], {
  extrapolateLeft: 'clamp',
  extrapolateRight: 'clamp',
});
const browLift = interpolate(frame, [5, 10, 20], [0, 0.7, 0.2], {
  extrapolateLeft: 'clamp',
  extrapolateRight: 'clamp',
});
```

Map these values to the chosen 2D rig, SVG layers, or 3D character controls. Confirm component hooks and rendering APIs against the installed Remotion version before implementation.

## Graphic Hierarchy

Keep these functions visually distinct:

1. **Top story label:** current question, guess number, or clue. Use a dark rounded backing and one highlight color. Keep it short enough to scan.
2. **Character reaction/dialogue emphasis:** brief words anchored near the speaker or reacting character, with an outline/shadow if needed for contrast.
3. **Narration captions:** timed speech near the lower third with consistent style and safe margins. Do not duplicate the top label as a subtitle.
4. **Clue graphic:** pointer, highlight ring, inset, or brief push-in that makes the evidence easy to find. Use callouts only when they explain something the viewer might miss.

## Common Mistakes

- Using one neutral face or permanent smile through the whole story. Build and animate a range of intentional expressions.
- Moving only the mouth. Include gaze, brows, head angle, torso lean, hands, and held reactions.
- Placing flat cartoon characters over a blank or generic box room. Give the workplace functional detail, spatial depth, material variation, and story-specific props.
- Filling every background surface with equal detail. Preserve clear focal hierarchy and phone-size readability.
- Using realistic industrial backgrounds that clash with character line weight and palette. Align edge treatment, lighting, color temperature, and shadow softness across layers.
- Putting the same text in top labels, reaction words, and subtitles. Assign each overlay a separate job.
- Making captions or clues too small for a phone screen, especially on detailed backgrounds.
- Showing guesses without meaningful clues or a final payoff. Each beat should advance the mystery.
- Using constant camera motion, repeated bobbing, or sound hits on every cut. Reserve emphasis for story changes.
- Making frame state depend on real time or prior renders. Reconstruct every pose deterministically from the frame number.
- Copying the source creator's exact character designs, logos, wording, or artwork. Use the reference for broad style and create original assets.

## Cross-Runtime Compatibility

This skill uses the Agent Skills format and is stored in `~/.agents/skills/illustrated-workplace-story/` when installed. Claude Code and Gemini CLI can use the shared `~/.agents/skills/` directory. Invoke it as `illustrated-workplace-story`. Keep tool instructions runtime-neutral and verify the installed Remotion, R3F, or Three.js APIs before using version-specific patterns.
