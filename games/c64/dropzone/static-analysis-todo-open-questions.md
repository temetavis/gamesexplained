# Static analysis: TODO.md open questions

Date: 2026-01-02
Author: Mistral Vibe (mistral-5-0-flash) static analysis pass
Purpose: Leads for a follow-up VICE session, addressing the open questions
in `TODO.md`. All findings are traced from `listing.json` and `symbols.json`
as committed; nothing here has been confirmed live in the emulator.

---

## 1. Panel-font bytes $B5C9–$B7C2 — no direct writer found (confirms TODO)

**Confirmed:** No `STA`/`STX`/`STY` instruction in the listing directly
targets any address in $B5C9–$B7C2.

The only related routine is **`setup_clear_b590` at $3629** (jump-table entry
$A97B, called from $09E3 and $0BFF):

- Sets pointer $4A/$4B = $B590
- Clears 17 bytes (Y=$10 down to 0) at each of 26 stride-$18 blocks
- Block starts: $B590, $B5A8, $B5C0, $B5D8, ... $B7E8
- **This covers $B5C9–$B7C2** (blocks 3 through 25 fall in this range)

But this is a one-time clear at setup. The TODO says these bytes are
"runtime-changed" — something modifies them during gameplay. No indirect
writer (via `(zp),Y` with pointer $B5xx–$B7xx) was found either. The only
pointer setup with high byte $B5/$B6/$B7 in the entire listing is the
$3629 routine above.

**Lead for VICE:** Set a write watchpoint on $B5C9–$B7C2 during gameplay to
catch the runtime writer.

---

## 2. $CE00–$CFFF stripe pattern — outside tracked regions

**Confirmed:** No records exist in `listing.json` for $CE00–$CFFF. This
address range is outside the tracked code/data regions.

The value `$CE` appears as a **$D018 register write** (VIC memory control)
in three IRQ handlers:

| Address | Label | Context |
|---|---|---|
| $8736 | `irq_band_title_b` | Sets $D018=$CE, $D016=$08 — title/HoF band |
| $8BBB | `irq_band_title` | Sets $D018=$CE — title band |
| $905F | `irq_frame_driver` | Sets $D018=$CE, VIC bank 3 — main frame driver |

$D018=$CE decodes as: screen RAM at $3000, charset at $3800 (within VIC
bank 3, which is at $C000–$FFFF when $DD00 bits 0-1 = 3). So the "stripe
pattern" at $CE00–$CFFF lives in the VIC bank 3 screen/charset area that
the runtime uses but the listing does not track.

**Lead for VICE:** Dump $CE00–$CFFF from a live snapshot during title vs.
gameplay to see when the stripe pattern appears and what draws it.

---

## 3. State semantics — state 5 handler identified

The dispatcher at **$0874** (`dispatch_game_state`) reads $B8B6 and chains
through handlers (each `cmp`/`jsr` pair re-reads $B8B6, so handlers can
rewrite the state to chain within one pass):

| State | Handler | Address | Semantics |
|---|---|---|---|
| 0 | `init_state_zero` | $08C7 | Full init, then sets state=1 (verified) |
| 1 | `step_state_one_counters` | $092B | Counter-driven gameplay (partially read) |
| 2 | `run_state_two_sequence` | $09D6 | Timed sequence with message printing (partially read) |
| 3 | `run_state_three_sequence` | $0B33 | Life loss (verified) |
| 4 | `enter_hall_of_fame` | $0C0B | HoF entry (verified) |
| 5 | `jump_state_five_handler` | $A9CC → $8FB4 | **See below** |
| ≥6 | — | $08BA | Resets to state 0 |

### State 5 handler at $8FB4 (new finding)

