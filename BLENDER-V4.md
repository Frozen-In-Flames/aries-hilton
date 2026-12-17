# Blender Character v4 — Build Notes (Dec 16, 2026)

Aries's direction: use free Blender plugins to maximize render quality on the
next iteration. Nothing published or posted. Likeness remains IN PROGRESS /
DISPUTED, bar 100%, Aries judges. Base: scene_v3.blend (his likeness build,
copper-red hair/beard, handlebar mustache, blue eyes, black tee/jeans,
ice/fire environment). Old twin GLB not used as base or goal.

## Free plugin / tool audit (official sources, licenses verified)

Used in v4 (bundled with Blender 4.2.3, GPL, verified headless):
- **Node Wrangler** (bundled, GPL) — enabled in build_v4.py for shader work.
- **Rigify** (bundled, GPL) — enabled/verified; rig generation is a future
  step, not applied to the likeness mesh in v4.
- **Principled Hair BSDF** (Cycles core, GPL) — the big fix, see below.
  Melanin/pheomelanin parametrization per Blender Manual.
- **OpenImageDenoise** (Apache-2.0, bundled with Cycles) — denoising.
- **AgX view transform** (core) — filmic color, Medium High Contrast look.

Researched, free, NOT used in v4 (reasons stated):
- **MPFB** (extensions.blender.org, GPL, assets CC0/CC-BY) — parametric human
  generator. Rejected as a base: it would replace Aries's likeness build with
  a generic base mesh, violating build-only-on-his-likeness. Useful later only
  for body/rig reference if he directs.
- **LoopTools / PolyQuilt / Bsurfaces GPL Edition / Node Arrange**
  (extensions.blender.org, GPL) — retopology/modeling tools. Install attempted
  Dec 16 via Blender's extension CLI into an isolated config under v4/; the
  official extensions API returned HTTP 403 on install (sync/list worked).
  Not installed; no third-party mirror used. Retopo tools are manual/interactive
  and would not change this render headless in any case.
- **fSpy + fSpy-Blender importer** (GPL-3.0) — camera matching from photos.
  Not applied: reference photos are close phone selfies without parallel
  architectural lines, so vanishing-point solving has nothing to lock to.
  Recommended when a full-body/room reference exists.
- **QRemeshify / CurioMesh / Quadami** (GPL-3.0, GitHub) — automatic quad
  retopology. Not needed: v3 head is already a clean analytic mesh; retopo
  would risk likeness planes for no render gain.
- Paid tools (Quad Remesher, RetopoFlow paid, Softwrap) excluded by direction.

## What changed in v4 (build_v4.py, reproducible)

1. **Hair shading root-cause fix.** v3 hair/beard/brow materials used plain
   Principled BSDF (surface shader) on strand curves. v4 uses Principled
   Hair BSDF with melanin concentration + pheomelanin redness
   (scalp melanin 0.60–0.78, redness 0.8–0.95; beard 0.56–0.74, redness
   0.85–1.0), random color/roughness per strand, coat, IOR 1.55.
2. **Finer strands:** hair curve radius attribute scaled 0.82.
3. **Skin:** subsurface weight 0.15→0.42, radius (1.0, 0.42, 0.25),
   scale 0.012, roughness 0.62→0.48, sheen 0.18, pore bump strengthened.
4. **Eyes:** iris darkened to blue-grey #2e4a5e (from bright blue; sampled
   reference iris #405a6c shaded), coat gloss on iris/sclera/pupil,
   iris scaled 0.92.
5. **Proportion tweaks toward reference photos:** brows thinner (z 0.62),
   upper lids less heavy, nose mass/tip/wings slightly larger, nostrils
   smaller and recessed, mustache volume 0.88 (handlebar kept, less massive),
   beard volume 0.96.
6. **Lighting:** added soft portrait area key, eye catchlight, cool fill;
   ice/fire duel retained. Head shots hide fire/steam volumes and particle
   emitters (they veiled the face in v1/v3 and cost most of the render time);
   full shot keeps the environment.
7. **Render:** Cycles CPU, 24 samples adaptive (0.025) + OIDN, AgX.
   Local VM measured ~10 s/sample at 720×900; higher samples are a
   fif-host/Azure job, not a quality-method change.

## Outputs (v4/)
- v4_head_front.png, v4_head_threeq.png, v4_head_profile.png,
  v4_full_front.png — stills.
- comparison_v3_v4.jpg — side-by-side head front, v3 vs v4.
- scene_v4.blend — saved v4 scene. build_v4.py — reproducible build.
- Turntable: see notes below.

## Honest likeness limits (unchanged gaps)
- Face remains smoother/rounder and more stylized than the target sculpt and
  photos; brow/cheek/nose plane definition still weaker than reference.
- Hair still reads as a groomed cap mass at the hairline; strand direction
  is procedural, not hand-groomed. No right-profile or back-of-head
  reference exists; right side is mirrored inference.
- Eyes, nose, mustache improved in proportion/color, not yet exact.
- No full-body turn/photo, WAV voice corpus, or Luma capture yet (standing
  needs). Likeness is in-progress, not 100%, pending Aries's judgment.

## Turntable feasibility (measured)
Local VM: ~3.5-5 min/frame at 720x900, 24 samples. A 24-frame turntable is
~1.5-2 hours locally; 96-frame production is a fif-host/Azure job using
scene_v4.blend and the v3 render pipeline. Stills delivered now; turntable
not rendered locally in this pass.
