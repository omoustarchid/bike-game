# Rider: rigged human, posed by IK

Decided by main: a real rigged human beats a well-animated block figure, because the real bike
now gives the eye a reference for how wrong the placeholder is. Do not chase a mountain-bike
animation - none exists that fits - pose a neutral rig ourselves.

## Source

Mixamo (mixamo.com), which signs in with an Adobe ID. A candidate account already exists in the
vault: **"Adobe Podcast (agent)"**, kind login, `is_agent_entry: true`, limited to `adobe.com`
(so the vault will ask before filling on mixamo.com). If Adobe rejects that account, stop and ask
main for a user-approved one; do not create accounts.

Download settings that keep the file small:
- Format: glTF Binary (.glb), not FBX.
- One character, one short clip (an idle or "riding"-ish loop is enough; the clip is only a
  source of bone rest pose - the pose is driven by IK at runtime).
- 30 fps, keyframe reduction on, skin weights on.

If Mixamo is not reachable, the fallback order is: (1) ask main, (2) three.js examples'
Soldier.glb (MIT, 2.16 MB, full humanoid rig, but a soldier with a rifle and needs a heavy
decimate), (3) CC0 packs from Quaternius/Kenney, which are stylised and were rejected twice by
the user on looks - so only as a last resort and flagged as such.

## Build step (Node, same pattern as the bike)

`bake/rider.js` + `src/gen-assets.mjs`:
- strip every animation except one (or all of them: the runtime pose is procedural)
- decimate to ~8-12k tris (gltf-transform `simplify`, keeps skin weights)
- textures to 512 JPEG, or drop them and use two solid materials (skin, kit) if that is smaller
- quantise positions/normals, emit the same packed format the bike uses
- budget: <= 500 KB of base64, so real.html stays under ~2.5 MB (hard ceiling 3 MB)

## Runtime

- `SkinnedMesh` in the existing `bike` group, scaled so the rider's hip height matches the saddle
  (saddle top measured at 0.65 m above the chassis origin on the real bike).
- Pose every frame with analytic two-bone IK (law of cosines), no animation mixer:
  - hands -> bar grips (bar at ~0.48 m up, ~0.67 m forward in chassis space)
  - feet -> pedal positions, cranks turning with speed
  - spine/head: forward lean that follows pitch and speed
- Clamp joint angles so the pose stays plausible when the bike is airborne or landing.

## Acceptance

Screenshot of real.html at the same corner as real-bike3.png with hands on the bars and feet on
the pedals, plus the file size, before it goes in front of the user.

## Status: build step is done, only the download is missing

Written and working (2026-12-12):

- `bake/rider.js` + `bake/run-rider.mjs` - packer. Loads any rigged GLB in headless Chrome, reads
  the skeleton from the bind pose, and emits one JSON with: 49 bones as `{name, parent, pos, quat,
  scale, inv}`, and per skinned mesh the packed geometry (Int16 positions + scale/offset, Int8
  normals, Uint16 uv, Uint16 skinIndex, Uint8 skinWeight, Uint16 indices).
- `src/rider-ik.js` - the pose rig. Analytic two-bone IK with a pole vector and reach clamping,
  plus `RIDER_TARGETS` (saddle 0.65 m up, bar grips 0.48 up / 0.67 forward, bottom bracket 0.19 up,
  0.17 m cranks) and `pedalPosition(angle, side)`.
- `test/ik.test.mjs` - `node test/ik.test.mjs`. 2,000 random reachable targets: worst joint error
  6.4e-13 m. Unreachable target clamps instead of stretching. Pedals stay on the crank circle and
  180 degrees apart. All green.

Proof the pipeline runs, on a fixture (three.js Soldier.glb, MIT - **test fixture only, never
shipped**, it is a soldier with a rifle): simplified to 5,596 tris, packed to 203,445 bytes with a
49-bone Mixamo skeleton (`mixamorigHips`, `Spine`, `LeftArm`, `LeftForeArm`, `LeftHand`, ...), model
in centimetres so the runtime scale is 0.01. That is the size the real download will land at, and it
confirms Mixamo's bone naming is what the IK targets assume.

Still to do when the browser is free: download the character, run `bake/run-rider.mjs`, add the
result to `src/gen-assets.mjs`, and wire `mountRider`/`poseRider` into main.js (bones by name, then
IK hands to bar grips and feet to pedals every frame). Then the screenshot.

## Character Guy (OpenGameArt, CC0) - state at the end of the 2026-12-12 pass

