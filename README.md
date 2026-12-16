# Palworld move mechanics

An unofficial, searchable reference for **Palworld 1.1**. Revision 12 covers 398 move entries, including projectile counts, hitbox timing, status buildup and enemy damage modifiers.

## AI disclosure

The project maintainer supplied the game data and guided the investigation. OpenAI’s ChatGPT generated code for the viewer and analysis tools, helped interpret game data and effect scripts, and drafted the mechanics explanations and documentation.

**Revision 12 is based on static analysis.** Automated checks covered the viewer and its calculations. The project has yet to confirm the reported mechanics through controlled in-game testing. AI-assisted interpretations may contain errors, particularly where several effects interact.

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

## Revision 12

Use **All attributes → Updated in R12** to see 39 moves with corrections or new evidence. **Shared windows added** shows 15 moves with 20 additional contact windows. **Animation link under review** isolates four cases where the clip reference alone cannot identify the damage source.

The audit covered 398 moves. The supplied files linked 347 to an action, including 55 with separate skill modules. For 51 entries, the files lacked a direct action link. Their other evidence is preserved. A missing link does not establish that a move deals no damage.

- **Horn Burst and Ice Burst** schedule five projectiles per throw. A separate horn contact can hit at 0.2×.
- **Nightmare Claw** has two 0.5× windows in each of two alternative clips. Select the regular or boss form for a single cast.
- **Aqua Tornado** requests six standard or five companion tornadoes. Placement can fail.
- **Bull Rush and Snow Rush** have a stored tackle counter of 1, while the Raging variants store 3. Their descriptions list two and four rushes. Whether the counter excludes the first rush needs in-game confirmation.

## Crystal Wing and Dark Wing

The newer actions store `TackleMaxCount = 2`. This counter alone cannot establish how many passes or hits occur. Both moves use the same start and loop animations. The start contact has a 1× rate and the loop contact has a 0.8× rate. Those values describe animation phases. The game files do not establish which contacts land on each pass. The viewer includes two examples for comparing accepted hits.

Each volley schedules six shots at 0.04× per shot. The number of volleys per cast and the conditions for hitting the same target again remain unconfirmed.

## Reporting discrepancies

If a move behaves differently in game, please include the game version, move name, attacking Pal, target and what you observed. A short recording or a repeatable test helps distinguish timing differences from data errors.

## Hosting and updates

For GitHub Pages, select **Deploy from a branch** and publish the repository root. No build step is required. Replace `index.html` in the same location to update the viewer.

## Attribution

Palworld and its associated intellectual property belong to Pocketpair, Inc. This independent fan project is unaffiliated with Pocketpair and has no official endorsement.
