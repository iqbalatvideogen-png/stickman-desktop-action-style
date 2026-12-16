# Worked example: "Spreadsheet escape" (30 s, 9:16 beat sheet)

Hypothetical wordless short. The spreadsheet is a generic grid drawn in the scene (no real product UI).

## Beat sheet

| t (s) | UI element | Figure action | Cursor action | SFX |
|---|---|---|---|---|
| 0.0–1.5 | grid window, cell C4 selected | sits inside cell C4 like a box, scarf hanging | cursor glides in | room tone, click |
| 1.5–3.0 | cell C4 | squished as the user types "123" into the cell (digits push it sideways) | typing | key ticks, squeak |
| 3.0–4.2 | cell border | pushes the cell border outward (IK hands on the line), column widens | cursor tries to drag the border back | stretch creak |
| 4.2–5.0 | column header | border snaps back; figure catapults up (ballistic, apex 300 px) | — | twang, whoosh |
| 5.0–6.0 | header row | lands on the header row, crouch → stand; looks at cursor 0.5 s | stops | landing tap |
| 6.0–8.5 | header row | runs along the headers (gait run, stride 1.5); letters A, B, C bounce under each step | chases with 0.45 s lag | tiny footsteps, boing per letter |
| 8.5–9.3 | scroll bar | leaps onto the vertical scroll thumb | — | whoosh |
| 9.3–11.0 | scroll bar | rides the thumb down as the cursor scrolls; rows blur past | scroll drag | ratchet clicks |
| 11.0–12.2 | "#DIV/0!" cell | lands next to an error cell, kicks it; it shatters into seeded characters (letters as debris) | — | glitch crack, tinkles |
| 12.2–14.0 | debris | picks up a "#", throws it at the cursor | cursor hit, spins away | throw swish, bonk |
| 14.0–16.0 | sheet tab bar | walks to the tab bar, sits on "Sheet2", scarf flick | — | sit, cloth flick |

Escalation: cell → column → scroll → error cell → cursor. Longest beat without a new action: 2.5 s (6.0–8.5), acceptable because the run itself changes picture continuously.

## Physics plan

- Gravity 2600 px/s² for the catapult, the leap and the debris.
- Catapult: from (540, 1100) with `v = [180, -1250]` → apex ≈ 300 px above, landing on the header row at y 560 after ≈ 0.78 s (solve with `ballistic`).
- Error-cell debris: 14 glyph fragments ("#", "D", "I", "V", "/", "0", "!") from the cell centre, delays by distance, restitution 0.3.

## Variation

Light mode palette, with the error cell in `#E5484D` and the hero `#FF5724` so the two warm colours meet only at the kick.
