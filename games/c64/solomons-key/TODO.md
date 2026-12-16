# Solomon's Key — TODO

Current tier: **bronze**. Coverage is 6.6 % (913 bytes of 13,903
explained), which is where a deliberate Bronze run stops.

## For Silver

- **The player's input path.** `read_controls` at `$1982` leaves the bits
  in `$13`; find the routine that consumes them and moves Dana, and trace
  the grid steps it takes. This is the spine of everything else.
- **Block creation and removal.** The central mechanic: find the routine
  that writes a block into the room map in front of Dana, how it decides
  which cell, and what stops it (an edge, a monster, an item).
- **The room map and the level data.** Which bytes hold the current room
  and where the tables for the game's rooms live; then how many rooms the
  conversion has, which the C64-Wiki page only guesses at (33).
- **The key and the door.** The two objects that end a room.
- **Monsters.** Spawn points, movement rule and the "objects to the block
  under its feet" behaviour the documentation describes.
- **Items.** The bonus items, the invisible ones that appear when a block
  is conjured and removed over them, and the fairy that earns a life.
- **The bonus clock.** `panel_animation` at `$1FF3` and the value in `$55`
  are a lead; the counter behind `BMS` is not found yet.
- **The level editor.** The trainer's note says the original had one,
  reachable by typing a password into the score table. Finding the code
  would make a good Discoveries page, and the trainer's F8 path reaches
  it directly.
- **The high-score saver.** `SOLOMON'S KEY-HI` loads at `$0BD6` and lands
  in memory whole; find who calls it and whether it writes back to disk.
- **Music.** Port David Whittaker's driver (`$C135`, `$C154`, `$C3E7`) for
  a player on the page, one tune per level or per title screen.

## Before this game can be Silver

- `50-coverage` to 100 %, then `60-verify` over every claim.
- **A sample of the listing's comments on a proven model.** This run's
  model is not in `kit/models.json`, so the 32 comments the listing
  carries are unchecked; `kit/CHECKING.md` says what the maintainers do
  about that, and `game.json`'s `accuracy` stays empty until it is done.
- `media.json` lists all four items and every one is answered (the game as
  a packed part, the picture and the notes as data, the high-score file as
  saved), so a Silver run starts from a closed ledger.
- The `manual` link in `game.json` is empty: no scanned manual was found
  for this conversion.

## Article ideas, for a Silver run

- The four-band sprite multiplexer, drawn: what the room would look like
  if only eight sprites were allowed.
- The trainer's note that the original shipped with a hidden level
  editor, and what the editor does to a room.
- The fireball key that this crack took away, and whether the code is
  still there.
