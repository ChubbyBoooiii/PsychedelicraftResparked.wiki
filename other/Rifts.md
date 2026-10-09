# Rifts

![Reality Rift](https://raw.githubusercontent.com/wiki/ChubbyBoooiii/PsychedelicraftResparked/images/other/riftOverview.png)

Reality Rifts are tears in the world that randomly open up near players. Being near one slowly gives you Zero and Power, and a [Rift Jar](#rift-jar) can collect a rift to release later.

## Reality Rifts

### Spawning

Every online player has a small random chance each tick of a rift opening near them - on average about once every 3 hours per player. This can be changed, or turned off, with `randomTicksUntilRiftSpawn` in the [[Config]].

A rift opens up to 50 blocks away from the player in any direction, including up and down, so it can end up underground or up in the sky. A rift can also be spawned with `/psyche spawnrift` (see [[Commands]]).

### Size

Each rift starts at a random size between 0.5 and 1, and shrinks by 1 every 20 minutes. A naturally spawned rift lasts 10-20 minutes before closing on its own.

### Being Near a Rift

Players within 5 blocks of a rift slowly gain Zero and Power - more the closer they are, and the bigger the rift. Players in Creative or Spectator mode aren't affected.

### Critical Rifts

A rift that grows past a size of 3 goes **critical**. Rifts can't spawn this big - it only happens when overfilled [Rift Jars](#overfilling) keep breaking into the same rift.

A critical rift:

- stops shrinking
- reaches further and further, up to 50 blocks away, giving Zero and Power to every player in range
- hurts any mob in range (not players) with magic damage
- fills any Rift Jar collecting from it almost instantly

After about 45 seconds of being critical, the rift collapses and closes quickly.

## Rift Jar

The Rift Jar is used to collect a Reality Rift and release it later. Craft one with 5 Glass, 1 Planks, 1 Gold Ingot and 1 Iron Ingot. It can be turned off with `enableRiftJars` in the [[Config]].

![riftJarRecipe.png](https://raw.githubusercontent.com/wiki/ChubbyBoooiii/PsychedelicraftResparked/images/other/riftJarRecipe.png)

Right-click the jar to open or close its lid. Sneak + right-click to flip its handle between **collecting** and **releasing**. A jar does nothing while its lid is closed.

### Collecting

![riftJarCollecting.png](https://raw.githubusercontent.com/wiki/ChubbyBoooiii/PsychedelicraftResparked/images/other/riftJarCollecting.png)

An open jar with its handle down collects from any rifts in a 5x5 area above it, up to 10 blocks high, with tendrils reaching up to each one. It fills from empty to full in about 50 seconds - with more than one rift above it, the same rate is shared between them. A rift shrinks as the jar takes from it, and closes once it's emptied, so a small rift may not be enough to fill a jar.

### Releasing

![riftJarReleasing.png](https://raw.githubusercontent.com/wiki/ChubbyBoooiii/PsychedelicraftResparked/images/other/riftJarReleasing.png)

An open jar with its handle up slowly lets the rift back out, giving Zero and Power to everyone within about 5 blocks. A full jar takes about a minute and a half to empty.

### Fill Level

Breaking a Rift Jar keeps whatever is inside it, so a filled jar can be picked up and moved. Its tooltip shows how full it is:

| Tooltip | Fill |
| ------- | ---- |
| Slightly Filled | Under 40% |
| Half Filled | 40-60% |
| Full | 60-80% |
| Overflowing | 80% and over |

### Overfilling

An open jar left collecting doesn't stop once it's full. If it goes past full, it breaks and explodes, and everything inside it goes back into the rift above it - or opens a new rift above the jar if there isn't one. Since that rift can now be bigger than before, overfilling jars into the same rift again and again can push it past 3 and make it [go critical](#critical-rifts).

Server admins can turn this off with `riftJarOverfillingEnabled` in the [[Config]] - jars then just stop collecting once they're full.