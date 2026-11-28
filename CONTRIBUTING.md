# Contributing

Issues and pull requests are welcome.

## The one rule

**Nothing from the game goes in the repository.** No game files, no lifted C
(`src/recomp/gen/`), no catalog dumps (`work/`), no disassembly listings,
nothing generated from `XWING95.EXE`. The tool ships; its output is made on
each person's machine from their own copy. `.gitignore` covers the usual
paths; check `git status` before you commit anyway. Screenshots of the game
running are fine.

## Where your code comes from

Write it yourself, from the game's own behavior, Microsoft's documentation and
pcrecomp. Don't bring in code from GPL or LGPL projects (Wine, ReactOS,
DOSBox, ScummVM) or from wrappers such as dgVoodoo or nGlide, and don't write
code with them open. Permissively licensed code is fine with its notice kept:
add a row to [NOTICE](NOTICE) and its license text under `LICENSES/`.

## Before a pull request

1. Build from a clean lift: `py -3 run_lift.py --all` (its summary counts the
   errors; a change must not add any), then `build.cmd`.
2. Check it: `build\xwingrecomp.exe` with no `--run` maps and binds the game
   and stops (the dry run); then the test run in
   [docs/flight_script.txt](docs/flight_script.txt) must still reach the
   cockpit. A new behavior comes with a `--keys` script that shows it.
3. A difference from the original goes in the README's *How it differs from
   the original* table: what, and why.

## Where a fix belongs

- A bug in the lifter, the catalog or the `native32` runtime belongs in
  [pcrecomp](https://github.com/sp00nznet/pcrecomp), not here.
- A fix to the game itself is a patch in `run_lift.py` or a shim in
  `src/runtime/`, with a comment that says what it fixes and why.
- [TIE Fighter](https://github.com/sp00nznet/tiefighter-recomp) and
  [X-Wing vs TIE Fighter](https://github.com/sp00nznet/xvt-recomp) share this
  host and remaster, so a fix in `src/runtime/` often applies to them too; say
  so in the pull request.
