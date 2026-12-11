# EMI & JEI Integration

ReSource ships full, standalone client integration for both **[EMI](https://www.curseforge.com/minecraft/mc-mods/emi)** (including **[PF-EMI](https://www.curseforge.com/minecraft/mc-mods/pf-emi)** and **[SEMI (Seasonal EMI)](https://www.curseforge.com/minecraft/mc-mods/semi-seasonal-emi)**) and **[Just Enough Items (JEI)](https://www.curseforge.com/minecraft/mc-mods/jei)**. Everything is driven by the connected server's live synced replacements and updates automatically on `/reload`.

![Live EMI Ore Generation pages and deduplicated sidebar](https://raw.githubusercontent.com/LatroX-dev/ReSource/main/artwork/listing/screenshots/emi-worldgen-ingame.jpg)

---

## Feature Matrix: EMI vs. JEI

| Capability | Config Key (`pack.json → emi`) | EMI (PF-EMI / SEMI) | JEI |
| --- | --- | :---: | :---: |
| Hide unused ReSource items & replaced duplicate items | `hide_replaced_items` *(default `true`)* | Yes | Yes |
| Localized search aliases for replaced supplier items | `search_aliases` *(default `true`)* | Yes | Yes |
| Live **Ore Generation** category synced from server placements | `worldgen_pages` *(default `true`)* | Yes | Yes |
| Keep canonical items searchable under replaced mods (`@mod` & `@/regex/`) | `hide_replaced_items` | Yes | — |
| Project replaced items to canonical material in recipe slots & BoM trees | `canonicalize_slots` *(default `true`)* | Yes | — |
| Deduplicate unified equivalents on tag viewer pages | `hide_replaced_items` | Yes | — |
| Redirect loot/worldgen viewer outputs (`ali:*_loot`, `jeresources:mob`, `jeiworldgen:world_generation`) | `canonicalize_slots` | Yes | — |

> **Client-side freedom:** All `emi.*` toggles can be customized locally via **Mods → ReSource → Config** (or `config/resourceunified/pack.json`) without causing multiplayer config-mismatch disconnects.

---

## `@mod` Provider Attribution & Deduplicated Recipes in EMI

When ReSource hides a replaced item (such as Mekanism's Tin Ingot in favor of the canonical unified Tin Ingot), searching `@mekanism` in EMI still displays the canonical Tin Ingot, Ore, Raw Tin, and Storage Block cleanly under Mekanism—so players browsing a mod's items never think a material disappeared:

![EMI @mekanism provider attribution and deduplicated recipes](https://raw.githubusercontent.com/LatroX-dev/ReSource/main/artwork/listing/screenshots/emi-unification-ingame.jpg)

- Recipe slot and Bill-of-Materials (BoM) tree projection is **display-only**: underlying recipe ingredients remain intact so quick-fill crafting transfer (`+`) and missing-item checks always match what the server expects.

---

## Live Ore Generation Pages

When `emi.worldgen_pages` is enabled (default `true`), ReSource reads the server's real active ore placements (including any active `config/resourceunified/worldgen.json` multipliers, Y-bands, and dimension filters) and publishes live **Ore Generation** pages with interactive Y-level distribution graphs in both EMI and JEI:
- **Interactive height-distribution graph:** Plots combined ore density from high Y (left) down to deep/negative Y (right), highlights the peak Y-level and Overworld deepslate boundary (`Y = 0`), and shows exact Y-level tooltips when hovering over the curve.
- Automatically reflects `/reload` changes to `worldgen.json` and data packs.
- Automatically hides itself when the pack declares `#resourceunified:externally_managed_materials` so external worldgen viewer mods or custom pack plugins never clash.

---

## Keeping Specific Items Visible

- **Force visibility in EMI/JEI only** (while keeping unification active): add the item ID to `data/resourceunified/tags/item/emi/always_visible.json`.
- **Opt a native item out of unification AND hiding completely:** add the item ID to `data/resourceunified/tags/item/preserve_native_materials.json`.
- Note: Sidebar visibility rules affect only the recipe browser—stored stacks in worlds and inventories keep their real IDs.
