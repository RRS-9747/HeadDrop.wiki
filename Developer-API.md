# Developer API

HeadDrop provides a lightweight event and registration API for other plugins to react to, modify, cancel, or register custom head drops.

---

## Listening to `HeadDropEvent`

`me.rrs.headdrop.api.HeadDropEvent` is a `Cancellable` Bukkit event fired whenever HeadDrop is about to drop a head.

```java
import me.rrs.headdrop.api.HeadDropEvent;
import org.bukkit.entity.LivingEntity;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.inventory.ItemStack;

public class MyHeadListener implements Listener {

    @EventHandler
    public void onHeadDrop(HeadDropEvent event) {
        Player killer = event.getKiller(); // May be null if not killed by a player
        LivingEntity victim = event.getEntity();
        ItemStack head = event.getHeadItem();

        // Example: cancel drops for a specific entity or modify the dropped head
        if (victim.getCustomName() != null) {
            event.setCancelled(true);
            return;
        }

        // Replace the dropped head item
        event.setHeadItem(head);
    }
}
```

### `HeadDropEvent` Methods

| Method | Return Type | Description |
| --- | --- | --- |
| `getKiller()` | `Player` | The killer who triggered the drop (nullable) |
| `getEntity()` | `LivingEntity` | The entity that died |
| `getHeadItem()` | `ItemStack` | The head item about to drop |
| `setHeadItem(ItemStack)` | `void` | Replaces the head item to be dropped |
| `isCancelled()` / `setCancelled(boolean)` | `boolean` / `void` | Cancels or checks cancellation of the drop |

---

## Registering Custom Entity Drops (`HeadDropAPI`)

Use `me.rrs.headdrop.api.HeadDropAPI` to register, update, or remove custom entity drop handlers programmatically:

```java
import me.rrs.headdrop.api.HeadDropAPI;
import org.bukkit.entity.EntityType;
import org.bukkit.inventory.ItemStack;

// Register a 25% drop chance on ZOMBIE awarding 5 database points
HeadDropAPI.registerEntityDrop(
        EntityType.ZOMBIE,
        25.0f,
        () -> createMyCustomHead(),
        5
);

// Dynamically update drop chance or item supplier later
HeadDropAPI.updateDropChance(EntityType.ZOMBIE, 50.0f);
HeadDropAPI.updateHeadItem(EntityType.ZOMBIE, () -> createAnotherHead());

// Remove custom handler
HeadDropAPI.removeEntityDrop(EntityType.ZOMBIE);
```

Custom drops registered via `HeadDropAPI` automatically respect Looting bonuses, fire `HeadDropEvent`, and award configured points when `Database.Enable: true`.

---

## Custom Skull Compatibility (PDC)

HeadDrop marks all `PLAYER_HEAD` items it creates with the `PersistentDataContainer` key:

```text
headdrop:headdrop_item (BYTE = 1)
```

When a player places and breaks a `PLAYER_HEAD`:
- HeadDrop **only** persists and restores display names/lore for items carrying a `headdrop:*` key and **no foreign plugin PDC keys**.
- Custom heads from third-party plugins (e.g. EvenMoreFish, ItemsAdder, Oraxen, HeadDatabase) are completely ignored, and HeadDrop modifies drops in-place via `BlockDropItemEvent` to avoid event conflicts or item duplication.
