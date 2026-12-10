# World Migration & Storage Protection

ReSource protects existing worlds across modpack updates, supplier-mod removals, and even a full uninstall of ReSource itself—covering placed ores, containers, offline players, machines, and digital storage networks.

> **First-time migration duration:** Before changing any save data, ReSource automatically creates a full byte-verified backup and shows live progress (current stage, progress bar, percentage, and file/region counters in singleplayer; periodic `INFO` status lines in client and server logs). On large or older worlds with thousands of explored chunks, this one-time migration can take several minutes—do not close the game or server while it is running. Once finished, future loads open normally without re-migrating.

![ReSource World Migration UI dialog](https://raw.githubusercontent.com/LatroX-dev/ReSource/main/artwork/listing/screenshots/migration-ui-ingame.jpg)

---

## Supported Storage & Machine Coverage

When a material supplier mod is removed (or during world migration / removal), ReSource preserves recognized ingots, raw materials, nuggets, dusts, gems, and plain storage blocks across:

| Ecosystem | Covered Blocks, Entities & Saved Data |
| --- | --- |
| **Terrain & World** | Saved ore blocks across all dimensions (Overworld, Nether, End, modded dimensions); unmapped ores with unique state/BE data are safely held in a **Preserved Ore** block until the supplier returns |
| **Players & Vanilla** | Online & offline player inventories (primary + backup `.dat`), equipment, ender chests, item entities, chests, trapped chests, barrels, shulker boxes, bundles, vanilla furnaces & crafters |
| **[Iron Chests](https://www.curseforge.com/minecraft/mc-mods/iron-chests)** | All upgraded chest tiers |
| **[Sophisticated Storage](https://www.curseforge.com/minecraft/mc-mods/sophisticated-storage) / [Backpacks](https://www.curseforge.com/minecraft/mc-mods/sophisticated-backpacks) / [In Motion](https://www.curseforge.com/minecraft/mc-mods/sophisticated-storage-in-motion)** | Chests, barrels, limited barrels, shulker boxes, tanks, decoration tables, placed backpacks, picked-up/taped `item_contents_storage`, Ender-linked `linked_storage_groups`, `moving_storage_data`, `backpack_storage`, `settings_templates`, `backpack_templates`, `mounted_storage`, Mob Catcher entities, memory filters, upgrades, render caches & decorative barrel materials |
| **[Functional Storage](https://www.curseforge.com/minecraft/mc-mods/functional-storage)** | Wooden/framed drawers, compacting drawers, armory cabinets, picked-up drawers & Ender Drawers saved data |
| **[Storage Drawers](https://www.curseforge.com/minecraft/mc-mods/storage-drawers)** | Standard, compacting, taped, detached & framed drawers, trims, controllers & framing tables |
| **[Applied Energistics 2](https://www.curseforge.com/minecraft/mc-mods/applied-energistics-2) (+ [ExtendedAE](https://www.curseforge.com/minecraft/mc-mods/extendedae))** | ME item cells, `facade_item`, `cable_bus` facades, Molecular Assembler `myPlan`, `exported_upgrades`, ExtendedAE Assembler Matrix/Buffer/Canner/Crystal Assembler/ME Packing Tape packages & Import/Export Card filters |
| **[Refined Storage](https://www.curseforge.com/minecraft/mc-mods/refined-storage)** | Item disks, placed storage blocks, `configuration_card_state`, Crafting/Pattern Grid matrices, External Storage tracked resources & Autocrafter in-flight tasks |
| **[Mekanism](https://www.curseforge.com/minecraft/mc-mods/mekanism)** | QIO drives, Portable QIO Dashboards, locked bins (`lock_type`/`mekanism:lock`), Personal Storage (`personal_storage/*.dat`), Entangloporter frequencies, Logistical Transporters, Robits, Digital Miner overflow & replace targets, Cardboard Boxes, Configuration Cards & machine slots |
| **[EnderDrives](https://www.curseforge.com/minecraft/mc-mods/enderdrives)** | Item disks & frequency storage (supporting 64-bit quantities beyond 32-bit limits without overflow, including WAL recovery) |
| **Processing Machines** | Machine slots & queued outputs in [Mekanism](https://www.curseforge.com/minecraft/mc-mods/mekanism), [Energized Power](https://www.curseforge.com/minecraft/mc-mods/energized-power), [FTB Industrial Contraptions](https://www.curseforge.com/minecraft/mc-mods/ftb-industrial-contraptions-forge), [Oritech](https://www.curseforge.com/minecraft/mc-mods/oritech), [Ender IO](https://www.curseforge.com/minecraft/mc-mods/ender-io), and [ReMatter](https://www.curseforge.com/minecraft/mc-mods/rematter) |

> **Component preservation:** Ordinary stacks seamlessly combine into their canonical ReSource equivalent. Stacks carrying supplier-specific data components are wrapped in a labeled **Preserved Material** holder (with a tooltip naming the original item ID, supplier mod, and sealed count) and automatically restore when the supplier returns.

---

## Converting an Existing World (Manual Workflow)

New worlds created with ReSource start normal play immediately without prompting. When adding ReSource to an existing save (keeping the original provider mods installed during conversion):

1. Open the world—the world owner or a server operator sees the **Unify materials** dialog (or open it anytime via `/resourceunified migrate ui`).
2. Optionally preview first without stopping the server:
   - `/resourceunified migrate preview install`
3. Start conversion via the button or `/resourceunified migrate install`.
4. ReSource saves and closes the world, creates a **byte-verified backup** under `.resourceunified-migrations/<world-folder>/<run>/backup/`, converts a separate copy, and swaps it atomically into place.
5. Check the result dialog (singleplayer) or `last-result.txt` / server log (`READY install`, dedicated server), then reopen the world.

---

## Uninstalling ReSource Safely (Reversible Removal)

Before removing ReSource from a converted world:

1. Keep the target supplier mods installed (with compatible configuration).
2. Preview return targets with `/resourceunified migrate preview remove`.
3. Open **Prepare removal** in `/resourceunified migrate ui` or run `/resourceunified migrate remove`.
4. Wait for **Ready to remove ReSource** (or `READY remove` in `last-result.txt`).
5. Remove the ReSource JAR from both server and clients.

If any saved ReSource item or block has no compatible installed supplier to return to, ReSource **refuses** the removal cleanly, keeps the world intact, and reports the missing provider mod(s).

---

## Retiring Legacy Material Providers (`retirement.json`)

To retire legacy unification/material mods (such as AllTheOres or JAOPCA) through the in-place workflow, supply `config/resourceunified/retirement.json` before launch while the retiring JARs are still installed:

```json
{
  "schema_version": 1,
  "providers": ["alltheores", "jaopca"]
}
```

ReSource captures the departing providers' active recipes, tags, and ore placements into a world-scoped `datapacks/resourceunified-retained.zip` so future chunks and crafting keep working after you remove the named JARs listed in `READY install`. To apply that snapshot as the default for brand-new worlds in your modpack, copy `datapacks/resourceunified-retained.zip` to `config/resourceunified/provider-preset.zip` (optionally ordering pack overrides via `config/resourceunified/provider-preset-before.txt`).

---

## Pack-Author Automated Upgrades (`auto_on_open` & `Import world`)

For verified modpack updates where players upgrade from earlier pack versions:
- **Automatic in-place conversion on open:** Supply verified `config/resourceunified/direct-import/profile.json` (with `"auto_on_open": true`), `resourceunified-materials.json`, and `resourceunified-retained.zip`. When players open their existing save normally, ReSource creates a byte-verified backup, displays live progress while converting the save before Minecraft loads it, and keeps the world's folder and name.
- **Broad cross-version matching (`auto_match_mode`):** Set `"auto_match_mode": "providers"` when an update profile should automatically migrate saves from any earlier pack release carrying the retiring provider mods (even with grown `DataPacks`, custom `serverconfig/`, or extra player mods), while still skipping vanilla/unrelated worlds and already-migrated saves.
- **Timeless profile IDs & `profile_aliases`:** Use a timeless `"profile"` identifier (without a version suffix) and list any older versioned profile IDs in `"profile_aliases"` so previously migrated saves stay recognized and upgradable.
- **Manual copy import:** Leave `"auto_on_open": false` so singleplayer users can pick **Import world** in the world list (or set `-Dresourceunified.importWorld=/absolute/path/to/source/world` on a dedicated server) to create a separate playable copy alongside a verified backup under `.resourceunified-imports/<run>/`.
- **Chained profile upgrades:** List earlier supported releases in `previous_material_profiles` (with `core_version`, `profile_sha256`, `mapping_sha256`, and `retained_sha256`) and guard custom variants with `source_identity_mods`.

For exhaustive low-level profile schema details, see [docs/pack-configuration.md](https://github.com/LatroX-dev/ReSource/blob/main/docs/pack-configuration.md#changing-an-existing-world).
