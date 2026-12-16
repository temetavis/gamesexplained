# Solomon's Key — features

Read this before annotating code. What the game is documented to do, with
verification status against the binary. Statuses: **open** (documented,
not found yet), **traced** (in the code, could not be exercised; say what
was tried), **confirmed** (in the code, consistent with the emulator),
**live** (observed directly), **differs** (the code does something else).
"Absent" is not a status.

Sources:

- C64-Wiki, <https://www.c64-wiki.com/wiki/Solomon%27s_Key>, read 16 December 2026
- Wikipedia, <https://en.wikipedia.org/wiki/Solomon%27s_Key>, read 16 December 2026
- Lemon64's documentation for the game, <https://www.lemon64.com/game/solomons-key>, the
  contributor supplied its instruction text on 16 December 2026 and it is saved as
  `reference/lemon64-instructions.png`; the site refuses an agent's own request, so
  the words below are read from that image
- the game itself: trainer menu, title screen and panel, observed in the emulator, 16 December 2026

This is a **Bronze** run: the rows below record what the documentation
and the first pass over the code say. Only the rows marked *live* were
observed; the rest are what the sources claim and what the plot of the
code suggests, and each is work for a Silver run.

## Features

| Feature | Status | Where |
|---|---|---|
| The keyboard drives Dana: the arrow keys move, SPACE fires | confirmed | the instructions name the four arrows and the space bar; `read_extra_keys` `$199F` merges key-matrix bits into the joystick bits, which is how a keyboard player reaches the same `$13` the stick writes |
| Dana, the player's sorcerer, moves left and right along a grid of blocks | live | sprite 7's X register follows the stick on control port 2; `read_controls` at `$1982` |
| The player climbs and drops between rows | live | stick up and down change sprite 7's Y register |
| Each single-screen room is solved by taking the key and reaching the door | open | documented; the key and door graphics are in the `$8000` bank, no routine found yet |
| Fire makes an orange block appear next to Dana; fire again removes it | confirmed | the instructions call SPACE "fire (or knock a block in or out)"; live, fire changes the screen beside Dana. The input path is `read_controls` `$1982`; the consumer is not yet found |
| Blocks can also be broken by hitting them with the head twice | open | documented; no routine found |
| C= fires a fireball at the monsters | differs | the instructions name the Commodore key for a fireball, and this release puts "commit suicide" on the same key; on the C64-Wiki page's account a fireball cannot be fired in the Nostalgia release at all. The fireball code is not yet found |
| Monsters can be locked inside a conjured block | open | documented; no routine found |
| Some monsters object to the block under their feet being removed | open | documented; no routine found |
| Bonus items: fireballs, points, extra lives | open | documented; the panel's BMS counter was seen to rise after collecting something |
| Bonus items can be invisible, and appear when a block is conjured and removed over them | open | documented; no routine found |
| Caught fairies earn an extra life | open | documented; the panel's `FAIRY 0` counter was observed, which is the count this feature feeds |
| A countdown clock runs, and running out ends the attempt | live | the panel's `BMS` value falls every frame; the string `TIME UP!` is at `$22A5` |
| The panel shows the player, score, bonus time, bonus points and lives | live | drawn from the template at `$184B` (`ROUND`, `FAIRY`) by `panel_draw` `$187D`; lives appear as keys at the bottom left |
| Two players, in turns | confirmed | documented; the instructions say C= switches one player to two on the options screen, the strings `PLAYERS - ONE` and `PLAYERS - TWO` are at `$0AB2` and `$0AC0`, and the options code reads them |
| The original's level editor, reached during play, was already in the game | confirmed | the trainer's own text says so, and its note names the trick (typing "assistance" into the score table). This image can enable it with F8 |
| David Whittaker's music plays through the SID | live | the music driver at `$C135` is called from the interrupt's last raster band; three voices are written at `$C189`-`$C235` |
| Sound effects play over the music | traced | `sound_effect_tick` at `$CB26`, gated by `$C12E`; not distinguished by ear from the music in play |
| 33 rooms in this conversion | open | a reviewer on the C64-Wiki page recalls 33 for the C64 against 20 elsewhere; no level count has been found in the code |

## Beyond the documentation

- **The screen is drawn in four raster bands.** The interrupt at `$1569`
  dispatches on a counter and rewrites eight sprites per band on four
  different raster lines, so more than eight sprites appear at once.
  Nothing in the documentation mentions the technique.
- **The KERNAL is banked out for play** (`$01 = $35`), and the hardware
  interrupt vector at `$FFFE` is pointed straight at the game's handler,
  so the KERNAL's own interrupt never runs.
- **The NMI is disabled** by an `RTI` at `$1388`, which `$FFFA` points to.
- **The trainer is the only code in the image that is not Probe's**, apart
  from the high-score saver: all five options were left off.

## Open questions

- Which routine consumes the input bits at `$13` and moves the player? The
  read is at `$1982`; the consumer was not found in this pass.
- Is there a fireball in this image at all? The instructions give it to C=,
  the trainer took that key for suicide, and no routine that creates a
  moving projectile has been found. A search of the code for a second
  write to the sprite tables would settle whether the fireball was
  removed with the key or only made unreachable.
- Are the arrow keys and SPACE read through `read_extra_keys` `$199F`?
  Its row and mask tables at `$19B7` and `$19BF` are a lead, but which
  entry is which key was not worked out.
- Where are the level data, the key and door graphics, and the monster
  behaviour tables? The `$8000`-`$BFFF` VIC bank holds graphics; the level
  tables are most likely in `$2F00`-`$3FFF`, where the largest undescribed
  code runs sit.
- Does anything use the sprite multiplexer's fourth band for a fixed set
  of sprites, such as Dana's fireballs? Not traced.
- Is the "+4HI" trainer's high-score saver (`SOLOMON'S KEY-HI`, loaded at
  `$0BD6`) called at the end of a game, and does it write back to disk?
  Not traced.
