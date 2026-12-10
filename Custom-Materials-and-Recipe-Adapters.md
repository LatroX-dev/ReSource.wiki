# Custom Materials & Machine Recipe Adapters

ReSource lets modpack authors declare brand-new materials without writing Java and unify machine outputs/inputs across **17 built-in mod families** or any custom recipe serializer via JSON.

![ReSource unified material catalog](https://raw.githubusercontent.com/LatroX-dev/ReSource/main/artwork/listing/screenshots/material-showcase.jpg)

---

## Declaring Custom Materials (`materials` in `pack.json`)

Add entries to the top-level `materials` array in `config/resourceunified/pack.json`. ReSource registers deterministic IDs before registry freeze on both client and server (`resourceunified:<material>_<form>` or `resourceunified:raw_<material>`), generates common `c:*` tags, pickaxe/harvest tags, loot tables, baseline smelting/blasting/packing/unpacking recipes, English translations, and fallback client models (mounted at lowest resource-pack priority so custom resource packs override them effortlessly).

```json
{
  "schema_version": 1,
  "profile_id": "cobalt-pack",
  "materials": [
    {
      "id": "cobalt",
      "display_name": "Cobalt",
      "forms": [
        "ore",
        "deepslate_ore",
        "raw",
        "raw_block",
        "ingot",
        "nugget",
        "dust",
        "plate",
        "block"
      ],
      "mining_tier": "iron",
      "light_level": 0,
      "color": "#3B74D6",
      "recipes": {
        "smelting": true,
        "blasting": true,
        "packing": true,
        "unpacking": true
      }
    }
  ]
}
```

### Supported Material Forms (19)

- **Ores & storage:** `ore`, `deepslate_ore`, `nether_ore`, `end_ore`, `raw`, `raw_block`, `block`
- **Primary refined:** `ingot`, `nugget`, `gem`, `dust`, `small_dust`, `tiny_dust`
- **Workshop parts:** `plate`, `rod`, `wire`, `gear`, `screw`

### Material Declaration Options

| Field | Default | Description |
| --- | --- | --- |
| `id` | *(required)* | Lowercase registry path identifier (e.g., `"cobalt"`). |
| `display_name` | *(required)* | English display name prefix used in generated `en_us` translations. |
| `forms` | *(required)* | Non-empty list of forms to register. |
| `mining_tier` | `"iron"` | Harvest tier for ore/storage blocks: `"none"`, `"stone"`, `"iron"`, or `"diamond"`. |
| `light_level` | `0` | Light emission (`0..15`) for registered block forms. |
| `color` | `null` | Hex RGB tint (`"#3B74D6"`) applied to generated fallback item models. |
| `recipes` | all `true` | Toggle generated baseline `smelting`, `blasting`, `packing`, and `unpacking` recipes. |

> **Important:** Keep declared material IDs and forms stable alongside saves that use them. Back up your world and `pack.json` together before editing custom declarations.

See the complete working **[Independent Cobalt Example Pack](https://github.com/LatroX-dev/ReSource/tree/main/examples/independent-cobalt-pack)** in the repository.

---

## Built-In Machine Recipe Support (17 Mod Families)

The `recipes` use automatically unifies outputs—and expands exact-item inputs to accept the canonical material alongside the original—across these built-in serializer families:

| Mod | Built-in Output Unification | Exact-Item Input Expansion |
| --- | :---: | :---: |
| **Vanilla** (crafting, smelting, blasting, smithing, stonecutting) | Yes | Yes |
| **[Mekanism](https://www.curseforge.com/minecraft/mc-mods/mekanism)** / **[Version Locked](https://www.curseforge.com/minecraft/mc-mods/mekanism-version-locked)** | Yes | Yes |
| **[Mekanism: More Machine](https://www.curseforge.com/minecraft/mc-mods/mekanism-more-machine)** | Yes | Yes |
| **[Energized Power](https://www.curseforge.com/minecraft/mc-mods/energized-power)** | Yes | Yes |
| **[Ender IO](https://www.curseforge.com/minecraft/mc-mods/ender-io)** | Yes | Yes |
| **[Oritech](https://www.curseforge.com/minecraft/mc-mods/oritech)** | Yes | Yes |
| **[FTB Industrial Contraptions](https://www.curseforge.com/minecraft/mc-mods/ftb-industrial-contraptions-forge)** | Yes | Yes |
| **[Occultism](https://www.curseforge.com/minecraft/mc-mods/occultism)** | Yes | Yes |
| **[Infinity Nexus](https://www.curseforge.com/minecraft/mc-mods/infinity-nexus-mod)** | Yes | Yes |
| **[Integrated Dynamics](https://www.curseforge.com/minecraft/mc-mods/integrated-dynamics)** | Yes | Yes |
| **[Create](https://www.curseforge.com/minecraft/mc-mods/create)** | Yes | Yes |
| **[Applied Energistics 2](https://www.curseforge.com/minecraft/mc-mods/applied-energistics-2)** | Yes | Yes |
| **[Immersive Engineering](https://www.curseforge.com/minecraft/mc-mods/immersive-engineering)** | Yes | Yes |
| **[Modern Industrialization](https://www.curseforge.com/minecraft/mc-mods/modern-industrialization)** | Yes | Configurable via `recipe_adapters` |
| **[Thermal Expansion](https://www.curseforge.com/minecraft/mc-mods/thermal-expansion)** (CoFH) | Yes | Yes |
| **[Industrial Foregoing](https://www.curseforge.com/minecraft/mc-mods/industrial-foregoing)** | Yes | Yes |
| **[PneumaticCraft: Repressurized](https://www.curseforge.com/minecraft/mc-mods/pneumaticcraft-repressurized)** | Yes | Yes |
| **[ReMatter](https://www.curseforge.com/minecraft/mc-mods/rematter)** | Yes | Yes |

In addition, **Villager & Wandering Trader offers** normalize plain replaced materials while preserving custom components, trade uses, demand, prices, and XP flags, and **Anvil repairs** accept canonical materials for tools and armor whose repair ingredient was unified (respecting vanilla's 40-level cap).

---

## Custom Machine Recipe Adapters (`recipe_adapters`)

For any third-party machine serializer not listed above, declare verified JSON field paths either inside `pack.json` (`"recipe_adapters": [...]`) or in a data pack under `data/<namespace>/resourceunified/recipe_adapters/*.json` (supporting either a single adapter object or `{"adapters": [...]}`). Precedence order: `pack.json` overrides data packs, which override built-in defaults.

```json
{
  "recipe_type": "examplemod:hydraulic_press",
  "item_result_paths": ["result", "byproducts[]"],
  "ingredient_paths": ["catalyst"],
  "counted_ingredient_paths": ["inputs[]"]
}
```

- At least one of `item_result_paths`, `ingredient_paths`, or `counted_ingredient_paths` must be non-empty.
- Use `.` for nested objects and `[]` to traverse JSON arrays (`counted_ingredient_paths` targets wrapper objects containing an `ingredient` field).
- Energy costs, fluid tanks, processing times, and secondary drop chances remain completely untouched.
- Run `/resourceunified audit` to detect any unhandled material recipe serializers present in your modpack.

---

## Smart Recipe Deduplication & Questbook Protection

Controlled by `defaults.deduplicate_recipes` (default `true`):
- Collapses functionally identical vanilla and supported machine recipes on unified materials (and cleans up narrower single-item recipes strictly covered by a broader surviving recipe).
- **Never collapses** recipes that differ in multi-input ratios, ordered machine slots, output counts, experience, cooking times, energy, byproducts, custom components, non-item `tag_empty` conditions, or custom serializer fields.
- **Always preserves** genuine vanilla recipes, IDs listed in `protected_recipes`, and recipe IDs referenced by installed questbooks or guidebooks:
  - **[FTB Quests](https://www.curseforge.com/minecraft/mc-mods/ftb-quests)**
  - **[Ember's Questing](https://www.curseforge.com/minecraft/mc-mods/embers-questing)**
  - **[Patchouli](https://www.curseforge.com/minecraft/mc-mods/patchouli)**
  - **[Modonomicon](https://www.curseforge.com/minecraft/mc-mods/modonomicon)**
  - **[GuideME](https://www.curseforge.com/minecraft/mc-mods/guideme)** (AE2 Guide)
