# Lilly Max Fish Population

A RimWorld 1.7 mod that applies one maximum fish population value to every loaded biome and adjusts fishing candidates and the default repeat mode of newly created fishing zones.

## Features

- **Maximum fish population:** Applies one shared value to all loaded biomes.
- **Biome-independent fishing candidates:** When the Harmony patch is enabled, fish registered in the game's Fish category are added to the common and uncommon fish lists for water bodies.
- **Default fishing-zone repeat mode:** When the Harmony patch is enabled, newly created fishing zones use **Do Forever**.

## How to use

1. Open **Options → Mod Settings → Lilly Max Fish Population**.
2. Enter the shared maximum in **Max Fish Population**. The default is 1,000,000.
3. Toggle **on Patch** to enable or disable the Harmony patches for fish lists and the repeat mode of newly created fishing zones.
4. Save the settings and continue playing. The maximum population value is applied to all biomes loaded when the mod initializes.

## Settings

| Setting | Default | Description |
|---|---:|---|
| Debug | On | Stored diagnostic setting. It is not currently connected to the logging methods and does not filter log output. |
| on Patch | On | Enables the Harmony patches for fish lists and the repeat mode of new fishing zones. |
| Max Fish Population | 1,000,000 | Maximum fish population shared by all loaded biomes. |

## Limitations and dependencies

- Harmony is required.
- Fishing candidates are taken from ThingDefs registered in the game's **Fish** ThingCategory. Custom fish not registered in that category may be excluded.
- The population value is shared globally across loaded biomes; separate per-biome values are not supported.
- Disabling **on Patch** does not disable the maximum population assignment. This option controls only the fish-list and fishing-zone repeat-mode patches.

## License

GNU General Public License v3.0 only (GPL-3.0-only). See [LICENSE](LICENSE) for the full license.
