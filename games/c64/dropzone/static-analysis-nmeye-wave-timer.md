# Static analysis: NMEYE / wave-timer / spawn-gating leads

Date: 2026-01-02
Author: Mistral Vibe (mistral-5-0-flash) static analysis pass
Purpose: Leads for a follow-up VICE session. No code changed; this document
records what the existing listing and symbol map already show about the three
areas requested. Everything below is traced from `listing.json` and
`symbols.json` as committed; nothing here has been confirmed live in the
emulator.

## 1. References to the NMEYE message string

### 1a. Message string table

- Label `message_strings` at **$39DE** (decimal 14814). The full string block
  lives at **$39CC–$3C2E**, copied at startup from **$3A2B–$3B49**.
- The creature-name sequence in that block is:
  `MAN, NEMESITE, SPORE, PLANTER, BLUNDER STORM, TRAILER, ANDROID, NMEYE, ANTI MATTER`.
- Source: `symbols.json` comment index 240; `listing.json` record at $39DE.

### 1b. Title-screen award entry

- NMEYE title icons are glyph codes **203 ($CB)** and **204 ($CC)** — two
  cells, like SPORE and BLUNDER STORM.
- Title-screen point value: **100**.
- Source: `DZ_MECH.titleAwards` embedded in `how-it-works.html` and
  `discoveries.html`; `facts.md` score table line 84.

### 1c. World glyph — NOT yet identified

- Only three world glyphs have been shape-matched to title glyphs so far:
  Android $5D↔$B8 (exact), Planter $2C↔$C7 (8/64), Nemesite $96↔$BC (8/64).
- **No world glyph has been matched to NMEYE title glyphs $CB/$CC.**
  Finding the in-play NMEYE glyph is an open lead.
- Source: `facts.md` "Score awards" section; `work/all-world-glyph-matches.json`
  (not committed — gitignored `work/`).

### 1d. Documented behaviour claim (unverified)

- `features.md` line 42: *"Nmeyes are sent when a wave takes too long;
  successive Nmeyes are harder; they drop bombs"* — status **open**.

## 2. Timer/counter comparisons that could represent "wave takes too long"

### 2a. `branch_on_wave_state` at $3198 — the primary candidate

Jump-table entry **$A92A**, called from the state 1 handler
(`step_state_one_counters` at **$092B**) at **$0933** every frame where
`$B842 < $B837`.

```
$3198  lda a_B852       ; threshold
$319B  bne b_31A0
$319D  jmp r_32A5       ; threshold == 0 → no spawn, return

$31A0  lda a_B8F6       ; mode flag
$31A3  beq b_31B0       ; flag == 0 → use quarter threshold

$31A5  lda a_B86A       ; counter
$31A8  cmp a_B852       ; counter vs threshold
$31AB  bcc b_31BD       ; counter < threshold  → SPAWN PATH
$31AD  jmp j_3244       ; otherwise skip

$31B0  lda a_B852       ; threshold
$31B3  lsr a
$31B4  lsr a            ; threshold / 4
$31B5  cmp a_B86A       ; (threshold/4) vs counter
$31B8  bcs b_31BD       ; threshold/4 >= counter → SPAWN PATH
$31BA  jmp j_3244       ; otherwise skip
```

### 2b. The variables involved

| Address | Role | How it is set |
|---|---|---|
| **$B852** | Spawn threshold | `init_activity_vars` at **$A313**: loads `$04`, replaces with `$08` when `$B8E7 < 3` (early waves), stores at **$A32D**. |
| **$B86A** | Activity counter | Written at **$32A2** from `$B880`; `$B880` is incremented at **$3277** (`inc a_B880`) inside the column-processing loop that starts at **$3244**. |
| **$B8F6** | Mode flag / secondary counter | Zeroed at **$A1D9** (wave init). Set to `$01` at **$2869** (after `update_column_state` call path). Incremented by `advance_counter_capped` at **$377F**, capped at `$4B`; returns `$09` when zero, `$0B` when `≥$4B`, else `$B8F6 >> 2`, stored to `$B8B0`. |

### 2c. Why this looks like "wave takes too long"

- `$B86A` accumulates column-processing iterations (`$B880` incremented per
  column processed in the loop at $325F–$329C, result stored to $B86A at
  $32A2). The more columns are processed without the wave ending, the higher
  `$B86A` climbs.
- The spawn path at `$31BD` is taken when `$B86A` is **below** `$B852` (or
  below `$B852/4` when `$B8F6 == 0`). This is an inverse relationship:
  spawning is *enabled* while the counter is low and *suppressed* once the
  counter reaches the threshold. Whether this is the "Nmeyes when a wave
  takes too long" trigger or a normal spawn-rate limiter is **not yet
  determined** — it needs a live VICE watch on `$B86A`, `$B852`, `$B8F6`
  during a long wave.
- `$B8F6` changing the threshold by 4× (via the two `lsr` at $31B3–$31B4)
  and also selecting the spawn parameter at **$3223** (`lda #$86` vs
  `lda #$1C` written to `$FB00,Y`) suggests `$B8F6` distinguishes two spawn
  modes — possibly "normal wave spawns" vs "pressure spawns when the wave
  stalls".

### 2d. Other counter comparisons in the state 1 handler

`step_state_one_counters` at **$092B** also runs these comparisons each frame,
any of which could be a wave-duration timer:

