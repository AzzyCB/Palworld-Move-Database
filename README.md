# Palworld move mechanics

An unofficial, searchable reference for **Palworld 1.1**. Revision 15 covers 398 move entries, including projectile counts, hitbox timing, status buildup and enemy damage modifiers.

## AI disclosure

The project maintainer supplied the game data and guided the investigation. OpenAI’s ChatGPT generated code for the viewer and analysis tools, helped interpret game data and effect scripts, and drafted the mechanics explanations and documentation.

**Revision 15 is based on static analysis.** Automated checks covered the viewer and its calculations. The project has yet to confirm the reported mechanics through controlled in-game testing. AI-assisted interpretations may contain errors, particularly where several effects interact.

## Using the viewer

Open `index.html` in a browser and search by move, Pal or internal name. All data and controls are embedded in the file. The optional PalDB links open a third-party site.

In **Damage candidates**, read **Per cast** as the number of scheduled shots or effects. **Filter limit** describes how many contacts one filter can register against one target. Several projectiles can share a filter, and a projectile can create a separate explosion.

- **Volcanic Rain** schedules 28 projectiles in four groups. The launcher itself has no separate damage hitbox in the traced script.
- **Diamond Rain** schedules 20 drops. Each drop can produce an explosion. Whether both stages can damage the same target remains unresolved.
- **Acid Rain** has a nominal four-second damage window if the cloud survives. The hit interval is 0.5 seconds.

## How to interpret the evidence

These terms describe the basis for a finding. The viewer also uses more specific labels for timers, limits, estimates and conditional effects.

| Evidence | Meaning | Example |
| --- | --- | --- |
| Extracted | A value read directly from game data | Volcanic Rain stores a projectile count of 28. |
| Derived | A calculation from recorded values | Acid Rain’s five-second cloud timer minus its one-second activation delay gives about four seconds of damage time. |
| Inferred | An interpretation of how the game uses those values | Diamond Rain’s separate hit filters explain how successive drops can hit the same target. |
| Verified in game | A result reproduced under documented gameplay conditions | Reserved for future testing. |

References to a **verified** field or interval in the viewer mean it was checked against the game files. Actual hits can vary with positioning, interruptions, animation speed and target behavior.

## Revision 15 · Apex Panthalus

Use the **Apex Panthalus** shortcut to see all seven moves. Each entry links to its regular counterpart. All seven have 20% higher listed power and the same cooldown as their regular versions.

| Move | Regular → Apex power | Cooldown | What the action schedules |
|---|---:|---:|---|
| Bubble Rain | 200 → 240 | 12 s | 17 shots per uninterrupted emitter. A direct hit skips the lingering bubble. |
| Aqua Blade | 300 → 360 | 16 s | Three fans, with 7, 6 and 7 blades. The middle fan is offset by 11°. |
| Creeping Bubbles | 200 → 240 | 12 s | 14 requested bubbles and one central burst if the valid count stays positive. |
| Maelstrom | 500 → 600 | 24 s | Two sets of up to seven vortices, 3.6 s apart. |
| Aqua Tornado | 800 → 960 | 40 s | Six placements per version. Choose the standard or companion version separately. |
| Tidal Charge | 400 → 480 | 20 s | One side slam and one wave request. The four wave capsules use one filter. |
| Grand Breach | 700 → 840 | 30 s | A jump burst and three rings per successful landing check. Each ring tracks targets separately. |

The installed English name and description tables identify seven Ultra skill keys as Apex Panthalus exclusives. The viewer groups them under Boss for discovery. This is a catalogue choice. The boss level table still lists regular moves and supplies no separate Apex unlock levels. The original numeric links remain in Direct_links in the analysis archive. The new associations follow the named actions, their parent classes and effect spawns.

A launch count is not a guaranteed hit count. Some effects retain a regular skill ID in the export. The calculator uses the Apex table power as a conditional example. In particular, the standard Apex Aqua Tornado child stores a 5× rate while the companion variant resolves to 1×. The active ID and final damage require verification.

## Revision 14 · Dash counters and projectiles

