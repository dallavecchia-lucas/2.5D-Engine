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
| `Q` `E` | roll — no stops, roll all the way round · `R` levels out |
| `LMB` or `F` | fire the selected tool |
| `1` `2` `3` / wheel / `RMB` | drill · laser · bomb |
| `T` | dock at the refinery (when in range) |
| `X` | inertial dampeners · `V` chase cam · `M` radar |

## The rock model

The engine is unchanged in spirit — every map cell still has a floor `F` and a
ceiling `C`, and per screen column it marches the grid near→far painting floors,
ceilings and riser walls. What is new is that a cell is now a **slab of rock
between two surfaces**, `RB` (rock bottom) and `RT` (rock top), with at most one
carved-out void inside it:

```
rock:  [RB, F)  ∪  (C, RT]      void:  [F, C]  ∪  everything outside [RB, RT]
```

`C = SKY` means the carved void reaches the top, so the column reads as a plain
rock face or as a pit you blew into it. `C < SKY` means the void is a **roofed
tunnel** with rock still sitting over it. Those two extra arrays are what let you
fly *over* a rock, *under* it, and also bore *through* it.

`RB` is what makes an asteroid a **closed body** rather than an infinite tower:
both surfaces bulge from the middle and meet at the rim, so the mass tapers to
nothing instead of running on downward into the dark. Because height change per
cell has to stay well under a cell width — or every cell becomes its own riser
and the rock reads as a stack of cubes — the bodies come out as flattened
potatoes, which is what most real belt objects look like anyway.

Roofed cells render as their tunnel only while the ray is already inside the
rock (tracked per column as the march steps). Seen from outside they render as
solid stone with the tunnel void punched into the face as a dark **cave mouth** —
which is exactly what a mine entrance looks like from a hundred metres out.

### Splitting the column's open span

A floating slab has open space above it *and* below it, so painting its side
splits the column's single open span in two — something the classic march cannot
carry. When that happens the column keeps one span and **defers the other as a
job**, re-entering the same DDA position with the opposite reading of the cell:
its top surface is ground, or its underside is a ceiling. Two jobs cover the
ordinary "rock against stars" view; a small budget caps runaway splits, and any
span that cannot be deferred falls back to sky. This is the one place the
renderer grew past the original single-open-band invariant, and it is what makes
a rock read as a body you can circle rather than a cliff face.

Mining is `carveColumn()`: it merges a new cut with whatever void is already in
the column, and if the cut reaches `RT` the roof breaks and the column opens to
space. Drill a shallow seam and you get an open trench; go deep and you get a
gallery you can fly down.

## Flying: a real attitude, a sheared view

The rig carries a full 3D body frame (`fwd` + `up`) rather than clamped euler
angles, so pitch and roll have no limits — hold the nose up and you come over the
top, inverted, and round again. All thrust is body-relative, so a loop stays
coherent.

The *renderer* pitches by shearing the horizon, which cannot express "looking
straight up", so the shear **saturates** at a fixed slope while the true nose
direction keeps going; past the stop the reticle slides off centre to where the
rig is actually aimed, with an edge marker. Roll is exact — an image-plane
rotation *is* camera roll — so the world genuinely turns over at the top of a
loop even though the pitch is an approximation.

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
- There is no ground plane. Open space has no floor at all, so looking down gets
  you stars rather than a dust sheet.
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
