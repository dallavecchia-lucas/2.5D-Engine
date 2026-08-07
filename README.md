# Vanishing Point — Height-Field Raycast Engine

A single-file, dependency-free 2.5D engine (`index.html`). Every map cell has a
floor height **F** and a ceiling height **C** (`SKY` = open air). Walls, stairs,
ramps, columns and sunken floors are all just floor-height steps. Per screen
column the engine marches the grid near→far, casting each cell's floor and
ceiling (Mode-7), drawing textured riser walls where the floor rises, then
Z-buffered billboard sprites, depth-sorted 3D polygon meshes, and depth fog.
Open it in any browser — no build step.

**Controls:** `WASD` move · `Space` jump · `←/→` turn · `↑/↓` or mouse look ·
`Q/E` roll · `R` reset · `Shift` run · `M` map · `V` 1st/3rd-person.

## Projection — one focal length, square pixels

Everything the engine draws (floors, ceilings, riser walls, billboards, polygon
meshes) is projected with a **single focal length in pixels**, `engine.focal`.
Author the **vertical** field of view; the horizontal ray-fan half-width follows
from the aspect ratio:

```
focal = (RES_H/2) / tan(vfov/2)     // px per world unit at depth 1
T     = (RES_W/2) / focal           // ray-fan half-width → hfov = 2·atan(T)
screenX = W/2 + right * focal/depth
screenY = horizon - (z - eyeZ) * focal/depth
```

`index2.html` (OREBELT — the 6DOF variant of this engine) goes further, because
a raycaster column is a fixed azimuth and a pitched pinhole's column is not: it
marches a PANORAMA in angles and resamples the picture out of it, which is a true
pinhole at any attitude. See the projection note at the top of that file.

Using a different scale per axis is what makes a scene look squashed: the
horizontal scale used to come from the fov (`(W/2)/tan(fov/2)` = 346 px) while
the vertical one was hardcoded to the buffer height (`H` = 225 px), so every
world unit rendered 1.54× wider than it was tall. Keep both axes on `focal` and
a 1×1×1 cube measures the same in x and y at any resolution. The display frame
takes its `aspect-ratio` from `RES_W`/`RES_H` at boot for the same reason — the
canvas is never scaled unevenly into a mismatched box.

## The asset gallery

The gallery room holds hand-built polygon assets. Historically every asset was
made of **axis-aligned boxes** (`assetStatue`, `assetCar`, `assetTable`) — which
is why the originals read as blocky. Assets are plain functions that return a
merged mesh `{verts, faces}`; each face is `{ i:[vertexIndices…], c:[r,g,b] }`
and must wind so its normal points **outward** (the renderer back-face culls).

### Organic primitives

To get curves and higher poly counts, the engine now ships a small library of
curved primitives that live right next to `box()` and return the same `{v, f}`
shape, so they drop straight into `merge()`:

| Primitive | Makes |
|-----------|-------|
| `sphere(cx,cy,cz, rx,ry,rz, seg,rings, col,jit)` | spheres & ellipsoids |
| `blob(cx,cy,cz, r, seg,rings, col, amp,jit)` | noise-warped rocks / leafy canopies |
| `lathe(cx,cy,cz, profile, seg, col, opt)` | any surface of revolution (vases, domes, basins) |
| `cylinder(cx,cy,cz, rBot,rTop, h, seg, col, opt)` | tubes, cones, barrels (`bulge`) |
| `dome(cx,cy,cz, r, height, seg,rings, col, opt)` | hemispheres / rounded caps |

Two helpers keep the winding correct automatically so you never hand-order
vertices: `orient()` (star-convex shapes — spheres, blobs) and `orientRadial()`
(surfaces of revolution). `jitCol()` adds a faint per-face colour jitter so a
curved surface reads as many facets instead of one flat sheet, and
`flattenBase(mesh, z)` clamps geometry to a flat base so an asset rests cleanly
on the floor.

### Organic assets

Built from the primitives above and placed in the gallery beside the blocky
trio (and, at larger scale, out in the open-air courtyard):

- `assetBoulder` — a mossy rock cluster (blobs)
- `assetTree` — tapered trunk + leaf-blob canopy
- `assetShrub` — a huddle of leaf blobs
- `assetAmphora` — a lathe-turned Greek vessel with curved handles
- `assetMushroom` — cream stem + domed red cap with pale spots
- `assetFountain` — two lathe basins on a turned pedestal, capped with an orb

### Adding your own

```js
function assetThing(){
  return flattenBase(merge([
    lathe(0,0,0, [[0.3,0],[0.4,0.4],[0.1,0.8]], 16, [180,120,80], {capBottom:true}),
    sphere(0,0,0.9, 0.2,0.2,0.2, 12,8, [90,160,200], 0.05),
  ]), 0);
}
// place it so its base (local z≈0) sits on the target floor:
meshes.push(makeMesh(assetThing, { pos:[22, 8, 1.70], scale:1.0 }));
```
