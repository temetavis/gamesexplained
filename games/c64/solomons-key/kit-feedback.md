# Solomon's Key — kit feedback

A deliberate Bronze run on the Commodore 64, on Ubuntu 26.04.1 x86_64,
16 December 2026. The contributor asked for Bronze, so the run stopped
after `40-sweep`.

## Skill text that changed what I did

- `40-sweep`: "Take the accesses from every decoded instruction": the
  register census is what found the music driver at `$C135` and the input
  read at `$1982`, and the string sweep found neither of them.
- `10-orient`: "Save a snapshot** of the machine in play": it is why the
  listing is built from a named, state-named snapshot taken in Round 1
  rather than from whatever the emulator was holding, so the next run can
  rebuild the same image.
- `12-media`: "Every answer but open takes --why": I left all four items
  open instead of inventing an answer for the picture and the notes, which
  I could not place in memory.
- `c64/steps`: "the hand-over is work/entry.vsf": it told me the entry
  snapshot is optional and named, so I built the listing from
  `work/play-round1.vsf` and said why in `orientation.md` instead of
  hunting for a hand-over this run did not need.
- `80-retro`: "A script could stop it or catch it": it is why the census's
  missing-`listing.json` failure became a script message rather than a
  paragraph in a skill.

## What cost the most time

Installing Rust and building `regenerator2000` from source, about 25
minutes, most of it one dependency; `kit/c64/INSTALL.md` already warns
this is what a machine without `cargo` costs, so nothing there needs to
change, but a Bronze run on a fresh clone pays it before it can measure
anything. The single change that would have saved the most is telling a
reader of `40-sweep` that `census.py` and `strings.py` read
`listing.json` and so come after `symbols_export.py` and `listing.py`,
not before them.

## Changes made to the kit on this branch

- `kit/cpu/opcodes.py`: `image()` now says which file is missing and the
  two commands that build it, instead of raising a bare
  `FileNotFoundError` on `listing.json`. Both `census.py` and
  `strings.py` go through it, and both are the first things `40-sweep`
  asks for, before a listing exists.
- `kit/c64/INSTALL.md`, Linux section: records that the v4.0.0 release
  zip also wants `libportaudio.so.2`, that `apt-get download
  libflac12t64` fails on Ubuntu 26.04 so the `.deb` comes from the
  archive pool by its exact name, and that with both unpacked into
  `tools/vice-libs` the release passes its own check with `DISPLAY` set.

## This machine, for the install notes

- Ubuntu 26.04.1 LTS x86_64, desktop with `DISPLAY=:0`, no `xvfb-run`
  and no need of one.
- `cargo` was absent; rustup installed into `tools/rustup` and
  `tools/cargo-home`, and `regenerator2000` into `tools/cargo`, exactly as
  the notes describe. `tools/` came to 1.1 GB.
- The v4.0.0 release zip needed `libFLAC.so.12` and `libportaudio.so.2`
  from `tools/vice-libs`; nothing was installed on the system and nothing
  outside the repository was written.

## Candidates

- A lesson about **loading time as a measurement risk**: the first file
  is 100 blocks and takes about ninety seconds at standard KERNAL speed,
  and three screenshots taken during it show `SEARCHING FOR` and
  `LOADING` rather than a hang. I nearly restarted the emulator. The tool
  skill says to prove the machine is running before believing a negative
  result; what it does not say is that a `LOADING` screen for ninety
  seconds is normal for a `D64`. Filed as a candidate rather than an edit,
  because I can name only this game where it happened.
- `kit/skills/core/40-sweep` could say, in one sentence, that
  `census.py` and `strings.py` read the listing, so the order is
  `symbols_export.py`, `listing.py`, then the sweeps. Left as a candidate:
  the run that meets it again will find it here.

## Maintainer asks

- **Say in 40-sweep that the census and the string sweep read the listing.** `census.py` and `strings.py` both need `listing.json` and fail without it, and `40-sweep` presents them as the first cheap thing to run; on a fresh clone that costs a cycle of work and a confusing traceback. One sentence in `kit/skills/core/40-sweep`, in the order the outputs are made, would fix it. The script message added on this branch covers the traceback half.
- **A Bronze page has no worked example in the repository.** `AGENTS.md` says a Bronze run cuts `index.html` to the header plus what it learned and deletes `how-it-works.html`, but the three games whose `game.json` says `bronze` are full minisites awaiting a maintainer's model check, so there is no folder that shows the cut shape. A pointer to one, or a stub in `kit/template/`, would remove the guesswork.
