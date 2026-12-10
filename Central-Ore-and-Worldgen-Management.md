# Central Ore & Worldgen Management

ReSource preserves your modpack's natural ore balance by default, while giving pack authors full centralized control over ore generation across **every installed mod** from a single live-reloadable file.

![In-game ReSource ores across Stone, Deepslate, Nether, and End with Jade harvest tier](https://raw.githubusercontent.com/LatroX-dev/ReSource/main/artwork/listing/screenshots/ores-showcase-ingame.jpg)

---

## How Native Ore Unification Works

1. **Zero stray deposits:** Installing ReSource alone adds **no** ore veins to fresh worlds.
2. **Original generators stay in control:** If both [Mekanism](https://www.curseforge.com/minecraft/mc-mods/mekanism) and [Energized Power](https://www.curseforge.com/minecraft/mc-mods/energized-power) generate tin in the same biome, both original placements run with their own heights, vein sizes, and frequencies.
3. **Post-decoration block conversion:** During chunk generation, supported veins and disks place their original blocks first so subsequent worldgen features in the same or neighboring chunks still match them. Once decoration finishes, surviving blocks of shared materials are swapped to the matching ReSource ore and host rock (`stone`, `deepslate`, `netherrack`, `end_stone`, etc.).
4. **Provider-aligned harvest tiers:** ReSource's ore and storage block harvest tags (`#minecraft:needs_stone_tool`, `#minecraft:needs_iron_tool`, `#minecraft:needs_diamond_tool`, `#neoforge:needs_netherite_tool`) are aligned with originating mods and displayed accurately in [Jade](https://www.curseforge.com/minecraft/mc-mods/jade).
5. **JAMD safety guard:** When [JAMD](https://www.curseforge.com/minecraft/mc-mods/jamd) is installed, ReSource guards JAMD ore target tables against uninstalled optional ore providers by substituting zero-probability air placeholders so remaining dimension features keep deterministic seeds.

### Global Single-Provider Ore Unification (Opt-In)

By default, an ore supplied by only one mod keeps its original block and drops. To unify compatible single-provider modded ores alongside multi-provider ores, set this flag in `config/resourceunified/pack.json`:

```json
{
  "schema_version": 1,
  "unify_single_provider_ores": true
}
```

Even when enabled, `minecraft`, `protected_mods`, `#resourceunified:preserve_native_ores`, block entities, structure templates, and non-default block states keep their original blocks.

---

## Centralized Worldgen Rules (`worldgen.json`)

Create optional `config/resourceunified/worldgen.json` (override path via `-Dresourceunified.worldgenConfig=/path/to/worldgen.json`) to tune ore placements across **all mods** from one place. Changes reload live with `/reload` for newly generated chunks and [EMI](https://www.curseforge.com/minecraft/mc-mods/emi) / [JEI](https://www.curseforge.com/minecraft/mc-mods/jei) ore pages. When `worldgen.json` is absent, chunk generation runs untouched with zero overhead.

```json
{
  "schema_version": 1,
  "rules": [
    {
      "target": "tin",
      "enabled": false
    },
    {
      "target": "osmium",
      "count_multiplier": 1.5,
      "min_y": 8,
      "max_y": 40,
      "dimensions": ["minecraft:overworld"]
    },
    {
      "target": "#c:ores/uranium",
      "max_y": 0,
      "exclude_dimensions": ["minecraft:the_nether"]
    },
    {
      "target": "mekanism:fluorite_ore",
      "count_multiplier": 0.75
    },
    {
      "target": "@examplemod",
      "count_multiplier": 0.5
    }
  ]
}
```

### Supported `target` Selectors

| Selector Syntax | Example | Matches |
| --- | --- | --- |
| Material name | `"tin"`, `"osmium"` | All ores belonging to that material family across all mods |
| Exact block ID | `"mekanism:osmium_ore"` | One specific ore block ID |
| Block tag | `"#c:ores/uranium"` | Every ore block matching that tag |
| Mod namespace | `"@examplemod"` | All ore placements belonging to that mod |
| Wildcard | `"*"` | All managed modded ore placements |

### Rule Fields & Merge Behavior

- **`enabled`** (`boolean`, default `true`): Set `false` to disable matching ore placements entirely.
- **`count_multiplier`** (`0.0` .. `16.0`, default `1.0`): Scales vein placement count (`0.0` disables placement).
- **`min_y` / `max_y`** (`integer`, optional): Setting **both** resamples veins uniformly within that Y-band; setting only one acts as a hard lower or upper clamp.
- **`dimensions` / `exclude_dimensions`** (`string[]`, optional): Dimension IDs (`"minecraft:overworld"`, `"minecraft:the_nether"`, `"minecraft:the_end"`, or modded dimensions).
- **Merge precedence:** Rules apply from least-specific (`"*"`, `"@mod"`) to most-specific (`"#tag"`, `"material"`, exact block ID), and multiple per-dimension rules for the same ore combine their allowed dimensions cleanly rather than cancelling each other out.
- Startup/reload errors are written with exact JSON field locations to `logs/resourceunified-worldgen-diagnostics.json`.

---

## Live Ore Distribution Scanner (`/resourceunified scan-ores`)

Verify your worldgen balance against **real generated chunks** directly in-game:

```text
/resourceunified scan-ores [radius_chunks]
```

- `radius_chunks`: `1` to `6` (default `3`, scanning a `(2r+1) × (2r+1)` chunk area around the caller; requires operator or single-player owner).
- Reports live per-ore counts, average `blocks/chunk`, observed `min_y..max_y`, `peak_y`, and per-mod totals in chat, and writes full machine-readable exports to:
  - `logs/resourceunified-ore-scan-<dimension>.json`
  - `logs/resourceunified-ore-scan-<dimension>.csv`

---

## Custom Ore Mapping & Preservation Tags

- **Preserve specific native ores:** Add block IDs to `data/resourceunified/tags/block/preserve_native_ores.json`.
- **Map untagged or custom-host ores:** Add source block IDs to `data/resourceunified/tags/block/ore_replacements/<target_ore>.json`, e.g. `deepslate_silver_ore.json`:
  ```json
  {"values": [{"id": "example:silver_in_deepslate", "required": false}]}
  ```
- **Supplemental built-in deposits:** Put target biomes in `resourceunified:extra_deposits/<material>` (and optional untagged source blocks in `resourceunified:ore_sources/<material>`). Restart the world after changing datapack ore mapping tags.