Select **Updated in R14** for ten moves. The opening dash starts with the repeat counter at zero. The game compares it with TackleMaxCount and increments it once when a repeat is approved. Hits and projectile launches do not spend this counter. A repeat can be denied by owner or state checks. The probability test starts after the first approved repeat. The specific owner checks for riding and companion control remain partly unresolved.

| Move | Repeat limit | Total dashes if all are allowed | Projectile behavior |
|---|---:|---:|---|
| Crystal Wing and Dark Wing, newer modules | 2 | 3 | Six launches per attack-end volley, each at 0.04× |
| Twin Spears and Spear Thrust | 2 | 3 | Count animation windows separately |
| Bull Rush and Snow Rush | 1 | 2 | Companion repeats enabled |
| Raging Bull Rush and Raging Snow Rush | 3 | 4 | Companion repeats enabled |
| Divine Disaster | N/A | Separate module | Emitter requests every 0.15 s, each with a 2.4 s hold |
| Divine Disaster II | N/A | Separate module | Homing requests every 0.1 s with a 2 s stop timer |

Each Wing projectile starts along its socket direction. The script chooses a target before the volley and assigns its capsule for homing when valid. Homing acceleration drops at 0.4 s. A blocking impact or expiry can also play the visual effect. The files do not identify why a particular shot missed.

Divine Disaster II disables its parent’s emitter timer. The inherited 0.05× standard laser remains in the reference data. The traced attack uses 0.042105× homing rays. No guaranteed count follows from the timer alone.

## Revision 13 · Crystal Wing and Dark Wing

Select **Updated in R13** and try **Point-blank · both hits** or **Moving dash only**. A point-blank target can be in range at startup and still be in range when the moving hitbox activates. If both contacts register, 700 + 560 = 1,260 nominal power before modifiers. No turn is needed for this explanation. The six projectiles are separate.

The opening hitbox is active for the last 0.1333 s of its clip. The moving hitbox begins at the start of the next clip and lasts 0.4333 s on that clip’s clock. Both clips use the same body sphere position on spine_03. A target reached later may only take the moving hit.

The two wings and body use the same filter within one window. Each new attack window requests a filter reset. The default one-hit limit therefore applies within a window and does not rule out a second hit during the same dash. The executable requests a reset at the beginning and end of each collision window. A filter that forwards hits to another filter may bypass its local reset. The two wing clips use the default nonshared setting.

The newer modules store `TackleMaxCount = 2`. The native constructor initializes `bCanOtomoMultiTackle` to false and `ContinueProbability` to 0.75. Neither wing module explicitly overrides these last two fields. Owner and state checks can prevent additional dashes. Do not interpret 0.75 as the chance to hit twice.

A finishing volley schedules six projectiles at 0.04× each. The number of volleys and the number of accepted hits per cast remain open.

## Revision 12

Use **All attributes → Updated in R12** to see 39 moves with corrections or new evidence. **Shared windows added** shows 15 moves with 20 additional contact windows. **Animation link under review** isolates four cases where the clip reference alone cannot identify the damage source.

The revision 12 audit initially linked 347 of 398 moves to an action, including 55 with separate modules. Revision 15 brings coverage to 355 and leaves 43 untraced. Their other evidence is preserved. A missing link does not establish that a move deals no damage.

- **Horn Burst and Ice Burst** schedule five projectiles per throw. A separate horn contact can hit at 0.2×.
- **Nightmare Claw** has two 0.5× windows in each of two alternative clips. Select the regular or boss form for a single cast.
- **Aqua Tornado** requests six standard or five companion tornadoes. Placement can fail.
- **Bull Rush and Snow Rush** have a stored tackle counter of 1, while the Raging variants store 3. Their descriptions list two and four rushes. The counter excludes the opening rush.

## Reporting discrepancies

If a move behaves differently in game, please include the game version, move name, attacking Pal, target and what you observed. A short recording or a repeatable test helps distinguish timing differences from data errors.

## Hosting and updates

For GitHub Pages, select **Deploy from a branch** and publish the repository root. No build step is required. Replace `index.html` in the same location to update the viewer.

## Attribution

Palworld and its associated intellectual property belong to Pocketpair, Inc. This independent fan project is unaffiliated with Pocketpair and has no official endorsement.
