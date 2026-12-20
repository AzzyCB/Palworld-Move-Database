# Palworld 1.1 move database · R23

## R23 · Shield damage and encounter sequence

### Which hits count at full power?

The raw records confirm that Hartalis’s mounted and raid shields skip the per-hit multiplier. Extreme Astralym’s elemental shield applies it to ordinary skill hits. Astralym’s breakable Paldium Explosion wing uses the Hartalis rule. The two Astralym targets are separate objects.

Select a target under **Shield comparison** in the power view. Click **Shield** to sort the chosen contact examples, or enter landed hits in a move’s calculator. The regular estimate, condition filters and highest/lowest example selection continue to use ordinary power. Export CSV includes the selected target and score range. The full analysis package includes Shield_contact_scores.csv for all modeled examples, Shield_flags.csv for the checked template settings and Astralym_breaks.csv for the event decisions.

Scores compare the same set of accepted direct contacts. They do not predict whether a projectile will land or how much HP a shield will lose. The comparison holds attacker stats and other modifiers constant and uses the move’s element. It excludes status damage, partner rank, type-specific overrides, buffs and the extra attacker factors on the Astralym path. Alternate damage records, redirected stages and attacks requiring a character need individual checks. The classification of the move itself still refers to damage against ordinary targets.

| Target | Collision rate | Matching weakness | Other element |
| --- | --- | --- | --- |
| Mounted Hartalis | Skipped | No weakness | 1× |
| Raid and Ultra Hartalis | Skipped | 2× | 0.8× |
| Extreme Astralym elemental barrier | Applied | 2× | 0.1× |
| Paldium Explosion wing | Skipped | No weakness | 1× |

Hartalis score = sum of each internal stage power × registered contacts × barrier element factor. Astralym barrier score also includes the stage’s hit rate. A special record with bApplyNativeDamageValue set bypasses the additional rate path. Regular skill records start with this flag clear.

### Magma Laser and Flare Storm

Before the barrier element factor, one beam hit counts as 700 against Hartalis and 350 against Astralym. Each registered magma pool tick contributes 700 or 35 respectively. Several visible pools share a filter. Flare Storm’s ten contacts total 2,000 or 200. Ten vortex hits therefore outrank one or two Magma Laser contacts on Hartalis. Three combined beam and pool contacts give 2,100 and reverse the ranking. A single accepted beam hit outranks the ten vortex hits in the Astralym comparison. The comparison assumes identical attacker factors.

Nightmare Ray and Nightmare Bloom are an extreme example. At base rank before any partner bonus, a contact gives a score of 600 on the Hartalis path and 3.75 on the Astralym path before element. The move-specific partner multiplier enters the same collision-rate field. Hartalis skips that particular bonus too. The rate-enabled path can use it when loaded. Never assume all 160 contacts hit a shield.

### Defense and capacity

An accepted hit starts with an attack quantity prepared before receiver selection. A common move branch multiplies internal power by the attacker’s adjusted attack value. The shield reads that quantity, applies its own element factor and multiplies by rates selected for the attacker and owner from shared settings. Hartalis uses the result directly. The native code subtracts it and clamps remaining HP between zero and maximum. Hartalis’s Defense and rider Defense are absent from that calculation. A pure Defense increase should not increase barrier durability. Increasing Hartalis max HP by 20% does increase its mounted starting pool by 20%. A passive modifying the incoming attack separately needs its own check.

Astralym’s elemental shield also processes collision rate, attacker element and other attacker effects. A direct character Defense divisor is absent from the shield calculation. This does not prove that every possible passive is ignored. Shield scores are comparisons, and the internal pool is not equivalent to displayed character damage.

### Extreme Astralym

The game schedules a shield at or below 80% and another at or below 40% HP. It waits for a free action slot and can defer the cast during a pending return. The first draw is uniform over nine elements. Every later draw advances by a random 1–8 modulo 9. Only the immediately previous shield is excluded. The first can return on the third draw. Grass and Ice both take Fire, so the weakness can repeat.

Breaking the 80% barrier requests a knockdown and return warp. Breaking the scheduled 40% barrier immediately requests one new barrier instead. Breaking the extra barrier requests the knockdown and return warp. A timeout releases the attack and exits the break handler without requesting an extra barrier. Timing out at 80% does not count as a break, but the scheduled activation count still advanced. Every new barrier action starts its own 30-second release timer after setup. The call requests the replacement immediately. Animation and networking can affect visible timing.

