# crumple — for agents

The why behind the code. It was built on 2026-09-23 as the stretch goal of
Allan's request ("scrunched paper and other similar effects"), in the same
session as millpond. The spec is `~/Projects/resolume/specs/SPEC-crumple.md`.
v0.1.1 adds six Arena-native presets and the fixes under "Five more, found
for v0.1.1" below. On macOS, Resolume has only checked the presets; v0.1.1 on
Windows: this release's build passed the same gate (Arena 7.27.1, software rendering): all 26 controls as declared, 20 shown moving the picture, the two audio controls skipped, and all 6 presets listed and recalled exactly.

## The one idea

Paper bends but does not stretch. Everything else follows:

- the sheet is facets and creases;
- the print is pulled in where the sheet tilts, and kinks where it creases;
- a lamp lights each facet at its own angle.

## The sheet, and why it is not the first model

**The first model was a sum of tent ridges.** Each crease was a finite ridge
with a rounded spine and a tapered end. It rendered as sticks lying on a flat
page: the space between ridges stayed flat, and crumpled paper has no flat
space. It was replaced within the hour. The lesson is general: a crumple is
*all* facets, so the model has to tile the sheet with tilted planes, not
decorate it.

**The model now is a sum of up to four piecewise-planar layers.** Each layer
is built like this:

- Junctions are stratified, one per cell of a grid at the layer's spacing, so
  facet sizes are even and nothing is a sliver.
- They are joined by a Delaunay triangulation (Bowyer–Watson in double; O(n²),
  cached).
- Each junction gets a height of ±`kSteepness`·spacing, so every generation
  has slopes of the same order.

The sum of piecewise-linear functions is piecewise linear on the overlay, so
every facet of the SUM is flat too.

- **Generations arrive in turn.** Layer L's junctions arrive between 0.55·L/(n−1)
  and that + 0.3, and each rises over 0.15. Everything is whole at Crumple 1,
  and a height only ever grows with Crumple.
