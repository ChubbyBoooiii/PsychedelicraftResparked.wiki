# Config

The config file is `config/psychedelicraftresparked.cfg`. It can also be edited in game from the Mods list (Psychedelicraft Resparked → Config).

It's split into two halves:

- **client** - only affects your own screen, so it's safe for every player to set these differently.
- **server** - affects gameplay and the world, so it's best kept the same on the server and every client.

All times are in ticks (20 ticks = 1 second).

## Client

| Option | Default | What it does |
| ------ | ------- | ------------ |
| `simpleShadersEnabled` | true | Simple screen effects from drugs, like desaturation, bloom, double vision and motion blur |
| `advancedShadersEnabled` | true | Advanced drug effects: world waves, fractals, colour contrast, and Zero's digital effect |
| `skyDrugEffects` | true | Whether pulses, fractals and colour contrast also show on the sky. Needs `advancedShadersEnabled` |
| `digitalEffectPixelRescaleX` | 0.05 | How blocky Zero's digital effect gets horizontally at full strength (1.0 = no pixelation, smaller = blockier) |
| `digitalEffectPixelRescaleY` | 0.05 | The same, vertically |
| `biomeHeatDistortion` | true | Heat shimmer on distant terrain in hot biomes (desert, mesa, Nether). Not a drug effect, and not affected by the shader options |
| `waterDistortion` | true | Wobble while your view is underwater. Not a drug effect, and not affected by the shader options |
| `sunFlareIntensity` | 0.25 | Strength of the lens flare and glare when looking at the sun. 0 turns it off. Not a drug effect, and not affected by the shader options |
| `sunFlareDisabledDimensions` | none | Dimension IDs where the sun flare never shows, e.g. modded dimensions without a sun. Not needed for the Nether or End |
| `hallucinationEntitiesEnabled` | true | The fake hallucinated mobs some drugs show you |

If you're using a shaderpack and seeing rendering glitches, try turning `advancedShadersEnabled` off first - it's the most likely to clash. If a mod with its own sky looks wrong while on drugs, try `skyDrugEffects`.

## Server

| Option | Default | What it does |
| ------ | ------- | ------------ |
| `drugEffectsEnabled` | true | Turns every drug effect off server-wide, making drug items purely cosmetic. Also wipes and blocks any drug levels, including ones set with `/psyche druglevels set` (see [[Commands]]) |
| `distortOutgoingMessages` | true | Whether a player's own chat messages get slurred or glitched (Alcohol, Zero) or padded with filler words (Cannabis), depending on their drug levels. Everyone sees the distorted message |
| `enableHarmonium` | true | Harmonium's crafting recipes |
| `dryingTableTickDuration` | 3600 (3 min) | How long the [[Drying Table]] takes to dry a batch at 100% speed |
| `vatMixingTime` | 100 (5 sec) | How long the [[Vat]] spends mixing ingredients in before fermenting starts |
| `slurryHardeningTime` | 36000 (30 min) | How long a full [[Vat]] of Slurry takes to harden into dirt |
| `enableRiftJars` | true | The [[Rift Jar\|Rifts]] block, item and recipe - the only way to collect a Reality Rift |
| `riftJarOverfillingEnabled` | true | Whether a Rift Jar keeps filling past full. If on, an overfilled jar breaks and explodes. If off, it just stops once full |
| `randomTicksUntilRiftSpawn` | 216000 (~3 hours) | Average time between a [[Reality Rift\|Rifts]] spawning near each online player. Negative stops new rifts spawning but leaves existing ones. 0 stops spawning and removes existing rifts too |

### World Generation

Toggles for each wild plant and tree. Chances are rolled once per chunk, against the first of the plant's biome types that the chunk's biome matches.

| Option | Default | Found in |
| ------ | ------- | -------- |
| `generateJuniper` | true | Cold + Hills biomes (10%), Cold + Forest biomes (5%), Snowy + Wasteland biomes (5%) |
| `generateCannabis` | true | Plains biomes (4%), Forest biomes (4%) |
| `generateHop` | true | Plains biomes (6%), Forest biomes (6%) |
| `generateTobacco` | true | Plains biomes (4%), Forest biomes (4%) |
| `generateCoffea` | true | Plains biomes (5%), Forest biomes (5%) |
| `generateCoca` | true | Plains biomes (2%), Forest biomes (2%) |
| `generatePeyote` | true | Sandy + Hot biomes (4%), Mountain + Hot biomes (4%) |

### Fluid Timings

Each alcohol has its own section under `server.fluids`, named after the fluid (e.g. `server.fluids.wheat`), so every drink's timings can be changed separately. Each section has four options:

| Option | What it does |
| ------ | ------------ |
| `ticksPerFermentation` | How long each fermentation step takes in the [[Vat]] |
| `ticksPerDistillation` | How long each pass through the [[Distillery]] takes |
| `ticksPerMaturation` | How long each maturing step takes in a sealed [[Barrel]] |
| `ticksUntilAcetification` | How long a fully fermented drink can sit in an open [[Vat]] before turning to vinegar. -1 means it never does |

### Vat Ingredients

Each [[Vat]] recipe has its own section under `server.oredict`, listing the oreDict tags each of its ingredients accepts. Editing a list replaces the built-in tags rather than adding to them, so include the defaults too if you still want them to work. The defaults are listed on the [[Vat]] page.