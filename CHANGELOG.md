# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[SemVer](https://semver.org/).

## [Unreleased]

### Added
- `Setup.cmd` (`tools/setup.ps1`): from a download to a build in one
  double-click. It checks the tools and asks before installing any, copies the
  game from Steam into `game\`, removes the SteamStub DRM, catalogs, lifts and
  builds, and leaves `X-Wing (recomp)`. A rerun skips finished steps.
- `launcher/launcher.json` and an installer workflow for recomp-launcher, run
  on pushes to master and on `v*` tags.
- X-Wing's Windows 95 executable (the Steam edition, SteamStub removed with
  Steamless) lifted on pcrecomp `native32` with the Crazy Taxi recomp's host:
  it boots and plays the intro.
- Input: the DirectInput buffered keyboard, and `--keys` scripts of keys and
  clicks, from the intro to pilot registration.
- `--keys` scripts wait for a screen (`on:FILE`) and take shots; pilot select,
  the concourse, the tech room and the transition cutscene.
- Flight: Historical Combat mission 1 in the cockpit, with the 3D texture
  mapper's self-modified fields read at run time.
- The remaster: a Direct3D 11 presenter, and the game's 3D hardware mode drawn
  at the window's resolution.
- The remaster: HD textures (dump and replace), the `mods\files` overlay,
  flying with a pad, the mouse or the arrow keys, and the settings menu.
- Sound in play (test runs stay muted), and `--sound-log`, which counts what
  DirectSound and the music play.

### Changed
- The SteamStub DRM is removed with pcrecomp's `tools/drm/steamstub.py`
  instead of Steamless, so nothing outside the toolkit is needed.
- `--keys` scripts take 512 steps, and shots queue so a burst keeps every
  frame; the README has a hero GIF.
- The CD music is played by the host (`music.c`, from xvt-recomp), decoding
  `Music\TrackNN.ogg` with the game folder's `libvorbisfile-3.dll`, instead of
  the Steam edition's `MUSIC.dll`, whose player thread raced the game's stop
  and play. Before that, the music DLL was called by one thread at a time.
- README in the house order (What the remaster adds, Getting Started, Status,
  Screenshots, Documentation, License); `CHANGELOG.md` and `CONTRIBUTING.md`
  added; the roadmap says what is out of scope.

### Fixed
- The game no longer thinks every key is held down on a PC that has been up
  for 25 to 50 days.
- softdd: text and pictures the game draws with GDI on an 8-bit surface get
  the current palette. The surface kept the colors it was made with, often
  from before the palette was set. Found by
  [@CodaLilitari](https://github.com/CodaLilitari) (sp00nznet/swgb-recomp#8).
- Icons and cursors are read from the game's executable on disk, as reading
  them from the mapped image faulted; crash reports name the module.
- From XvT: `SuspendThread` keeps the machine lock; a frame the game does not
  clear starts cleared; a screenshot of a still screen is taken as it stands.
- Textures: a new surface never matches a freed one's cached picture (from
  xwa2).
