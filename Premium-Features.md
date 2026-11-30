# Premium Features

**HeadDrop Premium** extends HeadDrop Free with progression, economy, visual effects, and community features. You can get HeadDrop Premium on [SpigotMC](https://www.spigotmc.org/resources/%E2%9C%85-headdrop-premium-26-fully-customizable.111758/).

---

## 1. Head Browser GUI

Browse all 890+ mob and variant heads in a paginated in-game GUI (or native Cumulus form for Bedrock players via GeyserMC).

- **Commands:** `/headdrop gui` or `/hdp gui`
- **Permissions:**
  - `headdrop.gui.view` — Open and browse the GUI
  - `headdrop.gui.move` *(or `headdrop.take`)* — Claim heads directly into your inventory

---

## 2. Achievements & Collection (`achievements.yml`)

Reward players for collecting mob heads and variants.

- **Command:** `/hdp achievements` (or `/hdp ach`)
- **Enable:** Set `Enabled: true` in `achievements.yml`
- **Achievement Types:**
  - `TOTAL_HEADS` — Collect a total number of heads (`Required: <number>`)
  - `UNIQUE_HEADS` — Collect a number of unique head variants (`Required: <number>`)
  - `SPECIFIC_MOB` — Obtain a head from a specific mob (`Mob: "SLIME"`)
  - `MOB_LIST` — Collect heads from every mob in a list (`Mobs: ["SLIME", "MAGMA_CUBE"]`)
  - `ALL_VARIANTS` — Collect every single head variant
- **Reward Formats:**
  - `MONEY:<amount>` *(requires Vault + an economy plugin)*
  - `EXP:<amount>`
  - `COMMAND:<command>` *(supports `{player}`)*
  - `MESSAGE:<text>`

---

## 3. Mob Bounties (`bounties.yml`)

Rotating timed mob-hunting bounties with tiers (`COMMON`, `RARE`, `LEGENDARY`), weighted selection, and kill progress tracking.

- **Command:** `/hdp bounty`
- **Enable:** Set `Config.Bounties: true` in `config.yml`
- **Configurable Options (`bounties.yml`):**
  - `BroadcastInterval` — Minutes between spawning new bounties
  - `MaxActiveBounties` — Maximum simultaneous active bounties
  - Per-mob `Tier`, `Weight`, `RequiredKills`, `Duration` (minutes), `MoneyReward` *(Vault)*, `ExperienceReward`, and `Reward` list (`ITEM:<MATERIAL>:<AMOUNT>` or `COMMAND:<cmd>`)

---

## 4. Head Trading Market (`market.yml`)

A player-to-player marketplace for buying and selling heads using **Vault** economy.

- **Commands:**
  - `/hdp market` — Open the Market GUI
  - `/hdp market search <query>` — Search listings
  - `/hdp market claim` — Open your Storage Box for expired/cancelled items
  - `/hdp sell <price>` — List the head in your main hand
- **Enable:** Set `Enabled: true` in `market.yml`
- **Settings:** `TaxPercent`, `MaxListingsPerPlayer`, `ListingFee`, and `ListingDurationDays` (expired listings move safely to the seller's Storage Box, and offline sellers are notified on join).

---

## 5. Head Fusion & Wearable Head Effects (`fusion.yml`)

Craft or fuse heads into upgraded trophy heads that grant potion effects while worn in the helmet slot.

- **Commands:** `/hdp fusion` (or `/hdp upgrade`), `/hdp reload` *(admin)*
- **Enable:** Set `Enabled: true` in `fusion.yml`
- **Recipe Types:**
  - `SHAPED` — Standard 3×3 shaped crafting table recipe
  - `SHAPELESS` — Standard shapeless crafting recipe
  - `ALTAR` — Custom Head Fusion Altar GUI (`/hdp fusion`)
- **Wearable Effects:** Define `Effects:` in `fusion.yml` using `<POTION_EFFECT_NAME>:<LEVEL>` (e.g., `REGENERATION:2`, `FIRE_RESISTANCE:1`). Effects are applied automatically while wearing the fused head, fully compatible with Paper and Folia.

---

## 6. Drop Particles & Sound Effects (`config.yml`)

Play customizable particle bursts and sounds whenever a head drops:

```yaml
Effects:
  Enabled: true
  Particle: FLAME
  Count: 10
  OffsetX: 0.5
  OffsetY: 0.5
  OffsetZ: 0.5
  Speed: 0.1
  Sound: ENTITY_PLAYER_LEVELUP
  Volume: 1.0
  Pitch: 1.0
```

---

## 7. Discord Notifications (`config.yml`)

Post head drop embeds to a Discord channel using **DiscordUtils**:

```yaml
Bot:
  Enable: false
  Channel-ID: "123456789012345678"
  Title: "HeadDrop"
  Description: "{KILLER} killed {MOB} using {WEAPON} and got a head!"
  Footer: "HeadDrop by RRS"
```

---

## 8. Web Leaderboard (`config.yml`)

Host a built-in HTTP leaderboard page backed by your HeadDrop database:

```yaml
Web:
  Enable: false
  Port: 8080
  Endpoint: "leaderboard"
```
