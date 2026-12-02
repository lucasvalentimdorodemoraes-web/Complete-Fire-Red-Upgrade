# WIAR — CFRU Type System Audit

Branch: `wiar-dev`  
Status: source audit only; no gameplay code changed.

## Confirmed structure

- Type IDs are defined in both `include/pokemon.h` and `include/constants/pokemon.h`.
- Current named battle types run from Normal (`0x00`) through Dark (`0x11`), with internal values `TYPE_ROOSTLESS = 0x13`, `TYPE_BLANK = 0x14`, and Fairy `TYPE_FAIRY = 0x17`.
- `NUMBER_OF_MON_TYPES` is currently `TYPE_FAIRY + 1`. Adding Sound requires a deliberate ID/layout decision; the apparent gaps must not be assumed free.
- `src/defines_battle.h` treats Mystery, Roostless and Blank as special/blank types through `IS_BLANK_TYPE`.
- `src/Tables/type_tables.h` contains the C type-effectiveness matrix. Its dimensions are tied to `NUMBER_OF_MON_TYPES`.
- `strings/type_names.string` defines `gTypeNames`; the maximum type-name length is 6, so the approved name “Sound” fits.
- `assembly/data/type_tables.s` defines `gMoveMenuInfoIcons`. It contains the type-icon offsets, including Fairy at its current index, plus move-menu labels. A Sound icon needs a real graphic/offset and a matching table entry; simply adding a type constant is insufficient.
- `src/Tables/battle_moves.c` stores each move's `.type` and individual `.split` (Physical, Special, Status). The engine can therefore represent WIAR's approved move categories without changing the split model.
- `include/pokemon_summary_screen.h` stores the two displayed Pokémon types in `monTypes[2]`; the summary UI and battle UI still need tracing to ensure the new type is rendered correctly.

## Important expansion dependency

The CFRU repository README points to Dynamic Pokémon Expansion (DPE) for Pokémon expansion. The current CFRU tree does not expose the full per-species base-stat/type data as a normal source table in the paths audited so far; this must be resolved through the documented DPE insertion workflow before assigning WIAR species types. DPE is not integrated merely by copying its repository over CFRU.

## Sound type work still required

1. Trace every consumer of type IDs, including battle calculations, type names, move-menu icons, summary screen, battle healthbox/type indicators, Hidden Power, Arceus plates/forms, type-changing moves/abilities, and any AI logic.
2. Confirm the correct unused ID and all alignment/padding requirements from the upstream engine and build scripts.
3. Add Sound to both type-constant headers and the type-name string table in a consistent layout.
4. Add the approved Sound effectiveness matchups to the full matrix, preserving the user's approved chart.
5. Add a dedicated Sound icon graphic and update the icon offset table.
6. Complete the DPE-first, CFRU-after insertion workflow and then add the approved Sound typings to the expanded species data.
7. Only then implement the 18 approved Sound moves and their custom battle effects. Some require new battle-script/C logic; move data alone is not enough.

## Safety of current work

No type IDs, effectiveness values, battle scripts, move data, species data, or binary graphics were modified in this audit. No ROM was added to the repository. The ROM and build environment requirements in the upstream README remain applicable.
