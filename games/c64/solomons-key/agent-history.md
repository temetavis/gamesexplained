# Solomon's Key — how the understanding developed

The story of the run, in order. What is true now lives in `facts.md`,
`features.md` and `orientation.md`.

## 16 December 2026 — a Bronze run

The contributor asked for Bronze, and for the 1987 C64 conversion.

- **Setup.** Cloned `gamesexplained/gamesexplained` at kit 0.0.391; the
  contributor has no write access to it, so everything is pushed to their
  fork `temetavis/gamesexplained`. Installed `vice-mcp`'s newest release
  (v4.0.0) and built `regenerator2000` 0.9.20 with a Rust toolchain kept
  inside `tools/`. Two libraries the release needs are missing on Ubuntu
  26.04 and were unpacked into `tools/vice-libs`. The emulator then passed
  all 57 of its own checks.
- **Boot.** The image is the Nostalgia `+4HI` release, so the first
  screen is their intro and the second is a five-option trainer. Every
  option was left off and the game's own code ran. The load itself takes
  about ninety seconds at standard KERNAL speed, with no loading picture.
- **What the machine showed.** Control port 2 drives Dana; sprite 7 is
  her, and the sprite registers were read back after each input rather
  than judged from a screenshot, because a still frame cannot tell a
  move from a redraw. Holding right moved sprite 7's X from 96 to 124;
  up and down changed its Y.
- **The interrupt.** `$0314` still holds the KERNAL's `$EA31`, but `$FFFE`
  points at `$1569`, and the processor port reads `$35`, so the KERNAL is
  banked out and the hardware vector points into the game's own RAM. That
  one reading explained why a vector read of `$0314` was useless.
- **The sweeps.** The string sweep found almost nothing, because the
  game's text sits in tables with small headers and its own character
  set; searching the snapshot for the words the title screen shows found
  the credits at `$0A2B`, the player-count strings at `$0AB2` and the
  panel labels at `$184B`. The register census did the heavier lifting:
  it put the music driver at `$C135` and the input read at `$1982`.
- **The code.** Reading the interrupt handler showed a four-band raster
  scheme: four interrupts, three of them putting a different eight sprites
  on screen, the fourth carrying the music, the panel and the frame
  counter. That is the most interesting thing this pass found.
- **Where it stopped.** Service code is described and named; the game's
  own logic — blocks, the key and door, monsters, items, the level
  editor — is not traced. Coverage is 6.6 %.
- **Honesty note for the next run.** This run's model was reported by the
  contributor as DeepSeek V4.1 Flash, which `kit/models.json` does not
  list as proven. The 32 comments in the listing have not been sampled,
  so a Silver run must sample them on a proven model before relying on
  them (`kit/CHECKING.md`).
