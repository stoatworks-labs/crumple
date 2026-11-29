# crumple

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. On a Mac, **Resolume
> has only checked its presets**: in Arena 7.29 all six are listed and each
> recalls exactly through Arena's REST API, and each was drawn there as a
> still, never watched moving. v0.1.0 was loaded into Arena on Windows, on a
> software rasteriser; v0.1.1 on Windows: this release's build passed the same gate (Arena 7.27.1, software rendering): all 26 controls as declared, 20 shown moving the picture, the two audio controls skipped, and all 6 presets listed and recalled exactly. Everything else
> below is measured by an offline harness
> that drives the plugin's own class in a headless GL context, starting with the
> central claim, that paper bends but doesn't stretch: across a straight ridge of
> slope s the print must pull in by exactly ½s² of the ridge's width, and it does,
> at every Detail. Every check is also run against a wrong model to show it can
> fail. The full rundown is in the Status section below.

Crumpled paper for Resolume Arena and Avenue, as an FFGL effect. The clip is
printed on a sheet that gets crumpled, then smoothed out again, under a desk
lamp. Roughly what happens to the running order by the second half of any show.

The [project page](https://stoatworks-labs.com/software/crumple/) has the downloads and the video.

![A printed page, crumpled: facets lit and shaded by a lamp from the top left, the ruled grid and lines of text kinking at every crease](docs/hero.png)

<sub>The harness's own card (a ruled grid, a headline, lines of text, a
photograph) at the plugin's defaults. Rendered by the plugin's offline harness
(`crtest`) rather than captured from Resolume.</sub>

