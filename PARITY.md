# Parity with Husks Drop Sand

Upstream: [Mars-The-Planet/Husks-Drop-Sand](https://github.com/Mars-The-Planet/Husks-Drop-Sand),
commit `5b3d4f63c357c83cee3e1b8c8f5d6f48b54475f5`.

| Upstream | Here |
|---|---|
| Husks drop `min_rolls` to `max_rolls` sand (0 to 1) | Same (`.LootModify` on `minecraft:entities/husk`) |
| Looting adds to the range | Same, as Fabric counts it: the level times a number below 1, rounded |
| `min_rolls`, `max_rolls` in a config file | Same names, `config/husksdropsand.bcfg` and a settings screen |
| A change needs a restart | Works on the next husk |

On NeoForge the original adds a whole number from 0 to the Looting level, each as likely as another.
Here the two ends of that range are half as likely as the rest.

The range is bounded to 0 to 1000.

## Cost

Nothing runs on a tick. A loot table that is not the husk's is left after one comparison.
