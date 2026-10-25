# Mining

Mining allows the player to gather ore at Mine buildings.

It provides a way to earn money, obtain raw materials, and improve the Mining skill.

***

## Requirements

The player must carry a pickaxe in their inventory.

Pickaxes are produced by Blacksmiths and may be available in settlement Markets. Availability depends on local workers, ingredients, and production.

Any pickaxe satisfies the requirement. Pickaxe material does not currently affect mining success.

Without a pickaxe, the Mine popup displays:

> You need a pickaxe to mine.

***

## Using a Mine

1. Enter a Mine building.
2. Enter a whole number from **1–24** for the mining duration.
3. Select **Mine**.
4. Check your inventory for collected ore.
5. Select **Leave** to close the popup.

Mining advances game time immediately. Collected ore is placed directly into the player's inventory; no results summary is displayed.

### Timing

Each mining interval advances time to the next hour boundary.

The first interval may therefore be shorter than a full hour if mining begins partway through an hour. Subsequent intervals each span a full hour.

***

## Success Chance

Each completed mining interval provides one chance to collect one ore.

Success chance averages:

- The settlement region's mineral abundance
- The player's current Mining skill level

The result is capped at 100%.

```python
mining_chance = min(100, (mineral + mining_level) / 2)
```

Examples:

| Mineral Abundance | Mining Level | Success Chance |
| --- | --- | --- |
| 50 | 1 | 25.5% |
| 50 | 20 | 35% |
| 80 | 40 | 60% |
| 100 | 100 | 100% |

Both richer regions and greater Mining skill improve the chance of finding ore.

***

## Ore Selection

On success, one ore is randomly selected from the loaded ore definitions.

The standard ores are:

- Gold Ore
- Platinum Ore

Ore types currently have equal selection chances. Mineral abundance affects the chance of finding ore, not which type is found.

Ores are not currently restricted to particular biomes or individual deposits.

***

## Skill Progression

Each completed mining interval grants Mining XP, even if no ore is found.

As Mining levels increase, the player's success chance improves.

***

## Needs and Supplies

Mining advances character needs along with game time.

The player automatically consumes compatible carried supplies when needs become low.

Mining can stop before the selected duration is completed when the low-needs check detects a need requiring attention. If the player dies during time advancement, mining ends immediately.

Carry suitable food and drinks before beginning a long session.

***

## Inventory and Encumbrance

Collected ore is added directly to the player's inventory, and carried weight is recalculated.

Mining does not automatically stop when the player becomes over-encumbered.

Accumulated ore can therefore slow subsequent overworld travel.

***

## Selling Ore

Ore can be sold at Markets, provided the settlement has enough currency to purchase it.

Prices depend on local supply and demand. A settlement with substantial mining production may pay little for ore because it already has an abundant supply.

Transporting ore to another settlement may earn more, but requires travel time, supplies, and carrying capacity.

***

## Settlement Miners

Player mining is separate from the settlement's Miner profession.

Settlement Miners produce ore during background production cycles based on their active worker count and regional mineral abundance.

Their output enters the settlement's inventory. Player mining output enters the player's inventory.