[![Crumple — crumpled paper as an effect, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=wWfb8NyeoY8)

*[Watch it](https://www.youtube.com/watch?v=wWfb8NyeoY8) (42 seconds): a print crumpled from
flat, straight lines kinking at the creases, the lamp coming down and swinging round, and the
sheet flattened with its crease marks left in. It's all the plugin's own output, rendered by its
offline harness from Resolume's own demo clips rather than captured from Resolume.*

<!-- downloads:start -->

## Download

**[v0.1.0](https://github.com/stoatworks-labs/crumple/releases/tag/v0.1.0)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`crumple-0.1.0-macos-universal.dmg`](https://github.com/stoatworks-labs/crumple/releases/download/v0.1.0/crumple-0.1.0-macos-universal.dmg) | 240 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`crumple-macos-universal.zip`](https://github.com/stoatworks-labs/crumple/releases/latest/download/crumple-macos-universal.zip) | 203 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`crumple-0.1.0-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/crumple/releases/download/v0.1.0/crumple-0.1.0-windows-x86_64-setup.exe) | 229 KB |
| x64 · .zip archive | [`crumple-windows-x86_64.zip`](https://github.com/stoatworks-labs/crumple/releases/latest/download/crumple-windows-x86_64.zip) | 124 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/crumple/releases](https://github.com/stoatworks-labs/crumple/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## The one idea

**Paper bends but doesn't stretch.** Crumpled paper is facets and creases:
each facet is nearly flat, because a sheet can curve one way without
stretching but not two, and the facets meet along straight creases. The sheet
here is just that. Crease junctions are scattered, joined by a Delaunay
triangulation and given heights, so every triangle is a flat facet and every
edge a straight crease. There are up to four generations of it, each 0.45
times finer and arriving later, the way a hand crumples: big folds first,
then smaller ones inside them.

Where the sheet tilts, the print on it has to come from somewhere. The ink
doesn't stretch with the paper; it gets pulled in. The in-plane displacement
that keeps the sheet unstretched to second order in slope (Föppl–von Kármán:
sym∇u + ½∇h⊗∇h = 0) is solved in least squares, one Fourier mode at a time,
and the print is read from where the sheet pulled it.

What falls out of that, without anything being drawn on:

- **The print kinks at every crease.** A straight line crossing a crease
  bends there, because the facets either side pull it in by different
  amounts. A texture overlay can't do this, and it's the tell of real crumpled
  paper.
- **Facet-by-facet light.** Each facet takes the lamp at its own angle.
  Lambert is normalised to the flat sheet, so a flat sheet is exactly the
  picture.
- **Shadows** from the ridges at a low lamp.
- **The marks stay when it's smoothed out.** Flatten lowers every facet, but
  the fibres broken along each crease were measured on the sheet as crumpled,
  so a flattened sheet still shows them.

![The same sheet smoothed most of the way flat, lit from the other side: the crease marks remain](docs/flattened.png)

<sub>Flatten 0.8, the lamp swung round. Rendered by `crtest`.</sub>

## Controls

- **Sheet:**
  - **Crumple:** how far through the crumpling, 0 to 1. Animate it.
  - **Flatten:** how far it has been smoothed back out.
  - **Scale:** the first generation's facet size, as a fraction of the frame.
  - **Layers:** one to four generations.
  - **Relief:** a multiplier on every slope.
  - **Seed:** which sheet.
  - **Stretch:** 1 is physical; 0 leaves the print where it was printed.
  - **Detail:** the stretch solve's grid.
- **Lamp:** Lamp Elevation, Lamp Azimuth, Ambient, Shadows, Sheen, Wear (the
  crease marks) and Paper (the colour they show).
- **Audio:** Audio (Resolume's FFT buffer) and Audio Scrunch. The level, and
  harder on a kick, adds to Crumple, so the sheet scrunches to the music.
  The sum stops at 1, so keep Crumple at 0.4 or under to leave the music
  room: at the default 0.85 there's only 0.15 left.
- **Output:** View (*Picture*, or the *Height*, *Normals* or *Stretch* on its
  own) and Mix.

Every length is a fraction of the frame height, so the same settings crumple
the same sheet at any raster.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the
effect's panel) has six for SW Crumple. Crumple has no Preset control of its
own, so all six live only in that menu:

- **Balled Up**: screwed up hard and barely smoothed out, four generations of
  creases, deep shadows.
- **Ironed Flat**: fully crumpled, then pressed most of the way flat, with
  the crease marks left in.
- **Raking Light**: the lamp low (about 18°) on the left, so every ridge
  throws its shadow to the right.
- **Folded Map**: big facets in two generations, half smoothed out, like a
  map opened out once too often.
- **Old Newsprint**: yellowed paper and heavy wear, with no sheen. The yellow
  shows only along the crease marks.
- **Scrunch to the Beat**: Crumple low and Audio Scrunch up, so the sheet
  scrunches with the music. It needs audio routed into Resolume; with none
  it sits lightly crumpled.

There's nothing to install: the first time Arena or Avenue loads the effect,
it writes them into `Documents/Resolume Arena/Presets/Video Effects/SW Crumple/`
(Avenue's own folder in Avenue) before Resolume reads that folder. Loaded
anywhere but Resolume, it writes nothing. They set every other control, and
leave Audio, View, Mix, Seed, Detail and Arena's Opacity alone: the audio
routing, the view, how you're mixing it, which sheet you picked and what the
solve costs are yours. Crumple only replaces a preset it wrote and you
haven't changed: edit one and yours stays, delete one and it stays gone.
Delete the `SW Crumple` folder to get all six back, or set
`STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

Picking a preset that changes Scale or Layers rebuilds the sheet once, a
one-frame hitch of a few milliseconds.

## Status

**v0.1.1, and still early days.** v0.1.0 came out on 2026-09-23. v0.1.1 adds
the presets above, and:

- **Audio Scrunch follows the music under Resolume's repeat draws.**
  Resolume draws each frame more than once (preview, output, thumbnails),
  and before, any sound pinned
  the level at full scale: the scrunch pushed the sheet a fixed amount, and a
  kick showed for one frame in only one of preview or output. Now the level
  and the kicks drive the crumple, and every view shows the same picture.
- **Keyed clips:** soft edges no longer glow brighter than the clip on lit
  folds and sheen highlights.
- The quarter-second jump in the audio response a few frames after the
  effect starts is gone.
- Crumple hands Resolume back its own shader, buffer and texture bindings,
  where before it cleared them.
- The log is written even when your home folder's path has an apostrophe in
  it.

On macOS, **Resolume has only checked the presets.** v0.1.1 was loaded in
Arena 7.29 on macOS, and every one of the six presets is listed under SW
Crumple and recalls exactly the values `presets/arena.json` asks for, read
back through Arena's REST API. Each was drawn there as a still; none was
watched moving, so the fixes above are proven by the harness, not in
Resolume.

v0.1.0 was loaded into **Resolume Arena 7.27.1 on Windows, on a software
rasteriser**. The machine is win-lab, an x64 Windows 11 VM with
no GPU, where OpenGL is Mesa llvmpipe 26.2.0. The DLL was built there with
MSVC 2022 and vcpkg's `x64-windows-static-md`. In Arena:

- it loaded, and was registered and listed as `SW Crumple` / `CR01`, an
  effect;
- all 26 controls came back with the declared name, order, type, range and
  default;
- the shaders compiled and it rendered. The plugin's own log recorded
  `GL vendor=Mesa … 4.5 (Core Profile)` and `initialised`;
- all 22 controls the probe sweeps moved the picture;
- Arena stayed up and logged no errors throughout.

`oxbow selftest` on the same VM rendered 120 frames with no GL error. Nothing
is known about performance on Windows, or about the RGBA32F float blending
the sheet draw relies on when it runs on a real Windows GPU. v0.1.1 on
Windows: this release's build passed the same gate (Arena 7.27.1, software rendering): all 26 controls as declared, 20 shown moving the picture, the two audio controls skipped, and all 6 presets listed and recalled exactly. There's no OpenFX port, and no Preset control of its
own: the six presets are in Resolume's own menu only. Everything below was
built and measured on macOS (Apple Silicon, M4 Max).

What's measured, on this Mac:

| | |
| --- | --- |
| isometry | a straight ridge of slope 0.5 pulls the print in by **0.03000**, against ½s²·2W = 0.03000. Worst error 8e-5 at Detail 512, 1.1e-4 at 1024, 3.9e-4 at 256 (one coarse pixel of facet edge). No sideways stretch (1e-9). The same ridge turned on its side pulls in y to 2.2e-4 |
| the print | is read from x − u, to **4.5e-6** across a row |
| Lambert | the two facets of a known ridge, upright under a lamp at 30° and on its side under one at 120°, at two rasters, to **1e-7** |
| shadow | a ridge 0.08 high under a 20° lamp ends its shadow at **0.7824** (1080p), against H/tan e = 0.7802; the bound is the march step's worth, 0.0064 |
| identity | Crumple 0: the output is the picture **exactly**, at two rasters and with a host texture padded beyond its picture (MaxUV). Crumpled hard, the padding never shows |
| monotone | 2,466 junctions and 4,863 facets, the same bit for bit from the same seed. No corner ever moves back towards the flat sheet as Crumple rises, and the facets tile the frame |
| GL state | viewport, vertex array, array buffer, program, active unit, framebuffer, blend, scissor, clear colour, pixel alignment and eight texture units, the host's own textures on four of them, are all as the host left them. Under this check v0.1.0 cleared the host's array buffer, program and textures |
| keyed clips | from v0.1.1: the card at alpha ½ comes out as exactly half the opaque output as an 8-bit host stores it, every channel (v0.1.0: 31,569 pixels brighter than their alpha) |
| clock | from v0.1.1: Resolume's millisecond clock, drawn three times a frame, is joined in the host's own step, 0.0167 s (v0.1.0: 0.25 s) |
| constructor | from v0.1.1: microseconds, and no disk; the log folder is made at InitGL without a shell, even through a quote in its path (v0.1.0 wrote no log through such a path) |
| repeat draws | from v0.1.1: 90 frames on a beat with Audio Scrunch on, each drawn 3 and 12 times at one host time, are byte for byte the take drawn once (v0.1.0: 89 of 90 frames differed) |
| Arena presets | from v0.1.1: the preset XML compiled into the plugin is exactly what `presets/arena.json` says |
| negative controls | **8** deliberately wrong models, **all 8** detected. The frame-coverage line of `--monotone`, `--state`, `--construct` and the repeat draws have none |
| dead controls | **20** parameters, all live |

Render cost (`crtest --bench`, four generations): a still sheet is built once,
and each later frame is the composite alone, **0.1–0.3 ms** from 720p to 4K. A
moving sheet (Crumple automated) is rebuilt every frame: **2.3 ms at 720p,
2.5 at 1080p, 2.9 at 4K**.

What **isn't** verified yet:

- **Second order in slope.** The isometry is the small-slope one, so at the
  steepest Relief the print is pulled in less than a fully nonlinear sheet
  would pull it. Where facets meet at a junction the sheet can't be exactly
  unstretched (those are the d-cones of real crumpled paper), and the least
  squares spreads the difference.
- **A heightfield.** The sheet never folds over itself, so there are no
  overlapping layers and nothing hidden behind a fold.
- **A directional lamp, a flat ambient, no bounce light** between facets.
- **The sheet's edges are held to the frame's**, as if taped down; a real
  sheet's edges pull in.

**Browser demo:** [crumple-demo.stoatworks-labs.com](https://crumple-demo.stoatworks-labs.com)
runs the plugin's eight shaders ported to WebGL2, and
`demo/tools/check_shaders.py` holds that GLSL character-for-character against
`source/Shaders.cpp` (`tools/verify.sh` runs it). The sheet generator
(`Sheet.cpp`), the control conversions and the frame sequence are a hand
translation to JavaScript that nothing checks but somebody reading it. One word is removed
from the sheet pass at load: `noperspective`, which GLSL ES 3.00 lacks and which
changes no arithmetic when every vertex has w = 1. The audio control is absent.

## Build

C++17 + GLSL 4.10, CMake, FFGL 2.1 (SDK vendored as a submodule). macOS builds
are universal (arm64 + x86_64); Windows needs GLEW via vcpkg.

    git clone --recursive https://github.com/stoatworks-labs/crumple
    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build
    cmake --install build          # into Resolume's Extra Effects

## Building and testing

    ./build/crtest --out /tmp/frame.png       the card, crumpled
    ./build/crtest --flat                     Crumple 0 is the identity
    ./build/crtest --isometry                 the print pulls in by 1/2 s^2
    ./build/crtest --lambert                  each facet lit by the formula
    ./build/crtest --shadow                   a ridge's shadow is H / tan e long
    ./build/crtest --monotone                 crumpling only deepens the sheet
    ./build/crtest --state                    the host's GL state comes back as it went in
    ./build/crtest --alpha                    a keyed clip is the opaque one, faded by its alpha
    ./build/crtest --clock                    Resolume's millisecond clock joined without a jump
    ./build/crtest --construct                the constructor takes microseconds, no disk
    ./build/crtest --film 90 --beat --repeat 3 > f.raw
                                              each frame drawn three times, as Resolume does
    ./build/crtest --negative                 every numeric check above, against a wrong model
    ./build/crtest --bench                    still and moving, 720p through 4K
    python3 tools/sweep.py                    no control is silently dead
    tools/verify.sh                           all of it, in about twenty seconds

The presets in Resolume's menu are written down by hand in
`presets/arena.json`. `arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under
`presets/arena/`, which is committed and compiled into the plugin, and
`tools/verify.sh` checks the XML is still what the JSON says.

    ./build/crtest --film 600 --size 1280x720 --script docs/demo.cues \
      | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - demo.mp4

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT.

The sheet is a random triangulated surface (Delaunay, by Bowyer–Watson). The
stretch is the Föppl–von Kármán in-plane strain of plate theory, solved by
least squares. The light is Lambert and Blinn. The Fourier transform is
[millpond](https://github.com/stoatworks-labs/millpond)'s. Nothing is copied
from anyone's source.
