---
name: bold-ink-cartoon-story
description: Use when creating vertical illustrated story videos with bold outlined cartoon characters, highly readable facial acting, pose-based animation, layered detailed backgrounds, and graphic captions or callouts in Remotion.
---

# Bold Ink Cartoon Story Animation

## Overview

Create illustrated narrative shorts with expressive, boldly outlined cartoon characters, clear pose-based animation, and thoughtfully designed environments. This is a visual language, not a setting or genre: it works for workplace comedy, fantasy, mystery, romance, adventure, science fiction, everyday life, explainers, and other stories. Choose the world, characters, props, and graphic overlays from the user's story.

Use vector/illustration layers, 2D rigs, cutout animation, or a 2.5D/Three.js hybrid as appropriate. Remotion controls frame timing, camera moves, captions, overlays, audio, and final edit. Three.js is optional. The repository includes an original multiscene sample at [assets/style-sample.svg](assets/style-sample.svg); it demonstrates the graphic language across unrelated settings and is not an image from the reference video.

The analyzed reference is a 70.37-second, 1080×1920 video at approximately 29.97 fps. It uses simplified round-headed characters with strong dark outlines, highly legible facial reactions, and detailed, perspective-rich environments. Its black rounded top labels use italic white text with yellow emphasis, and short reaction words punctuate the action. Those labels and its workplace setting are optional examples, not mandatory ingredients.

## When to Use

- A user asks for an outlined cartoon, cutout-animation, or graphic 2D story short.
- The desired image mixes readable, simplified characters with richly staged backgrounds.
- A story benefits from expressive reaction poses, quick holds, callouts, or concise graphic labels.

## Production Workflow

1. **Read the brief and assets.** Identify story, narration, characters, setting, visual references, audio, runtime, and aspect ratio. Preserve the project structure. Pick 2D art, layered 2.5D, Three.js/R3F, or a hybrid based on the desired look and assets.
2. **Map story beats.** Plan hook, setup, changes/escalation, reveal or emotional turn, and payoff. Mystery stories may use guesses and clues; other genres should use the beat pattern appropriate to their plot. For each shot, record the line, character intention, visible action, environment, framing, timing, and optional graphic cue.
3. **Set frame format.** Use 1080×1920 and 30 fps by default, or match the supplied source when frame-accurate sync matters. Derive runtime from the story and narration, not the reference length.
4. **Create a character sheet before full animation.** Define silhouette, outline width, proportions, palette, clothing, and face controls. Provide brows, eyelids, pupils/gaze, mouth shapes, and any signature marks as separable layers when possible. Make clear poses for the emotions the script needs; supporting characters should have distinct shapes and reaction patterns.
5. **Design the setting from the story.** Choose specific environmental forms, props, light, and color for the actual location: a village, spaceship, forest, classroom, city, fantasy hall, workshop, or any other world. Build visual depth with foreground, midground, background, perspective, overlap, material variation, shadows, and atmospheric separation. Add details that explain how the place works and support the action. Never default to an office or factory unless the brief calls for one.
6. **Block shots with readable silhouettes.** Stage the focal character and important prop first. Reserve enough clean space for faces, clue/action, and any text. Keep the frame portrait-aware from the first composition pass. Vary wide, medium, and close views to make the setting and reactions legible.
7. **Animate the performance.** Lead with eye direction, then head/body response. For each important beat, use anticipation, a decisive pose/action, a readable reaction hold, and settle. Animate brows, eyelids, mouth, head angle, torso lean, shoulders, hands, and prop follow-through as needed. Add blink/breathing idles only during holds and vary them with the character's state. Use squash/stretch only when it fits the design.
8. **Make every frame deterministic.** Derive transforms, face poses, props, and camera from the current Remotion frame. For Three.js, set the complete state from frame/time instead of accumulating uncontrolled real-time simulation. Avoid wall-clock time, unseeded randomness, and physics that depends on render history.
9. **Edit and add graphic language selectively.** Use Remotion `<Sequence>` for shot timing. Add labels, reaction words, clue marks, arrows, impact shapes, or transitions only when they clarify the story or match the brief. A dark pill with italic white text and a yellow accent is one available treatment, not a fixed template. Keep dialogue/narration subtitles distinct from labels and callouts.
10. **Add audio and captions.** Keep narration intelligible. Use supplied word timestamps for word-level captions; otherwise use concise phrase cues and mark inferred timing approximate. Add a restrained sound vocabulary for meaningful actions, reactions, or transitions. Keep music below speech and fade audio cleanly.
11. **Review at phone size.** Scrub the hook, every major action and reaction, shot changes, captions, emotional turn, and ending. Confirm faces and story-critical props read at small size, backgrounds are detailed without competing with the character, text fits safe areas, and the scene's style remains coherent across cuts.

