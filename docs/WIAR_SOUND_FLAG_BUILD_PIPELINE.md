# WIAR — Sound Flag Build Pipeline Findings

## How the CFRU compiles move flags

The move flags in `assembly/data/move_tables.json` are not handwritten C tables. `scripts/build.py` processes that JSON through `ProcessSpecialFlagFile()`:

1. It reads each named JSON list.
2. It creates a generated C source file for `gSpecialMoveFlags[MOVES_COUNT]`.
3. Each listed move receives the corresponding bitfield, such as `.gSoundMoves = TRUE`.
4. It compiles the generated C file and removes the temporary source.

This means new WIAR moves can be registered as sound moves by adding their move constants to the existing `gSoundMoves` array in the JSON, once their constants are defined. The generator wraps named move constants in `#ifdef`, but that is not a substitute for defining the move and its move data.

## Sound-move behavior already present

- `CheckSoundMove()` reads the generated `gSoundMoves` bit.
- Move restrictions consult `CheckSoundMove()` and `CantUseSoundMoves()`.
- The Throat Chop timer is set to 2 turns through `SetThroatChopTimer()`.
- The existing sound-move list includes both damaging and status moves, and moves of several elemental types.

## Consequences for WIAR

- Add every new WIAR Sound-type attack to `gSoundMoves` so it participates in sound-specific behavior.
- Do not automatically add every move that has the Sound elemental type if its design is not an audible sound; the current WIAR list's 18 attacks are intended to be sound moves.
- Do not change the existing list or assume the Sound type alone activates Soundproof/Throat Chop behavior.
- Add new move constants and `gBattleMoves` entries in a coordinated change, avoiding renumbering existing move IDs.

## Current status

This is a source/build-pipeline finding only. No JSON flags, move constants, move data, battle scripts, or ROM files were changed.