- **Each layer reaches one cell plus 0.02 past the frame.** The corner cells'
  junctions then lie diagonally outside the frame's corners, and their convex
  hull (the triangulation's extent) covers the frame. `--monotone` samples
  6,000 points per layer to prove it.
- **The GPU draws facets, not creases.** Each triangle carries its facet's
  slope as a flat attribute (computed on the CPU from its three corners), its
  three edges' crease angles, and its three altitudes. Barycentrics come from
  `gl_VertexID % 3`, so the distance to each edge is barycentric × altitude,
  and that places the crease marks. Additive blending sums the layers.

## The stretch

To second order in slope, a sheet that does not stretch has in-plane
displacement u with ε(u) + A = 0, where ε = sym∇u and A = ½∇h⊗∇h. That is
solvable exactly only where the sheet is developable, so it is solved in least
squares: minimise ∫|ε + A|². The Euler–Lagrange equation is div(ε + A) = 0.
Per Fourier mode, with ∂ → ik:

    ½(|k|² û_b + k_b (k·û)) = i (Â k)_b

The matrix ½(|k|² I + kkᵀ) has inverse (2/|k|²)(I − kkᵀ/(2|k|²)). To check:
(|k|²I + kkᵀ)(I − kkᵀ/2|k|²) = |k|²I + kkᵀ(−½ + 1 − ½) = |k|²I. The mean
(a rigid shift) and Nyquist are zeroed. A's three components go through one
RGBA forward transform, packed as (Axx + iAyy, Axy + i0). The solve unpacks
them with the Hermitian trick and packs û_x + iû_y for one inverse.

The domain is the frame mirrored to 2W × 2H. A is even about both edges, so
u_x is odd in x and u_y is odd in y: the sheet's edges are held to the frame's
edges. The composite reads the print from x − u.

For a single straight ridge, A_xx = ½s² on the two facets and 0 elsewhere,
which is developable. The exact solution has du_x/dx = −A_xx + mean. Over an
interval spanning the ridge, the print pulls in by ½s²·2W more than over an
equal interval of flat sheet. That is `--isometry`, and it holds to 0.3% at
Detail 512 and 1024.

## The traps

**`flat` is a GLSL reserved word, and `round` is a built-in.** Both were in
the first composite, as the flat normal and the rounded spine.
`verify.sh`'s grep catches `flat`. Nothing catches `round` except the compiler.

**A picture-sized strain buffer made a moving sheet cost 13.7 ms at 4K.**
Drawing the sheet, squaring its gradient and building a mip chain of RGBA32F
at 3840×2160, every frame the sheet moves. The solve only ever reads the
strain averaged over its own grid cells, so the strain now comes from a
second, coarse drawing at four samples a cell (`coarse`): 2.9 ms. That coarse
drawing places facet edges to half a coarse pixel. At Detail 256 that is the
largest error `--isometry` sees (3.9e-4), and it is the bound's second term.

**A still sheet is rebuilt for nothing.** Most frames nothing that shapes the
sheet has moved. `ProcessOpenGL` keeps what it last built for, and a frame
whose settings, raster and grid all match is the composite alone (0.1–0.3 ms).
Anything new that shapes the sheet must be added to the `dirty` test, or it
will change nothing until something else does.

**The shadow march must be adaptive.** A fixed 40 steps put a ridge's peak up
to half a step between samples, 0.011 of the frame at the test's reach, and
shortened the shadow by s·step/(2 tan e). The step count is now
`ShadowSteps()`: one every 1.5 pixels of a picture of at most 1080 lines, 16
to 96 steps. The harness uses the same function to derive its bound.

**An independent review found five more.**

- **Three texture units cannot be unwound by the scoped bindings.** The
  composite left the sheet texture bound on unit 1 in the host's context.
  `releaseTextureUnits` fixes it, and `--state` now checks.
- **The host's clear colour was not put back.** Neither were depth test,
  culling and scissor forced off. `SavedGLState` now handles all four.
- **`SetSheetForTest( {} )` did not rebuild.** The cache still matched the
  generator's settings. It now clears `built`.
- **The shadow reach came from twice the tallest single corner.** The layers
  ADD, so a four-layer sheet at full Relief has a range a fifth bigger than
  that, and its valleys were lit where a peak should shade them. The reach
  now comes from the sum of each layer's highest minus its lowest.
- **At the bottom of Scale, the junction cap made the finest generations
  coincide.** They were three copies of one spacing, built in 12–18 ms. The
  cap now iterates to a fixed point, and the capped layer is the last.

The review also showed `--monotone`'s wording was wrong ("raises": half the
junctions are valleys and go DOWN), and that the lamp's y component and the
solve's y axis were never tested. Now a ridge on its side is lit from 120° and
must pull the print in along y.

**The `x − u` readback also sees the light.** Checking that the composite reads
the print from x − u needs every other term to be the identity, and Lambert is
not: Ambient 1 makes it so.

**Five more, found for v0.1.1 against what Resolume actually does.**

- **Resolume draws every instant two or more times** (preview, output,
  thumbnails), with SetTime repeating the same time. The analyser took each
  repeat as a whole release, so under any sound the level sat pinned at full
  scale, the kick never registered, and a kick that did flash showed in only
  one of preview or output. Now a draw whose host time moved less than
  `kRepeatSeconds` (0.0005 s) reuses the last envelope and moves neither the
  analyser nor the clock-unit vote, and `Audio.cpp` moves nothing on a draw
  with no time passed (only the very first frame snaps). More than
  `kMaxRepeats` (8) in a row is a stopped clock, and every draw counts again.
  This is rosette's fix to the same analyser.
- **An audio comparison at the defaults is blind.** Crumple plus the scrunch
  is clamped to 1, and at the default Crumple of 0.85 Audio Scrunch saturates.
  verify.sh's "Repeat draws" step runs at Crumple 0.3 and Audio Scrunch 0.6
  for that reason, and Scrunch to the Beat keeps Crumple at 0.35.
- **The clock change-over jumped a quarter of a second.** Until the plugin has
  voted that the host clock is milliseconds it runs on the wall clock, and the
  frame where it changed over took the gap between the two clocks, which the
  0.25 s clamp turned into a quarter-second release. That frame now takes the
  host's own step. `--clock` shows it, at a host clock of 1e8 ms.
- **The scoped bindings clear to 0, not to the host's.** `ffglex::Scoped*`
  put 0 back on the way out, so the host lost its program, its array buffer
  and its textures on units 0-2. And allocating a buffer binds on the ACTIVE
  unit, so a host that left another unit active had its texture there
  cleared. `SavedGLState` now captures and restores all of it, the passes
  work on unit 0 whatever the host left active, and `InitGL` restores state
  too. The old `--state` missed this because its host bound no program and no
  textures of its own; the new one does, on units 0-3 with unit 3 active.
