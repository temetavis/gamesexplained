# Solomon's Key — orientation

How to get from the contributor's own copy to the analysed state. Someone
else must be able to follow this exactly.

## The image

`SOLOMON.D64`, single-sided 683-sector image, disk name
`ASS PRESENTS:` (the full name is the crack group's; the C64's directory
bytes hold `??ASS PRESENTS:` with two non-printing bytes where the name is
cut short). SHA-256
`1e9899221dfe7e6a7e40fe70b77f9c5af9b24e2cbb82f0d0ddf0aa712729a899`.

The directory holds four PRG files and no sectors that no file holds:

| File | Size | Load |
|---|---|---|
| `SOLOMON'S KEY+` | 25,173 | `$0801` |
| `SOLOMON'S K. DOX` | 7,409 | `$0801` |
| `SOLOMON'S KEY-HI` | 389 | `$0BD6` |
| `SOLOMON'S K. PIC` | 5,963 | `$0801` |

This is a **cracked re-release, not the original**: the Nostalgia group's
version, `+4HI` (four trainers plus a high-score saver by "Didi"). The
original C64 release is Probe Software's for U.S. Gold, 1987, and its
code is what this image carries apart from the trainer patch described
below. The `.DOX` file is packed and does not read as text in any
encoding the kit knows.

## From power-on to play

Run everything through `kit/scripts/tools.py`, per `kit/c64/INSTALL.md`:

```
python3 kit/scripts/tools.py vice
python3 kit/scripts/tools.py r2000 games/c64/solomons-key/work/play-round1.vsf
```

1. **Power-cycle, then autostart the disk.** `vice_autostart` (or
   `autostart()` in `kit/c64/vice.py`) with `work/SOLOMON.D64`. VICE types
   `LOAD"*",8,1`. The load of the 100-block first file takes about a
   minute and a half at standard KERNAL speed, with no loading picture.
2. **Cracktro.** A Nostalgia screen: "nostalgia proudly presents /
   SOLOMON'S KEY +4HI / (C)1987 PROBE SOFTWARE", with a scroller. Press
   **SPACE** to leave it.
3. **Trainer menu.** Five options, all `N` by default: F1 infinite lives,
   F3 infinite time/bonus, F5 invincibility, F7 level skip, F8
   editor-mode. `RETURN` (not SPACE) starts the game from this menu.
   **Nothing was toggled**, so the game runs its own code: this is the
   plain game.
4. **Title screen.** `SOLOMON'S KEY`, `(C) TECMO LTD 1986`,
   `(C) PROBE SOFTWARE LTD 1987`, the Probe logo, and the panel already
   drawn at the top. Press **SPACE** to start play; the first frame of
   play is Round 1.
5. **Snapshot taken:** `work/play-round1.vsf`, a VICE `.vsf` saved from
   the running machine during Round 1 with the panel showing `PL=1
   SCR=0`. That is the image `symbols.json` and `listing.json` come from.

## The parts

Delete this section: the game is one load. Everything the game runs comes
from the single file `SOLOMON'S KEY+`; the other three files are the
high-score saver, the picture and the packed notes.

## Steady state

Read live during play, in the snapshot the listing is built from:

| Vector / register | Value | Meaning |
|---|---|---|
| `$FFFE` (hardware IRQ) | `$1569` | the game's own handler; the ROM is banked out, so this is RAM |
| `$0314` (KERNAL IRQ) | `$EA31` | untouched: the KERNAL's own interrupt never runs, because the hardware vector points straight into the game |
| `$0316` (BRK) | `$FE66` | untouched |
| `$FFFA` (hardware NMI) | `$1388` | a bare `RTI`: the NMI does nothing |
| `$01` processor port | `$35` | KERNAL **out**, BASIC out, I/O in: `$E000`-`$FFFF` is the game's RAM |
| `$D011` / `$D018` | `$BB` / `$09` | screen matrix at `$0400`, character set at `$2000` |
| `$DD00` | `$C6` | VIC bank 2: `$8000`-`$BFFF` |

The panel and the playfield are characters, not sprites; the sprites are
multiplexed four bands deep (`$17B0`, and `facts.md`).

The game does not reload during play: there is no `LOAD` after the
hand-over and no overlay. A level change rewrites screen memory and the
level tables in RAM.

## The loader, in a paragraph

`SOLOMON'S KEY+` loads at `$0801` and begins with a BASIC line,
`1997 SYS 2059`, so `RUN` jumps into machine code at `$0838`. That code
seals interrupts, increments `$01` (banking out the ROMs), and copies 256
bytes from `$6987,X` down to `$00F0,X` in a `BNE` loop, then jumps to
`$014E`: a small mover staged in zero page, which is where the rest of the
unpacking happens. The file is therefore packed: most of its 25 KB is not
the bytes the game runs, and only 105 of them survive verbatim in the
snapshot (the trainer's own text and tables). Nothing here is annotated
further, by policy; the game's own code is what the listing is about.

## Where the disk's files land in memory

Found by searching the snapshot for each file's bytes in 16-byte pieces
and taking the offset most pieces agree on:

| File | In the snapshot | Bytes equal |
|---|---|---|
| `SOLOMON'S KEY-HI` | whole, at `$0BD6` | 389 of 389 |
| `SOLOMON'S KEY+` | packed: no single offset, best is `$9F6A` | 105 of 25,173 |
| `SOLOMON'S K. PIC` | not found | 0 of 5,963 |
| `SOLOMON'S K. DOX` | not found | 0 of 7,409 |

The high-score file is the one file that sits in memory exactly as the
disk holds it, which is why it can be read out of the snapshot directly.
The picture and the notes were loaded and then written over by the game,
so they survive nowhere in play.

`SOLOMON'S K. PIC` is nevertheless a picture and not a mystery: started on
its own it draws a multicolour bitmap of the title art, the Probe logo and
1987, then stops (`reference/disk-picture.png`). The boot path never asks
for it, so what the original release drew it for is still open.