## Division of Responsibilities

| Need | Use |
|---|---|
| Character drawings and expression poses | Layered vector/illustration art, shape layers, or a 2D rig |
| Environments and props | Painted/vector layers, textured geometry, or authored Three.js/R3F scenes |
| 2D depth and parallax | Separate foreground, character, prop, and background layers |
| Timeline, shot changes, and camera reframing | Remotion composition, `<Sequence>`, and frame-driven transforms |
| Captions and optional labels/callouts | React/Remotion overlays, separated by purpose |
| Narration, music, and effects | Remotion audio components and frame-based volume/fades |
| Preview and final render | Remotion Studio/CLI |

Choose the simplest representation that delivers the requested art direction. A 2D character can live in a 3D environment; a detailed painted background may be better than a modeled set.

## Visual Style Guide

| Element | Treatment |
|---|---|
| Characters | Simple, recognizable silhouettes; bold controlled outlines; a consistent palette; separable facial features |
| Expression | Brows, gaze, eyelids, mouth, head angle, and held reaction poses carry emotion |
| Animation | Pose-driven, graphic timing with anticipation, clear action, reaction, and settle |
| Environments | Setting-specific design with perspective, layered depth, useful props, and authored detail |
| Composition | Portrait-first staging; face and key action stay readable; text has a safe zone |
| Color | Cohesive character/environment palette with contrast reserved for the focal action |
| Graphic accents | Optional labels, clue marks, reaction text, and impacts chosen for the story |
| Story | Any genre or setting; use only the narrative structure appropriate to the brief |

## Deterministic Motion Pattern

Calculate the whole pose from local frame values inside a shot; do not depend on the previously rendered frame.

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

Map these values to the chosen 2D rig, SVG layers, or 3D character controls. Confirm hooks and renderer APIs against the installed Remotion version before implementation.

## Common Mistakes

- Constraining the style to a particular setting or plot. This skill is for the illustration and animation language; let the user's story choose the world.
- Using one neutral face or permanent smile through the whole story. Build and animate the expressions the script needs.
- Moving only the mouth. Include gaze, brows, head angle, torso, hands, and reaction holds where appropriate.
- Placing flat cartoon characters over a blank generic background. Give the setting perspective, layered depth, specific props, and authored detail.
- Filling every surface uniformly. Preserve focal hierarchy and readability on a phone.
- Making highly realistic backgrounds clash with the characters' outline, palette, light, and shadow style. Align the rendering treatments across layers.
- Repeating labels and subtitles with the same text or visual role. Use graphic overlays only when they clarify or punctuate.
- Using constant camera motion, repeated bobbing, or sound hits on every cut. Reserve emphasis for meaningful changes.
- Making frame state depend on real time or prior renders. Reconstruct every pose deterministically from the frame number.
- Copying exact characters, logos, wording, or artwork from a reference creator. Use broad visual traits and create original assets.

## Cross-Runtime Compatibility

This skill uses the Agent Skills format and is stored in `~/.agents/skills/bold-ink-cartoon-story/` when installed. Claude Code and Gemini CLI can use the shared `~/.agents/skills/` directory. Invoke it as `bold-ink-cartoon-story`. Keep tool instructions runtime-neutral and verify installed Remotion, R3F, or Three.js APIs before using version-specific patterns.
