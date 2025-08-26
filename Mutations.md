# Mutations

This page explains the **mutation system** in WispWorks, including animals, plants, and configuration options. Mutations allow mobs and plants to **transform into other types**, adding dynamic gameplay.

---

## 🐾 Animal Mutations

Animals can randomly transform into other animals defined in the configuration.

```yaml
mutations:
  animals:
    cow: [sheep, pig, chicken, rabbit]
    sheep: [cow, pig, chicken, rabbit]
    pig: [cow, sheep, chicken, rabbit]
    chicken: [cow, sheep, pig, rabbit]
    rabbit: [cow, sheep, pig, chicken]
    horse: [donkey, mule, llama]
    donkey: [horse, mule, llama]
    mule: [horse, donkey, llama]
    llama: [horse, donkey, mule]
    wolf: [fox, ocelot, cat]
    fox: [wolf, ocelot, cat]
    ocelot: [wolf, fox, cat]
    cat: [wolf, fox, ocelot]
    zombie: [skeleton, spider, creeper]
    skeleton: [zombie, spider, creeper]
    spider: [zombie, skeleton, creeper]
    creeper: [zombie, skeleton, spider]
    enderman: [zombie, skeleton, spider, creeper]
    witch: [zombie, skeleton, spider, creeper]
```

**Details:**

* Each mob can transform into one of the listed alternatives.
* Hostile mobs are limited to common enemies for balance.
* Use **Mutation Apple** to trigger transformations on mobs.

**Example:** A `cow` can turn into a `sheep`, `pig`, `chicken`, or `rabbit`.

---

## 🌱 Plant Mutations

Plants and saplings can also mutate into other types when using **Mutation Bonemeal**.

```yaml
mutations:
  plants:
    oak_sapling: [spruce_sapling, birch_sapling, jungle_sapling, acacia_sapling, dark_oak_sapling, mangrove_propagule, cherry_sapling, azalea, flowering_azalea]
    spruce_sapling: [oak_sapling, birch_sapling, jungle_sapling, acacia_sapling, dark_oak_sapling, mangrove_propagule, cherry_sapling, azalea, flowering_azalea]
    ...
```

**Details:**

* Each sapling or plant has a set of possible mutations.
* Use `mutation-bonemeal` on a plant to randomly mutate it into one of the allowed types.


---

## 💡 Tips & Notes

* Mutations are **randomly** selected within the allowed mutation plants.
* Players **cannot mutate themselves**.
* Plants and mobs not listed in the config **cannot be mutated**, unless you add them.
* You can **customize mutations** by editing the `mutations` section in `config.yml`, e.g.:

`dandelion: [poppy, red_tulip]`

---

## 🛠 Configuration Example

```yaml
mutations:
  animals:
    cow: [sheep, pig, chicken, rabbit]
  plants:
    oak_sapling: [spruce_sapling, birch_sapling]
```

This will allow cows to mutate only into the listed animals and oak saplings to mutate only into spruce or birch.

---

## 📚 Related Wiki Pages

<p><a href="https://github.com/arminosz/wispworks/wiki/Rituals">Rituals</a>
<p><a href="https://github.com/arminosz/wispworks/wiki/Magic-Cauldrons">Magic Cauldrons</a>
<p><a href="https://github.com/arminosz/wispworks/wiki/Configuration">Configuration</a>