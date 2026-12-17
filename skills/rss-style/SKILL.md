---
name: rss-style
description: Use when choosing a visual style from Remotion Skill Set or when a user supplies a style reference for a Remotion narrative video.
---

# Remotion Skill Set Style Router

Choose a style from the visual evidence, not from the story subject alone. A jellyfish story can be a 3D cinematic scene, a flat infographic, or an outlined-character/dimensional-world hybrid. A falling dream does not automatically imply Roblox or voxel art.

## Available Styles

1. **Roblox Story Shorts** — [skill](../../styles/01-roblox/roblox-story-remotion/SKILL.md)
   - Use for blocky 3D game-story footage or original block-style Three.js/R3F worlds with cinematic gameplay framing and captions.
2. **Bold Ink Cartoon Story** — [skill](../../styles/02-bold-ink-cartoon/bold-ink-cartoon-story/SKILL.md)
   - Use for the analyzed reference's illustrated/cutout characters with bold contours, acted reactions, and dimensional, richly detailed environments. This style works in any setting; it is not limited to workplaces.

## Routing Workflow

1. **Check for a supplied reference.** If the user gives a video/image/reference and asks for a match, inspect its visual medium, character rendering, environment rendering, shot language, and graphics first. The reference takes precedence over assumptions based on the script topic.
2. **Classify the visual treatment.** Distinguish true blocky 3D characters/worlds from drawn 2D characters composited into a dimensional 3D-like set. A drawn character over a 3D background belongs to Bold Ink Cartoon Story, even when the subject or setting is a game, ocean, city, or space.
3. **Ask only when needed.** If no reference or explicit style is provided and the look cannot be inferred, ask which style the user wants. Use the current runtime's supported question interface.
4. **Load the chosen skill in full.** Read its `SKILL.md` and inspect any linked sample art before planning or coding.
5. **Create a representative proof shot.** For a reference-driven request, make one short representative scene before building the full video. Compare it against the reference's defining visual properties and revise mismatches first.
6. **Use Remotion guidance where needed.** For a new project or Remotion composition, consult the installed Remotion creation/best-practice guidance while keeping the selected style skill as the visual spec.

## Reference Matching Gate

When matching the Stickora reference, the Bold Ink skill should preserve both halves of its visual signature: graphic outlined characters and a dimensional, detailed environment. A flat infographic backdrop with labels is not enough; a voxel game scene is a different style. Use the Bold Ink skill's fidelity check before committing to a long render.
