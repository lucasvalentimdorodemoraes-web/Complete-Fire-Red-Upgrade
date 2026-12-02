# WIAR — DPE Integration Notes

## Confirmed relationship

Dynamic Pokémon Expansion (DPE) describes itself as a dynamic FireRed Pokémon-data insertion tool intended to be used alongside Complete FireRed Upgrade (CFRU). Its README explicitly recommends inserting DPE first and applying CFRU afterward.

The documented order matters because DPE enables expanded learnsets by default. Its `src/defines.h` warns that applying DPE without CFRU afterward can crash when selecting certain Pokémon, unless expanded learnsets are disabled or manually supported.

## DPE data locations

- `include/species.h`: expanded species constants.
- `include/base_stats.h`: species base-stat structure, including `type1` and `type2`.
- `src/Base_Stats.c`: per-species base stats and type assignments.
- `src/Learnsets.c`: expanded level-up learnsets.
- `src/Pokedex_Data_Table.c`: Pokédex entries.
- `scripts/make.py` and `scripts/insert.py`: ROM insertion/build process.

This gives WIAR a clear place to add the approved species typings after DPE is correctly inserted. It does not mean DPE has already been installed in the WIAR repository or applied to a ROM.

## ROM and build requirements

DPE expects a legally obtained FireRed USA 1.0 ROM named `BPRE0.gba` in its working folder. Its scripts use devkitARM and Python. The insertion process outputs `test.gba`; keep the original ROM untouched and work on a separate copy.

DPE's README also describes optional extraction of existing graphics from the user's ROM. Any graphics extraction or replacement must be done against the user's own ROM copy; no ROM file should be committed to the public WIAR repository.

## WIAR implementation order

1. Obtain and verify the user's own compatible FireRed USA 1.0 ROM outside the public repository.
2. Set up a private build workspace containing the DPE and CFRU source trees and the ROM copy.
3. Apply DPE to the ROM first.
4. Apply CFRU to the DPE-expanded ROM second, following the upstream instructions and checking the learnset configuration.
5. Confirm the expanded species, Pokédex, sprites/icons, cries and learnsets work in a clean build.
6. Add WIAR's species typings to DPE's `src/Base_Stats.c` data, then implement and test the Sound type and moves in CFRU.
7. Keep ROM outputs and proprietary ROM data out of the public GitHub repository.

## Current state

This is documentation only. DPE has not been copied into the WIAR repository, no ROM has been inserted or built, and no species typings have been changed.
