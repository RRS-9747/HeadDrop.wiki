# Configuration

HeadDrop generates two core configuration files inside `plugins/HeadDrop/`:

- `config.yml` — Drop mechanics, worlds, weapons, database, lore, and per-mob settings.
- `lang.yml` — Player-facing command and error messages.

Run `/headdrop reload` after editing either file.

---

## `config.yml`

### General Settings (`Config`)

```yaml
Config:
  Version: 26.6 # Auto-managed by BoostedYAML — do not edit
  Require-Killer-Player: true
  Enable-Looting: false
  Baby-HeadDrop: false
  Enable-Perm-Chance: false
  Nerf-Spawner: false
  Bounties: false # Premium only
  WorldGuard-Integration: false
  Disable-Worlds:
    - demoWorld
    - demoWorld2
  Debug: false
```

| Option | Default | Description |
| --- | --- | --- |
| `Require-Killer-Player` | `true` | Only drop heads when the entity is killed by a player. |
| `Enable-Looting` | `false` | Adds the killer's Looting enchantment level to the drop chance. |
| `Baby-HeadDrop` | `false` | Allows baby mobs to drop heads (including Baby Happy Ghast). |
| `Enable-Perm-Chance` | `false` | Adds bonus drop chance from `headdrop.chance.1`–`headdrop.chance.100` permissions (highest granted permission is used). |
| `Nerf-Spawner` | `false` | Prevents mobs spawned from mob spawners from dropping heads. |
| `Bounties` | `false` | Enables the Mob Bounties system *(Premium only)*. |
| `WorldGuard-Integration` | `false` | Registers and checks the `HeadDrop` WorldGuard region flag. Requires a server restart when toggled. |
| `Disable-Worlds` | `[]` | List of world names where HeadDrop is completely disabled. |
| `Debug` | `false` | Enables additional informational console logs. |

---

### Weapon Whitelist (`Require-Weapon`)

Restrict head drops so they only occur when the killer uses one of the listed Bukkit `Material` names:

```yaml
Require-Weapon:
  Enable: false
  Weapons:
    - DIAMOND_AXE
    - NETHERITE_SWORD
```

---

### Database (`Database`)

Enable database storage to track player head hunter points and unlock `/headdrop leaderboard` and leaderboard placeholders.

```yaml
Database:
  Enable: false
  Online: true
  URL: "jdbc:sqlite:HeadDrop.sqlite"
  User:
  Password:
  Cleanup: 30
```

| Option | Description |
| --- | --- |
| `Enable` | Turns database tracking on/off. |
| `Online` | Set to `true` for online-mode servers (tracks by UUID); set to `false` for offline-mode servers (tracks by player name). |
| `URL` | JDBC connection URL. Defaults to local SQLite (`jdbc:sqlite:HeadDrop.sqlite`). Also supports MySQL/MariaDB (e.g. `jdbc:mysql://host:3306/database`). |
| `User` / `Password` | Credentials for remote SQL databases (leave empty for SQLite). |
| `Cleanup` | Automatically purges records for players inactive for this many days on startup. |

---

### Head Lore (`Lores`)

Configure the lore attached to dropped heads. Supports legacy `&` color codes, built-in placeholders, and **PlaceholderAPI** placeholders.

```yaml
Lores:
  - "&7Killed by &e{KILLER}"
  - "&7Killed on &f{DATE}"
  - "&7Weapon: &b{WEAPON}"
```

| Placeholder | Replaced With |
| --- | --- |
| `{KILLER}` | Killer's player name (or `Unknown`) |
| `{DATE}` | Date the head dropped (`YYYY-MM-DD`) |
| `{WEAPON}` | Material name of the weapon held in the killer's main hand |

> **Disabling lore:** Leave `Lores:` empty (or blank lines) to disable custom lore.
>
> **Lore persistence:** When a HeadDrop head is placed as a block and later broken in Survival, its display name and lore are automatically restored without touching custom heads from other plugins (such as EvenMoreFish or ItemsAdder).

---

### Per-Mob Settings

Every supported mob (plus `PLAYER`) has its own section in `config.yml`:

```yaml
ZOMBIE:
  Drop: true
  Chance: 100.00
  Sound: "default"
  Point: 1
```

| Key | Description |
| --- | --- |
| `Drop` | Enables/disables custom head drops for this entity. When `false`, vanilla behavior applies. |
| `Chance` | Base drop percentage (`0.00` – `100.00`). |
| `Sound` | Note block sound played when the skull is placed on a note block. Use `"default"` for the built-in mob ambient sound, or any valid Minecraft sound key (e.g. `"entity.zombie.ambient"`). |
| `Point` | Points awarded to the killer when this head drops (requires `Database.Enable: true`). |

> **Mob Variants:** HeadDrop automatically detects mob variants and states — such as Axolotl colors, Bee angry/stung/pollinated states, Cat breeds & collar colors, Copper Golem weathering states, Fox red/snow & sleeping states, Frog temperates, Goat horns & screaming, Horse coats, Iron Golem crack states, Llama colors, Mooshroom colors, Panda genes, Parrot colors, Rabbit variants (+ `Toast`), Sheep colors (+ `jeb_`), Shulker colors & open/sideways states, Tropical Fish named varieties, Villager & Zombie Villager professions/biomes, Wither charged/invulnerable states, Wolf collar/angry states, Happy Ghast baby/adult, and Zombie Nautilus temperate/warm — using the base mob's config entry for drop chance, sound, and points.

---

## `lang.yml`

Customize plugin messages in `plugins/HeadDrop/lang.yml`:

```yaml
Version: 26.6
MyHead-Success: "Your Head added in your inventory!"
Head-Success: "%player%'s Head added in your inventory"
Head-Error: "You Need to give a player name to get head!"
Head-Search-Error: "You need to give a name to search for head!"
Custom-Head-Success: "Head Added on your Inventory"
Reload: "Plugin reloaded!"
Permission-Error: "You don't have permission to execute this command!"
Player-Command: "This is player only command!"
```