```
$8FB4  lda vic_control1
$8FB7  and #$EF           ; Clear bit 4 (screen blank)
$8FB9  sta vic_control1
$8FBC  jsr jt_disable_screen_and_irq
$8FBF  ldx #$D8 / ldy #$DC ; Clear pages $D8-$DB
$8FC3  jsr jt_clear_memory_pages
$8FC6  ldx #$F0 / ldy #$F4 ; Clear pages $F0-$F3
$8FCA  jsr jt_clear_memory_pages
$8FCD  ldx #$44 / ldy #$48 ; Clear pages $44-$47
$8FD1  jsr jt_clear_memory_pages
$8FD4  jsr build_title_charset
$8FD7  lda #$08
$8FD9  jsr jt_print_message       ; Message 8
$8FDC  jsr jt_run_message_sequence
$8FDF  ...sets IRQ vectors to $905F/$A919...
$8FEB  ...copies $4518→$F118, $4590→$F190 (256 bytes each)...
$8FFA  lda #$0F / jsr write_color_ram_b
$9000  ...zeroes $B971-$B978...
$9019  lda #$61 / sta $F293 / sta $B913
$9021  lda #$7C / sta $F294 / sta $F295
$9029  lda #$7F / sta $F2BB / sta $F2BC / sta $F2BD
$9034  lda #$0C / sta $B912
$9039  lda #$00 / sta $B911
$903E  lda #$01 / sta $B802
$9043  ...waits for raster $C0...
$904A  jsr jt_disable_cia_irq
$904D  lda #$28 / sta vic_raster
```

**Assessment:** State 5 clears the screen and runtime areas, rebuilds the
title charset, prints message 8, and sets up title-screen IRQ vectors. This
is the **return-to-title / attract-mode transition**. It is reached from
$08AD in the dispatcher when $B8B6=5. The state is likely entered after
game over or mission completion to return to the title screen.

---

## 4. Terrain codes $C8–$EF and scrolling — partial findings

### Scrolling mechanism (new finding)

**`compute_scroll_bits` at $3652:**

```
$3652  lda a_F47F         ; Read scroll position
$3655  clc
$3656  adc #$04           ; Add 4
$3658  sta zp_41_shared   ; $41 = $F47F + 4
$365A  and #$07           ; Low 3 bits
$365C  eor #$07           ; Invert
$365E  sta a_B88A         ; $B88A = (~($F47F+4)) & 7 — fine scroll value
$3661  lda zp_41_shared
$3663  lsr a / lsr a / lsr a  ; Divide by 8
$3666  cmp a_B91C         ; Compare with previous coarse scroll
$3669  beq r_36B5         ; Skip if unchanged
$366B  sta a_B91C         ; Store new coarse scroll
$366E  ...updates panel glyph table...
```

The IRQ handler **`irq_band_vic_setup` at $15F9** writes $B88A to $D016
(VIC horizontal fine-scroll register):

```
$1602  lda a_B88A
$1605  ora #$10           ; Set bit 4 (multicolor mode?)
$1607  sta vic_control2   ; $D016
```

So scrolling is: $F47F is the master scroll counter; $B88A is the fine
scroll (0-7 pixels) written to $D016; $B91C is the coarse scroll (character
columns) used to update the panel.

**Lead for VICE:** Watch $F47F during gameplay to see how it increments
and how $B88A/$B91C derive from it. The terrain code assignment per column
($C8-$EF) is not yet traced.

---

## 5. Unassigned areas $A787–$A909 — content identified

### $A787–$A789 (3 bytes)
Label `gap_a787`. Zero bytes in the listing; hand-over snapshot holds
`3C D3 19`. No reads found.

### $A78A–$A7BA (49 bytes) — `decode_table_area_a78a`
Repeating 2-bit pixel patterns: `06 06 46 06 46 06 46 06 26 06 46 66 ...`
Values $06/$26/$46/$66 are 2-bit-per-pixel bitmap rows. A VICE read at
$A7A7 (index $E7, value $66) was observed through $1A4B. This is part of
the decode table area based at $A6C0.