- **A keyed clip's soft edges glowed.** An effect works premultiplied, and the
  lamp multiplies, which is right in float. But an 8-bit host clamps an opaque
  pixel at 1 and a half-transparent one at 1 too, not at its alpha, so a lit
  facet or a sheen highlight left a soft edge brighter than the clip and no
  longer a valid premultiplied pixel. Below alpha 1 the composite now holds
  colour to 0..alpha. **Opaque pixels are left alone on purpose**: a float
  host still gets highlights past white, and `--lambert` and `--isometry` read
  them. The sheen term goes slightly negative (about −0.005) on dark ink in
  opaque float output; that was left alone.

The log folder was made with a shell `mkdir -p '…'` at InitGL. A quote
anywhere in the path ended the quoted argument, so the command was a syntax
error and no log was ever written. It is mkdir(2) now, a part at a time. The
constructor was already fine, about 20 µs and no disk, and `--construct`
holds it there; `installBundled` (the presets) is the one thing it does that
touches the disk, and only inside Arena or Avenue.

**Not tested: thumbnails at another size.** If Resolume's extra draws come at
a different size from the output, the picture-sized buffers reallocate and
the sheet rebuilds on every draw. Nothing in the fleet says either way.

## Every numeric check, and where its tolerance comes from

| check | bound | why |
| --- | --- | --- |
| `--flat` | 1e-5 | every term is normalised to the flat sheet; measured 0 |
| `--isometry` pull | max(1% of the pull, 1.1 × ½s² × one coarse pixel) | facet edges placed to half a coarse pixel each side; measured 0.3% at the finer Details |
| `--isometry` sideways | 1e-4 of the pull per width | a vertical ridge has no y-strain; measured 1e-9 |
| `--isometry` x − u | 1e-5 | the coordinate card is linear, so reading it anywhere is exact to float |
| `--lambert` | 1e-5 | the formula; measured 1e-7 |
| `--shadow` | s·step/(2 tan e) + 1.5 px | a peak can fall between two march samples |
| `--monotone` | exact | integer hashing, and smoothstep arrivals |
| `--state` | exact | every piece of GL state a host could care about, after three frames, from a host context dirtied with its own program, buffers and textures |
| `--alpha` | exact | the card at alpha ½ is half the opaque output as an 8-bit host stores it, every channel; v0.1.0 had 31,569 pixels over their alpha |
| `--clock` | the changeover step to 1e-6 s; any frame under 0.1 s | the unit voted as milliseconds, then the changeover frame takes exactly the host's step, 1/60 s. Before the vote the step is the wall clock's, and the first frame builds the sheet, so a frame or two of real time is honest. The bug was 0.25 s |
| `--construct` | 2000 µs | the first constructor, with no disk; measured about 20 µs. Through a path with a quote in it, the log must read `initialised` after InitGL |
| repeat draws | byte for byte | verify.sh: 90 frames on a beat drawn 3 and 12 times a frame against drawn once; v0.1.0 differed in 89 of 90 frames |

Each numeric check has a negative control: one 8-bit step brighter, 5% more
pull, the lamp one degree higher, 15% longer shadows, the next seed's sheet, a
sheet expected to flatten as it crumples, the see-through output expected one
8-bit code value brighter, and the changeover expected to step two frames.
All eight fail as they must. `--monotone`'s frame-coverage line, `--state`,
`--construct` and the repeat draws have none. `--state` was instead shown to
fail with the unit-1 fix removed, in millpond, which shares it; the v0.1.1
checks were each run against the old code (the old `Audio.cpp` under the new
guard, drawn 12 times, still differed), and failed.

## Decisions taken without asking

- **A separate repo from millpond.** It is a different mechanism: an opaque
  folded sheet under a lamp, not a transparent moving surface.
- **Small-slope isometry, in least squares.** The nonlinear version is a real
  simulation, and this one is exact for developable pieces and honest about
  the junctions.
- **The edges are pinned**, because mirroring makes the spectral solve clean.
  A real sheet's edges would pull in.
