# Remotion Skill Set

A growing library of reusable Agent Skills for producing stylized narrative videos with Remotion and 3D tools. Each style lives in its own folder so new styles can be added without changing existing ones.

Style selector: [rss-style](skills/rss-style/SKILL.md) routes by visual reference and medium, not story subject alone. It helps distinguish blocky 3D worlds from outlined characters composited into dimensional environments.

## Styles

### Style 1: Roblox story shorts

Create vertical narrated game-story videos using Three.js or React Three Fiber for deterministic 3D scenes and Remotion for the timeline, voiceover, captions, transitions, and final render.

- Skill: [roblox-story-remotion](styles/01-roblox/roblox-story-remotion/SKILL.md)
- Reference: analyzed Indonesian Roblox-like gaming short (1080x1920, 30 fps)
- Original style sample: [view SVG](styles/01-roblox/roblox-story-remotion/assets/style-sample.svg)

![Original blocky 3D game-style sample showing a dusk city street, detailed buildings, and expressive avatars](styles/01-roblox/roblox-story-remotion/assets/style-sample.svg)

### Style 2: Bold ink cartoon story

A flexible illustrated story language with expressive outlined characters, pose-based animation, richly layered environments, and optional graphic captions or callouts. It can support any story setting or genre.

- Skill: [bold-ink-cartoon-story](styles/02-bold-ink-cartoon/bold-ink-cartoon-story/SKILL.md)
- Original style sample: [view SVG](styles/02-bold-ink-cartoon/bold-ink-cartoon-story/assets/style-sample.svg)

![Three original scenes showing the bold ink cartoon style across city, jungle, and space settings](styles/02-bold-ink-cartoon/bold-ink-cartoon-story/assets/style-sample.svg)

## Add a style

For each new style, add a numbered directory under `styles/`, with a skill folder containing `SKILL.md`. Include when to use it, a production workflow, style guide, implementation patterns, and common mistakes. Add it to this README. Keep styles independently invokable and update existing style guidance only when shared behavior needs to change.

## Use with Claude Code or Gemini CLI

This repository uses the Agent Skills format. Copy the desired skill folder to the runtime's personal skills directory, so the skill is discoverable at:

```text
~/.agents/skills/<skill-folder>/SKILL.md
```

Claude Code and Gemini CLI support `~/.agents/skills/` as a shared cross-runtime skills directory. Invoke a skill by its name in its `SKILL.md` frontmatter.

## Reference video analysis

Style 1 was based on an 85.55-second, 1080x1920, 30 fps video with stylized blocky 3D scenes, Indonesian narration, story-driven cuts, and bold blue/cyan captions with a heavy black outline.

Style 2 was based on a 70.37-second, 1080x1920, approximately 29.97 fps illustrated video with bold outlined characters, expressive reactions, graphic overlays, and detailed environments. The style is separated from the reference's specific workplace setting.

The sample artwork for Style 2 is original and demonstrates the drawing language across three settings. The repository does not package or reproduce either reference video's frames or other media.
