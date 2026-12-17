---
name: roblox-story-remotion
description: Use when creating vertical narrated game-story videos in Remotion with Three.js or React Three Fiber 3D scenes, Roblox-like characters and environments, cinematic camera animation, Indonesian voiceover, or word-synced captions.
---

# 3D Game Story Shorts with Three.js and Remotion

## Overview

Create a complete vertical story video by building deterministic 3D scenes with Three.js (usually through React Three Fiber in Remotion), then editing those scenes with Remotion sequences, narration, captions, transitions, music, and effects.

The analyzed reference is an 85.55-second, 1080×1920, 30 fps H.264/AAC short: Roblox-like 3D scenes in town, classroom, and home settings; frequent narrative cuts; varied establishing and character shots; Indonesian voiceover; and bold cyan/blue word captions with thick black outlines near the lower third. Use this as a visual reference, not as a script or a requirement to copy its assets.

Three.js creates the geometry, materials, lighting, camera, and character/environment motion. Remotion controls the frame-by-frame scene state, edit timeline, sound, captions, preview, and final render. Avoid relying on uncontrolled real-time simulation: the same frame must produce the same scene state on every render.

Reference artwork: [original Roblox-style scene sample](assets/style-sample.svg). It demonstrates the broad blocky 3D visual direction with an original character and environment, rather than reproducing a frame from the analyzed video.

## When to Use

- Creating a narrated Roblox-like or stylized 3D game story for Shorts, Reels, or TikTok.
- Building 3D environments and characters in Three.js/R3F and assembling multiple scenes in Remotion.
- Combining 3D scene animation with Indonesian voiceover, timed captions, and short-form editing.

## Production Workflow

1. **Inspect the project and assets.** Preserve existing code and asset organization. Identify narration/audio, script or transcript, character models, textures, environment references, target length, and existing framework. Decide whether the project is a new Remotion composition or an existing one.
2. **Plan the story as shots.** Write a compact beat sheet: hook, setup, escalation, reveal/payoff, ending. For each beat record narration, location, characters, shot size, camera angle, action, start/end time, and any caption cue. Let the voiceover control edit timing. Favor readable action and clear cause/effect over many decorative cuts.
3. **Set output defaults.** Use 1080×1920 at 30 fps unless the brief specifies otherwise. Derive total frames from the intended runtime. Keep all key subjects and captions inside a vertical safe area.
4. **Build a reusable but authored 3D kit.** Reuse characters and sets for continuity, but do not reduce every object to an unmodified box. Establish a target quality level with one detailed hero character and one finished environment before mass-producing shots. Use bevels, layered silhouettes, varied proportions, secondary shapes, authored materials, and set dressing to preserve a playful blocky style without the toy-block placeholder look. Use original/user-provided/licensed assets.
5. **Create one scene component per shot or location.** Implement each shot as a React component with explicit props for the local frame or normalized progress, character actions, camera target, and scene parameters. Keep scene changes independently editable. Use `ThreeCanvas` when available in the installed Remotion version; otherwise use a compatible R3F `<Canvas>` setup supported by the installed Remotion renderer. Check local Remotion docs and package versions before choosing APIs.
6. **Make animation deterministic.** Derive all transforms from the current Remotion frame: `time = frame / fps`, then compute position/rotation/scale from that time. Set the camera, skeletal pose, morph weights, light intensity, and material values directly for each frame. Avoid `Math.random()` without a seeded generator, wall-clock time, unbounded `useFrame` integration, physics state that accumulates between frames, and asynchronous asset changes that alter output. For imported animation clips, seek to the frame's exact time with the supported Remotion/R3F pattern.
7. **Design camera and lighting for vertical storytelling.** Compose for a tall frame from the outset: keep faces and action near the center band, reserve the lower region for captions, use wide establishing shots sparingly, and use medium/close shots for emotion. Build motivated key/fill/rim lighting, atmospheric depth, warm/cool contrast, contact shadows, and practical sources such as windows, lamps, streetlights, or signs. Keep faces readable while preserving mood. Animate camera position/target with bounded eases and deliberate holds.
8. **Edit in Remotion.** Define scene timing in one data structure, convert seconds to frames once, and place scene components in `<Sequence>` ranges. Use hard cuts for most dialogue beats; use brief fades, dips, or push transitions when motivated. Add restrained 2D scale/position moves only where they strengthen an already clear 3D shot.
9. **Add voiceover and captions.** Keep speech foregrounded. If word timestamps are available, show the active word with bold cyan/blue text, heavy black outline, and safe lower-third positioning. If only a transcript is available, use phrase-level captions or derive approximate timing and label it approximate; do not imply exact word sync without timing data. Test long Indonesian words, punctuation, and line wraps.
10. **Mix and finish.** Lay music well below dialogue; add selective sound effects on meaningful actions or transitions. Fade audio cleanly. Preview in Remotion Studio at the hook, each scene cut, character motion, subtitle changes, payoff, and final frame. Check vertical composition, model loading, lighting, temporal consistency, and audio sync before rendering.

