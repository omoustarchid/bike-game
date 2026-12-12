# Assets and licences

Status: **the realism page (`real.html`) now ships two third-party assets**: the tevy.dev
mountain bicycle LOD1 and one tevy.dev sky panorama, both fetched 2026-12-12. The default page
(`index.html`) still carries no third-party asset at all: on that page everything visible is
generated at runtime (geometry, textures drawn on a canvas, the sky shader). The entries below
record what was fetched, from where and under which licence line, plus the assets still planned.

Rule for this project: every asset gets a row here with its URL, the date it was fetched, the
licence line as published, and a copy of the licence text in `docs/licenses/`. A CC0 claim from a
vendor is recorded as a vendor claim, not as fact.

## Planned: bike

- tevy.dev mountain bicycle, full-suspension 29er. https://tevy.dev/models/mountain-bicycle
- Pinned files: `/models/mountain-bicycle/v1/lod0.glb` (63,900 tris, 3.4 MB),
  `lod1.glb` (22,052 tris, 1.5 MB), `lod2.glb` (12,576 tris, 285 KB)
- Separate nodes for wheel_F, wheel_R, cranks, handlebar, pedals: rotate, no rigging needed.
- Needs KTX2Loader (basis transcoder) + MeshoptDecoder; 25 primitives must be merged by material
  at build time or the bike alone eats the draw-call budget.
- Licence as published: CC0 (vendor claim, unverified; site first seen October 2026, single author).
  Evidence: `docs/licenses/tevy-bike.txt`
- **Fetched 2026-12-12** from `https://tevy.dev/models/mountain-bicycle/v1/lod1.glb`
  (1,556,680 bytes, 22,052 tris, verified from the GLB itself). Ships KTX2 textures,
  EXT_meshopt_compression and KHR_mesh_quantization.
- Build-time conversion (`bake/bike.js` run in headless Chrome, then `src/gen-assets.mjs`):
  textures decoded to JPEG (colour 1024x1024 q0.86 299 KB, normal 512 q0.9 79 KB,
  ORM 512 q0.85 68 KB); geometry flattened to world space, split into frame / wheel_F / wheel_R,
  merged per material class, quantised to Int16 positions + Int8 normals + Uint8 colours;
  793 KB of base64 in the page, 6 draw calls for the whole bike, no runtime transcoder.
  Raw conversion inputs are kept in `/downloads/assets/` (lod1.glb, *.ktx2, bike.json, *.jpg).

## Planned: materials (seamless PBR, 2K KTX2, sized in real metres)

- https://tevy.dev/materials - Forest Gravel Road (4 m), Spruce Forest Floor (2 m),
  Granite Rock Face (2 m), Gravel Shoulder (2 m)
- Licence as published: CC0 (vendor claim). Evidence: `docs/licenses/tevy-materials.txt`
- Fetched: not yet. Plan: three sets, not ten.

## Planned: sky

- https://tevy.dev/skies - fifteen 2K HDR panoramas, 40-234 KB each. One set as
  `scene.environment` and `scene.background`.
- Licence as published: CC0 (vendor claim). Evidence: `docs/licenses/tevy-skies.txt`
- **Fetched 2026-12-12**: `https://tevy.dev/skies/snowy-overcast/v1/2k.jpg` (59,699 bytes).
  Used as `scene.environment` through PMREM on the realism page. Note: the published files are
  equirectangular **JPEG**, not HDR - the brief said HDR. Its lower half is ground, so it is used
  as environment only; the gradient shader sky stays the background or a dark band appears
  wherever the terrain mesh ends.

## Planned: trees

- https://tevy.dev/models/norway-spruce - 41,432 tris. Not instanceable at that count:
  LOD2 inside 30 m, crossed billboards from a baked impostor atlas beyond, one instanced draw call.
- Licence as published: CC0 (vendor claim). Evidence: `docs/licenses/tevy-spruce.txt`
- Fetched: not yet. The build currently uses a painted spruce billboard drawn on a canvas.

## Planned: rocks

- https://tevy.dev/models/granite-boulder - 8,500 tris, instance 50-100 at LOD1.
- Licence as published: CC0 (vendor claim). Evidence: `docs/licenses/tevy-boulder.txt`
- Fetched: not yet.

## Planned: surfaces and vegetation detail

- Quixel Megascans, free on Fab under the Fab Standard License: commercial use, any engine,
  no credit required, resale of the assets themselves not allowed.
  https://quixel.com/news/update-megascans-are-going-free-again and https://www.fab.com/eula
  Evidence: `docs/licenses/quixel-free.txt`, `docs/licenses/fab-eula.txt`
- Fetched: not yet.

## Planned: rider animation

- Mixamo, Adobe terms: royalty-free, commercial use including games. No mountain-bike animation
  exists there, so the pedal cycle, the pump and the crash need hand animation.
  Evidence: `docs/licenses/mixamo-faq.txt`
- Fetched: not yet.

## In this build

- three.js r181, MIT. Copyright (c) 2010-2025 three.js authors.
  https://github.com/mrdoob/three.js/blob/dev/LICENSE
- All geometry, textures, sky and terrain: generated at runtime by this project's own code.
- No code or art from shoshone-shredder (MIT) or downhill-mayhem (Apache-2.0) is included yet.
  If any is taken, their notices plus a note listing modified files must be added here.

## Rider candidates checked 2026-12-12 (none shipped yet)

Four candidates, each checked against: reads as a real person, rigged with named bones, decimatable
to 8-12k tris and packable to ~500 KB, licence verifiable from the source page.

1. **Innerscene "Human base mesh with editable 53-bone rig"** - https://www.innerscene.com/tools/library/3d-parts/human-base-mesh-with-editable-53-bone-rig-8e7c8ab1
   CC0 (stated on the page), GLB 4,994,820 bytes downloaded for inspection 2026-12-12.
   Verified from the file: 53 joints named Root, pelvis, spine_01..03, clavicle/upperarm/lowerarm/
   hand per side, thigh/calf/foot/ball, neck_01, head; 107,024 tris; 1 material; **no textures**.
   `gltf-transform simplify --ratio 0.09` gives 14,298 tris in 0.8 s with JOINTS_0/WEIGHTS_0 intact.
   Clears rig, licence and budget. Fails "real person" only because it is an unclothed grey body.
2. **Mint "Realistic Human"** - https://mint.gg/free-3d-models/realistic-human - CC0 1.0, 19,602
   tris, 1.3 MB, textured, realistic with shirt and trousers. **Static: no skeleton, no skin
   weights** (their own FAQ). Needs a Blender rigging step.
3. **Schmoove anatomical.glb** (ronakpai.com) - MakeHuman hm08 body, rig and weights, CC0 chain
   documented in its ATTRIBUTION.md. 20,290 tris, 19-bone skin. Body-only mannequin, 19 bones.
4. **Innerscene "Runner character in hoodie"** - CC0 and rigged, but its own description calls it a
   "stylised runner character". Excluded: the user has rejected stylised twice.

Not usable: Mixamo. It needs an Adobe account, and the vault's only Adobe identity has no account
("We don't have an account with this email address"). The vault entry should be treated as dead.
