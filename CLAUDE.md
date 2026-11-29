# crumple

Crumpled paper for Resolume Arena/Avenue, as an FFGL effect. The clip is
printed on a sheet that is crumpled and smoothed out under a lamp. Paper bends
but does not stretch, so the print is pulled in where the sheet tilts and kinks
at every crease. C++/GLSL, CMake MODULE → universal `.bundle` (macOS) +
Windows `.dll`. MIT. ID `CR01`, display name `SW Crumple`. Sibling of
`~/dev/millpond`, whose FFT it reuses.

Read `AGENTS.md` before touching the sheet model, the solve or the dirty
tracking.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release` (fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`)
- Build: `cmake --build build`; install to Resolume: `cmake --install build`
- Render offline: `./build/crtest --out /tmp/frame.png --set "Crumple=0.6"`
- List parameters: `./build/crtest --list`
- Film: `./build/crtest --film 600 --size 1280x720 --script docs/demo.cues | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - out.mp4`

## Verify
- Everything: `tools/verify.sh` (~20 s): the checks, a "Repeat draws" step, the
  negative controls, the sweep, the bench and the Arena presets
- `--flat` (identity at Crumple 0), `--isometry` (½s² pull across a ridge, all
  Details, and the composite reads x − u), `--lambert`, `--shadow` (H/tan e),
  `--monotone` (the sheet only rises; the facets tile the frame), `--negative`
  (8 wrong models, all must fail), `--bench` (still and moving).
- `--state`: a dirtied host context (its own vertex array, array buffer,
  program, textures on units 0-3 with unit 3 active, blending, scissor, clear
  colour, odd pixel alignments) comes back as it went in, over three frames.
- `--alpha`: the card at alpha ½ is exactly half the opaque output as an
  8-bit host stores it. `--clock`: Resolume's millisecond clock, drawn three
  times a frame, is joined in the host's step (0.0167 s, not 0.25).
  `--construct`: the first constructor under 2 ms and no disk; the log folder
  made at InitGL through a path with a quote in it.
- `--repeat N` draws every frame N times at one host time. verify.sh holds a
  90-frame take on a `--beat`, Crumple 0.3 and Audio Scrunch 0.6, drawn 3 and
  12 times a frame, to the take drawn once, byte for byte (12 is past
  `kMaxRepeats`, the stopped-clock path).
- `python3 tools/sweep.py`: 20 live; Audio Scrunch needs `--beat`.
- The Arena presets' XML is current: verify.sh's "Arena presets" step, which
  runs `arena_presets.py build . --check` (kit path overridable with
  `ARENA_PRESETS_KIT`; skipped loudly without the backend checkout).

## Arena presets
- Six, Arena-only (no Preset control): Balled Up, Ironed Flat, Raking Light,
  Folded Map, Old Newsprint, Scrunch to the Beat. An effect:
  `presets/arena/Video Effects/SW Crumple/`. Ledger key `CR01`.
- `presets/arena.json` is **edited by hand**: values as Arena's REST API shows
  them (sliders 0..1, Layers by option name, so `"3"`). Each sets every look
  control, Audio Scrunch included (0 but in Scrunch to the Beat). `keep` =
  Audio, View, Mix, Seed, Detail, Opacity.
- Scrunch to the Beat keeps Crumple at 0.35: Crumple plus the scrunch is
  clamped to 1, so Crumple has to stay at 0.4 or under or the scrunch
  saturates.
