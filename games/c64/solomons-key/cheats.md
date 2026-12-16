# Solomon's Key — cheats

What this image offers, and what each does. The options were left off for
this run; the record is here so a later run knows what it avoided.

## The trainer (Nostalgia `+4HI`, by "Didi")

The trainer menu appears after the cracktro. Keys toggle each option
between `N` and `Y`; `RETURN` starts the game.

| Key | Option |
|---|---|
| F1 | Infinite lives |
| F3 | Infinite time and bonus |
| F5 | Invincibility |
| F7 | Level skip with the left arrow |
| F8 | Enable editor mode |

The menu itself warns that any selected option disables the high-score
saver. F8 uncovers the level editor the original game already had.

## Keys the trainer mentions

| Key | Effect |
|---|---|
| C= | Commit suicide, in play |
| RUN/STOP | Enter editor mode, once F8 has enabled it |
| C= | Switch between one and two players, at the title screen |
| S | Save the high-score table to disk, at the title screen |

## The editor, as the trainer describes it

| Key | Effect |
|---|---|
| F1 / F3 | Move the cursor left / right |
| F5 / F7 | Move the cursor down / up |
| P / N | Increase / decrease the block under the cursor |
| `*` | Put the block |
| Q | Leave the editor and continue |

The C64-Wiki page adds that the cursor is invisible until `N` is pressed,
`C` shows the cursor's position, `1` places an object under a block and
`2` places an invisible object, and that the levels called `HI` and `ST`
crash the game unless they are entered from the game's own routine.

## POKEs, from the C64-Wiki page (not tested here)

- `POKE 2213,234` and `POKE 2214,234` for more lives.
- `SYS 2063` to restart the game.