Source: https://opengameart.org/content/character-guy-rigged (EmoPreben, CC0, file hosted on the
page). Clothed realistic-leaning man, ShapeLab sculpt + Substance Painter, autorigged with the
standard Mixamo skeleton (52 bones, mixamorig* names). FBX 3.8 MB + diffuse/normal/metallic PNGs.

Chain that works, no Blender: `bake/fbx2glb.js` (FBXLoader -> GLTFExporter, textures stripped) ->
`gltf-transform simplify --ratio 0.22` (47,786 -> 10,512 tris, weights intact) ->
`bake/run-rider.mjs` (packs bones + skinned geometry, 371 KB) -> `src/rider-real.js` builds it ->
`poseRider` IK. Diffuse repacked as a 1024 WebP, 113 KB.

Fixed this pass:
- the skeleton's joint order does not start at the root (a Mixamo rig lists a finger first), so
  attaching `bones[0]` to the mesh left the spine detached from the scene graph. Attach every
  bone whose parent index is -1 instead.
- FBX carries a unit scale on an armature node above the bones; the packer now normalises the
  skeleton into the mesh's space (`M^-1 * boneWorld`, inverse binds recomputed from that).
- translate the rig by moving a wrapper group in chassis space, not by setting the root bone's
  local position: that keeps every IK target in metres whatever the rig's units are.
- bind with an identity bind matrix; reusing the source bind matrix double-applies the offset.

Verified offline (bake/posetest.html): pelvis lands exactly on the saddle (0, 0.665, -0.26), both
feet on the pedals to 0.000 m, hands 0.05 m and 0.13 m from the grips at lean 1.05 rad.

