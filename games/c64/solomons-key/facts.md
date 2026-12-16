# Solomon's Key — verified technical facts

Current truth for this game. The workflow lives in `kit/skills/`; how this
understanding developed lives in `agent-history.md`. Every fact names
the routine or table it comes from. Unless marked *live*, a fact comes
from reading the code in the snapshot named in `orientation.md`.

This is a Bronze run: the facts below are the ones traced far enough to
state. Everything else is open, and `features.md` lists it as such.

## Build

- C64 conversion by Probe Software Ltd., published by U.S. Gold, 1987,
  from Tecmo's 1986 arcade game. Title screen text at `$0A2B`.
- The image analysed is the Nostalgia group's `+4HI` release: a cracktro,
  a five-option trainer by "Didi" and a disk high-score saver. Every
  trainer option was left off, so the code in play is Probe's.
- Music by David Whittaker, per C64-Wiki and the HVSC entry it names; the
  driver itself is in the image at `$C100`-`$C2FF`.

## Memory layout

| Thing | Where |
|---|---|
| BASIC stub, `1997 SYS 2059` | `$0801` |
| Loader and unpacker entry | `$0838`, then the mover at `$014E` |
| Hardware IRQ handler | `$1569` |
| Hardware NMI handler | `$1388` (a bare `RTI`) |
| Sprite tables, four bands of 34 bytes | `$062E` onwards, band *n* at `$062E + 34n` |
| Interrupt band counter | `$12` |
| Input bits, current and previous | `$13` and `$2D` |
| Frame counter | `$2F` |
| Music driver | `$C135` (tick), `$C154` (sequencer), `$C3E7` (step) |
| Sound effects | `$CB26` |
| Screen matrix | `$0400` |
| Character set | `$2000` |
| VIC bank 2 | `$8000`-`$BFFF` |
| High-score file as loaded | `$0BD6` |

## Timing

- The screen is rewritten in **four raster bands**, one per interrupt on
  lines `$5E` (94), `$94` (148) and `$CA` (202), the fourth band being the
  one that also runs the game's per-frame work. `irq_handler` `$1569`,
  `irq_band0`-`irq_band3` `$1598`-`$15BF`.
- Band 3 increments `$2F` once per frame (`irq_band3` `$15BF`); that byte
  is the only frame counter the game keeps.
- The machine is PAL, VIC-II 6569, SID 8580, two 6526A CIAs, as
  `vice_machine_config_get` reports for the VICE build used.

## Controls

- **Control port 2** (`$DC00`), not port 1: `read_controls` `$1982` reads
  it, keeps the five direction and fire bits, and merges the key matrix
  bits `read_extra_keys` `$199F` finds. The result is `$13`; `$2D` holds
  the previous pass for edge detection.
- Keys are scanned by `scan_keyboard` `$19D1`, which writes the row to
  `$DC00` and reads `$DC01` twice to debounce.
- The instructions name the controls: the four arrow keys move, **SPACE
  BAR** is fire, which knocks a block in or out, and **C=** fires a
  fireball and, on the options screen, switches one player to two
  (`reference/lemon64-instructions.png`).
- Live, in the emulator: stick left and right move Dana; stick up and down
  move her between rows; fire changes the screen next to her. The stick
  bits are those of a standard C64 joystick on port 2.
- The trainer's own menu says C= commits suicide in this version, which is
  the key the instructions give to the fireball. This image therefore
  cannot fire a fireball from its documented control, and no routine that
  creates a projectile has been found yet.

## Graphics

- The playfield is **characters**: a single character set at `$2000` and a
  screen matrix at `$0400`, in VIC bank 2 (`$DD00 = $C6`).
- **Sprites are multiplexed four bands deep**: `load_sprite_band` `$17B0`
  copies one band of eight entries from four parallel tables into
  `$D000`/`$D001` (position), `$D027` (colour) and `$43F8` (sprite
  pointers), then sets `$D015` and `$D010` from that band's own two bytes.
  Each band record is 34 bytes: 8 X, 8 Y, 8 pointer, 8 colour, enable, MSB.
- `sprite_tables_clear` `$15D7` hides every sprite by writing `$7F` into
  each pointer byte.
- The panel is a screen-code template at `$184B`: the word `ROUND`, then
  spaces, then the `FAIRY` label at `$1873`; the numbers are written over
  the spaces. `panel_draw` `$187D` draws it.
- `panel_animation` `$1FF3` runs every fourth frame and writes a value it
  keeps adding `$11` to into the panel cells around `$43B2`.
- The disk carries a standalone picture, `SOLOMON'S K. PIC`: a multicolour
  bitmap of the title art, the Probe logo and the year 1987. Run on its
  own it draws that picture and stops. The game's boot path never shows
  it, so what the original release did with it cannot be settled from this
  image; `reference/disk-picture.png` is what it draws.

## Mechanics

- The **interrupt owns the frame**: nothing runs in the main loop that the
  four band handlers do not; band 3 carries the per-frame work (music,
  panel, sprite tables).
- Live: the `BMS` counter in the panel decreases steadily, and it rose
  again after the player collected something. That counter is the bonus
  timer whose expiry prints `TIME UP!` (`$22A5`).
- Nothing below Silver has been traced of block creation, the key and
  door, the monsters or the items. `features.md` lists each as open.

## Data tables

| Table | Address |
|---|---|
| Sprite band records, 4 × 34 bytes | `$062E` |
| Band enable and MSB bytes | `$064E`, `$064F`, and 34 bytes apart after that |
| Interrupt band vectors (lo/hi) | `$1590`, `$1594` |
| Panel row template (screen codes) | `$184B` |
| Player-count strings (PETSCII) | `$0AB2`, `$0AC0` |
| Title credits (PETSCII) | `$0A2B` |
| `GAME OVER` (PETSCII) | `$1264` |
| `TIME UP!` (PETSCII) | `$22A5` |
| High-score filename `SOLOMON'S KEY-HI` | `$7FF0` |

## Sound

- **Three SID voices, driven from the interrupt.** `music_tick` `$C135`
  is called from band 3 once a frame; it saves `$F8`/`$F9`, counts the
  tempo byte `$C255` down and then runs `music_sequencer` `$C154` and
  `sound_effect_tick` `$CB26`.
- `music_sequencer` does nothing unless the play flag `$C12D` is set; it
  counts the note timer `$C254` and starts a step through `$C3E7`.
- The driver writes frequency, pulse, control and envelope registers for
  all three voices between `$C189` and `$C235`, and the volume/filter
  register `$D418` at `$C235`.
- `sound_effect_tick` `$CB26` is gated by the flag at `$C12E` and keeps
  its own counter at `$CBF4`.

## The listing's error rate

No sample was taken: this is a Bronze run, and "sample the listing's
comments" is a Silver requirement (`kit/skills/core/60-verify`). The
listing's 32 comments are one pass over the code by an **unproven model**
(`DeepSeek V4.1 Flash`, Mistral hosted), so a Silver run must sample them
on a proven model before they are relied on. See `TODO.md`.

## Live tests

- Boot, cracktro, trainer menu, title screen and Round 1 play: observed,
  screenshots in `reference/`.
- Stick left and right, up and down, and fire: each sent from the
  emulator, with sprite 7's registers read back to confirm the move.
- Music: three voices written every frame at `$C189`-`$C235` while the
  SID is gated by `$D418`; heard in play.
- The `BMS` panel counter: read from the screen matrix over several
  seconds, falling each frame and rising after a pickup.
