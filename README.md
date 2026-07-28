# OREBELT — Deep Core Mining

A single-file, dependency-free space mining game (`index.html`) built on the
Vanishing Point height-field raycast engine. You fly a one-seat mining rig
through an asteroid belt, cut your way into the rock, and haul what you find
back to the refinery. Open it in any browser — no build step.

**Controls**

| | |
|---|---|
| `W` `A` `S` `D` | thrust — forward goes where you are looking |
| `Space` / `C` | up · down thrusters |
| `Shift` | boost |
| Mouse or `←→↑↓` | fly |
| `Q` `E` | roll · `R` levels out |
| `LMB` or `F` | fire the selected tool |
| `1` `2` `3` / wheel / `RMB` | drill · laser · bomb |
| `T` | dock at the refinery (when in range) |
| `X` | inertial dampeners · `V` chase cam · `M` radar |

## The rock model

The engine is unchanged in spirit — every map cell still has a floor `F` and a
ceiling `C`, and per screen column it marches the grid near→far painting floors,
ceilings and riser walls. What is new is that a cell is now a **column of solid
rock capped at `RT`** (the rock top) with at most one carved-out void inside it:

```
rock:  (-inf, F)  ∪  (C, RT]          void:  [F, C]  ∪  (RT, +inf)
```

`C = SKY` means the void reaches open space, so the column reads as a plain rock
face or as a pit you blew into it. `C < SKY` means the void is a **roofed
tunnel** with rock still sitting over it. That one extra array is what lets you
fly *over* a rock and also bore *through* it.

Roofed cells render as their tunnel only while the ray is already inside the
rock (tracked per column as the march steps). Seen from outside they render as
solid stone with the tunnel void punched into the face as a dark **cave mouth** —
which is exactly what a mine entrance looks like from a hundred metres out. This
keeps the single-open-band invariant the column march depends on, so there are no
holes in the sky above a tunnel and no seeing through a mountain.

Mining is `carveColumn()`: it merges a new cut with whatever void is already in
the column, and if the cut reaches `RT` the roof breaks and the column opens to
space. Drill a shallow seam and you get an open trench; go deep and you get a
gallery you can fly down.

## Tools

- **Drill** — short range, bites a ball of rock at a time, full ore recovery.
  The rig is speed-clamped while the head is engaged, so you burrow rather than
  ram. This is how you make a tunnel you can fly through.
- **Laser** — ranged, melts a narrower bore much faster, but burns off part of
  the yield and builds heat against a capacitor.
- **Bombs** — arc out, stick, and blow a crater. Best for opening a face fast or
  cracking a chamber; the blast will hurt you if you are still inside it.

Ore richness rises with depth below the surface, and each asteroid carries a
poor body seam plus a rich core seam, so the payoff really is deep inside. Ore
shows in the rock as glowing veins in the wall texture — if you can see colour in
the stone ahead, cut there.

## World

15 procedurally placed asteroid masses (S/C/M type, different hardness), each
pre-bored with 1–3 wandering tunnels ending in a chamber salted with the good
stuff; plus drifting polygon-mesh boulders that are true floaters, an orbital
refinery to dock at, five ores from Ferrite up to Kyberite, a cargo hold, hull,
fuel, contracts, and six upgrade tracks.

## Rendering notes

The original engine's primitives are all still here — `box`, `sphere`, `blob`,
`lathe`, `cylinder`, `dome`, `merge`, and the `orient()` / `orientRadial()`
winding helpers — and the ship, the refinery and the floaters are built from
them. Changes worth knowing about:

- Solid cells no longer terminate the ray. They are just ground at height `RT`,
  so the march behaves like a proper voxel landscape and you can see the belt
  laid out below you from altitude.
- Rock faces are lit from the sun direction using the step normal, on top of the
  precomputed ray-traced shadow map (re-baked lazily as you reshape the terrain).
- Fog and the sky are table-driven. Both were per-pixel `Math.exp`/`Math.pow`
  before; the sky is now a baked azimuth × elevation panorama with the star
  layers hashed in live.
- The corner vignette is composited into the framebuffer. As a DOM layer with
  `mix-blend-mode: multiply` it forced a full-page composite every frame and cost
  half the framerate on its own.
- `fillTri` steps its edge functions incrementally instead of re-evaluating the
  barycentrics per pixel.

Runs at a locked 60 fps at 400×225 in headless Chromium software rendering.