## Division of Responsibilities

| Need | Use |
|---|---|
| Meshes, materials, lights, 3D camera | Three.js / React Three Fiber |
| Character rigs and authored clips | GLB/GLTF assets and Three.js animation tools |
| Exact time-based 3D pose | Remotion frame state driving Three.js/R3F |
| Scene order and duration | Remotion `<Sequence>` and composition metadata |
| Narration, music, sound effects | Remotion audio components and volume/fade curves |
| Word/phrase captions, 2D overlays | React/Remotion markup above the 3D scene |
| Final composition preview and video render | Remotion Studio/CLI |

Use prerecorded renders or video clips for an effect that cannot be made deterministic in the chosen Three.js setup. Keep such footage as an explicit scene asset in the Remotion timeline.

## Timeline Pattern

Keep timings in seconds in the shot plan, then convert once using `Math.round(seconds * fps)`. Store scene start frame and duration together instead of scattering offsets through JSX.

```tsx
const fps = 30;
const shots = [
  {id: 'hook', from: 0, duration: 72, scene: 'street', action: 'turn-and-react'},
  {id: 'setup', from: 72, duration: 96, scene: 'classroom', action: 'look-at-clock'},
];

{shots.map((shot) => (
  <Sequence key={shot.id} from={shot.from} durationInFrames={shot.duration}>
    <StoryShot {...shot} />
  </Sequence>
))}
```

`StoryShot` chooses a scene component and uses its local frame (`useCurrentFrame()` inside the sequence) to compute the scene state. Avoid duplicating timeline values inside the scene implementation.

## Deterministic Three.js Pattern

For each frame, calculate the complete transform from time rather than incrementally mutating the prior frame's value:

```tsx
const frame = useCurrentFrame();
const {fps} = useVideoConfig();
const t = frame / fps;
const bob = Math.sin(t * Math.PI * 2) * 0.04;
const turn = interpolate(frame, [0, 12, 24], [0, 0.2, 0], {
  extrapolateLeft: 'clamp',
  extrapolateRight: 'clamp',
});

<group position={[0, 1 + bob, 0]} rotation={[0, turn, 0]}>
  <Character />
</group>
```

Use only APIs supported by the installed Remotion/R3F version. In R3F, `useFrame` is normally a render-loop hook; when used with Remotion, use the integration's documented frame-driven approach and ensure seeking to any frame reconstructs identical state. Do not assume the snippet above belongs inside every `Canvas` renderer unchanged.

## Acting, Expression, and Character Life

A character should communicate an inner state even when the camera is muted. Before animating, define each beat with an emotion, intention, and change: for example, “confidently explains” becomes “notices the threat” then “tries to hide fear.” Animate the change, not just a loop.

- **Face:** provide brows, eyelids, pupils/gaze, mouth shapes, and cheek/jaw variation suited to the style. Create distinct poses for neutral, curious, worried, surprised, angry, relieved, and happy. A fixed smile on every line reads as lifeless.
- **Eye direction:** lead attention with gaze before a head turn; use blinks and short holds at thought changes. Avoid rapid, random eye darts.
- **Body acting:** use head tilt, shoulder height, torso lean, asymmetrical stance, hand gestures, and weight shifts to support the line. Keep gestures motivated by the character’s intention.
- **Timing:** build anticipation, primary action, reaction, and settle. Add overlapping follow-through for head, arms, clothing, and props. Use breathing or subtle idle motion only during holds; vary it by emotional state.
- **Staging:** make emotion readable in silhouette and at phone size. Use facial close shots for key reactions and keep captions clear of the face.
- **Determinism:** define facial and body poses as frame-indexed curves/key poses so scrubbing to any frame reconstructs the same expression and gesture.

## Environment Design: Rich Blocky Worlds

Keep the blocky game-world identity in the large shapes, proportions, and playful palette. Add material, lighting, and silhouette detail at several scales so the image reads as a designed place rather than a row of boxes.

