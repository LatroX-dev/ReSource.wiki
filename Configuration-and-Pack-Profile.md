# Configuration & Pack Profile (`pack.json`)

ReSource works out of the box with **no configuration file required**. When you want to customize unification, pin specific mod suppliers, protect mods or recipes, or declare new materials, create `config/resourceunified/pack.json` (or override the path via `-Dresourceunified.packConfig=/path/to/pack.json`).

For multiplayer, install the same `pack.json` on the dedicated server and every client, then restart. Changes to ordinary data-pack recipes and `worldgen.json` apply live with `/reload`.

---

## In-Game Configuration Screen

Clients can open **Mods → ReSource → Config** in NeoForge's mod list to toggle core options without touching JSON files:

![ReSource native NeoForge configuration screen](https://raw.githubusercontent.com/LatroX-dev/ReSource/main/artwork/listing/screenshots/config-screen-ingame.jpg)

- Edits are merged **non-destructively** into `config/resourceunified/pack.json`, preserving all custom `selections`, `materials`, `protected_mods`, `protected_recipes`, and `recipe_adapters`.
- In remote multiplayer, server-authoritative toggles are locked read-only and only client-side EMI/JEI display toggles are saved locally.
- Purely client-side `emi.*` options **never** trigger multiplayer profile-mismatch disconnects.

---

## Top-Level `pack.json` Schema

```json
{
  "schema_version": 1,
  "profile_id": "my-modpack",
  "unification_mode": "auto_with_overrides",
  "unify_single_provider_ores": false,
  "require_client_config_match": true,
  "protected_mods": [],
  "protected_recipes": [
    "examplemod:custom_steel_recipe"
  ],
  "emi": {
    "hide_replaced_items": true,
    "canonicalize_slots": true,
    "search_aliases": true,
    "worldgen_pages": true
  },
  "defaults": {
    "supplier_preference": ["resourceunified", "mekanism", "energizedpower"],
    "missing_provider": "fallback",
    "uses": ["recipes", "loot", "pickup", "inventory"],
    "deduplicate_recipes": true
  },
  "selections": [],
  "materials": [],
  "recipe_adapters": []
}
```

### Top-Level Fields

| Field | Default | Description |
| --- | --- | --- |
| `schema_version` | `1` | Required schema version (`1`). |
| `profile_id` | `"default"` | Identifier shown in `/resourceunified status`, logs, and multiplayer handshake checks. |
| `unification_mode` | `"auto_with_overrides"` | `"auto_with_overrides"` merges your `selections` on top of automatic unification for all other shared materials. `"explicit_only"` disables automatic unification so only explicit `selections` apply. |
| `unify_single_provider_ores` | `false` | When `true`, also unifies compatible single-provider modded ores into ReSource ores (still respecting `minecraft`, `protected_mods`, `#resourceunified:preserve_native_ores`, block entities, and custom block states). |
| `require_client_config_match` | `true` *(when `pack.json` exists)* | Verifies that connecting clients match the server's material declarations and gameplay configuration. |
| `protected_mods` | `[]` | Mod namespaces excluded from automatic unification, ore replacement, deduplication, and migration (`minecraft` is always protected). Example: `["create", "thermal"]`. |
| `protected_recipes` | `[]` | Exact recipe IDs pinned against automatic deduplication. |
| `emi` | all `true` | Client-side [EMI](https://www.curseforge.com/minecraft/mc-mods/emi) & [JEI](https://www.curseforge.com/minecraft/mc-mods/jei) display options (see [EMI & JEI Integration](EMI-and-JEI-Integration)). |
| `defaults` | see above | Shared defaults inherited by every entry in `selections` unless overridden. |
| `selections` | `[]` | Explicit per-material / per-form supplier rules. |
| `materials` | `[]` | Custom materials registered before registry freeze without writing Java (see [Custom Materials & Recipe Adapters](Custom-Materials-and-Recipe-Adapters)). |
| `recipe_adapters` | `[]` | Custom machine recipe JSON path definitions (see [Custom Materials & Recipe Adapters](Custom-Materials-and-Recipe-Adapters)). |

---

## Explicit Supplier Selections (`selections`)

Each entry in `selections` targets a `(material, form)` pair and looks up candidates in its common item tag (for example `c:ingots/tin`):

```json
{
  "material": "tin",
  "form": "ingot",
  "supplier_preference": ["energizedpower", "resourceunified"],
  "missing_provider": "fallback",
  "uses": ["recipes", "loot", "pickup", "inventory"],
  "candidates": {
    "mekanism": "mekanism:ingot_tin"
  },
  "extra_items": [],
  "exclude_items": [],
  "exclude_recipes": []
}
```

- **`supplier_preference`**: Ordered priority list of mod namespaces or explicit item IDs (`"namespace:item"`).
- **`candidates`**: Disambiguates a mod namespace that registers multiple items in the same tag.
- **`extra_items`**: Includes untagged item IDs in the selection.
- **`exclude_items`**: Excludes specific items that have distinct gameplay behavior.
- **`exclude_recipes`**: Excludes specific recipe IDs from rewriting.

### `missing_provider` Policies

| Value | Behavior when preferred supplier is unavailable |
| --- | --- |
| `"fallback"` | Try remaining `supplier_preference` entries, then an explicit `fallback` item, then ReSource's registered form. |
| `"warn"` | Try remaining preferences and log a warning; if none resolves, retain the original output. |
| `"keep_original"` | Keep the original output whenever the first preference is absent. |
| `"fail"` | Record a startup diagnostic error if no preference resolves or a pinned item from a loaded mod is missing. |

### Gameplay `uses`

| Use | What it normalizes |
| --- | --- |
| `"recipes"` | Crafting, smelting, blasting, smithing, villager trades, anvil repairs, and supported machine recipe outputs/inputs. |
| `"loot"` | Block and entity loot drops for replaced materials. |
| `"pickup"` | Plain replaced items picked up by players. |
| `"inventory"` | Plain replaced items in survival and adventure player inventories (including offhand; creative and spectator players are bypassed). |

Set `"uses": []` on a selection to dry-run and inspect resolution in `/resourceunified inspect <material>` before activating it.

---

## Stack Component Safety

By default, automatic conversions preserve stack counts, custom item names, and lore. Any stack carrying other custom components, exceeding target stack limits, or having distinct functional defaults (such as armor trim materials) keeps its original identity untouched.

Pack authors can fine-tune component handling inside `defaults` or individual `selections` using:
- `allowed_stack_components` — Data component IDs preserved safely during automatic conversion.
- `ignored_prototype_components` — Prototype component differences ignored when comparing item equivalence.

---

## Externally Managed Packs

If a modpack handles all material unification through external scripts or custom data packs, include the empty item tag `data/resourceunified/tags/item/externally_managed_materials.json`:

```json
{"values": []}
```

When present, ReSource hands material rules and EMI/JEI ore-generation pages over to the pack while still keeping its built-in blocks, items, and migration tooling available.
