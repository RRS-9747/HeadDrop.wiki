# Installation & Setup

## Requirements

| Requirement | Minimum |
| --- | --- |
| **Server Software** | Paper, Purpur, or Folia |
| **Java Version** | Java 21+ |
| **Optional Dependencies** | PlaceholderAPI, WorldGuard, Geyser-Spigot, Vault *(Premium)*, DiscordUtils *(Premium)* |

> **Runtime Libraries:** `HikariCP` and `org.json` are automatically downloaded by Paper/Folia via `plugin.yml`'s `libraries:` section on first startup.

---

## Installation Steps

1. Download the latest HeadDrop JAR from [Modrinth](https://modrinth.com/plugin/headdrop), [GitHub Releases](https://github.com/RRS-9747/HeadDrop/releases/latest), or [SpigotMC](https://www.spigotmc.org/resources/%E2%9C%85-headdrop-1-13-1-18-2-fully-customizable.99976/).
2. Stop your server and place the JAR inside your `plugins/` directory.
3. Start the server so HeadDrop generates `plugins/HeadDrop/config.yml` and `plugins/HeadDrop/lang.yml` (plus Premium config files if running HeadDrop Premium).
4. Customize the configuration files to fit your server.
5. Apply changes in-game or from console using:
   ```text
   /headdrop reload
   ```

---

## Updating HeadDrop

HeadDrop uses **BoostedYAML** with automatic config versioning (`Config.Version` and `Version`). When you replace the plugin JAR with a newer version:

- New config keys and newly added mobs are merged automatically into your existing `config.yml` and `lang.yml`.
- Your customized drop chances, points, worlds, and messages are preserved.
- Do **not** manually change `Config.Version` or `Version` in the YAML files.

---

## Building from Source

To compile `HeadDrop-Free` yourself:

1. Install **Maven** and **JDK 25** (the build compiles to Java 21 bytecode via `--release 21`).
2. Clone and build:
   ```bash
   git clone https://github.com/RRS-9747/HeadDrop.git
   cd HeadDrop
   mvn clean package
   ```
3. The shaded plugin JAR will be generated at:
   ```text
   HeadDrop-Free/target/HeadDrop-Free-<version>.jar
   ```
