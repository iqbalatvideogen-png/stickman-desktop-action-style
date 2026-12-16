# Desktop Stickman Action

> Wordless physical-comedy stick fights and software-desktop interaction with IK and debris.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Stickman and character styles). Version 1.2.0.

Produces wordless physical-comedy and action shorts where a stick figure lives inside a fake computer desktop: it gets marquee-selected and dragged toward the recycle bin, kicks its way free, runs along the taskbar, leaps onto window title bars, kicks the close button so the window shatters into seeded ballistic shards, and fights the mouse cursor. Ships a runnable deterministic Canvas2D scene (16:9 and 9:16) with an original faceless rig, 2-bone IK, a scarf that trails velocity, fixed-step debris physics re-integrated per frame, screen shake and impact flashes, plus an action-beat grammar, SFX palette and variations (light mode, retro OS, terminal green, phone home screen). Use when the user asks for "stickman vs cursor", "animator vs animation style", "stick figure on my desktop", "stickman breaks the window", "desktop action short", or "computer screen stickman fight".

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/stickman-desktop-action-style.git ~/.claude/skills/stickman-desktop-action-style
```

Project-only install: clone into `<your-project>/.claude/skills/stickman-desktop-action-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `stickman-desktop-action-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the stickman-desktop-action-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  spreadsheet-escape-beats.md
references/
  action-physics.md
  stick-rig.md
templates/
  scene.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Inspired by the publicly visible techniques of Alan Becker. This is an independent, original skill: it is not affiliated with or endorsed by them, and it contains none of their assets. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