### Hartalis raid

Phase one has two barrier thresholds, 50% and 25%. A random Grass/Water choice flips after the first barrier. Bring Fire and Electric. Phase two uses Neutral at 25%, weak to Dark. The Ultra child adds two phase-two Purge actions at 100% and 50%. A break requests a knockdown. A timeout follows the release path. The 15-second timer is separate from the boss HP thresholds and the visual changes at 66% and 33% shield HP.

### How this was verified

- The R22 raw scan contains 12 packages in 24 parts. All part lengths and hashes matched the manifest. The native reports share build SHA-256 034664F448E5F425A3BC6418E333DFAE04671A861B9DFB699BB87E4BDB3AE1C2. This is a static analysis of those files. There was no live combat measurement.
- The field setter for bApplyAttackerDamageRates writes byte +0xD4. The constructor clears it. The native property order places it at serialized index 7. The mounted component in part 020 and wing in 024 write indices 2, 3 and 18. The raid parent in 018 writes 3–6 and 18. The Grass and Water children in 014 and 016 override only index 4. Astralym in 022 writes 3–7 and 18, with index 7 equal to one. The old mapping incorrectly suggested an empty EffectSlot.
- The common builder writes DamageRatePerCollision at +0xB0. The skill calculation at 0x2CFECB0 reads the element and calls 0x33BBC20. The complete helper selects settings at +0x30/+0x38 and +0x34/+0x3C based on actor classification, with a 1.0 fallback. It has no Defense lookup. At 0x2CFED94 a cleared flag returns the product. A set bApplyNativeDamageValue at +0xDB also skips the additional path. Otherwise 0x2CFEDAE applies +0xB0 before further attacker modifiers. Subtraction and clamping occur at 0x2D0FE4F–0x2D0FE72.
- The Extreme AI in raw part 008, export 3, has 679 serialized script bytes and 507 virtual bytes. OnBarrierActionBreak enters at 365. Release exits to 504. A break enters 384, tests BarrierActivateCount ≥ 2 and the inverse of bRebarrierDone, and chooses the new pick at 173 or pending return at 349. The replacement sets bRebarrierDone. The latter route jumps to the LargeDown request at 10. The action in package 30 of the partner export distinguishes break (false) from release (true).

## R20 · Partner moves and shield capacity

Open **Partner skills & shields** to enter Hartalis’s max HP, compare cooldowns or estimate beam power. The numbers come from the partner export, an earlier raw parameter table and matching Windows code reports. These findings have not been measured in combat.

### Mounted Hartalis

- At activation the server takes Hartalis’s maximum HP, converts it to a floating-point number and multiplies by 300. The shield receives that many internal HP units and a 15-second timer. A 10,000 max HP Hartalis starts with 3,000,000 units, even if injured. Changing only max HP by 20% changes the initial pool by 20%.
- Neither Defense stat appears in this calculation. See R23 for the confirmed per-hit paths. Keep maximum HP fixed when testing Defense. The displayed damage a shield can absorb cannot be inferred from this multiplier alone.
- The assigned cooldowns for partner levels 1–5 are 150, 120, 90, 60 and 30 seconds. The generic skill row has a separate 5-second default. The actor's 30-second lifetime is separate from the 15-second active timer.
- In the 231-package export, package 2, BP_Action_Coop_Barrier, CrateBarrier at 883–1087 supplies SetParam. Package 143 at 2446–2568 sets maximum HP and schedules AbortBarrier. Package 136 handles the break. Package 225 defines UniqueRide_Barrier. In the earlier DT_PartnerSkillParameter export, LegendDeer at byte 148624 references that name and contains the five override values.

### Bellanoir and Libero

The evidence favors ordinary casts receiving the same bonus as commanded casts. The hit path uses the attacker's matching move ID and a rank lookup. It contains no visible check for command source or cooldown. A live check is still useful because the reports do not show when the component receives its rank array. There is no evidence for applying this factor twice or transferring it to another species.

