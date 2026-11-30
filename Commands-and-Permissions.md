# Commands & Permissions

## Core Commands (Free & Premium)

| Command | Aliases | Description | Permission |
| --- | --- | --- | --- |
| `/headdrop` | `/hd` | Displays plugin info | — |
| `/headdrop help` | `/hd help` | Shows command usage help | — |
| `/headdrop reload` | `/hd reload` | Reloads `config.yml` and `lang.yml` | `headdrop.reload` |
| `/headdrop leaderboard` | `/hd leaderboard` | Shows the top 10 head hunters *(requires `Database.Enable: true`)* | `headdrop.view.leaderboard` |
| `/headdrop gui` | `/hd gui` | Opens the Head Browser GUI *(HeadDrop Premium)* | `headdrop.gui.view` |
| `/headdrop debug` | `/hd debug` | Writes a diagnostic `debug.txt` inside `plugins/HeadDrop/` | Console only |
| `/head` | `/skull` | Gives you your own player head | `headdrop.head` |
| `/head <player>` | `/skull <player>` | Gives you another player's head | `headdrop.head` |

---

## Premium Commands (`/hdp` / `/headdroppremium`)

Requires **HeadDrop Premium** and permission `headdrop.premium`:

| Command | Description |
| --- | --- |
| `/hdp` | Lists enabled Premium commands |
| `/hdp gui` | Opens the Head Browser GUI (Java inventory or Bedrock Cumulus form) |
| `/hdp achievements` / `/hdp ach` | Opens the Collection & Achievements GUI |
| `/hdp bounty` | Opens the active Mob Bounties GUI |
| `/hdp market` | Opens the Head Trading Market GUI |
| `/hdp market search <query>` | Searches market listings by head type or seller |
| `/hdp market claim` | Opens your Market Storage Box to claim expired/cancelled items |
| `/hdp sell <price>` | Lists the head held in your main hand on the Market |
| `/hdp fusion` / `/hdp upgrade` | Opens the Head Fusion Altar GUI |
| `/hdp reload` | Reloads Premium Fusion recipes *(requires `headdrop.admin`)* |

---

## Permissions

| Permission | Description | Default |
| --- | --- | --- |
| `headdrop.admin` | Parent permission granting `headdrop.reload`, `headdrop.head`, `headdrop.gui.move`, and `headdrop.notify` | `op` |
| `headdrop.reload` | Reload plugin configuration and language files | `op` |
| `headdrop.head` | Use `/head` and `/skull` to obtain player heads | `op` |
| `headdrop.view.leaderboard` | View `/headdrop leaderboard` | `true` |
| `headdrop.gui.view` | Open the Head Browser GUI via `/headdrop gui` | `true` |
| `headdrop.gui.move` *(or `headdrop.take`)* | Claim/take heads out of the Head Browser GUI | `op` |
| `headdrop.killer` | Required for a player to trigger head drops when killing entities | `true` |
| `headdrop.player` | Allows a player to drop their own head upon death | `true` |
| `headdrop.notify` | Receive update notification messages in chat | `op` |
| `headdrop.premium` | Access `/hdp` Premium subcommands *(Premium)* | `op` |
| `headdrop.chance.1` – `headdrop.chance.100` | Grants +1% to +100% bonus drop chance when `Config.Enable-Perm-Chance: true` | `false` |

> **Chance Permission Tip:** If a player has multiple `headdrop.chance.<N>` permissions, HeadDrop uses the **highest** value (from `100` down to `1`).
