---
name: bold-ink-cartoon-story
description: Use when creating vertical narrative videos with bold outlined illustrated characters composited into dimensional, richly detailed environments, expressive pose-based animation, and punchy editorial graphics in Remotion.
---

# Bold Ink Cartoon Story Animation

## Overview

This style is defined by its **visual medium and compositing**, not by a workplace setting or any particular plot: expressive 2D illustrated characters with bold dark contours are staged inside detailed, perspective-rich environments with convincing depth, light, materials, and props. The analyzed Stickora reference uses an industrial setting, but this visual treatment can support any story world: city, home, forest, fantasy, underwater, space, historical settings, and more.

Use layered vector/illustration characters over authored Three.js/R3F sets, painted dimensional backgrounds, or a hybrid. Remotion controls timing, camera reframing, captions, overlays, audio, and final edit. The included [original sample art](assets/style-sample.svg) explores the character language across different settings; use the reference-fidelity checklist below for background rendering and shot quality.

The reference video is about 70.37 seconds, 1080×1920, approximately 29.97 fps, H.264/AAC. Its key visual signature is not simply “cartoon”: simplified inked characters sit within a much more dimensional, detailed 3D-like set. The edit combines varied shot sizes, readable facial reactions, specific set props, perspective, shadows, and compact editorial labels.

## When to Use

- A user supplies the Stickora video or asks to match its illustrated-character/dimensional-set visual language.
- A user asks for a vertical cartoon story with bold outlines, facial acting, and cinematic environments.
- A story needs expressive drawn characters while its location should feel spatial, lived-in, and visually rich.

## Reference Visual Signature

| Layer | Match this visual property | Keep flexible |
|---|---|---|
| Character | Clearly illustrated 2D/cutout appearance, strong dark outline, simplified graphic face and limbs, distinct clothing/color silhouette | Character shape, age, outfit, species, palette, and acting style |
| Environment | Dimensional, perspective-rich authored set with depth, lighting, shadows, material response, signage, and many story-relevant props | The actual location, architecture, era, weather, and subject matter |
| Composition | Mix wide geography shots, medium interaction shots, close reaction shots, and inserts of important props | Exact shot order and camera angles |
| Acting | Specific expression and pose changes; reaction holds and motivated gestures | The emotion and performance required by the story |
| Graphics | Compact dark rounded top label with bold italic white text and one yellow emphasis; short high-contrast reaction words | Copy, accent color, position, and whether the story needs labels at all |

**Setting can change; visual medium should remain consistent.** For a jungle story, create a layered, dimensional jungle set, not an office and not a flat green backdrop. For a space story, use a perspective-rich spacecraft with panels, depth, light pools, and props. Preserve the illustrated character against the dimensional world unless the user asks for a different rendering treatment.

## Production Workflow

1. **Inspect the reference and project.** Identify aspect ratio, frame rate, shot rhythm, character treatment, environment treatment, captions/labels, narration, and existing assets. Preserve project structure. If a reference video is supplied, derive the visual signature from it rather than guessing from the story subject.
2. **Plan the story.** Map hook, setup, escalation or discoveries, emotional turn/reveal, and payoff. Mystery stories may use guesses and clues; use a suitable structure for other genres. For every shot, record the line, character intention, visible action, setting, focal prop, framing, and duration.
3. **Lock the output format.** Use 1080×1920 at 30 fps by default, or match the source rate for frame-accurate sync. Derive duration from the narration. Keep faces and important action clear of caption safe areas.
4. **Create a short proof-of-style before the full video.** Build one representative 3–5 second shot containing a character reaction, dimensional environment, a camera change or reframing, and one optional label. Review it at full portrait size and compare it with reference frames. Fix style mismatch before multiplying shots.
5. **Design the character layer.** Make a model sheet with silhouette, outline weight, palette, clothing, and separate controls/layers for brows, eyelids, pupils/gaze, and mouth. Give each character a distinct readable profile. Define the expressions needed by the script before animating.
6. **Build a dimensional setting from the story.** Select the appropriate world; do not default to an office/factory. Establish foreground, midground, background, perspective, and occlusion. Add location-specific architecture, furniture/terrain, props, signage, surface variation, practical lights, cast/contact shadows, and atmosphere. Arrange details to lead the eye toward the character and action.
7. **Composite the two visual layers intentionally.** Keep character contours crisp and graphic. Give the environment coherent volume, perspective, lighting, and material cues. Match color temperature, shadow direction, and contact points so the character belongs in the space. If using a fully drawn background, render it with enough dimensional perspective and authored detail to preserve this contrast.
8. **Stage varied shots.** Use establishing views to explain the space, medium views for interaction, close-ups for reactions, and inserts for evidence/props. Do not hold the same centered medium shot for most of the short. Every cut should add a new view, action, clue, or emotional beat.
9. **Animate readable acting.** Lead with gaze, then head/body response. Use anticipation, decisive action, a held reaction, and settle. Change brows, eyelids, mouth, head angle, torso lean, shoulders, and hands as motivated by the line. Add overlapping follow-through and subtle idle movement only where appropriate; avoid a permanent smile or repeated bob loop.
10. **Make every frame deterministic.** Derive transforms, face poses, props, and camera from the current Remotion frame. For Three.js, set the full state from frame/time rather than accumulating uncontrolled real-time simulation. Avoid wall-clock time, unseeded randomness, and physics dependent on render history.
11. **Edit graphics and captions.** Use Remotion `<Sequence>` for shot timing. For a close match, use a compact dark top pill with italic white text and a yellow highlighted word; use separate short emphatic words near the acting when helpful. Keep narration captions distinct and readable. Do not copy the reference's exact copy or branding.
12. **Mix and review.** Keep narration clear, music below speech, and effects selective. Review the proof shot, each scene change, important reaction, clue/prop insert, reveal, text-safe areas, and final frame at phone size. Check that the background has real visual depth and that the outlined character stays the focal subject.