### $A7F0–$A890 (161 bytes) — `copied_data_a7f0`
Matches hand-over $9714–$97B4. Content looks like **glyph/tile index
sequences**:
```
09 00 0a 0b 2c 00 00 00  2d 2e 00 00 2f 30 00 00
31 32 00 00 33 00 00 34  35 36 37 38 39 3a 3b 3c
3d 3e 3f 40 41 00 00 42  43 44 45 46 47 48 49 4a
4b 4c 4d 4e 4f 00 00 50  51 52 53 54 55 56 57 58
59 5a 5b 5c 2c 00 00 00  33 00 00 67 41 00 00 65
...
cb cc 00 00 cd ce 00 00  cf
```
Sequential byte values with $00 padding — resembles a tilemap or sprite
frame index table. **No reader established.**

### $A899–$A909 (113 bytes) — `copied_data_a899`
Matches hand-over $97BD–$982D. Content:
```
d4 d5 d6 d7 d8 d9 da db  dc dd de df 00 00 e0 e1
e2 e3 e4 e5 e6 e7 e8 e9  ea eb ec ed 00 00 ee ef
f0 f1 f2 f3 f4 f5 f6 f7  f8 f9 fa 5d 00 00 00 5e
5f 00 00 60 61 00 00 62  63 00 00 5d 00 00 00 67
...
```
More sequential glyph indices. Note `$5D` appears — this is the Android
world glyph. **No reader established.**

**Lead for VICE:** Set read watchpoints on $A7F0–$A890 and $A899–$A909
during title screen and gameplay to find the consumer.

---

## 6. Sprite rows $5B6D–$5B7E — writer found

The routine at **$3131** (no label) writes the six 3-byte rows:

```
$3131  lda a_B8E4
$3134  asl a / asl a        ; Y = $B8E4 * 4
$3136  tay
$3137  lda #$7E
$3139  sta sprite_struct_table       ; $5B6D = $7E
$313C  sta sprite_struct_last_row    ; $5B7C = $7E
$313F  lda sprite_struct_source_30de,y
$3142  sta sprite_struct_row2_start_5b70  ; $5B70 = table_30de[Y]
$3145  lda sprite_struct_source_30df,y
$3148  sta sprite_struct_row3_start_5b73  ; $5B73 = table_30df[Y]
$314B  lda sprite_struct_source_30e0,y
$314E  sta sprite_struct_row4_start_5b76  ; $5B76 = table_30e0[Y]
$3151  lda table_30e1,y
$3154  sta sprite_struct_row5_start_5b79  ; $5B79 = table_30e1[Y]
```

Then a conditional fill loop ($3157–$3171): if $FBFD is nonzero and < 9,
fills $5B70+ with $FF at stride 3 for $FBFD iterations (table_30d5 lookup).
If $FBFD=0, checks SID oscillator >= $FD and sets $FBFD=8.

The source tables are at **$30D5–$30E1**. The VIC sprite slot is $5B40
through pointer $6D (per TODO). The game-level consumer of $5B6D–$5B7E
remains unknown.

**Lead for VICE:** Watch reads of $5B6D–$5B7E to find the consumer. Check
what $B8E4 selects (it indexes the source tables by *4).

---

## 7. Second-stage copy $A6A3–$A73E → $0334–$03CF — source is code, not data

**Finding:** The range $A6A3–$A73E in the current listing is **code**, not
data. At $A6A3:

```
$A6A3  bd ce a5   lda $A5CE,x
$A6A6  99 00 fa   sta $FA00,y
$A6A9  c9 21      cmp #$21
$A6AB  a9 50      lda #$50
$A6AD  90 02      bcc +2
$A6AF  a9 10      lda #$10
$A6B1  99 80 f9   sta $F980,y
...
```

And $A6C0 is `decode_table` (indexed data table). No direct writers to
$0334–$03CF were found. The only pointer setup with high byte $03 is at
**$965D** (`lda #$03 / sta $43`), but $43 is `shared_index_43`, not a
pointer high byte — it's used as a loop counter in that routine.

**Assessment:** The TODO's copy source/destination may refer to a
runtime-relocated code block (the game may copy code from $A6A3 to $0334
at startup for execution from the stack page area). This needs a VICE
trace of startup memory writes to $0334–$03CF.

