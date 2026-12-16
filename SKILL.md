---
name: stickman-desktop-action-style
description: >-
  Produces wordless physical-comedy and action shorts where a stick figure lives inside a fake
  computer desktop: it gets marquee-selected and dragged toward the recycle bin, kicks its way free,
  runs along the taskbar, leaps onto window title bars, kicks the close button so the window
  shatters into seeded ballistic shards, and fights the mouse cursor. Ships a runnable deterministic
  Canvas2D scene (16:9 and 9:16) with an original faceless rig, 2-bone IK, a scarf that trails
  velocity, fixed-step debris physics re-integrated per frame, screen shake and impact flashes,
  plus an action-beat grammar, SFX palette and variations (light mode, retro OS, terminal green,
  phone home screen). Use when the user asks for "stickman vs cursor", "animator vs animation style",
  "stick figure on my desktop", "stickman breaks the window", "desktop action short", or "computer
  screen stickman fight".
---

# Desktop stickman action

A small, defiant stick figure on a computer desktop, versus the interface itself. The comedy is physical: the user (the cursor) tries to tidy the figure away; the figure fights back with the desktop's own pieces. Wordless, readable at any size, and endlessly repeatable as a series.

## When to use

- Wordless Shorts (10–45 s) and longer action pieces (1–4 min) built on interface gags.
- Tech-channel intros, software tips with a character mascot, loopable social clips.
- Animation showcases where motion quality is the content.

## When not to use

- Speech and teaching are needed: `stickman-talking-host-style` or `stickman-minimal-style`.
- Story with dialogue jokes: `stickman-meme-shorts-style`.
- Realistic software walkthroughs (real UI recordings): `claude-code-mastery-playbook` or a screen-recording workflow.
- Pixel-art game-style action: `pixel-art-theater-style`.

## Inputs

| Input | Default |
|---|---|
| The gag chain (3–6 interface interactions) | select-drag-bin → escape → run → leap → close-button kick → shard throw at cursor |
| Format and length | 16:9 14 s sample; Shorts 9:16 up to 45 s |
| Desktop look | dusk wallpaper, dark taskbar, light window (Variation 1) |
| Hero design | orange faceless figure `#FF6A2B`, turquoise scarf `#10E6DC` |
| Audio | SFX only plus optional music bed; no voice |

Do not use real operating-system logos, icons, fonts or wallpapers; the desktop must be generic and original.

## Workflow

1. **Gates**: concept (gag chain) → beat sheet → style + animated sample (10–20 s) → first full piece → series production. No research or voice stages unless a narrated version is wanted (then `voiceover-direction`). Record approvals in `brief.md` `## Decisions`.
2. **Beat sheet.** Every gag follows *intent → obstacle → physical solution → consequence*. Write one line per beat with its time, the UI element involved, the figure's action, and the SFX. Escalate scale: a selection box → a window → the cursor itself.
3. **Blocking.** Place UI elements on the frame per aspect (16:9 window centred; 9:16 window in the middle third, taskbar at y 1790). Plan the figure's path on the UI surfaces it stands on (title bars, taskbar, icons). Mark contact frames (take-off, landing, impact).
4. **Physics plan.** Every ballistic move (jump, fall, kick-launch) uses real projectile maths with one gravity value for the whole piece (template: 2600 px/s² at 1080p). Debris is simulated at a fixed step (1/120 s) from the impact time, re-run every frame, so frames stay a pure function of time. Seed every random value.
5. **Build** from `templates/scene.html`; screenshot contact frames in both aspects; check that feet touch surfaces on landing frames and hands touch what they push.
6. **Sound** from `__scene.events` with `sound-design-mix`; review with `video-quality-review`; render with `video-assembly-render`.

## Style bible

**Palette (Dusk desktop)**

| Role | Hex |
|---|---|
| Wallpaper gradient | `#191732` → `#3E2C6E` → `#FF8A5B` |
| Mountain silhouettes | `#2A2050`, `#1E1840` |
| Taskbar | `#12111F` with slots `#2C2A44` |
| Window body / title bar | `#F8F5FF` / `#E4DEF5`, outline `#14121F` 4 px |
| Close button | `#FF5724` with white X |
| Selection | `#346CFA` dashed 3 px, fill α 0.12, white square handles |
| Hero body | `#FF6A2B`; scarf `#10E6DC` |
| Accent sparks | `#FFBD54` |

**Hero.** Faceless (`face: null`), filled head, thick limbs (line width 0.14 units) so it reads at small size; 70–82 px per rig unit. The scarf is the emotional signal: it trails opposite to velocity, with a sine flutter (18 rad/s), and flicks once when the figure settles. Poses are broad: panic arms up while dragged, crouch on landing (0.1–0.35 s recovery), wind-up before every throw or kick (anticipation ≥ 0.2 s), follow-through after.

**Cursor.** Large white arrow (2.1–2.3× system size) with dark outline; it behaves like a character: it approaches with ease-out, chases with a 0.45 s lag behind the figure, and gets hit (spins at 9 rad/s, shrinks to 45 %, falls ballistically).