Still broken: the mesh deforms badly (crumpled torso, noisy per-vertex colour regions) both at
full resolution and after decimation, so decimation is not the cause. Next suspect is the weight
path: FBX -> GLTFExporter -> packer (4-influence handling, or the exporter's skin output). Check
by packing the FBX with a known-good tool (gltf-transform cannot read FBX; Blender is not
available) or by comparing a single vertex's weights before and after the round trip.

## Diagnosis (2026-12-12, the "which side is it" test)

The question was: is the exported GLB already broken, or is my packer breaking it?

Answer: neither. Both are clean, and the fault is in my IK pose code.

1. `man.glb` (what GLTFExporter writes, before my packer) loaded straight into three with
   GLTFLoader and given crude raw bone rotations (arm and leg bent by 0.9 rad) deforms correctly:
   smooth arm and leg, no crumpling. Render: glb-posed.png. Note the file is in centimetres
   (250 units tall), so any camera has to fit its near/far planes to the model, which is what made
   the first attempt render an empty frame.
2. The packed rig (`rider-guy.json`) built by `src/rider-real.js` and given the *same* raw bone
   rotations also deforms correctly: blue jersey, black shorts, skin, white shoes, dark gloves all
   in the right places. Render: pack-rawpose.png. So the packer, the skeleton rebuild, the
   normalisation, the root-bone attachment and the skinning are all correct.

What is broken is `poseRider`/`aim()`. `aim()` rotates a bone so its bone->child vector points at a
target using `setFromUnitVectors`, which chooses the minimal rotation and leaves the twist free.
Applied down a chain (spine, then arm, then forearm), the accumulated roll twists the limb and the
mesh crumples. Next fix: constrain the swing, e.g. build the target rotation from the bone's rest
orientation plus a swing-only rotation about the axis perpendicular to the bone, keeping the roll
from the rest pose, or decompose into swing/twist and clamp the twist.

Everything else is ready: 10,512 tris, 371 KB packed, 52 Mixamo-named bones, pelvis on the saddle,
feet on the pedals to 0.000 m, hands 0.05/0.13 m from the grips.

## Attempt 2 (swing/twist fix): did not land, stop here

Tried two ways to replace aim():
1. Keep aim() for the limbs, pose the spine with small euler angles. Render: limb-ik.png. The torso
   still folds into a lumpy mass and the arm does not reach the bars, so aim() itself is the
   problem, not just the spine part of it.
2. Drop aim() entirely and fit a riding pose by coordinate descent on 45 euler angles, scoring only
   end-effector distance (hands to grips, feet to pedals). The fit hits the targets - hands 0.007 m,
   feet 0.003-0.02 m - but the resulting pose is anatomically nonsense: the torso folds over and an
   arm swings wide. Render: fit-pose.png. End-effector scoring with no joint limits is degenerate.

What a real fix needs: joint limits and per-bone axis handling (elbow/knee hinge constraints, no
inward fold, spine curvature limits), which is a proper IK implementation rather than a tweak. That
is more than one run's worth and the block rider is the right answer until someone decides it is
worth the time.

The rest of the pipeline stays proven: exporter clean, packer clean, skinning clean, 10,512 tris,
371 KB, Mixamo bone names, and raw bone rotations deform the mesh beautifully (pack-rawpose.png).

## Frame-time attribution on the flat page (2026-12-12)

Method: `?prof=1` records per frame [total, physics, render-submit, hud, other, draw calls]; the
layer-cost harness toggles one instanced layer at a time and samples 5 s per state.

| state | median ms | p95 ms | draw calls |
|---|---:|---:|---:|
| all on | 198.5 | 715 | 61 |
| no grass | 78.8 | 416 | 60 |
| no trees | 134.3 | 396 | 50 |
| no rocks | 138.3 | 396 | 50 |
| no grass + no trees | 69.2 | 366 | 49 |
| no foliage at all | 43.5 | 266 | 56 |

Findings:
- The spikes are not JavaScript. On the slow frames physics is 0.0-0.1 ms, render submit 2-7 ms and
  the HUD 0.1 ms; essentially the whole frame sits in the gap between frames, i.e. browser-side
  rasterisation and compositing on the software renderer.
- It is not per-pixel either: quartering the pixels (390x844 @2 -> 195x422 @1) moved the median only
  201 -> 164 ms. So the foliage cost is per-instance vertex work plus alpha-test overdraw, not fill.
- It is not GC: the heap stays flat across the whole window with a single 3.8 MB drop.
- Even with every foliage layer hidden the p95 is 6x the median (43.5 vs 266), so the spikes are
  the software compositor's, not the scene's. On this box the p95 cannot be attributed to the game.
- Scene content sets the median: grass is 60% of it (198.5 -> 78.8), trees 32%, rocks 30%.

Next: A/B the grass instance count on its own (not via ?q=low, which also changes trees and rocks),
and try single-sided quads, before deciding whether the flat page needs a grass budget cut.

## Ride-feel pass (same session as the rider decision)

Physics harness: `__game.ride(secs, {steer|auto, pedal, brake})` steps the 60 Hz physics directly and
returns a per-frame trace (x, z, y, yaw, velocity heading, pitch, ground slope, wheel contact, suspension).
No renderer in the loop, so these numbers are frame-rate independent. Measured on the flat page.

Steering. The old bike turned its chassis far faster than its direction of travel: at 45 km/h full lock the
chassis rotated 77 deg while the velocity turned 33 deg, slip 44 deg, 0.38 m of sideways movement over
13.9 m. Cause: the lateral force cap was tied to the braking friction coefficient (0.95 * normal load), so
the front tyre saturated. Fix: `BIKE.latGrip` (2.4) caps cornering force separately from drive/brake, and the
steer input filter went from a 100 ms to a 45 ms time constant. After: slip 9.4 deg at 45 km/h full lock,
direction change 47.7 deg, half lock unchanged (4.7 deg slip). A speed-tapered yaw request was tried first
and abandoned: the tyre model has a threshold, so throttling the request gave 0.8 deg of turn in 1.2 s
(the bike ignored the button). The remaining ~0.4 s before the heading changes is the lean, not the input:
yawGain 2.6 -> 6.5 moved it 0.40 -> 0.38 s and pushed slip to 32 deg; balK 1150 -> 2800 moved it 0.02 s.

Drops. The airborne pitch controller used to aim the bike along its own flight path, which steepens as it
falls, so every big jump landed nose-down 23-25 deg on the front wheel with the fork bottomed out. It now
aims at the predicted landing slope (`landingPitch()` ray-steps the ballistic arc against the terrain, takes
the ground slope along the travel direction there, and blends to the flight path when the landing is far
away). `BIKE.airPitchInput` lets the buttons pitch it: left nose up, right nose down. After: all three big
drops land on both wheels within 3 deg of the ground slope, and speed recovers instead of scrubbing 15 km/h.

Rival pace. `recordTime()` keeps the last three runs under `ridge.recent.<level>`; the rival chases the best
of those, so a fluke decays after three more runs. The all-time best stays separate as a record. Limit found:
the pace knob is a target speed and the bike's terminal speed on this grade is ~17.5 m/s, so any target above
that is simply flat out. The rival finishes ~49.5 s whatever the target; it cannot chase a player faster than
about 55 s by pace alone.
