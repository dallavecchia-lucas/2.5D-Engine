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
| `X` | flight assist — damps drift · `V` chase cam · `M` radar |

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

## Flying: a full 360° in every axis

The rig carries a full 3D body frame (`fwd` + `up`) rather than clamped euler
angles, so pitch and roll have no limits — hold the nose up and you come over the
top, inverted, and round again. All thrust is body-relative, so a loop stays
coherent. The crosshair is locked to the middle of the screen and the tools fire
along the nose, which is the same ray: the renderer follows the nose exactly, at
every attitude, so the reticle is honest everywhere.

### The vertical projection

The renderer pitches by a **true perspective vertical mapping**, not by shearing
the horizon:

```
row = BH/2 − H·(t·ch − sh)/(ch + t·sh)      (ch, sh) = cos, sin of the pitch
                                            t = rise over horizontal run
```

A shear is that formula with the denominator dropped. It keeps the offset but
loses the foreshortening, so pushed past ~50° it magnifies the ground into a thin
smeared annulus. That is why every engine of this kind caps its pitch — and the
cap is what broke looping, because a capped view can never reach the vertical.

The pitch is also carried round the **full circle** rather than folded into ±90°.
A nose that comes over the top can be written two ways — `(bearing, pitch)` or
`(bearing + 180°, 180° − pitch, roll + 180°)` — and the naive `atan2`
decomposition switches between them at the pole. Both describe the same attitude,
but they do not *render* the same, because a column of this raster is a fixed
azimuth: flipping the bearing negates the vertical axis and leaves the horizontal
one alone, so the picture comes back mirrored. So the decomposition picks whichever
branch keeps the bearing continuous, and the pitch is free to run to ±180°.
Measured over a lap around an asteroid with the nose held on its centre, the
worst frame-to-frame change is now 2× the median and falls on the fast near pass,
not at the half-moons.

### Two bands per column

The horizontal component of the ray at row `y` is `ch − k·sh`. Where that changes
sign the rays turn round and look **backward over the pole** — which is simply
true: at 70° down, the bottom of the screen really is behind you. So a column is
marched as up to two bands, one along the bearing and one against it. The
backward band numbers its rows from the bottom (`r = BH − y`), which restores the
"farther away means nearer the middle" ordering the span logic depends on, so it
is the *same* march code with the pixel stride flipped. Below ~63° of pitch the
split is off screen and there is only one band, at no extra cost.

Roll is exact — an image-plane rotation *is* camera roll.

One limit survives, and it is architectural: a column of this raster *is* an
azimuth, and azimuth is undefined at the pole. Billboards and meshes are projected
against the horizontal march axis, which collapses there, so anything within about
2° of the exact vertical at close range (a loose ore chunk directly beneath you at
90.0° of pitch) drops out until you are a couple of degrees off it. The height
field itself is unaffected — it is marched, not projected.

### The attitude ball

Out here the view is rock and stars with no horizon in it, so over the top of a
loop there is nothing in the picture to tell you which way up you are. The HUD
carries a gyro horizon under the radar, read from the **true body frame** in the
conventional decomposition — not the renderer's, which carries the nose past 90°
and calls the far side of a loop "bank zero". Pitch ladder, bank scale, a fixed
rig symbol and a heading readout. Like a real ADI it rolls through 180° over the
top of a loop and shows ground-over-sky when you are inverted.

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
  layers hashed in live. Elevation is baked per band per frame alongside the row
  tangents, so the stars hash against a sky direction rather than a raster row —
  they stay put in the sky instead of sliding with the view.
- The corner vignette is composited into the framebuffer. As a DOM layer with
  `mix-blend-mode: multiply` it forced a full-page composite every frame and cost
  half the framerate on its own.
- `fillTri` steps its edge functions incrementally instead of re-evaluating the
  barycentrics per pixel.

Runs at a locked 60 fps at 400×225 in headless Chromium software rendering.
