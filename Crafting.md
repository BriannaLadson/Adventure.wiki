# Crafting

Crafting turns carried materials into useful goods through defined recipes.

Characters can produce food, drinks, processed materials, tools, and currency. Mapmaking uses a separate destination-selection interface.

---

## Opening Crafting

Open the Character Sheet with **@**, then select **Crafting**.

The crafting interface includes:

- A skill filter
- A scrollable recipe list
- Recipe tooltips
- A **Draw Map** button

Select **All** to display recipes across all crafting skills.

---

## Recipe Information

Hover over a recipe button to view:

- Required skill
- Required ingredients
- Carried quantity of each ingredient
- Products and output quantities
- Crafting time in ticks

A recipe button is disabled when the character lacks a required skill or sufficient ingredients.

The current player interface lists loaded recipes directly. It does not require the player to learn each recipe before attempting it.

NPC recipe knowledge is handled separately.

---

## Requirements

To attempt a recipe, the character needs:

- The recipe's associated skill, when specified
- All ingredients in the required quantities

Materials are taken from the character's inventory. Coin ingredients, when required, are taken from their wallet.

Market stock and checking-account balances are not used directly.

The current general crafting system does not require visiting a workshop or standing inside a particular building.

---

## Crafting Process

Selecting an enabled recipe begins one attempt.

The game:

1. Checks the skill and ingredient requirements.
2. Removes the required ingredients.
3. Advances time by the recipe's configured duration.
4. Resolves the skill check.
5. Adds the products if successful.

Ingredients are consumed before the success check.

A failed attempt therefore costs both materials and time.

If the character dies during time advancement, crafting ends without producing the result.

---

## Success Chance

For recipes associated with a skill, the character's current level determines success chance, capped at **100%**.

| Skill Level | Success Chance |
| --- | --- |
| 1 | 1% |
| 25 | 25% |
| 50 | 50% |
| 75 | 75% |
| 100 or higher | 100% |

A recipe without an associated skill does not perform this skill-based failure check.

Success chance is calculated using the level before XP from that attempt is awarded.

---

## Skill Progression

After completing the crafting duration, a skill-based attempt awards XP to its associated skill.

XP is awarded whether the success check passes or fails.

The amount depends on the character's skill potential.

See [Skills & Encumbrance](Skills-&-Encumbrance).

---

## Time and Needs

Crafting advances game time one tick at a time.

During that time:

- Needs receive their scheduled updates.
- Compatible carried supplies can be consumed automatically.
- Local NPC activity continues.
- Hourly offscreen activity and migration continue.

Carry suitable supplies before starting lengthy crafting sessions.

Ingredients required for the current attempt are removed before time advances. Other carried food and drink remain available for automatic consumption.

---

## Crafting Examples

| Skill | Ingredients | Products |
| --- | --- | --- |
| Butchering | Animal carcass | Matching meat and hides |
| Tanning | Animal hide | Matching leather |
| Paper Making | Animal hide | Matching parchment |
| Wood Burning | Wood | Coal |
| Ink Making | Coal | Ink |
| Brewing | Matching fruit and Water | Fruit wine |
| Smelting | Matching Ore and Coal | Metal Bars |
| Blacksmithing | Matching Bars, Coal, and Wood | Metal Pickaxes |
| Coinsmithing | Matching Bars and Coal | Coins |

Exact quantities and durations depend on the recipe.

Animal definitions determine species-specific butchering yields. Metal and fruit definitions supply corresponding product variants.

---

## Products and Carrying Weight

Successful products are added directly to the character's carried possessions.

Ordinary goods enter the inventory. Coins enter the wallet.

Carried weight is recalculated as materials are removed and products are added.

Crafting can change encumbrance because ingredients and products may have different total weights.

Finished goods can be kept, consumed, used in another recipe, or sold at a Market.

---

## Drawing Maps

Select **Draw Map** in the Crafting tab to open the mapmaking window.

Mapmaking requires:

- A known destination
- The Cartography skill
- One Parchment, including supported species-specific variants
- One Ink

Drawing takes **60 ticks**.

Mapmaking uses Cartography level to determine coordinate accuracy rather than applying the general crafting failure check. An inaccurate map is still produced.

See [Cartographers](Cartographers) and [Exploration & Maps](Exploration-&-Maps) for details.

---

## NPC Crafting

NPC professions use crafting reactions as part of their work routines.

Workers can buy ingredients, attempt production, and sell completed goods. Some professions receive starting recipe selections based on their skill levels.

In the active town, these activities use queued local actions. Offscreen professions resolve simplified work activities without simulating every movement step.

NPC work is separate from the player's crafting interface.

See [Professions](Professions) and [NPCs & AI](NPCs-&-AI).

---

## Related Pages

- [Items](Items)
- [Professions](Professions)
- [Cartographers](Cartographers)
- [Skills & Encumbrance](Skills-&-Encumbrance)
- [Needs](Needs)
- [Market](Market)