- **Lambert is normalised to the flat sheet**, so the effect adds the creases'
  light and nothing else. The cost is that facets facing the lamp go brighter
  than the picture and clip on white paper.
- **Defaults:** Crumple 0.85, Flatten 0.4, Relief 0.35 (0.7 of the sheet as
  generated), three generations, the lamp at 40° from the top left. It reads
  as a crumpled, part-smoothed page the moment it is dropped on a layer.

## What is verified, and what is assumed

Verified on this Mac (M4 Max, macOS 26.4.1):

- everything in the README's Status table;
- `tools/verify.sh` green;
- `oxbow probe` reads `SW Crumple` / `CR01` / effect, and `oxbow selftest`
  passes.

Added for v0.1.1, on macOS: the plugin loaded in Arena 7.29, and every one of
the six Arena presets is listed under SW Crumple and recalls exactly through
the REST API (`arena_presets.py check`). Each was drawn there as a still
(`arena_presets.py shots`); none was checked moving.

Assumed or not done:

- ☠️ **On macOS, Resolume has only checked the presets.** The repeat-draw,
  clock, alpha and GL-state fixes are proven by the harness, not in Resolume;
  no one has watched Audio Scrunch follow music in Arena;
- v0.1.0 was loaded into Resolume on Windows, in win-lab's Arena 7.27.1 on
  llvmpipe (no GPU). v0.1.1 on Windows: this release's build passed the same gate (Arena 7.27.1, software rendering): all 26 controls as declared, 20 shown moving the picture, the two audio controls skipped, and all 6 presets listed and recalled exactly;
- float blending of RGBA32F (used by the sheet draw) worked there, and is
  standard on DX11-class GPUs, but is untested on a real Windows GPU;
- Resolume's FFT bins are as rosette assumed them;
- the limits in the README's Status.

## The browser demo

`demo/` is the page at **crumple-demo.stoatworks-labs.com**, built on the shared kit in `infrastructure/stoatworks-backend/resolume-demo/`, vendored into `demo/vendor/` by its `sync.sh` — fix a kit bug THERE, never here. There is no build step: `cf-run npx wrangler deploy` from the repo root uploads `demo/` as it stands, and the page is verified by content (its `<title>`), never by status code.

**What is the plugin's own code.** All eight shaders — `kVertexShader`,
`kSheetVertexShader`, `kSheetShader`, `kStrainShader`, `kSourceShader`,
`kFFTShader`, `kSolveShader`, `kCompositeShader` — copied into `demo/plugin.js`
character for character. `demo/tools/check_shaders.py` compares them and
`tools/verify.sh` runs it as its "Demo shaders" step.

**What is a port, checked by a reader and nothing else.** `Controls.cpp`, all of
`Sheet.cpp` (the `lowbias32` hash with `Math.imul`, the stratified junctions and
their fixed-point cap, Bowyer-Watson in double, the shared edges, the crease
angles, `Formed`, `FacetsFrom`), and the frame sequence of `ProcessOpenGL`: the
eleven-float vertex, the rebuild-only-when-something-moved test, `chooseGrid`,
`ShadowSteps`, the shadow reach and the lamp. Cross-checked by hand once, on
2026-09-24, and nothing re-runs it: at the defaults and seeds 0, 17 and 99 the
port builds the same junction counts (70, 228, 960) and the SAME triangulations
(identical facet counts per layer — 2459, 2467 and 2470 in all) as the compiled
`Sheet.cpp`, and the summed heights, crease angles and weighted corners agree to
about 1e-7 relative — float against double rounding, the port applying
`Math.fround` where the C++ stores a float. To redo it, slice the block from
`Controls.cpp, ported` to `Crumple.cpp's helpers` out of `plugin.js` into a `new
Function` under node, and print the same sums from a one-file C++ program built
against `source/Sheet.cpp` and `source/Controls.cpp`.

### The decisions, and why

- **`noperspective` is removed from the two sheet stages at load, by one named
  function (`withoutNoperspective`).** GLSL ES 3.00 has no such qualifier (it
  arrived in ES 3.20) and WebGL2 rejects the shader outright. It is the only
  change the page makes to the plugin's text, and it changes no arithmetic:
  every sheet vertex is emitted with `gl_Position.w = 1.0`, and
  perspective-correct interpolation divides by w. The copies in `plugin.js` stay
  verbatim, so the drift check still sees the plugin's text; the page, the
  header comment and this section all say so. Chrome does expose
  `NV_shader_noperspective_interpolation`, but the kit's `port()` puts its
  precision lines before anything a page could add, and an `#extension` after
  them is rejected in ESSL 3 — so using it would mean bypassing the kit's
  `Program`, for no change in the picture.