**Physical comedy rules.**
- Anticipation → action → reaction for every hit (0.2 s / 0.05–0.1 s / 0.3–0.6 s).
- Impacts: 2-frame white flash core, coloured ring expanding at 500 px/s, 10 seeded spark lines, screen shake 6–16 px decaying over 0.25–0.5 s, spring camera punch-in of 4–6 %.
- Debris: shards from a jittered grid (6 × 5 in the template), each with velocity away from the impact point plus seeded spread, gravity, spin, bounce on the taskbar with restitution 0.32 and friction 0.7; shards shrink to 50 % over 0.8 s so the pile stays readable.
- Timing: no beat longer than 2.5 s without a new action; a held "beat" (figure looks at the camera or at the cursor) of 0.4–0.6 s before each escalation.

**Camera.** Mostly locked to the desktop (it is a screen). Use punch-ins and shake only on impacts; for long pieces, slow 3 % drifts toward the action.

**SFX palette.** Mouse click and drag scrape, tiny yelp (pitched-up foley, no words), glass/UI shatter (layer: glass + digital glitch), shard tinkles staggered 0.13 s, footsteps (tiny, fast), jump whoosh, landing taps/thuds scaled by fall height, bonk on the cursor, metal clank on the bin lid, hand dusting. Music optional: a short percussive loop at −14 dB that drops out on the biggest impact.

## Variations

1. **Dusk desktop** (default).
2. **Light mode**: wallpaper `#DCE7F5` → `#F6F8FB`, taskbar `#FFFFFF` with `#D5DCE6` border, window outline `#1C2430`, hero `#FF5724`, scarf `#0BB5AC`.
3. **Retro OS**: teal desktop `#2A8C8C`, grey bevelled windows `#C3C3C3` with 2 px white/dark bevels, title bar gradient `#0A2A8C` → `#3C6ED8`, pixel-snapped positions (round to 2 px).
4. **Terminal green**: black `#050805`, phosphor `#39FF6A` outlines only (no fills), scanlines α 0.06, hero is the only filled shape (`#FF6A2B`).
5. **Phone home screen** (9:16 native): app-icon grid (rounded squares, original colours), dock instead of taskbar, the "cursor" becomes a fingertip circle `rgba(255,255,255,.35)` that taps and swipes.

## The template

`templates/scene.html`: 14 s sample "Do not drag me to the bin". The cursor marquee-selects the figure sitting on a window title bar and drags it toward the recycle bin; the figure kicks the selection apart (dashed fragments burst), falls to the taskbar, runs, leaps onto the title bar, kicks the close button; the window shatters into 30 shards with seeded ballistics; the figure throws a shard at the cursor (bonk, cursor spins away), walks to the bin, hops onto it and sits, dusting its hands. 18 SFX events. See `references/stick-rig.md` and `references/action-physics.md`.

## Quality checklist

- [ ] Every landing frame: feet on the surface (± 2 px); every push/kick: foot or hand touches the target on the contact frame.
- [ ] Same gravity everywhere; jump arcs are parabolas, not eased tweens.
- [ ] Debris is deterministic: rendering the same `t` twice gives identical frames.
- [ ] Each gag reads without sound (watch muted once).
- [ ] No real OS logos, icons, fonts or wallpapers; window titles are generic.
- [ ] Both aspects: action stays inside safe areas; the taskbar does not hide the feet in 9:16.
- [ ] SFX events land on contact frames (± 1 frame).

## Common mistakes

- Tweened jumps (ease-in-out up and down): they float. Use projectile motion with one gravity.
- Random debris with `Math.random()`: renders differ and frames flicker. Seed everything; integrate from the impact time.
- No anticipation: hits without wind-up feel weightless.
- Tiny cursor: at phone size the cursor must be at least 40 px tall to act as a character.
- Overlong piles of debris covering the action: shrink, fade or sweep shards after 1–2 s.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Rendering slows late in the clip | Debris re-integration cost grows with time; cap simulation at 2.5 s after impact and freeze shards (they are resting by then). |
| Figure lands inside the taskbar | Landing `y` must equal the surface top; compute landing time from the projectile equation and clamp. |
| Scarf jitters | It reads velocity from `fig(t - 0.08)`; make sure `fig()` is continuous at beat boundaries (match end/start positions). |
| Shards tunnel through the floor | Reduce the step to 1/240 s or clamp `y` to the floor before reflecting velocity. |
| Portrait feels empty | Move the window to the middle third and raise the leap target; keep the bin near the bottom-right thumb zone. |

## Works with

- `walk-cycle-character-motion` (runs: `gait(phase, {run: 1, stride: 1.5})`, phase from distance), `character-design-consistency` (hero model sheet), `camera-direction-cinematics` (impact punch-ins).
- `sound-design-mix` (impact layering), `deterministic-canvas-engine`, `video-assembly-render`, `video-quality-review`, `youtube-publishing-kit`.
- `silent-slice-of-life-style` for wordless storytelling rhythm outside the desktop.
- Family: `stickman-minimal-style`, `whiteboard-sketch-style`, `stickman-talking-host-style`, `stickman-meme-shorts-style`, `stickman-survival-thriller-style`.

Example: `examples/spreadsheet-escape-beats.md`.