- The owned NightLady row at offset 106032 specifies Nightmare Ray (235). NightLady_Dark at 106081 specifies Nightmare Bloom (234). Both contain 1.1, 1.3, 1.6, 2 and 2.5. Five related boss and raid rows have the same array. Shared parameters alone do not demonstrate which partner actions bosses use.
- The old mapping decoded only three rows in package 227. We cross-checked their IDs with package 231, then read all seven rows from the earlier raw DT_PartnerSkillParameter export. Its array label in the older mapping is unreliable. The damage interpretation also uses the native move lookup and the published skill descriptions.
- On the matching Windows build, the attack path at 0x2DE65EE–0x2DE662B passes the move ID to 0x2CDA320 and multiplies the attack's power rate by the result. The lookup compares two IDs and a list. A match leads to 0x2CD6680, which checks the owner and uses a one-based index to load a float. Unmatched IDs or invalid ranks fall back to 1.0. The earlier Wing Check 1.1, Status 0.7.1 and Status 0.8 reports share the same executable digest.
- At level 5, 600 × 0.00625 × 2.5 gives 9.375 nominal power per accepted contact. Eight beams reaching 20 contacts each would total 1,500. None of those numbers predicts actual hits landed or HP loss.

## R19 · Shields and contact patterns

R18 applied Hartalis’s parent HP to every variant. The child effect in 3614 overrides both HP fields. Grass now has 40,000,000 raw units on regular and 600,000,000 on Ultra. Neutral and Water retain 90,000,000 and 900,000,000. These are arguments to SetMaxHP. Conversion to displayed HP is unresolved.

### What the scripts establish

Mounted Hartalis (3620), raid Hartalis (3616) and Astralym (3915) use a PalSkillDamageReactionComponent and receive OnSkillHPUpdateDelegate(CurrentHP, MaxHP). Their receiving sphere radii are 300, 790 and 1,550 at default scale. These are Pawn collision objects. A Pawn collision channel does not require a PalCharacter class. The larger raid attack spheres of 840 and 1,600 briefly deal outward hits and should be excluded from incoming contact geometry. Astralym’s receiving sphere is offset by (300, 0, 600). The boss actions change body capsule collision. In 3620, the barrier also changes the rider's collision. No direct Defense reads appear in the three HP update scripts. See R23 for the per-hit paths.

### Same-element comparison

- Magma Laser, ID 281. Action 3127 attaches its laser at the jaw at 1066 and ends the cast and beam on LaserOff. Effect 3873 binds the beam capsule at 2371 and adjusts its length by trace at 2785–3633. One 72-radius beam at 700 × 0.5 per accepted hit has a two-hit cap and 0.4 s interval. Pools in 3872 have radius 180 and an 8 s configured life. In 3873 SpawnPendingOmens at 464, the individual spheres bind to one manager filter in 3871 at 700 × 0.05 with a 1.2 s interval. Do not multiply the visible patch count by the entire window.
- Flare Storm, ID 46. The paired launcher in 3497 creates two actors at 1440 and 2487. Each 3438 binds its own radius-250 capsule at 3868 with a 4.5 s end timer at 2277. Each has 200 × 0.1 power at 0.1 s intervals, with a five-hit limit. OnAttack routes to a sound at 4101 → 15. These rates and intervals use the corrected raw filters from R15_sources/Attack_filters.csv.

### Contact geometry and status

The viewer models a vertical capsule intersecting a sphere. The vertical gap to the capsule axis segment is max(0, abs(z) − (half-height − capsule radius)). Compare the 3D distance using this gap with the sum of the two radii. Sand Twister (3739, 3740) uses a radius-80, half-height-220 capsule attached beneath the moving effect. A centered raid shield plus 80 reaches 870 units, short of the nominal 900–1,100 outer orbit. At 1,550 plus 80, Astralym can intersect every path at the same height. Sacred Rain (3632–3634) uses a radius-200, half-height-1,000 capsule. Geometry is shown at default scale, excluding separate targeted pillars and random or enemy-directed displacements. Overlap does not ensure a damage event.

In 3401 an eligible overlap at 1336–1393 requests Volcanic Rain's explosion, which uses its own 3403 sphere. Comet and Meteorain rings in 3329 use the other actor's location at 436–644. In 3447 at 937–1078 Poison Promenade gas needs a status component. Toxic Dance gas in 3445 at 935–1151 needs the character and status component. Neither path establishes poison damage on skill HP.


## Using the database

Open the HTML file in a modern browser. The comparison opens on Fire Ball. Use the shortcuts for Apex Panthalus, player-owned Astralym, NPC companions, spawn diagrams and cancel cues. Expand **Partner skills & shields** for the Bellanoir rank calculator and the shield tables. Use the individual mechanics view for the underlying effects, phases and filters. Test records stay in local browser storage when available. Export your observations to CSV before changing file paths, browsers or sites.