## Division of Responsibilities

| Need | Use |
|---|---|
| Character drawings and face poses | Layered vector/illustration art, cutout parts, or a 2D rig |
| Dimensional setting and props | Three.js/R3F scene, painted perspective background, or authored hybrid |
| Depth between character/set layers | Separate character, foreground prop, midground, and background layers |
| Timeline, edits, and reframing | Remotion composition, `<Sequence>`, and frame-driven transforms |
| Captions and editorial overlays | React/Remotion overlays, separated by purpose |
| Narration, music, and effects | Remotion audio components with frame-based volume/fades |
| Preview and final render | Remotion Studio/CLI |

Use the simplest representation that meets the art direction. A drawn character can be composited into a 3D scene; a hand-painted background can replace 3D if it still carries perspective, depth, and location detail. Three.js is an option for the environment, not a requirement for the whole production.

## Reference Fidelity Check

Score each dimension from 0 to 2 after the first proof shot: **0** absent, **1** present but weak, **2** clearly readable.

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Character rendering | Generic voxel or flat icon | Some outline/face character | Crisp illustrated character with consistent bold contour and readable face |
| Environment | Flat stripe/polygon backdrop | Some perspective, few props | Layered dimensional set with perspective, authored details, lighting, and shadows |
| Acting | Same idle/face throughout | Small changes with weak holds | Clear expression/pose changes with anticipation and reaction holds |
| Shot language | One repeated composition | Some reframing | Establishing, interaction, reaction, and prop/detail views support the story |
| Graphics | Missing/conflicting text | Labels/captions exist but feel generic | Compact editorial labels and separate readable dialogue/caption layers |

For a Stickora-like result, revise if either **Character rendering** or **Environment** scores 0, or if the total is below 7/10. The sample videos reviewed so far show why this gate matters: a flat infographic background and a voxel world can both have labels and narration yet still miss the reference's illustrated-character/dimensional-set combination.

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

Map values to the chosen 2D rig, SVG layers, or 3D controls. Confirm hooks and renderer APIs against the installed Remotion version before implementation.

## Common Mistakes

- Treating the style as “any cartoon setting.” It is setting-agnostic but retains a specific 2D-character/dimensional-environment visual contrast.
- Replacing the drawn characters with voxel/Roblox characters when matching this reference.
- Using a flat striped background, a few floating polygons, or generic boxes instead of a spatially designed set.
- Using an elaborate environment whose lighting, perspective, or line treatment clashes with the character layer.
- Repeating the same centered pose and camera for most of the video. Vary shot size and show motivated changes.
- Using one neutral face or permanent smile; animate gaze, brows, mouth, body pose, and held reactions.
- Filling every surface uniformly. Keep detail concentrated around the story action and preserve visual hierarchy.
- Making captions tiny, placing all text in one band, or repeating the same line in labels and subtitles.
- Using constant camera motion, repeated bobbing, or sound hits on every cut. Reserve emphasis for story changes.
- Making frame state depend on real time or prior renders. Reconstruct every pose deterministically from the frame number.
- Copying exact characters, logos, wording, or artwork from the reference. Recreate the broad visual grammar with original assets.

## Cross-Runtime Compatibility

This skill uses the Agent Skills format and is stored in `~/.agents/skills/bold-ink-cartoon-story/` when installed. Claude Code and Gemini CLI can use the shared `~/.agents/skills/` directory. Invoke it as `bold-ink-cartoon-story`. Keep tool instructions runtime-neutral and verify installed Remotion, R3F, or Three.js APIs before using version-specific patterns.
