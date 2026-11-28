# Star Wars: X-Wing — Static Recompilation

Static recompilation of **Star Wars: X-Wing** (Totally Games / LucasArts,
1993), the 1998 Windows 95 edition as sold on Steam, from its executable
(`XWING95.EXE`) to a native 32-bit Windows program, with a remaster on top:
its own Direct3D 11 window, the 3D drawn at your screen's resolution, HD
texture packs, mod files, and flying with a pad or the mouse.

Built on the [pcrecomp](https://github.com/sp00nznet/pcrecomp) toolchain: its
`disasm32` catalogs the executable, its lifter turns the game's x86 code into
C, and the host runs on its `native32` runtime. It follows the house style
shared by the recomps built on it.
[TIE Fighter](https://github.com/sp00nznet/tiefighter-recomp) and
[X-Wing vs TIE Fighter](https://github.com/sp00nznet/xvt-recomp) are
recompiled the same way, on forks of this host and remaster.

![Flying in the remaster: Direct3D 11 at the window's resolution](docs/screenshots/hero.gif)

## What the remaster adds

All switchable in the settings menu (F10, or right-click beside the
picture), kept in `build\xwing.ini`:

| What | How |
|---|---|
| **Its own window** | Direct3D 11, resizable; F11 or Alt+Enter for borderless fullscreen. With no GPU (a VM, RDP) it falls back to WARP. |
| **Scaling** (F12) | sharp-bilinear (default), smooth, CRT (scanlines, aperture grille), nearest, integer, for the game's 640x480 art: menus, cutscenes, the cockpit. |
| **High-resolution 3D** | the game's "3D Hardware" mode hands Direct3D screen-space triangles; they are drawn at the window's resolution (1080p, 4K) with MSAA and bilinear or anisotropic filtering. The 2D drawn before the 3D (the stars) goes under it, the cockpit over it. On by default; `--software-3d` for the original renderer. |
| **HD textures** | each texture the game uploads is hashed, and `mods\textures\<hash>.png` (any size) is used in its place. `--dump-textures` (or the menu) writes the originals to `mods\dump\` to start from. |
| **Mod files** | a file under `mods\files\` replaces the game's file at the same path (ship models, resources, missions); the game's copy is not changed. |
| **Flying without a joystick** | an Xbox pad (left stick; right stick rudder; A or right trigger fires), the mouse in flight (distance from the center steers, left button fires), or the arrow keys. A real joystick is used when one is plugged in. |

`mods\` is in the game folder. Not done yet ([ROADMAP.md](ROADMAP.md)):
widescreen, which needs the flight engine's projection; and upgraded ship
models from X-Wing vs. TIE Fighter or XWA packs, which are newer OPT versions
than the version 1 X-Wing reads and would need converting.

## Getting Started

You need **your own copy** of the Steam edition of *Star Wars: X-Wing*: its
folder `STAR WARS X-Wing/remastered`, which holds the Windows 95 game
(`XWING95.EXE`). Nothing from the game is in this repository or downloaded for
you; everything is built on your machine from your copy.

### The installer (easiest)

1. Download `XWing-Recomp-Installer-windows-x64.exe`: from the
   [releases](https://github.com/sp00nznet/xwing-recomp/releases) once there is one, until then from the newest run
   of the [installer workflow](https://github.com/sp00nznet/xwing-recomp/actions/workflows/installer.yml) (signed
   in to GitHub, under **Artifacts**).
2. Open it. It finds your game in Steam, or you point it at the folder.
3. Press **Build my recomp**, and when it's done, **Play**.

The first build should take about half an hour and 1 to 2 GB, plus installing
what it needs (Python, and Visual Studio's Build Tools, about 3 GB more;
Windows asks for permission once). That is an estimate: X-Wing vs TIE Fighter,
two executables on the same host, took 67 minutes from a clean Windows VM with
8 threads. The installer isn't signed yet: SmartScreen asks first (**More
info**, then **Run anyway**).

### The setup script

1. Download this repository (the green **Code** button, then **Download ZIP**)
   and unzip it somewhere with 2 GB free.
2. Double-click **`Setup.cmd`**.
3. Play with `X-Wing (recomp)` in that folder.

The script asks before installing anything, finds the game in Steam
(`Setup.cmd -GameDir <folder>` names it; `-Yes` answers yes to everything),
copies it into `game\`, removes the SteamStub DRM from your copy, catalogs, lifts and builds it,
and makes the shortcut. A rerun skips finished steps; if it stops, it says why
in one sentence, and the details are in `setup.log`.

### Step by step

You need:

- Visual Studio 2022 (any edition, or the Build Tools) with the C++ x86 tools;
  CMake and Ninja come with them;
- Python 3.10 or later with `pefile`, `capstone` and `cryptography`
  (`py -3 -m pip install pefile capstone cryptography`);
- [pcrecomp](https://github.com/sp00nznet/pcrecomp), cloned beside this
  folder (`..\pcrecomp`).

1. Copy the Steam folder `STAR WARS X-Wing/remastered` into `game/`.
2. Remove the SteamStub DRM from your copy with pcrecomp's `steamstub.py`,
   which decrypts the code with the key the stub carries (statically: nothing
   is run):
   ```
   mkdir work
   py -3 ..\pcrecomp\tools\drm\steamstub.py game\XWING95.EXE work\xwing95.exe
   ```
   It prints:
   ```
   SteamStub 3.x (signature 0xC0DEC0DF): app 354430, header 0x00640220
     .text 0x00401000+0xC1400 decrypted (AES-256-CBC); OEP 0x004B76F0
   wrote work\xwing95.exe
   ```
3. Catalog and lift it:
   ```
   py -3 ..\pcrecomp\tools\disasm\disasm32.py work\xwing95.exe -o work\functions.json
   py -3 run_lift.py --all
   ```
4. Build: `build.cmd` (Visual Studio 2022, x86 tools).
5. Run: `build\xwingrecomp.exe --run`

Usual trip-ups: `py` is the Python launcher; if only `python` answers, use
that. The Microsoft Store's `python` alias opens the Store instead of running
Python (turn it off in Settings, Apps, Advanced app settings, App execution
aliases). A new install changes PATH only in a new window.

### Test switches

`N:stick:X:Y` (-100..100) and `N:fire` / `N:nofire` work the virtual joystick.
`--keys "on:lgmusic.lfd,1:space,..."` sends keys (esc, enter, space, arrows,
letters, f1-f10) and clicks (`click:X:Y`, `move:X:Y`, game pixels) at the
given seconds, `on:NAME` waits until the game opens a file with NAME in it (a
screen's resources) and later times count from there, `N:shot=file.bmp` takes
a screenshot. While a script runs the real keyboard and mouse are ignored.
`--watchdog S` ends the run after S seconds and answers message boxes itself.
`--shot S file.bmp` writes the frame presented after S seconds (only the
game's own frame buffer, never the screen). Test runs (a script or a
watchdog) are muted; `--sound` unmutes them, `--sound-log` prints what the
game played every five seconds. [docs/flight_script.txt](docs/flight_script.txt)
is the run that flies Historical Combat mission 1.

## Status

**No release yet, alpha.** X-Wing flies: it boots, plays the whole intro,
registers a pilot, walks the concourse, plays the briefing and the launch
cutscene, and flies Historical Combat mission 1 in the X-Wing cockpit. Whole
missions are not checked yet.

| Stage | State |
|---|---|
| Version recompiled | the Steam edition's `XWING95.EXE` (Windows 95, 1998), with its SteamStub removed (pcrecomp's `steamstub.py`) |
| Lift | the whole executable (`run_lift.py --all`), from pcrecomp's `disasm32` catalog |
| Intro, pilot registration | work |
| Concourse | works: tech room, film room, historical combat |
| Briefing, launch cutscene | play |
| Flight | Historical Combat mission 1 in the X-Wing cockpit, with its HUD and textured TIE fighters, the 3D at the window's resolution |
| Input | keys, clicks and the virtual joystick, from the player or from a `--keys` script |
| Sound | effects through DirectSound; the CD music through the host's own player (`src/runtime/music.c`), from the Steam edition's `Music\TrackNN.ogg`. `--sound-log` counts it for runs nobody listens to |
| Whole missions | not checked yet |

[ROADMAP.md](ROADMAP.md) has what comes next.

### How it differs from the original

| What | Why |
|---|---|
| DirectDraw is softdd (`src/runtime/softdd.c`) | the game sets an 8-bit fullscreen mode; softdd draws it in a window |
| A virtual joystick when none is plugged in | the game refuses to start without one |
| DirectInput devices are background, non-exclusive | Acquire fails otherwise while another window is in front |
| The 3D texture mapper's self-modified fields are read at run time | it writes texture addresses into its own instructions (`code_patches` in `run_lift.py`, 408 fields) |
| Vertical blank follows a 60 Hz clock | the game waits for the blank to start and end |

## Screenshots

| | |
|---|---|
| ![In flight, high-resolution 3D](docs/screenshots/flight_hires.png) | ![In the cockpit, Historical Combat mission 1](docs/screenshots/flight.png) |
| ![Concourse](docs/screenshots/concourse.png) | ![Tech room](docs/screenshots/tech_room.png) |
| ![Briefing](docs/screenshots/briefing.png) | ![The transition: leaving the Independence for the Rebel training facilities](docs/screenshots/transition.png) |
| ![Intro](docs/screenshots/intro.png) | ![Intro cinematic](docs/screenshots/intro_cinematic.png) |
| ![Pilot registration](docs/screenshots/pilot_register.png) | |

## Documentation

- [docs/flight_script.txt](docs/flight_script.txt): the `--keys` test run that flies Historical Combat mission 1, step by step
- [ROADMAP.md](ROADMAP.md), [CHANGELOG.md](CHANGELOG.md), [CONTRIBUTING.md](CONTRIBUTING.md)

## License

MIT for this repository's own code ([LICENSE](LICENSE)). Star Wars: X-Wing is
© Lucasfilm Ltd.; none of its files, and nothing generated from them, is in
this repository ([NOTICE](NOTICE)).