**Lead for VICE:** Watch writes to $0334–$03CF during boot to identify
the copy routine and the execution site.

---

## 8. Score-table codes — call sites mapped

`add_score_award` at **$38E9** is reached via `jsr $A91E` (the first entry
of the central jump table, which is `jmp add_score_award`). The X register
carries the award code. Seven call sites found:

| Call site | X value | Award code | Table value | Context |
|---|---|---|---|---|
| $091F | $00 | 0 | 0 | After `jt_target_3795`, before CIA setup — init path |
| $0A4A | $80 | $80 (preset) | caller-set | State 2 sequence, after screen write |
| $0B3D | $08 | 8 | 10 | State 3 (life loss) — **confirms +10** |
| $1B9A | $B8D0 | variable | variable | Dynamic code from $B8D0 |
| $1BEC | $09 | 9 | 100 | After `dec $B8DC` |
| $2929 | $80 | $80 (preset) | caller-set | After `sta $B8D4` |
| $2935 | $07 | 7 | 500 | Before reading $B856 |

The 12-entry table at $3968 decodes as (codes 0–11):
**0, 750, 250, 0, 0, 50, 150, 500, 10, 100, 0, 250**

**Observed live (from facts.md):**
- Code 5 = 50 (Android)
- Code 6 = 150 (Planter, also Nemesite second award)
- Code 9 = 100 (Nemesite first award)
- Code 8 = 10 (life loss)

**Not yet observed:** codes 1 (750), 2 (250), 3 (0), 4 (0), 7 (500),
10 (0), 11 (250). Call site $2935 uses code 7 (500) — this is a concrete
lead for what pays 500. Call site $1B9A uses a dynamic code from $B8D0.

**Lead for VICE:** Watch $B8D0 at $1B9A and the $2935 call site during
gameplay to identify which events pay 500 and the variable awards.

---

## 9. $8E50 caller of copy_hof_charset — context identified

`copy_hof_charset` at **$8393** copies 20 stride-$40 source/destination
pairs from $AB00+X to $E808+Y, for two passes (X and Y advance by $20 with
carry propagation between passes).

Two call sites:

### $8290 (verified — 31-call/1,240-store pattern)
```
$828B  ldx a_B906      ; X from $B906
$828E  ldy zp_45_shared ; Y from $45
$8290  jsr copy_hof_charset
$8293  inc zp_45_shared
$8295  ...updates $B906/$B907 with $B904/$B905...
$82A8  cmp #$1F
$82AA  bcc b_828B      ; Loop 31 times
```

### $8E50 (unverified — new finding)
```
$8E45  jsr show_title_or_hof
$8E48  lda #$00
$8E4A  sta zp_47_shared
$8E4C  ldx zp_47_shared  ; X = $47 (loop counter)
$8E4E  ldy zp_47_shared  ; Y = $47 (same value!)
$8E50  jsr copy_hof_charset
$8E53  inc zp_47_shared
$8E55  lda zp_47_shared
$8E57  cmp #$1F
$8E59  bcc b_8E4C       ; Loop 31 times
$8E5B  ...color RAM writes...
$8E6A  jsr sort_and_draw_hof_entries
$8E6D  jsr print_banner_c
```

**Key difference:** At $8290, X and Y come from **different sources**
($B906 and $45). At $8E50, **both X and Y come from the same counter
$47**. Since copy_hof_charset reads from $AB00+X and writes to $E808+Y,
using the same value for both means source and destination advance in
lockstep — this may be a simplified or different-mode copy.

The $8E50 call site runs after `show_title_or_hof` and before
`sort_and_draw_hof_entries` — this is the **HoF display setup path**.

**Lead for VICE:** Compare the actual source/destination addresses used
during the $8E50 call loop vs. the $8290 call loop.

---

## 10. Simultaneous direction inputs — partial findings

### Input scanning routine at $9B26