All 398 move records are retained. The opening filter shows 326 Active and 7 Apex moves. The remaining groups contain 32 Boss and 40 Unrevealed entries. The 11 breeding records are part of Active. A player and a boss can use the same skill. Access distinguishes companion skills, ordinary level unlocks, boosted form skills and Apex variants. A positive player unlock for the seven Apex variants remains unverified. The owned Astralym level table includes Psycho Gravity at Lv. 70. Its Anagenesis skills are conditional, with supporting context from [the Astralym guide](https://www.palmods.gg/guides/whats-new/astralym).

### Power, contact and timing

For a single target, add the products of each compatible stage's accepted hit count, base power and multiplier. Divide the result by the displayed power. This models nominal power before combat stats and modifiers. The first contact case is a named scenario. Expected damage for a particular fight depends on actual contacts. The 326 Active rows include 98 single hits, 82 multi-hit moves near listed power, 20 above, 65 variable, 53 partial, 5 unresolved and 3 separate cases. Fire Ball combines 0.6 and four 0.1 impacts. Purifying Light uses five hits at 250 against 1,250 displayed power.

The standard action time adds the ready, process and recovery phases. 121 moves have phase totals, and Sacred Rain has a separate script estimate. These include 93 Active moves. Five other moves have inherited estimates only, 213 have animation clips only and 58 lack that evidence. A blank total means insufficient evidence. Montage lengths may depend on species and playback speed. Travel, delay to last damage, zone persistence and cooldown are separate measures.

The 28 diagrams show spawn geometry, including sectors and possible offsets where individual locations vary. Step through the stages to inspect order. Circles and lines are schematic unless a distance is stated. A spawn does not guarantee a hit. A hit cap belongs to its filter and can be shared.

### Interruption evidence

There are 17 specific cues to test. The shared action allows a step check. Its end path clears action timers and its break path can destroy tracked effects. An independent effect may still require a later launch, continued ownership or a valid caster. No earliest safe mounted dodge or Pal swap frame has been established. Record these separately and compare against an uninterrupted cast on the same target. Count damage after interruption as well as visible effects.

- Fire Ball has a 3.8 s standard action. At about 0.1 s a close target can overlap the spawned projectile. Ranged launch needs the process callback and a further 0.1 s, at about 2.1 s. Check forward motion and the subsequent impacts.
- Sacred Rain has an estimated 7.33 s action. The opening clip, warp wait and charge imply a manager at 4.5 s. The first light is due at roughly 4.7 s. The manager fires its prepared pillars at about 6.5 s. The first visible ground light is a player-reported cue. Check that the resulting hits also survive recall.

### Partner skills and boss mechanics

The Bellanoir command and the move-specific bonus are described separately by [PalDB](https://paldb.cc/Partner_Skill). [Palpedia](https://palpedia.com/partner-skills) lists the same level multipliers for both species. The native hit path supports ordinary casts. Runtime initialization still needs verification. Check the tick estimates in the viewer and test the level 5 to level 1 ratio after normalizing for Attack with a control move. No partner multiplier has been baked into ordinary damage rows.

Mounted Hartalis changes collision for both Pal and rider, and the partner action supplies both maximum HP × 300 and the 15 s timer. [Hartalis](https://paldb.cc/en/Hartalis) lists the cooldown overrides. Do not use a cooldown or the 30 s actor lifetime as the active timer. The raid and Extreme Astralym use timed, destructible barriers. Raw SetMaxHP arguments have no confirmed conversion to displayed damage. The R23 raw analysis confirms the scheduled shields, random draws and conditional replacement.

### Evidence and disclosure

This is an unofficial fan research project based on supplied Palworld 1.1 static exports, observations and the sources linked above. AI assisted with code, data processing, interpretation, diagrams, testing and writing. Static estimates, public reference values and player reports can differ from gameplay. No new live game tests were performed for this revision. Package numbers refer to the original static export of 16 December 2026. Symbolic enum labels can be stale when mappings differ. Check numeric rows and script references. Palworld and its assets belong to their respective owners.

## GitHub Pages

Place index.html and README.md in the published directory, then commit to the branch selected in Settings → Pages. Keep the filename index.html when replacing it in a future release. No build or external runtime is needed. Keep the collector and research archives out of the published folder.
