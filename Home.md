# Welcome to the ReSource Wiki

<p align="center">
  <img src="https://raw.githubusercontent.com/LatroX-dev/ReSource/main/artwork/listing/resource-logo.png" alt="ReSource Logo" width="128" />
</p>

**ReSource** is a standalone ore, material, and worldgen unification mod for **Minecraft 26.1.2**, **NeoForge 26.1.2.130+**, and **Java 25**. It was developed for **[LatroX's Xtreme – Tech ReForging](https://www.curseforge.com/minecraft/modpacks/latroxs-xtreme-tech-reforging)** alongside its sister mod **[ReMatter](https://www.curseforge.com/minecraft/mc-mods/rematter)**, and works completely standalone in any modpack out of the box, with optional full pack configuration.

![ReSource pipeline overview](https://raw.githubusercontent.com/LatroX-dev/ReSource/main/artwork/listing/screenshots/unification-overview.jpg)

---

## How ReSource Works

1. **Multi-provider detection:** On startup and reload, ReSource inspects all loaded mods' material tags (`c:ores/*`, `c:raw_materials/*`, `c:ingots/*`, `c:dusts/*`, `c:plates/*`, `c:gears/*`, `c:wires/*`, `c:rods/*`, `c:nuggets/*`, `c:gems/*`, `c:storage_blocks/*`) and active worldgen features.
2. **Non-invasive defaults:** Only materials independently supplied by **two or more mods** are unified automatically. Ores and metals unique to a single mod keep their native blocks, drops, and recipes by default (pack authors can opt into global ore unification via `"unify_single_provider_ores": true`). Installing ReSource by itself adds **zero stray ore deposits**.
3. **Preserved original worldgen:** Overlapping mods' original ore placements continue running at their configured biomes, heights, vein sizes, and frequencies—ReSource converts surviving placed blocks of shared materials after chunk decoration so downstream features and biomes stay faithful.
4. **Full gameplay & UI coverage:** Recipes, machine outputs across 17 built-in mod families, villager & wandering trader offers, anvil repairs, loot drops, player pickups, survival inventories, [EMI](https://www.curseforge.com/minecraft/mc-mods/emi) / [JEI](https://www.curseforge.com/minecraft/mc-mods/jei), and backed-up world/storage migrations all stay synchronized from one authoritative source of truth.

---

## Wiki Guides

| Guide | What you will find |
| --- | --- |
| **[Material Catalog](Material-Catalog)** | Complete list of all 1,000+ built-in items and blocks across 215 material families, ore pickaxe tiers, standard & processing forms, and a full A–Z registry ID index. |
| **[Configuration & Pack Profile](Configuration-and-Pack-Profile)** | Full `config/resourceunified/pack.json` schema, supplier selection, `unification_mode`, `protected_mods`, `protected_recipes`, component safety, multiplayer sync, and the in-game Config GUI. |
| **[Central Ore & Worldgen Management](Central-Ore-and-Worldgen-Management)** | Native ore placement rules, `unify_single_provider_ores`, `config/resourceunified/worldgen.json`, target selectors, dimension/Y-range merging, ore replacement tags, and `/resourceunified scan-ores`. |
| **[Custom Materials & Recipe Adapters](Custom-Materials-and-Recipe-Adapters)** | Declaring custom materials without Java, all 19 supported forms, built-in compatibility across 17 machine families, questbook-safe deduplication, and custom JSON/datapack `recipe_adapters`. |
| **[EMI & JEI Integration](EMI-and-JEI-Integration)** | Sidebar hiding, `@mod` & `@/regex/` provider attribution, localized search aliases, slot & BoM tree projection, tag-page deduplication, and interactive live Ore Generation graphs. |
| **[World Migration & Storage Protection](World-Migration-and-Storage-Protection)** | Safe conversion of existing saves, automatic `auto_on_open` upgrades, `Import world`, `retirement.json`, reversible removal (`migrate remove`), and the full supported storage matrix. |
| **[Commands, Diagnostics & Troubleshooting](Commands-Diagnostics-and-Troubleshooting)** | All `/resourceunified` commands, report and diagnostic JSON/CSV files, multiplayer mismatch checks, and troubleshooting steps. |
| **[Developer API & Tags](Developer-API)** | `dev.latrox.resourceunified.api.ReSourceApi` reference (Java & [KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs)) and every public block/item tag exposed by ReSource. |

---

## Installation Requirements

- **Minecraft:** `26.1.2`
- **Mod Loader:** NeoForge `26.1.2.130` or newer
- **Java:** JDK / JRE `25`
- **Environment:** Required on both **client and dedicated server** (with matching `config/resourceunified/pack.json` when using a custom pack profile).

Looking for a hands-on starting point? Inspect the working **[Independent Cobalt Example Pack](https://github.com/LatroX-dev/ReSource/tree/main/examples/independent-cobalt-pack)** in the repository.