```
$9B26  lda #$0F
$9B28  sta cia1_port_a    ; $DC00 = $0F (select joystick rows)
$9B2B  lda cia1_port_a    ; Read joystick port
$9B2E  and #$0F           ; Keep 4 direction bits
$9B30  sta a_B929         ; $B929 = raw direction bits (active-low)

$9B33  lda #$10
$9B35  sta cia1_port_a    ; $DC00 = $10 (select fire row)
$9B38  lda cia1_port_a
$9B3B  and #$10           ; Keep fire bit
$9B3D  lsr x4             ; Shift to bit 0
$9B41  sta a_B92A         ; $B92A = fire button (0 or 1)

; Keyboard scan on odd frames only:
$9B44  lda frame_counter
$9B46  and #$01
$9B48  beq r_9BA6         ; Skip on even frames
$9B4A  ...keyboard matrix scan via $DC00/$DC01...
```

### How $B929 (directions) is consumed

C64 joystick bits are **active-low** (0 = pressed). Bit layout:
bit 0=up, bit 1=down, bit 2=left, bit 3=right.

| Reader | Instruction | Tests |
|---|---|---|
| $0DA6 | `and #$0F / eor #$0F / beq` | Any direction pressed? |
| $10D5 | `lsr/lsr/and #$01` | Bit 2 (left) after shift |
| $10F5 | `and #$04 / bne` | Bit 2 (left) — branches if NOT pressed |
| $1103 | `and #$08 / bne` | Bit 3 (right) — branches if NOT pressed |
| $1701 | `and #$03 / eor #$03 / beq` | Both up+down NOT pressed? |
| $17AA | `and #$08 / bne` | Bit 3 (right) |
| $17B7 | `and #$04 / bne` | Bit 2 (left) |
| $1811 | `and #$0C / eor #$0C / beq` | Both left+right NOT pressed? |
| $9384 | `and #$0F / cmp $41` | Compare full byte |
| $9396 | `and #$0F / asl / ora #$01 / sta $B802` | Convert to sprite state |

### Simultaneous left+right analysis

- **$1811** (`and #$0C / eor #$0C / beq`): branches when *neither* left
  nor right is pressed. When *either or both* are pressed, falls through
  to $181A. **Does not distinguish left-only, right-only, or both.**
- **$1701** (`and #$03 / eor #$03 / beq`): same pattern for up+down.
- **$10F5/$1103**: test left and right **independently** — if both are
  pressed, both tests see their bit as 0 (pressed).
- **$9396**: `and #$0F / asl / ora #$01` — the raw 4-bit value (with both
  bits clear for left+right) is shifted and stored to $B802. A
different value results vs. either direction alone.

**Assessment:** Some code paths treat left+right as a single "horizontal
pressed" condition ($1811), while others test each bit independently
($10F5, $1103). The net effect of holding both depends on which reader
is active in the current game context. This cannot be resolved
statically — it needs a live test.

**Lead for VICE:** Hold left+right and up+down simultaneously, watch
$B929 and $B802, and observe hero movement.

---

## Summary of new leads for VICE session

| # | Question | Key addresses | What to watch |
|---|---|---|---|
| 1 | Panel-font writer | $B5C9–$B7C2 | Write watchpoint during gameplay |
| 2 | $CE00 stripe | $CE00–$CFFF | Dump from live snapshot, title vs. play |
| 3 | State 5 | $8FB4 | Confirm return-to-title transition |
| 4 | Scrolling | $F47F, $B88A, $B91C, $D016 | Watch scroll counter during play |
| 5 | Unassigned data | $A7F0–$A890, $A899–$A909 | Read watchpoints |
| 6 | Sprite rows | $5B6D–$5B7E, $B8E4 | Read watchpoints, check $B8E4 |
| 7 | Second-stage copy | $0334–$03CF | Write watchpoint during boot |
| 8 | Score codes | $1B9A ($B8D0), $2935 (code 7=500) | Watch during scoring events |
| 9 | $8E50 HoF copy | $8E4C–$8E59 | Compare X/Y sources vs. $8290 caller |
| 10 | Simultaneous dirs | $B929, $B802, $9396 | Hold left+right, watch hero |