- Then `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  writes `presets/arena/**.xml`. Commit the XML: the build only embeds it
  (`cmake/ArenaPresets.cmake`). verify.sh's "Arena presets" step fails if
  it's stale.
- `presets/arena-schema.json` is `arena_presets.py harvest`, against a running
  Arena; redo it when a control changes. `check` and `shots` need Arena
  restarted on the new build (it reads the preset folder once, at startup).
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by
  the kit's `sync.sh`; edit the master. The constructor calls
  `installBundled`, which writes only inside Arena/Avenue, once per process.

## Notes
- **The sheet is a sum of piecewise-planar layers.** Each layer is a Delaunay
  triangulation (Bowyer–Watson, `Sheet.cpp`) of stratified junctions with
  random heights. Facets are drawn as triangles with ADDITIVE blending, so the
  layers sum per pixel. The triangulation is cached in `layers` until the
  seed, scale, layer count or aspect changes.
- **Crease marks are measured before Flatten**, so a smoothed sheet keeps them.
- **The stretch is least squares per mode:** û = (2/|k|²)(r − k(k·r)/2|k|²),
  r = iÂk, on the frame mirrored to 2W × 2H (the edges are pinned). Reuses
  millpond's Stockham FFT and double-precision twiddles.
- **The strain comes from a COARSE drawing of the sheet** (four samples a grid
  cell, `coarse`), mipmapped. The picture-sized strain was most of a moving
  sheet's cost at 4K.
- **Dirty tracking:** when nothing that shapes the sheet changed, the frame is
  the composite alone. Anything new that affects the sheet must be added to
  the `dirty` test in `ProcessOpenGL`.
- **Shadow steps** come from `ShadowSteps()`, which the harness also uses for
  its tolerance.
- **Repeat draws:** Resolume draws every instant two or more times (preview,
  output, thumbnails). A draw whose host time moved less than
  `kRepeatSeconds` (0.0005 s) reuses the last envelope and moves neither the
  analyser nor the clock-unit vote; more than `kMaxRepeats` (8) in a row is a
  stopped clock, and every draw counts again. `Audio.cpp`: a draw with no time
  passed moves the envelope nowhere (it used to apply a whole release).
- **The clock change-over** (wall clock to Resolume's milliseconds, once the
  unit is voted) takes the host's own step, not the gap between the clocks,
  which the 0.25 s clamp turned into a quarter-second release.
- **`SavedGLState` (`GLState.h`)** puts back the host's array buffer, program
  and textures on units 0-2 rather than clearing them, and the passes work on
  unit 0 whatever unit the host left active. `InitGL` restores state too.
- **Keyed clips:** below alpha 1 the composite holds colour to 0..alpha, so an
  8-bit host never sees a soft edge brighter than its alpha. Opaque pixels are
  left alone on purpose: a float host still gets highlights past white, and
  `--lambert` and `--isometry` rely on it.
- **The log folder is made with mkdir(2)** at InitGL, a part at a time, never
  a shell: a quote in the path broke `mkdir -p '…'` and no log was written.
  The constructor does nothing slow but `installBundled`.
- `flat` is a GLSL reserved word and `round` a built-in: the first draft used
  both. `verify.sh` greps for the reserved ones.
- All host parameters are 0..1 and mapped in `Controls.cpp`; option parameters
  hold the element value.
- Override `SetTextParameter` for the About block, or no host can instantiate it.
- `crumple_core` is an OBJECT library. The macOS build must be universal:
  check with `lipo`.
- Public at github.com/stoatworks-labs/crumple; registered in the fleet's
  tables in stoatworks-backend and on the website.

## Not done yet
- On macOS, Resolume has only checked the presets: v0.1.1 in Arena 7.29, every
  preset listed and recalled exactly through REST (`arena_presets.py check`),
  and drawn as stills, not checked moving. v0.1.0 was loaded in Resolume Arena
  7.27.1 on Windows, on llvmpipe in win-lab (no GPU). v0.1.1 on Windows:
  this release's build passed the same gate (Arena 7.27.1, software rendering): all 26 controls as declared, 20 shown moving the picture, the two audio controls skipped, and all 6 presets listed and recalled exactly. See the README's Status. No OFX, and no Preset control (the
  presets are Arena-only).
- If Resolume's extra draws (thumbnails) come at another size, the
  picture-sized buffers reallocate and the sheet rebuilds every draw. Nothing
  in the fleet says either way.
- `StoatworksAbout.h` is generated by `sync-about.py` in stoatworks-backend;
  `ATTRIBUTIONS.md` is still a provisional hand copy (see its note).

## Browser demo

`demo/` is the page at **crumple-demo.stoatworks-labs.com**: the plugin's eight
shaders copied across unedited, plus a hand port of `Controls.cpp`, `Sheet.cpp`
and the frame sequence. Run `python3 demo/tools/check_shaders.py` after touching
any shader — verify.sh fails on drift — and copy the C++ across rather than
editing `plugin.js` by hand. A change to `Sheet.cpp` has to be made in
`plugin.js` too. built on the shared kit in `infrastructure/stoatworks-backend/resolume-demo/`, vendored into `demo/vendor/` by its `sync.sh` — fix a kit bug THERE, never here. There is no build step: `cf-run npx wrangler deploy` from the repo root uploads `demo/` as it stands, and the page is verified by content (its `<title>`), never by status code. `AGENTS.md` has what the page leaves out and why.

## Diagnostics
`~/Library/Logs/crumple/crumple.YYYY-MM-DD.log`: which shader failed, and the
GL strings.
