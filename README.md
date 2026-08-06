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
| `X` | flight assist — off gives free attitude, for loops · `V` chase cam · `M` radar |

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

Bank is measured **about the sight line, not about the nose**. Measuring it about
the nose is a gimbal lock: the level reference there is `f × ẑ`, which vanishes as
the nose approaches vertical, so the derived roll ran away exactly when you were
trying to look straight down — the view would start spinning instead of pitching.
The sight line's elevation is capped by the shear, so its reference never
degenerates. The bearing is likewise frozen inside a narrow cone about the
vertical, where `atan2` of a vanishing horizontal component swings 180° for a hair
of off-plane error.

Pitch authority also eases off near the vertical, and **flight assist** (`X`, on by
default) stops the nose 87° from level. Without that, holding "look down" tips you
over the top: the heading flips, the world turns over, and a steady look down is
impossible to settle on. Assist off restores the full 360° for loops.

The *renderer* pitches by shearing the horizon, which cannot express "looking
straight up". A shear is not a rotation: the further it is pushed the more the
world stretches. So the shear tracks the nose exactly up to a knee (~40°) and
then eases asymptotically onto a cap (~55°) — always moving, never wildly
warped, and never frozen the way a hard clamp left it.

The crosshair is **locked to the middle of the screen** and the tools fire along
the *sight line* rather than along the nose. Past the knee those diverge, and
letting the tools follow the nose would force the crosshair to slide off centre
to stay honest — which is worse: a reticle that detaches mid-loop. This way the
reticle never moves and you always hit what is under it. The cost is that you
cannot aim steeper than the cap, which is fine, because past the cap the target
is off screen anyway.

Roll is exact — an image-plane rotation *is* camera roll — so the world genuinely
turns over at the top of a loop even though the pitch is an approximation.

### The attitude ball

Because the horizon shear saturates, the view stops being a reliable orientation
cue exactly when you need one — inverted, over the top of a loop. So the HUD
carries a gyro horizon under the radar, read from the **true body frame** rather
than from the rendered view: pitch ladder, bank scale, a fixed rig symbol and a
heading readout. Like a real ADI it rolls through 180° over the top of a loop and
shows ground-over-sky when you are inverted.

### Rolling without zooming

Rotating a 16:9 framebuffer inside a 16:9 window leaves empty corners, and the
obvious fix — scale up until it covers — ballooned the picture to **2×** and back
twice per barrel roll. Instead the raster itself is grown to the bounding box of
the *display rect rotated by −roll* (400×225 at level, 442×442 at 45°, 226×400 on
its side), and the blit draws it rotated at 1:1 with no scaling at all.

That would cost 2.3× the pixels at 45°, so the march also computes, per column,
which rows of the raster actually land on screen and paints only that band. The
painted area then equals the display area — **90,000 pixels at every roll angle**.
A barrel roll costs nothing and distorts nothing.

## On a phone: the OB-2 handheld

Touch devices get a different presentation entirely. The page becomes a **retro
handheld console** — a gunmetal mining-rig case with hazard striping, vent
slots, a speaker grille, corner screws and a warning plate — and the game plays
on a recessed screen inset into it. Controls are real hardware on the case, not
a HUD floating over the picture:

| | |
|---|---|
| D-pad | fly the nose (pitch · yaw) |
| `A` | mine — fire the selected tool |
| `B` | thrust |
| `X` `Y` | up · down thrusters |
| `L` `R` | roll left · right |
| `TURBO` | boost · `TOOL` cycles drill/laser/bomb · `DOCK` at the refinery |
| `VIEW` `MAP` | slide switches for the chase cam and the radar |

Portrait sizes the case to its own hardware and sits it at the **bottom** of the
viewport so the deck stays in thumb reach, with dark room above the device.
Landscape rebuilds it as a grid: screen in the middle, D-pad and face buttons
flanking it, shoulders at the top corners.

Every pad control writes into the same key map the keyboard uses, so the
simulation has exactly one input path — the deck is a virtual keyboard bolted to
the case. Desktop is untouched: the case containers are `display:contents` and
every piece of chrome is `display:none`, so `#frame` stays exactly where it was.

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