- **Three float extensions, and each one's absence throws.**
  `EXT_color_buffer_float` (RGBA32F targets throughout), `EXT_float_blend` (the
  fold generations sum by additive blending into RGBA32F) and
  `OES_texture_float_linear` (the sheet, the strain's mip chain and the stretch
  are read LINEAR; without it WebGL2 samples them as black and the page would
  show an uncrumpled print instead of an error). `generateMipmap` on RGBA32F is
  legal in WebGL2 once the format is both renderable and filterable, which those
  extensions make it.
- **The stretch buffers wrap.** The kit's `PassBuffer` clamps; the plugin
  allocates the stretch with `Wrap::Repeat`, so the page sets REPEAT itself
  after each `ensure()`.
- **Audio and Audio Scrunch are absent, not dead.** With no spectrum the
  plugin's analyser reports a level and kick of 0 and adds nothing to Crumple, so
  the removal is exact.
- **The default clip is the geometry card**: straight lines are what show the
  print being pulled in at a crease.
- **The About block is absent**; its links are in the page header.
- **The six Arena presets are not on the page.** They are Resolume's menu,
  not a control. v0.1.1's keyed-edge clamp is in `kCompositeShader`, so it
  was copied across with the rest, and `check_shaders.py` passes.

## Arena-native presets

Six presets in Resolume's own preset menu, written by the fleet kit
(`~/Projects/infrastructure/stoatworks-backend/resolume-presets/`): Balled
Up, Ironed Flat, Raking Light, Folded Map, Old Newsprint, Scrunch to the
Beat. There is no Preset control, so all six are Arena-only. No control is
shown or hidden by another.

- **`presets/arena.json` is written by hand.** Values as Arena's REST API
  shows them: sliders 0..1 in host units (Lamp Elevation 0.15 is about 18°,
  Lamp Azimuth 0.5 is the left), Layers by option name (`"3"`), Paper as its
  three channels. Every preset sets every look control, Audio Scrunch
  included (0 but in Scrunch to the Beat), so picking one never leaves the
  last one's audio drive on.
- **`keep` is Audio, View, Mix, Seed, Detail and Opacity.** Audio is
  host-filled routing; View is a diagnostic; Mix and Opacity are
  performance; Seed is which sheet the operator picked, and every seed looks
  as good; Detail is the stretch solve's cost and barely changes the look.
  The About block and the three link buttons are never carried.
- **Scrunch to the Beat keeps Crumple at 0.35.** Crumple plus the scrunch is
  clamped to 1: at 0.4 or more the scrunch saturates and the beat is gone.
  It needs audio reaching Resolume's FFT; with none it is a lightly crumpled
  sheet.
- **Old Newsprint's yellow shows only along the creases**, because Paper is
  the colour Wear shows, not the sheet's.
- **A preset that changes Scale or Layers re-triangulates once**: a
  one-frame hitch of a few milliseconds.
- **The workflow:** edit `presets/arena.json`, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  writes `presets/arena/Video Effects/SW Crumple/*.xml`. Commit the XML:
  `cmake/ArenaPresets.cmake` (`arena_presets_embed`) only compiles it in.
  verify.sh's "Arena presets" step runs `build . --check` and fails if the
  XML is stale; it skips loudly when the kit is missing (`ARENA_PRESETS_KIT`
  overrides the path).
- **Against a running Arena:** `harvest` rewrites `presets/arena-schema.json`
  (redo it when a control changes); `check` and `shots` need Arena restarted
  on the new build, because it reads the preset folder once, at startup.
- **The install:** the constructor calls `installBundled` once per process,
  and it writes only inside Arena or Avenue. The ledger is keyed `CR01`. It
  only replaces a preset it wrote and the user hasn't edited, and never
  deletes one, so a renamed or dropped preset stays on users' disks.
  `STOATWORKS_ARENA_PRESETS=off` stops it.
- **Names are file names.** Arena drops commas, and the kit refuses them.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by
  the kit's `sync.sh`: fix the master, never here.
