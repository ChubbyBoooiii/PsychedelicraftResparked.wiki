# Commands

All of the mod's commands are under `/psyche`, and need operator permission level 2. Running `/psyche` on its own lists the subcommands. They're mainly for testing and server admins.

## druglevels

Check or change a player's drug levels.

| Command | What it does |
| ------- | ------------ |
| `/psyche druglevels check <player>` | Lists the player's active drugs, their strength, and roughly how long until each wears off |
| `/psyche druglevels set <player> <drug> <strength>` | Sets a drug's level, from 0 to 1. Doesn't work if `drugEffectsEnabled` is off in the [[Config]] |
| `/psyche druglevels clear <player>` | Clears all of the player's drug effects |
| `/psyche druglevels list` | Lists every drug name, for use with `set`. Has to be run by a player |

## spawnrift

`/psyche spawnrift [x y z]` spawns a Reality Rift. Without coordinates it spawns at your own position (so it has to be run by a player); coordinates can be relative with `~`.

## hallucinate

Force a player's hallucinations on or off. The player always has to be given.

| Command | What it does |
| ------- | ------------ |
| `/psyche hallucinate set <player> <type> <value>` | Forces one hallucination on at an exact strength, from 0 to 5 |
| `/psyche hallucinate clear <player> [type]` | Removes one forced hallucination, or all of them if no type is given |
| `/psyche hallucinate status <player>` | Prints the player's hallucination state. It shows up in **that player's** chat, not yours |
| `/psyche hallucinate mindcolor <player> <r> <g> <b>` | Forces the shared mind colour, each value from 0 to 1 |
| `/psyche hallucinate mindcolor <player> clear` | Lets the mind colour go back to drifting on its own |

Hallucination types: `entities`, `super_saturation`, `slow_color_rotation`, `quick_color_rotation`, `big_waves`, `small_waves`, `wiggle_waves`, `pulses`, `surface_fractals`, `distant_world_deformation`, `bloom`, `color_bloom`, `color_contrast`.