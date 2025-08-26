# Magic Cauldrons


Magic Cauldrons allow you to **craft magical items** with unique recipes, particle effects, and configurable properties.


---

## 🛠 How to Use a Magic Cauldron

<img width="640" height="360" alt="2025-08-25_20 42 02" src="https://github.com/user-attachments/assets/269f0e14-c282-437b-9202-e039f3a86556" />

1. Place a cauldron **above a fire or campfire**.
2. Right-click the cauldron with an amethyst **to enchant it and allow the magic recipes**.
3. Fill it up with a water bucket, and make sure that your fire is still lit.
4. Drop into the water the required items for a recipe.
5. Once the recipe is complete:
   * Swirl particle effects will appear.
   * The cauldron will make an explosion effect, and **craft the magical item automatically**.
6. To clear a recipe, click **with an empty bucket**, and all items will be returned.

> Tip: Cauldrons have a **maximum number of items per recipe**, configurable in `config.yml`.

---

## ⚙️ Configuration Options

```yaml
cauldron:
  max-recipe-items: 10
  particles:
    swirl-duration: 3
    explosion-count: 10
```

* `max-recipe-items` – Maximum items allowed in a single recipe.
* `particles.swirl-duration` – Duration of swirl particle effects (seconds).
* `particles.explosion-count` – Number of particles when crafting finishes.

---

## 📜 Default Recipes

```yaml
recipes:
  mutation_bonemeal: bone_meal, nether_wart, gold_ingot
  mutation_apple: apple, nether_wart, gold_ingot
  gold_ingot: iron_ingot, iron_ingot
  diamond: coal, coal, coal, coal, coal, coal, coal, coal
```

* `RESULT: ingredient1, ingredient2, ...`
* Ingredients must use **valid Bukkit Material names** ([[link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)).
* Magical items (`mutation_bonemeal`, `mutation_apple`) can be customized or disabled.

---

## ✨ Adding or Changing Recipes

1. Open `plugins/WispWorks/config.yml`.
2. Scroll to the `recipes:` section.
3. To **add a new recipe**:

```yaml
new_magic_item: ingredient1, ingredient2, ingredient3
```

**Example:**

```yaml
emerald_ring: emerald, gold_ingot, diamond
```

4. To **modify an existing recipe**, change the list of ingredients:

```yaml
mutation_apple: apple, nether_wart, diamond
```

5. Save the file and run:

```
/wispworks reload
```

* The plugin will load all new or modified recipes automatically.
* Check console for any invalid material warnings.

---

## 💡 Tips

* Recipes are **case-sensitive**; use the correct Material names.
* Magical recipes can include **both normal or custom wispworks items**.

---

## 📚 Related Wiki Pages

<p><a href="https://github.com/arminosz/wispworks/wiki/Rituals">Rituals</a>
<p><a href="https://github.com/arminosz/wispworks/wiki/Mutations">Mutations</a>
<p><a href="https://github.com/arminosz/wispworks/wiki/Configuration">Configuration</a>