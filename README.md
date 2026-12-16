# Palworld move mechanics

An unofficial, searchable reference for Palworld 1.1. Revision 10 includes 398 move entries, contact timing, projectile counts, status buildup and enemy damage settings. All data and controls are embedded in a single HTML file.

## Use the viewer

Open `index.html` in a browser. Search by move, Pal or internal name. Open **Damage candidates** to see the planned number of shots or the timing of persistent hitboxes. **Filter limit** applies to a target tracked by a single filter. Several projectiles may share a filter. A single projectile may create a separate explosion.

- **Volcanic Rain** schedules 28 projectiles across four sectors.
- **Diamond Rain** schedules 20 falling diamonds. Explosion entries belong to those same drops.
- **Acid Rain** has a nominal four-second contact window when the cloud survives.

## Evidence and limits

Values come from static analysis of game data and effect scripts. Actual contacts depend on positioning, animation, interruptions and target behavior. Conditional counts, phase timers, estimates and unresolved results have their own labels. A fade timer alone cannot establish a damage window. The calculations do not represent measured in-game results.

## Hosting and updates

Publish the root directory using GitHub Pages with **Deploy from a branch**. No installation or build is needed. Replace `index.html` in the same location to publish an updated viewer. The optional PalDB links open a third-party site.

This is an independent reference project with no affiliation with Pocketpair.