| Address | Comparison | Action when counter < limit |
|---|---|---|
| $092E | `$B842` vs `$B837` | Calls `jt_branch_on_wave_state` ($0933), `jt_reset_step_sequence` ($0936); increments `$B842` ($0943) |
| $0960 | `$B841` vs `$B837` | Calls `jt_target_27C4` ($0965); increments `$B841` by 2 ($0968–$096B) |
| $0971 | `$B83E` vs `$B837` | Calls `jt_init_from_tables` ($0976); computes new `$B83E` from `$B869>>2 + $B86D`, capped at `$12` ($0985–$099D) |

`$B837` is the shared limit. It is reset to `$FF` (along with `$B83A` and
`$B842`) at **$0952–$095A** when `$B83A` reaches `$20`.

## 3. Conditional spawning logic gated on elapsed time

### 3a. The spawn path at $31BD (inside `branch_on_wave_state`)

Reached only when the counter comparison at $31A8/$31B5 passes.

```
$31BD  ldy a_B846       ; start column index
$31C0  lda f_F980,y     ; column state byte
$31C3  and #$40         ; bit $40 = column occupied
$31C5  beq b_31D0       ; free column found → spawn
$31C7  iny
$31C8  cpy a_B85E       ; column limit
$31CB  bcc b_31C0       ; keep scanning
$31CD  jmp j_3244       ; no free column → skip spawn

$31D0  sty shared_index_53
$31D2  lda sid_v3_oscillator   ; random source: SID voice 3 oscillator ($D41B)
$31D5  and #$03
$31D7  tax
$31D8  lda table_3190,x        ; creature type selector: table = 09 3A 8F 8F
...         (random position math using $B823, $57)
$31E9  cmp #$28         ; position bound check (40)
$31EB  bcs j_3244       ; out of bounds → skip spawn
```

### 3b. What the spawn writes (per-column arrays, Y = column index)

| Destination | Value | Notes |
|---|---|---|
| `$F400,Y` | `table_3190[X]` where X = `$D41B & 3` | **Creature type selector.** Table at **$3190** = `09 3A 8F 8F`. |
| `$F600,Y` | `$0F` | |
| `$F480,Y` | `$80` | |
| `$F680,Y` | `$FF` | |
| `$F800,Y` | `$E0` | |
| `$F880,Y` | `$E0` | |
| `$F700,Y` | `($D41B & $1F) + table_3194[X]` | Table at **$3194** = `0C 30 18 38`. |
| `$F780,Y` | `$01` | |
| `$FB00,Y` | `$1C`, or `$86` when `$B8F6 ≠ 0` | Set at **$321C–$3225**. Mode-dependent spawn parameter. |
| `$F500,Y` | `$D41B & $3F` | Random. |
| `$F580,Y` | `$D41B & $01` | Random bit. |
| `$F980,Y` | `$40` | Marks column occupied (the same bit tested at $31C3). |
| `$FD80,Y` | `$01` | |
| `$FE00,Y` | `$0F` | |

### 3c. Leads for the VICE session

1. **Watch `$F400,Y` after a spawn** to learn which of the four
   `table_3190` values (`09`, `3A`, `8F`, `8F`) corresponds to which
   creature. Note that `8F` appears twice — two of the four random slots
   spawn the same type. If NMEYE is the "wave takes too long" creature, its
   type byte may be selected not here but in a different routine entirely.
2. **Watch `$B86A`, `$B852`, `$B8F6`** during a wave that is left running.
   Log when `$B86A` crosses `$B852` and whether spawns stop or change
   character at that point.
3. **Watch `$FB00,Y`** after spawns. The `$1C`/`$86` split on `$B8F6` may
   be the "successive Nmeyes are harder" parameter.
4. **Identify the NMEYE world glyph.** Title glyphs are `$CB`/`$CC`.
   Extend `work/match_all_world_glyphs.py` to cover all world charset
   glyphs against `$CB` and `$CC`.
5. **Check `advance_counter_capped` at $3776** (called from $3726): it
   increments `$B8F6` over time, which gradually shifts the spawn threshold
   and the `$FB00` parameter. This is the most literal "elapsed time" gate
   in the codebase found so far.

## Summary of addresses for quick reference

| What | Address |
|---|---|
| NMEYE message string block | $39CC–$3C2E (label `message_strings` at $39DE) |
| NMEYE title glyphs | $CB, $CC (codes 203, 204) |
| `branch_on_wave_state` | $3198 (jump-table entry $A92A) |
| Counter comparison (spawn gate) | $31A5–$31BA |
| Spawn path start | $31BD |
| Creature type table | $3190 (`09 3A 8F 8F`) |
| Spawn position table | $3194 (`0C 30 18 38`) |
| Threshold init (`init_activity_vars`) | $A313, store at $A32D |
| Counter `$B86A` write | $32A2 |
| Counter `$B880` increment | $3277 |
| Mode flag `$B8F6` zeroed | $A1D9 |
| Mode flag `$B8F6` set to 1 | $2869 |
| `advance_counter_capped` (increments $B8F6) | $3776, increment at $377F |
| State 1 handler (`step_state_one_counters`) | $092B |
| Wave parameter tables | $A134–$A19C (7 tables, 15 bytes each, indexed by $B8E7) |
