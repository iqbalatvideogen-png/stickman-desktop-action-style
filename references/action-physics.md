# Action physics for deterministic desktop scenes

All motion is a pure function of `t`. Nothing is stored between frames; anything that needs simulation is re-simulated from its start time on every frame.

## Projectile moves (jumps, falls, launches)

```js
const G = 2600;                       // px/s² at 1080p; keep ONE value per piece
function ballistic(p0, v0, dt, floorY) {
  // time to reach the floor: solve p0.y + v0.y t + ½ G t² = floorY
  const tl = (v0[1] + Math.sqrt(v0[1] ** 2 + 2 * G * (floorY - p0[1]))) / G;
  if (dt >= tl) return [p0[0] + v0[0] * tl, floorY, tl];      // landed
  return [p0[0] + v0[0] * dt, p0[1] + v0[1] * dt + .5 * G * dt * dt, null];
}
```

To jump from A to B in a chosen time T: `v = [(B.x - A.x) / T, (B.y - A.y - ½ G T²) / T]`. Choose T from the height you want: apex height h above A needs `v.y = -sqrt(2 G h)`. Typical leaps: 0.6–0.9 s.

Landing: switch to a crouch pose for 0.1 s, then blend to stand over 0.25 s. Fire a landing SFX at the landing time returned by `ballistic`.

## Debris (shards, fragments)

1. Precompute shards once (outside `renderAt`) from a jittered grid with a seeded PRNG: polygon, centre, initial velocity (away from impact + seeded spread), spin, delay (distance from impact ÷ 4000 px/s, so the break propagates).
2. Per frame, for each shard, integrate from impact time to `t` at a fixed step:

```js
for (let k = 0; k < T / dt; k++) {
  vy += G * dt; x += vx * dt; y += vy * dt; a += w * dt;
  if (y > floor) { y = floor; if (Math.abs(vy) > 120) { vy = -vy * .32; vx *= .7; w *= .6; } else { vy = 0; vx *= .9; w *= .8; } }
}
```

3. Cap T (2.5 s) — shards are at rest by then — so late frames do not cost more.
4. Shrink shards to 50 % over 0.8 s after impact so the pile stays readable and does not hide the hero.

Cost: 30 shards × 300 steps = 9 000 updates per frame: negligible.

## Impacts

| Layer | Spec |
|---|---|
| Flash core | white disc, radius 46 → 6 px over 0.45 s, alpha 1 → 0 |
| Ring | stroke in the impact colour, radius 30 + 500·dt px |
| Sparks | 10 seeded lines, speed 500–1200 px/s, gravity applied, 18 px long |
| Shake | amplitude 6–16 px, linear decay over 0.25–0.5 s, seeded per frame |
| Camera punch | zoom 1 + 0.06·e^(−6·dt) |

## Secondary motion: the scarf

Sample the hero position 0.08 s earlier to get velocity. Scarf direction = `atan2(-vy - 120, -vx - 60·dir)` (trails behind, slight droop), two segments of 0.45 and 0.5 units with a sine flutter whose amplitude is 0.35 rad. When the figure stops, the flutter decays and the scarf hangs, then flicks once.

## Cursor as a character

- Approach: ease-out over 0.7 s from off-screen.
- Selecting: marquee from press point to release point with `E.io` over 0.5 s; then 8 handles.
- Dragging: the cursor owns the selection; the selection owns the figure (one offset applied to both).
- Chasing: follow the figure with a time lag (`fig(t − 0.45)`), offset up-right so it stays visible.
- Hit: spin 9 rad/s, scale to 45 % over 0.8 s, ballistic fall.

## Contact checklist per gag

1. Wind-up frame: weight shifts back, arm/leg cocked (≥ 0.2 s before contact).
2. Contact frame: foot/hand exactly on the target point; SFX here.
3. Follow-through: limb continues 20–30 % past the contact point.
4. Reaction: target moves on the frame after contact, never before.
