# Needs

Needs represent requirements a character must satisfy to survive.

A character's needs, maximum values, decay rates, and dietary compatibility are generated from their ancestry.

---

## Current Needs

The standard Human, Dwarf, Elf, and Goblin definitions use two needs:

| Need | Description | Starting Maximum |
| --- | --- | --- |
| Hunger | Restored by compatible food | 100 |
| Thirst | Restored by compatible drinks | 100 |

Both needs have a standard decay rate of **1 per need update**.

Additional needs and different values can be defined through race data.

Dwarves currently require compatible alcoholic drinks to restore **Thirst**. They do not have a separate Alcohol need in the standard data.

---

## Viewing Needs

Open the Character Sheet with **@**, then select **Health → Needs**.

Check an item's information window to see how consuming it affects your character's needs.

Effects depend on the character's dietary profile, so the same item can have different effects for different characters.

---

## Need Decay

Needs decrease as game time advances.

Travel, waiting, crafting, mining, and other activities that advance time can trigger need updates.

### Player and Loaded Town

The player's needs update each game hour.

NPCs in the player's active town also receive hourly need updates.

Each update subtracts the configured decay amount from each need.

### Offscreen Towns

Each hour, offscreen AI selects one living NPC from each inactive settlement.

The selected NPC's needs decay before their AI chooses an activity.

Other residents do not receive need decay through that selection. Offscreen need decay therefore occurs less frequently for an individual NPC than hourly updates in the active town.

---

## Dietary Compatibility

Characters restore needs by consuming compatible items.

Compatibility is inherited from ancestry. Mixed-ancestry characters can inherit different combinations of dietary effects.

The following table shows the standard dietary effects for characters with a single ancestry:

| Item Type | Human | Dwarf | Elf | Goblin |
| --- | --- | --- | --- | --- |
| Fruit | +15 Hunger | +15 Hunger | +15 Hunger | +20 Hunger |
| Animal Meat | +25 Hunger | +25 Hunger | +25 Hunger | +30 Hunger |
| Water | +25 Thirst | No effect | +25 Thirst | +30 Thirst |
| Wine | +10 Thirst | +25 Thirst | +10 Thirst | +5 Thirst |

These values can be changed through dietary-profile definitions.

Species-specific meat and fruit-specific wines can inherit effects from their general item types.

For mixed ancestry, check the character's item information rather than assuming the effects match one race's profile.

---

## Manual Consumption

To consume an item:

1. Open the Character Sheet.
2. Select **Inventory → Items**.
3. Select a compatible food or drink.
4. Choose **Consume**.

Consumption removes one item and applies its dietary effects.

A need cannot increase beyond its maximum value.

Compatible supplies can also be crafting materials. For example, fruit carried for brewing can be eaten.

---

## Automatic Consumption

During hourly updates, the player automatically attempts to restore needs at **25 or lower** using suitable carried items.

The game searches the inventory for an item with a positive effect on the low need.

It can consume multiple items until:

- The need rises above 25
- No suitable supplies remain

Automatic consumption does not purchase supplies or withdraw them from other inventories.

The player can still run out of compatible food or drink even when carrying items that sustain a different ancestry.

---

## NPC Survival AI

NPCs can address needs by:

- Consuming compatible items they already carry
- Buying compatible items from the local Market and consuming them

The chance that an NPC attempts to address a need increases as its value falls.

Purchasing supplies requires available stock and enough local currency.

Survival goals take priority over migration and work when the AI selects an available need-related goal.

NPCs may consume items originally intended as crafting ingredients or goods for sale.

---

## Low-Need Warnings

Low needs can trigger warning notifications.

Warnings indicate that supplies need attention. Activities such as mining may end early when a low-need warning is detected.

Carry compatible food and drink before beginning a long journey or extended work session.

---

## Player Death

If any player need remains at **0 or lower** when the hourly death check runs, the character dies.

Automatic consumption runs before this check, so suitable carried supplies can restore a depleted need during the update.

After death, you can continue in the existing world as another character.

---

## Modding

Race definitions specify which needs a character can inherit, along with their maximum values and decay rates.

Dietary profiles specify how compatible items affect those needs.

See:

- [Races](Races)
- [Dietary Profiles](Dietary-Profiles)
- [Items](Items)