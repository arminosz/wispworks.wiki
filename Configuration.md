# Configuration


This page explains all configuration options available in **WispWorks**. Edit `plugins/WispWorks/config.yml` to customize your server.




---

## 🧪 Magic Cauldrons

```yaml
cauldron:
  max-recipe-items: 10
  particles:
    swirl-duration: 3 # seconds
    explosion-count: 10
```

* `max-recipe-items` – Maximum items allowed in a cauldron recipe.
* `particles.swirl-duration` – Duration of swirl particle effects (seconds).
* `particles.explosion-count` – Number of particles when crafting completes.

---

## 🔮 Ritual System

Each ritual is defined with items, optional sacrifices, and properties:

```yaml
rituals:
  flying_torch:
    effect-type: "FLYING_TORCH"
    items:
      - "COAL:1"
      - "FEATHER:1"
    sacrifices: []
    properties:
      duration: 600
```

* `effect-type` – Type of effect (FLYING\_TORCH, GUARDIAN, HARVEST, BLOOD\_MOON, COMMAND, CRAFTING).
* Items and sacrifices follow the format NAME:AMOUNT (e.g., "BONE:2", "SHEEP:1"):
* `items` – Required items for the ritual.
* `sacrifices` – Optional sacrifices (e.g., "COW:1", "PLAYER:1").
* `properties` – Extra configuration depending on the effect type:

  * Duration in seconds (for timed effects)
  * Radius (for harvest rituals)
  * Entity type and health (for summoning rituals)
  * Commands (for COMMAND rituals)
  * Result item (for CRAFTING rituals)

**Example rituals included:**

* Flying Torch
* Guardian (summons Iron Golem)
* Harvest (instantly grows crops)
* Blood Moon (damages other players)
* Greed (command execution)
* Ender Duplication (crafting result)

---

## 🐾 Mutations

Define transformations for animals and plants:

```yaml
mutations:
  animals:
    cow: [sheep, pig, chicken, rabbit]
    wolf: [fox, ocelot, cat]
    zombie: [skeleton, spider, creeper]
  plants:
    oak_sapling: [spruce_sapling, birch_sapling, jungle_sapling, ...]
```

* **Animals** – Lists what each mob can turn into.
* **Plants** – Lists possible mutations for each sapling or plant.

e.g., `cow: [sheep, pig, chicken, rabbit]` means:
* A cow can turn into a: sheep, pig, chicken, or rabbit


e.g., `oak_sapling: [spruce_sapling, birch_sapling]` means:
* A Oak Sapling can turn into a: Spruce Sapling or a Birch Sapling

---

## 🍲 Cauldron Recipes

Recipes follow this format: `RESULT: ingredient1, ingredient2, ...`

```yaml
recipes:
  mutation_bonemeal: bone_meal, nether_wart, gold_ingot
  mutation_apple: apple, nether_wart, gold_ingot
  gold_ingot: iron_ingot, iron_ingot
  diamond: coal, coal, coal, coal, coal, coal, coal, coal
```

* You can add as many as you want, e.g., `emerald: diamond, iron_ingot`
* Use official Bukkit/Spigot [[Material names](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).
* Plugin special items can be commented out:
```yaml 
#mutation_bonemeal: bone_meal, nether_wart, gold_ingot
``` 
So that it'll only be available by comands (`/ww give (item) (player)`)

---

## 📝 Messages

Customize all in-game messages:

```yaml
messages:
  prefix: "&6[WispWorks] "
  plugin-enabled: "WispWorks has been enabled!"
  cauldron-activated: "&aYour cauldron has been magically enhanced!"
  ritual-started: "&6Ritual circle activated! Drop items or make sacrifices to begin."
  no-permission: "&cYou don't have permission to use this."
  mutation-bonemeal-name: "&dMutation Bonemeal"
  mutation-apple-name: "&dMutation Apple"
```

* **Prefix:** Shown before messages.
* **Cauldron messages:** Feedback during crafting.
* **Ritual messages:** Feedback during rituals.
* **Command messages:** For permissions, reloads, and giving items.
* **Mutation item messages:** Name and lore of custom items.

> Tip: Keep `ritual-sacrifice-metadata-key` unchanged

---

## 🔗 Related Wiki Pages

* [[Rituals]()](Rituals) – Detailed explanation of all rituals.
* [[Magic Cauldrons]()](Magic-Cauldrons) – Full crafting and recipe guide.
* [[Mutations]()](Mutations) – How to configure animal and plant transformations.
* [[Commands & Permissions]()](Commands-and-Permissions) – Complete list of commands and permissions.
