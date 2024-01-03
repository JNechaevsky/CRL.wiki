Welcome to the CRL wiki!

## Render counters

* **SPR:** Number of rendered sprites. Due to the nature of how engine handles them, not all of them might be really visible, but still rendered. It is overflow-safe.
* **SSG:** Number of rendered solid segments. Overflowing vanilla limit of 32 may resulting a crash.
* **SEG:** Number of rendered wall segments. Overflowing vanilla limit of 256 will resulting a HoM effect.
* **PLN:** Number of rendered floor and ceiling visplanes. Overflowing vanilla limit of 128 may result both HoM effect, as well as crashing.
* **OPN:** Number of rendered openings.

## Playstate counters

* **BRN:** Number of Icon of Sin monster spawner targets. The more vanilla limit of 32 is overflowed, the more chance of critical error increases, especially if multiple spawners are placed on map. This counter is appearing if at least one spawner target is placed on map.
* **ANI:** Number of lines with scrolling animations (line effect `48`). Vanilla will crash with "Too many scrolling wall linedefs" message if map contains 65 or more such lines.
* **BTN:** Number buttons pressed in simultaneously. Vanilla will crash with "P_StartButton: no button slots left!" message if more than `16` plats will be pressed in one second.
* **PLT:** Number of active of in-stasis platforms. Vanilla will crash with "P_AddActivePlat: no more plats!" message if more than `30` plats will be active.

## Game modes
* **Spectator mode.** Allows camera to move freely though the level. Use moving keys for horizontal camera movement and mouse wheel for vertical.
* **Freeze mode.** Freezes game world. Player will not be able to receive damage by touching monsters projectiles and environmental damage.
* **Buddha mode.** Player's health will never drop below `1`, matters no how much damage is dealt. 
* **No target mode.** Monsters will not react to player neither after see them, not after hearing a player's sound.
* **No momentum mode.** As stated in Doom source code: "Not really a cheat, just a debug aid."

## New cheat codes

Note that typing `ID` always freezes player movement for few moments, so no movement will happens while typing standard Doom codes or adding `ID` prefix to following ones:

* `IDKA` gives all keys only.
* `KILLEM` kills on monsters on level (reduces their health to `0`).
* `TNTEM` explodes on monsters on level (turns them into `xdeath` states).
* `FREEZE` freezes game world.
* `NOTARGET` monsters will not react to player neither after see them, not after hearing a player's sound.
* `BUDDHA` player's health will never drop below `1`.
* `MDK` kills monster on target.

Changes to standard Doom codes:

* `IDDQD` now able to resurrect dead player.
* `IDFA` and `IDKFA` gives backpack.

## New command line parameters:

CRL supports all Chocolate Doom parameters. These extra ones may be handy:

* `-console` open console output window, which is also showing game warnings.
* `-coop_spawns` adds multiplayer monsters and pickups to single player game.
* `-shorttics` reduces turning resolution like in demo recording.