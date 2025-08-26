
# Rituals


This page explains how to use rituals in **WispWorks**, including setup, sacrifices, and effects.


## 🛠 Tutorial

1. Build the **ritual circle** as shown in the reference image:
<img width="640" height="360" alt="2025-08-25_20 44 53" src="https://github.com/user-attachments/assets/a2966922-daf6-4f8e-b0d7-a918831b1544" />

(Smooth stone blocks aren't needed, they serve sole visual purpose in the image)

2. Right-click the **gold block in the center** with a stick.
3. The ritual will enter **waiting mode**, indicated by particle effects.
4. Inside the circle, you can:

   * **Sacrifice animals or players** (depending on ritual requirements)
   * **Drop items** to add them to the ritual recipe
5. When all required items and sacrifices are present, the ritual **executes automatically**.

> Tip: You can cancel a ritual by right-clicking again with the stick at the gold block in the center. All items will be returned, but no sacrifices will be resurrected

---

## ✨ Default Rituals

### 1. Flying Torch

* **Effect Type:** `FLYING_TORCH`
* **Items Required:** `COAL:1`, `FEATHER:1`
* **Sacrifices:** None
* **Properties:** `duration: 600` seconds (10 minutes)
* **Effect:** Creates a floating flame that follows the player, creating light around.

---

### 2. Guardian Ritual

* **Effect Type:** `GUARDIAN`
* **Items Required:** `EMERALD:1`
* **Sacrifices:** `COW:1`
* **Properties:** `entity: IRON_GOLEM`, `health: 80`
* **Effect:** Summons a Warden/guardian to protect the summoner.

---

### 3. Harvest Ritual

* **Effect Type:** `HARVEST`
* **Items Required:** `BONE_MEAL:6`
* **Sacrifices:** `COW:1`
* **Properties:** `radius: 15` blocks
* **Effect:** Instantly grows all crops in a large radius.

---

### 4. Blood Moon

* **Effect Type:** `BLOOD_MOON`
* **Items Required:** `REDSTONE:4`, `NETHER_WART:2`
* **Sacrifices:** `PLAYER:1` (requires another player)
* **Properties:** `duration: 300` seconds, `damage: 2` per interval
* **Effect:** Damages all players except the summoner.

---

### 5. Greed (Command Example Ritual)

* **Effect Type:** `COMMAND`
* **Items Required:** `DIAMOND:1`, `GOLD_INGOT:3`
* **Sacrifices:** `SHEEP:1`
* **Properties:** Executes commands:

  ```text
  money give %player% 5000
  tell %player% Be careful with your greed!
  smite %player%
  ```
* **Effect:** Runs configured console commands when ritual executes.

---

### 6. Ender Duplication (Example Crafting Ritual)

* **Effect Type:** `CRAFTING`
* **Items Required:** `ENDER_PEARL:1`, `DIAMOND:1`
* **Sacrifices:** None
* **Properties:** `result: ENDER_PEARL:2`
* **Effect:** Crafts any item from the defined ingredients.

Perfeito! Vamos adicionar uma **seção tutorial para criar rituais próprios** dentro da página de Rituals. Vou detalhar passo a passo, incluindo **estrutura, itens, sacrifícios e propriedades**, de forma simples para qualquer usuário configurar.

---

## 🛠 Creating Your Own Rituals

You can define custom rituals in your `config.yml` under the `rituals:` section. Here’s a step-by-step guide:

### 1. Define a Unique Name

Choose a name for your ritual. This will be the key in the config:

```yaml
rituals:
  my_custom_ritual:
    effect-type: "COMMAND"
```

* `my_custom_ritual` → unique identifier for the ritual
* `effect-type` → type of ritual (available: `FLYING_TORCH`, `GUARDIAN`, `HARVEST`, `BLOOD_MOON`, `COMMAND`, `CRAFTING`)

---

### 2. Set Required Items

List all items that must be dropped into the ritual circle:

```yaml
    items:
      - "DIAMOND:1"
      - "GOLD_INGOT:3"
```

* Format: `"MATERIAL:AMOUNT"`
* All items must be present for the ritual to execute.

---

### 3. Define Sacrifices (Optional)

If your ritual requires sacrifices, list entities or players:

```yaml
    sacrifices:
      - "SHEEP:1"
      - "PLAYER:1"
```

* `"PLAYER:1"` → requires sacrificing one player inside the circle
* `"SHEEP:1"` → requires sacrificing one sheep inside the circle
---

### 4. Configure Ritual Properties

Properties depend on the `effect-type`. Examples:

* **COMMAND Ritual:**

```yaml
    properties:
      commands:
        - "say %player% has triggered a ritual!"
        - "give %player% diamond 1"
```

* **CRAFTING Ritual:**

```yaml
    properties:
      result: "DIAMOND:2"
```

* **GUARDIAN Ritual:**

```yaml
    properties:
      entity: "IRON_GOLEM"
      health: 100
```

* **BLOOD\_MOON Ritual:**

```yaml
    properties:
      duration: 300
      damage: 2
```


### 5. Save and Reload

1. Save your `config.yml` changes.
2. Run `/wispworks reload` in-game to apply the new ritual.
3. Test the ritual in a proper ritual circle with the required items and sacrifices.


---

## 💡 Tips

* Rituals **must be activated in the correct structure**; invalid circles will not work.
* Particle effects indicate **active rituals** and waiting state.
* Only **players with permission `wispworks.ritual`** can perform rituals.
* Sacrificed items or entities are **consumed when ritual executes**, but be cautious, as restarting the server will make you lose all your items!

---

## 📚 Related Wiki Pages

<p><a href="https://github.com/arminosz/wispworks/wiki/Magic-Cauldrons">Magic Cauldrons</a>
<p><a href="https://github.com/arminosz/wispworks/wiki/Configuration">Configuration</a>
<p><a href="https://github.com/arminosz/wispworks/wiki/Mutations">Mutations</a>