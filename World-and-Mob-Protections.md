# World and Mob Protections

A big pile of `Disable*` toggles that lock down griefing, mob nonsense, redstone tricks, and environment stuff. Flip them on/off in `config.yml`.

> Requires: none for most. `DisableWorldGuardGlitchBuilding` pairs with WorldGuard (it reacts to `event.canBuild()` which WorldGuard cancels), and it's off by default.

All of these live under the `Disabled:` section:

```yaml
Disabled:
  DisableFallDamage:
    Enabled: true
    Permission: ''
```

Set `Enabled: false` to turn a protection off. Where a `Permission` is listed, players with that perm bypass the protection. Empty `Permission: ''` means it hits everyone.

## Player and world protections

| Config key | What it does | Notable options |
|-|-|-|
| `DisableFallDamage` | No fall damage | `Permission` (empty = everyone) |
| `DisableHunger` | Hunger bar never drops | `Permission` (empty = everyone) |
| `DisableBookWriting` | Blocks writing in book-and-quill | - |
| `DisableBlockBreaking` | Nobody breaks blocks | bypass `Permission: tools.breakblock.bypass` |
| `DisableBlockPlacement` | Nobody places blocks | bypass `Permission: tools.blockplace.bypass` |
| `DisableWorldGuardGlitchBuilding` | If a place is denied (WorldGuard), yanks the player down and opens a "stop glitching" GUI | bypass perm `blockglitchplace.bypass`, off by default |
| `DisableCropTrample` | Stops players/mobs trampling farmland | off by default |

## Mob and entity

| Config key | What it does | Notable options |
|-|-|-|
| `DisableMobSpawning` | No natural mob spawns in listed worlds | `worldsToDisable` list |
| `DisableMobAI` | Spawned mobs stand still (AI off) in listed worlds | `worldsToDisable` list |
| `DisablePhantomSpawn` | No phantoms | - |
| `DisableJockeySpawning` | Blocks jockey spawns (spider+skeleton, chicken riders, etc) | - |
| `DisableBlazeDrowning` | Blazes don't take water/drowning damage | - |
| `DisableEndermanTP` | Endermen can't teleport | - |
| `DisableGolemPoppies` | Iron golems drop no poppy on death | - |
| `DisableVillagerTrading` | Blocks opening villager trades | `Permission: villagertrading.use` bypasses, custom `Message` |
| `DisableStackablePotions` | Can't throw splash potions from a stack (gives the extra back) | - |
| `DisableEntityThrowing` | Blocks throwing listed items | `Items` list (default `EYE_OF_ENDER`, `EGG`) |
| `DisableWitherBlockBreak` | Withers don't break blocks | - |
| `DisableDragonEggTP` | Dragon egg won't teleport when hit | - |
| `ThreeHitGlitch` | Bare-hand hits deal 1 dmg (kills the 3-hit combo glitch) | lives under `Misc:`, not `Disabled:` |

## Redstone and block

| Config key | What it does | Notable options |
|-|-|-|
| `DisableWaterBreakingRedstone` | Water flow can't wash away listed redstone components | `items` list (redstone, repeaters, comparators, torches) |
| `DisableCaneTowers` | Can't place sugar cane on top of sugar cane (no cane towers) | - |

## Environment (weather, time, decay)

| Config key | What it does | Notable options |
|-|-|-|
| `DisableWeather` | Locks weather (no rain/storms) in listed worlds | `worlds` list |
| `DisableTimeChange` | Pins time per world | `DayInAllWorlds`, `SecondSync` (resync interval), `DayWorlds`, `NightWorlds` |
| `DisableLeaveDecay` | Leaves don't decay in listed worlds | `WorldsToDisable` list |
| `DisableGrassDecay` | Grass blocks don't turn to dirt | - |
| `DisableIceMelt` | Ice never melts | - |
| `DisableCactusDamage` | Cactus doesn't hurt entities | - |
| `DisableItemBurn` | Dropped items survive listed damage sources | `reasons` list (lava, fire, fire_tick, block/entity explosion) |

## Related (other sections)

Not under `Disabled:` but same spirit:

| Config key | Section | What it does |
|-|-|-|
| `NoBedExplosionInNether` | `Events:` | Right-clicking a bed in the Nether does nothing (no explosion) |
| `DisableJoinLeaveMsg` | `Disabled:` | Hides vanilla join/leave messages |
| `DisableDisconnectSpamKick` | `Disabled:` | Suppresses the spammy disconnect kick messages |