- **Silhouette and proportion:** vary building height, width, roofline, setbacks, and facade rhythm. Use eaves, ledges, cornices, awnings, balconies, parapets, stairs, stoops, and entrance frames. Do not repeat the same box with a window grid.
- **Facade detail:** combine recessed and projecting windows, frames, sills, trim, varied glass, curtains/blinds, signs, vents, pipes, drain spouts, utility boxes, cables, and local wear. Place details with hierarchy; avoid uniform procedural tiling.
- **Street life:** add sidewalks, curbs, crosswalks, lane markings, streetlights, poles, bins, benches, planters, parked vehicles, storefronts, overhead wires, and distant moving silhouettes where appropriate.
- **Depth:** build foreground, midground, and background layers. Use atmospheric perspective, haze, fog, depth-aware lighting, and selective background motion to create scale. Give streets and corridors clear vanishing points and layered occlusion.
- **Materials:** use authored roughness/metalness, bevels, edge variation, decals, dirt or wear masks, and non-uniform color variation. Avoid one flat material per entire building and exaggerated plastic shine.
- **Lighting and weather:** motivate pools of warm window light, cool sky or street fill, reflections, shadow shapes, volumetric haze, wet pavement, dust, or foliage movement from the story and time of day.
- **Set dressing:** use location-specific details that imply people live there (school notices, cluttered desk, family photos, shop displays, laundry, plants). Place them to support the shot, not as random noise.
- **Detail budget:** make the hero zone detailed, the midground moderately detailed, and distant buildings simpler but varied. Preserve readable action and reasonable render cost.

## 3D Scene Checklist

- **Characters:** clear silhouette, face controls, consistent wardrobe, and a library of authored emotional poses.
- **Acting:** readable emotion and intention, anticipation/action/reaction/settle, gaze, gesture, and overlapping follow-through.
- **Camera:** vertical-safe framing, eye line, focal subject, stable holds, intentional movement, and occasional reaction close-ups.
- **Environment:** varied silhouettes, layered facade detail, material response, street/room dressing, and foreground-to-background depth.
- **Lighting:** motivated key/fill/rim and practical sources, atmosphere, contact shadows, and readable faces.
- **Continuity:** preserve character identity, scale, screen direction, emotional state, and prop placement across adjacent shots.
- **Performance:** reuse cached assets/materials, keep geometry reasonable, and load assets before render frames depend on them.

## Reference Style Guide

| Element | Reference observation | Production treatment |
|---|---|---|
| Canvas | 9:16, 1080×1920, 30 fps | Match unless requested otherwise |
| Visual style | Stylized, blocky, Roblox-like 3D scenes | Build stylized Three.js/R3F characters and sets with expressive face/body posing and authored world detail, or use authorized assets |
| Locations | Town, school, bedrooms/home interiors | Reuse a modular set library with varied silhouettes, layered facades, and lived-in props |
| Shot rhythm | Narrated montage with frequent changes | Cut at story beats; hold longer on the reveal or emotional reaction |
| Lighting | Darker cinematic game footage, warm/cool contrast | Preserve readable faces and action while shaping atmosphere |
| Captions | Bold cyan/blue word with black outline near lower area | Use word cues when timed and keep the lower safe margin |
| Motion | Character action and camera provide scene movement | Animate with frame-derived values; add only restrained 2D accents |
| Audio | Voiceover-led short-form edit | Dialogue clear, music low, selective effects |

## Caption Data Shape

```ts
type WordCue = {text: string; startFrame: number; endFrame: number};
```

Select the cue active at the current composition frame. For a multiword phrase style, keep phrase timing explicit. Size text responsively, outline it strongly enough to read over varied scenes, and maintain a consistent baseline. Keep captions separate from the 3D scene so they remain sharp and easy to edit.

## Common Mistakes

- Treating Remotion as a 3D engine, or treating Three.js alone as a finished short-form editor. Assign scene creation to Three.js and timeline/postproduction to Remotion.
- Using real-time state accumulation so arbitrary frame seeking changes the character pose or camera state.
- Building a wide scene and cropping it vertically after the work is complete. Compose for portrait from the first blockout.
- Overbuilding expensive assets before the shot plan is clear. Block first, then add intentional silhouette, face, material, and environment detail to the hero zone; reusable does not mean generic.
- Using uncontrolled random, wall-clock time, network-dependent data, or late-loading assets in a frame render.
- Letting transitions, constant camera motion, or effects compete with narration and acting.
- Repeating a fixed smile, neutral idle, or gesture loop through different emotional beats.
- Treating “blocky” as “plain box”: add silhouette variation, layered facades, authored materials, lived-in dressing, and depth.
- Decorating every surface uniformly: cluster detail around the hero area and meaningful story cues.
- Guessing precise word timestamps from transcript text alone.
- Allowing captions to cover faces, props that explain the action, or the bottom UI-safe zone.
- Reproducing a creator's exact characters, logo, footage, or music without authorized assets. Use the reference for broad visual language and create original content.

## Cross-Runtime Compatibility

This skill uses the Agent Skills format (`SKILL.md` with YAML `name` and `description`) and is stored in `~/.agents/skills/roblox-story-remotion/`, shared with Claude Code and Gemini CLI. Invoke it by the skill name when creating this style of video. Keep guidance tool-neutral; use the current runtime's file, shell, and browser tools, and verify the installed Remotion/Three.js APIs before implementation.