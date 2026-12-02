# WIAR — Sound Move Implementation Map

Branch: `wiar-dev`  
Status: source mapping only; no battle code or move data changed.

## Existing sound-move support found in CFRU

- `include/new/move_tables.h` already declares the `gSoundMoves` flag in `struct SpecialMoveFlags`.
- `assembly/data/move_tables.json` owns the `gSoundMoves` list. It currently includes sound moves such as Growl, Roar, Sing, Uproar, Hyper Voice, Bug Buzz, Echoed Voice, Boomburst and Overdrive.
- `src/battle_util.c` exposes `CheckSoundMove(move)`, which reads that flag.
- Move limitation checks call `CheckSoundMove(move)` and `CantUseSoundMoves(bank)`.
- `src/battle_script_util.c` contains `SetThroatChopTimer()`, which sets the existing sound-move lockout timer to 2 when the target is not already blocked.
- Sound move classification is independent of elemental type. WIAR's Sound-type moves should be added to the `gSoundMoves` list, but the existing list should not be replaced: non-Sound elemental moves can also be sound moves.

## Existing reusable move effects

CFRU already provides effects that may cover several approved WIAR moves without new effect IDs:

- `EFFECT_HIT`: ordinary damaging move.
- `EFFECT_SPECIAL_DEFENSE_DOWN_HIT`: damaging move with a chance to lower the target's Sp. Def.
- `EFFECT_FLINCH_HIT`: damaging move with a flinch chance.
- `EFFECT_ATTACK_DOWN_HIT`: damaging move with a chance to lower Attack.
- `EFFECT_SPEED_DOWN_HIT`: damaging move with a chance to lower Speed.
- `EFFECT_SPEED_DOWN`: lower Speed as a status move.
- `EFFECT_SPECIAL_ATTACK_UP_2`: raise the user's Sp. Atk by 2 stages.
- `EFFECT_RECOIL`: existing recoil family; exact fraction and battle-script behavior must be checked before using it for Vibrating Crash.
- `EFFECT_DEF_SPD_UP`: an existing combined Defense/Speed effect, not the Sp. Def/Speed combination WIAR's Rising Pitch requires. Do not use it as a substitute.

Move data also has an individual `split` field (`SPLIT_PHYSICAL`, `SPLIT_SPECIAL`, `SPLIT_STATUS`), so the approved split categories can be represented directly.

## Initial mapping of WIAR's 18 approved moves

This is an implementation assessment, not a change to the user's move designs.

| WIAR move | Likely implementation path |
|---|---|
| Sonic Burst | Existing ordinary hit effect |
| Resonant Wave | Existing Sp. Def-lowering hit effect |
| Echo Strike | Needs accuracy-stage bypass verification; do not assume generic hit does this |
| Shatter Tone | Existing flinch-hit effect |
| Vibrating Crash | Existing recoil effect may be reusable after confirming it is exactly 25% of damage dealt |
| Sonic Lance | Custom handling or a verified existing ignore-target-Sp. Def-boost mechanic |
| Dissonant Roar | Existing Attack-lowering hit effect |
| Frequency Break | Existing Speed-lowering hit effect |
| Mute Pulse | Reuse the existing Throat Chop sound-move lockout behavior if its duration/target rules match |
| Feedback | Custom conditional power based on the target's previous-turn move |
| Damping Wave | Existing guaranteed Speed-down status effect |
| Overtone | Custom conditional flinch check based on the target's lowered stat stages |
| Discordant Field | Custom field/side timer and damage modifier for opposing sound moves |
| Harmonic Focus | Existing +2 Sp. Atk status effect |
| Resonance Guard | Custom timer and damage reduction for incoming sound moves |
| Rising Pitch | Custom combined Speed + Sp. Def stage increase |
| Echoing Rhythm | Custom one-use power modifier for the user's next Sound-type move |
| Sonic Barrier | Custom protection check that blocks sound-wave moves only, not all attacks |

## Important distinction

The engine's existing `gSoundMoves` flag is a property of an individual move. The new elemental type `TYPE_SOUND` is a separate property stored in the move's `.type` field. Every new WIAR Sound-type move should be included in the sound-move list so sound-specific mechanics work, but existing sound moves of other elemental types must remain classified too.

## Next code work

1. Identify how the JSON move-flag tables are generated and compiled, then add new WIAR move constants and sound flags without shifting existing IDs unexpectedly.
2. Confirm the exact recoil fraction, accuracy-stage bypass support, and ignore-Sp. Def-boost support before assigning existing effects.
3. Implement the custom effects with battle-script/C changes and dedicated timers/flags where needed.
4. Add test cases for Throat Chop/Mute Pulse, Soundproof, opposing field reduction, one-use Echoing Rhythm, and Sonic Barrier's selective protection.
5. Only after the type ID and UI/icon audit is complete, connect these moves to the new Sound elemental type.

No battle code, move constants, effect IDs, sound flags, species data, or ROM files were modified for this document.
