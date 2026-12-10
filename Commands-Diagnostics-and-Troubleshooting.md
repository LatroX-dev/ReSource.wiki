# Commands, Diagnostics & Troubleshooting

ReSource includes built-in inspection, auditing, live chunk ore scanning, and structured JSON/CSV diagnostics so players and pack authors never have to guess why an item, recipe, or ore resolved the way it did.

![Live /resourceunified scan-ores output in chat](https://raw.githubusercontent.com/LatroX-dev/ReSource/main/artwork/listing/screenshots/commands-scanner-ingame.jpg)

---

## Command Reference

| Command | Permission | Description |
| --- | --- | --- |
| `/resourceunified status` | All players | Displays the active `profile_id`, unification mode, active replacement counts, and loaded `worldgen.json` rule count. |
| `/resourceunified inspect <material>` | All players | Shows explicit `pack.json` selections, active automatic ownership, candidate items, and active gameplay uses for `<material>` (e.g., `tin`, `silver`, `uranium`). |
| `/resourceunified audit` | Operator / SP owner | Audits all detected shared material families, active machine recipe adapters, and any unhandled material recipe serializers; writes `logs/resourceunified-audit.json`. |
| `/resourceunified scan-ores [radius_chunks]` | Operator / SP owner | Scans real generated chunks around the caller (`radius_chunks`: `1..6`, default `3`), reporting counts, `blocks/chunk`, Y-ranges, peak Y, and per-mod totals; exports `logs/resourceunified-ore-scan-<dim>.json` and `.csv`. |
| `/resourceunified migrate ui` | Operator / SP owner | Opens the World Migration UI (**Unify materials** or **Prepare removal**). |
| `/resourceunified migrate preview install` | Operator / SP owner | Dry-runs world conversion against a copy while the server stays running; writes `resourceunified-materials.json` under `.resourceunified-migrations/<world>/`. |
| `/resourceunified migrate install` | Operator / SP owner | Stops the world/server, creates a verified backup, and converts the save in place. |
| `/resourceunified migrate preview remove` | Operator / SP owner | Dry-runs return targets for uninstalling ReSource and verifies all required supplier mods are installed. |
| `/resourceunified migrate remove` | Operator / SP owner | Stops the world/server, creates a verified backup, and converts saved ReSource materials back to installed supplier mods. |

---

## Log & Diagnostic Files

| File Path | Contents |
| --- | --- |
| `logs/resourceunified-pack-report.json` | Every resolved replacement, skipped conversion reason, and active material rule summary. |
| `logs/resourceunified-pack-diagnostics.json` | Exact JSON field paths for any `pack.json` syntax, schema, or `missing_provider: "fail"` errors. |
| `logs/resourceunified-worldgen-diagnostics.json` | Exact JSON field paths for any `worldgen.json` validation errors or warnings. |
| `logs/resourceunified-audit.json` | Output of `/resourceunified audit`: shared material families, adapter coverage, and unhandled recipe serializers. |
| `logs/resourceunified-ore-scan-<dim>.json` & `.csv` | Output of `/resourceunified scan-ores`: per-ore block totals, `blocks/chunk`, `min_y`, `max_y`, `peak_y`, and per-mod totals. |
| `.resourceunified-migrations/<world>/last-result.txt` | Latest migration receipt (`READY install`, `READY remove`, or `REFUSED` with exact diagnostic cause). |

---

## Troubleshooting

### Multiplayer disconnect: profile/config mismatch
- By default (`require_client_config_match: true` when `pack.json` exists), clients must have the same `config/resourceunified/pack.json` material declarations and gameplay toggles as the server.
- Purely client-side `emi.*` options are ignored during the handshake and never cause mismatches.
- Copy `config/resourceunified/pack.json` from the server to every client and restart.

### An ore was not replaced in newly generated chunks
1. Run `/resourceunified inspect <material>` to verify whether two independent providers were detected (single-provider ores stay native unless `"unify_single_provider_ores": true`).
2. Check if the block belongs to `minecraft`, a namespace in `protected_mods`, `#resourceunified:preserve_native_ores`, has custom block state properties/block entity data, or lacks a `c:ores/<material>` tag (if untagged, map it via `data/resourceunified/tags/block/ore_replacements/<target>.json`).
3. Remember: existing already-generated chunks keep their saved blocks until migrated; only newly generated chunks use live ore placement conversion.

### A recipe from a niche mod still outputs an old ingot
1. Run `/resourceunified audit` and check `logs/resourceunified-audit.json` for unhandled material recipe serializers.
2. Add a custom JSON path entry in `pack.json` (`recipe_adapters`) or under `data/<namespace>/resourceunified/recipe_adapters/*.json` (see [Custom Materials & Recipe Adapters](Custom-Materials-and-Recipe-Adapters)).

### Migration returned `REFUSED`
- Open `.resourceunified-migrations/<world>/last-result.txt` for the exact offending mod, block, item, or missing return supplier.
- For `migrate remove`, ensure every supplier mod required by saved items/blocks is installed before retrying `preview remove` / `remove`.
- Your world was **not modified** when a migration is refused; backups of completed runs remain under `.resourceunified-migrations/<world>/<run>/backup/`.
