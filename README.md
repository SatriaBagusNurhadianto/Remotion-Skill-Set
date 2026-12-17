# Remotion Skill Set

A growing library of reusable Agent Skills for producing stylized narrative videos with Remotion and 3D tools. Each style lives in its own folder so new styles can be added without changing existing ones.

## Styles

### Style 1: Roblox story shorts

Create vertical narrated game-story videos using Three.js or React Three Fiber for deterministic 3D scenes and Remotion for the timeline, voiceover, captions, transitions, and final render.

- Skill: [roblox-story-remotion](styles/01-roblox/roblox-story-remotion/SKILL.md)
- Reference: analyzed Indonesian Roblox-like gaming short (1080x1920, 30 fps)

### Style 2: Illustrated workplace story

Create vertical workplace mysteries or comedies with expressive outlined cartoon characters, richly staged office/factory environments, and clear question, clue, reaction, and reveal graphics.

- Skill: [illustrated-workplace-story](styles/02-illustrated-workplace/illustrated-workplace-story/SKILL.md)
- Reference: analyzed Indonesian workplace-story short (1080x1920, ~29.97 fps)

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

Style 2 was based on a 70.37-second, 1080x1920, approximately 29.97 fps video with outlined cartoon characters in detailed industrial settings, guessing/clue labels, and expressive reaction words.

These skills capture broad production traits and guide creation of original content; the repository does not package or reproduce either reference video's media.
