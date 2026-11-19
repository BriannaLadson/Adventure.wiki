# Mining

Mining allows characters to gather ore at Mine buildings.

Ore can be sold, smelted into bars, or used in further production chains.

---

## Requirements

Mining requires:

- A Mine building
- An available pickaxe
- A hand capable of holding the pickaxe

Pickaxes can be purchased from Markets when available. Blacksmiths produce them using metal bars, coal, and wood.

The game attempts to equip a suitable carried pickaxe automatically when mining begins. You can also manage held equipment through the inventory.

Without a carried pickaxe, the Mine window displays:

> You need a pickaxe to mine.

---

## Using a Mine

1. Enter a town and step onto a Mine's entrance.
2. Choose a whole number from **1–24** for the mining duration.
3. Select **Mine**.
4. Check your inventory for collected ore.
5. Select **Leave** to close the window.

Mining advances game time immediately. Collected ore goes directly into the character's inventory.

### Timing

Each mining interval advances time to the next hour boundary, then makes one mining attempt.

The first interval may be shorter than a full hour. For example, starting at 10:45 AM makes the first attempt at 11:00 AM.

Subsequent intervals each span a full hour.

NPC activity continues while mining advances time.

---

## Success Chance

Each mining attempt can produce one ore.

Success depends on:

- The region's mineral abundance
- The character's Mining level
- The hand skill associated with the hand holding the pickaxe

The game first averages mineral abundance and Mining level, capped at 100. It then applies a hand-skill modifier.

```python
base_chance = min(100, (mineral + mining_level) / 2)
hand_modifier = 0.5 + (min(100, max(1, hand_level)) / 200)
mining_chance = base_chance * hand_modifier
```

Examples:

| Mineral Abundance | Mining Level | Hand Skill Level | Success Chance |
| --- | --- | --- | --- |
| 50 | 20 | 1 | 17.675% |
| 50 | 20 | 50 | 26.25% |
| 50 | 20 | 100 | 35% |
| 100 | 100 | 100 | 100% |

Richer regions, greater Mining skill, and a more skilled working hand improve the chance of finding ore.

Pickaxe material affects durability rather than this success calculation.

---

## Ore Selection

On success, one ore is randomly selected from the loaded ore definitions.

Each loaded ore type has an equal selection chance.

Mineral abundance affects the chance of finding ore, rather than which ore is found. Ore selection is not currently restricted to biome-specific deposits.

---

## Skill Progression

Each mining attempt awards XP to:

- Mining
- The hand skill used to hold the pickaxe

XP is awarded even when the attempt finds no ore.

As these skills improve, future mining attempts become more likely to succeed.

---

## Pickaxe Durability

Each mining attempt removes **one durability point**, whether or not ore is found.

A pickaxe's maximum durability is calculated from its metal's durability modifier:

```python
max_durability = max(1, round(100 * durability_modifier))
```

A modifier of `1.0` gives a new pickaxe 100 durability.

Durability appears in the item's information window.

When durability reaches zero, the pickaxe breaks, is unequipped, and is removed from the inventory.

If another suitable pickaxe can be equipped, mining can continue. Otherwise, the session ends.

---

## Needs and Supplies

Needs continue to decay as mining advances time.

The player automatically consumes compatible carried supplies when needs become low.

A mining session can end early when:

- No usable pickaxe can be equipped
- The low-needs check detects a need requiring attention
- The character dies

Carry suitable food, drink, and spare tools before beginning a long session.

See [Needs](Needs) for dietary compatibility and automatic consumption.

---

## Inventory and Encumbrance

Collected ore is added directly to the character's inventory, and carried weight is recalculated.

Mining does not automatically stop when the character becomes over-encumbered.

Accumulating ore can slow subsequent travel or prevent movement at extreme carried weights.

See [Skills & Encumbrance](Skills-&-Encumbrance).

---

## Selling and Processing Ore

Ore can be sold at Markets for the settlement's local currency.

Markets have unlimited transaction funding, so sales do not depend on the town's treasury balance.

Prices depend on local supply and demand. A settlement with abundant ore may offer lower prices than another settlement.

Ore can also be processed through smelting reactions when the character has the required skill and materials.

See [Market](Market) for trading information.

---

## NPC Miners

NPC Miners use the same mining calculation, hand skills, and tool durability system.

Their work can include:

- Buying an affordable pickaxe when they lack one
- Mining at a Mine
- Selling carried ore at a Market

In the player's current town, miners travel between buildings and perform their actions locally.

In offscreen settlements, selected miners resolve work through simplified AI without simulating each movement step.

Their success depends on skills, regional mineral abundance, tools, available supplies, and local prices.