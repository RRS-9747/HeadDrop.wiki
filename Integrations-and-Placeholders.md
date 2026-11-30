# Integrations & Placeholders

## PlaceholderAPI

When **PlaceholderAPI** is installed, HeadDrop automatically registers the `headdrop` expansion.

### Player & Leaderboard Placeholders
*(Requires `Database.Enable: true` in `config.yml`)*

| Placeholder | Output |
| --- | --- |
| `%headdrop_points%` | Player's total head hunter points |
| `%headdrop_headcount%` | Alias for `%headdrop_points%` |
| `%headdrop_top_name_<rank>%` | Player name at leaderboard position `<rank>` (e.g. `%headdrop_top_name_1%`) |
| `%headdrop_top_points_<rank>%` | Points at leaderboard position `<rank>` (e.g. `%headdrop_top_points_1%`) |

> Points and leaderboard lookups are cached and refreshed asynchronously so scoreboards and holograms do not block the main server thread.

### Mob Config Placeholders

| Placeholder | Output |
| --- | --- |
| `%headdrop_mob_chance_<MOB>%` | Configured drop chance for `<MOB>` (e.g. `%headdrop_mob_chance_ZOMBIE%`) |
| `%headdrop_mob_points_<MOB>%` | Configured point value for `<MOB>` |
| `%headdrop_mob_enabled_<MOB>%` | `true` or `false` depending on `<MOB>.Drop` |

### Bonus Placeholders
*(Requires online player)*

| Placeholder | Output |
| --- | --- |
| `%headdrop_looting_bonus%` | Looting bonus from the player's currently held weapon (when `Enable-Looting: true`) |
| `%headdrop_perm_bonus%` | Player's highest `headdrop.chance.<1-100>` bonus (when `Enable-Perm-Chance: true`) |
| `%headdrop_total_bonus%` | Combined Looting + permission drop chance bonus |

---

## WorldGuard

HeadDrop includes built-in **WorldGuard** region support.

1. Set `Config.WorldGuard-Integration: true` in `config.yml`.
2. **Restart the server** (WorldGuard flags must be registered during `onLoad`).
3. HeadDrop registers a custom `HeadDrop` state flag (defaults to `deny` inside regions that match it unless explicitly allowed).
4. Configure per region using WorldGuard commands:
   ```text
   /rg flag <region> HeadDrop allow
   /rg flag <region> HeadDrop deny
   ```

Outside any WorldGuard region, head drops behave normally according to `config.yml`.

---

## GeyserMC (Bedrock Support)

When **Geyser-Spigot** is installed, HeadDrop automatically subscribes to `GeyserDefineCustomSkullsEvent` and registers all custom mob head textures so Bedrock Edition players see the real mob heads instead of Steve/Alex skulls.

In **HeadDrop Premium**, Bedrock players opening the Head Browser GUI (`/headdrop gui` or `/hdp gui`) automatically receive a native **Cumulus** Bedrock form menu instead of a chest inventory.

---

## Folia Support

HeadDrop declares `folia-supported: true` and detects Folia automatically at startup:

- Database queries, placeholder cache refreshes, and update checks run on Folia's `AsyncScheduler`.
- Player-scoped actions (such as head effects and notifications) run on the player's own `EntityScheduler`.
- Global periodic tasks use Folia's `GlobalRegionScheduler`.
