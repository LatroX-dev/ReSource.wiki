# Developer API & Public Tags

ReSource exposes a stable, read-only Java API for mod developers and **[KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs)** scripts, plus a clean set of data-pack tags for fine-grained pack integration.

---

## Java & KubeJS API (`ReSourceApi`)

Class: **`dev.latrox.resourceunified.api.ReSourceApi`**

| Method | Return Type | Description |
| --- | --- | --- |
| `canonicalItemId(Identifier itemId)` | `Identifier` | Returns the active canonical item ID for `itemId` (or `itemId` unchanged if not replaced). |
| `canonicalItem(Item item)` | `Item` | Returns the active canonical `Item` for `item`. |
| `resolveCanonical(ItemStack stack)` | `ItemStack` | Safely resolves a stack to its canonical equivalent while respecting component safety rules (`allowed_stack_components`, stack size limits, custom functional defaults). |
| `isReplaced(Identifier itemId)` | `boolean` | Returns `true` if `itemId` is actively replaced by another canonical item. |
| `activeReplacements()` | `Map<Identifier, Identifier>` | Unmodifiable snapshot of all active `source → canonical` item replacements. |
| `activeForms()` | `Set<Identifier>` | Unmodifiable set of active ReSource material form IDs. |
| `activeOreGeneration()` | `List<OreGenerationEntry>` | Live snapshot of active ore-generation metadata (material, block ID, dimensions, Y-ranges, distribution, count multiplier). |
| `isProtectedNamespace(String namespace)` | `boolean` | Returns `true` if `namespace` is protected (`minecraft` or listed in `protected_mods`). |
| `isExternallyManaged()` | `boolean` | Returns `true` if `#resourceunified:externally_managed_materials` is present. |
| `activeProfileId()` | `String` | Returns the active `profile_id` from `pack.json` (default `"default"`). |

### Java Example

```java
import dev.latrox.resourceunified.api.ReSourceApi;
import net.minecraft.world.item.ItemStack;

public final class MyModCompat {
    public static ItemStack unifyReward(ItemStack reward) {
        return ReSourceApi.resolveCanonical(reward);
    }
}
```

### KubeJS Example

```js
const ReSourceApi = Java.loadClass('dev.latrox.resourceunified.api.ReSourceApi');

ServerEvents.loaded(event => {
  console.info('Active ReSource profile: ' + ReSourceApi.activeProfileId());
  console.info('Active replacements: ' + ReSourceApi.activeReplacements().size());
});
```

---

## Public Block & Item Tags

### Control & Opt-Out Tags

| Tag Type | Tag ID | Purpose |
| --- | --- | --- |
| Block | `resourceunified:preserve_native_ores` | Prevents listed ore blocks from being replaced during worldgen or unified in single-provider mode. |
| Item | `resourceunified:preserve_native_materials` | Opts specific native items out of automatic unification, recipe rewriting, and EMI/JEI hiding. |
| Item | `resourceunified:emi/always_visible` | Keeps listed items visible in EMI and JEI sidebars even when replaced. |
| Item | `resourceunified:externally_managed_materials` | Declaring this tag as empty (`{"values":[]}`) hands material rules and EMI/JEI ore pages over to external pack scripts/datapacks. |

### Ore Mapping & Supplemental Deposit Tags

| Tag Type | Tag ID Pattern | Purpose |
| --- | --- | --- |
| Block | `resourceunified:ore_replacements/<target_ore>` | Maps untagged or custom-host ore block IDs directly to `resourceunified:<target_ore>` (e.g. `deepslate_silver_ore`). |
| Biome | `resourceunified:extra_deposits/<material>` | Opt-in biomes where ReSource's supplemental built-in deposit for `<material>` should generate. |
| Block | `resourceunified:ore_sources/<material>` | Identifies untagged ore providers when checking supplemental deposit eligibility. |

### Migration Profile Tag

| Tag Type | Tag ID | Purpose |
| --- | --- | --- |
| Item | `resourceunified:migration/explicit_sources` | Lists original item IDs that manual world conversion maps using the pack's verified direct-import profile mappings. |

### Harvest-Tier Catalog Tags

ReSource organizes its built-in catalog ore and storage block harvest tiers cleanly via:
- `resourceunified:catalog/needs_stone_tool` (referenced by `#minecraft:needs_stone_tool`)
- `resourceunified:catalog/needs_iron_tool` (referenced by `#minecraft:needs_iron_tool`)
- `resourceunified:catalog/needs_diamond_tool` (referenced by `#minecraft:needs_diamond_tool`)
- `resourceunified:catalog/needs_netherite_tool` (referenced by `#neoforge:needs_netherite_tool`)
