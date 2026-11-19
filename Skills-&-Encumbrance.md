# Skills & Encumbrance

Skills affect gathering, crafting, movement, and carrying capacity.

Encumbrance measures carried weight. Exceeding carrying capacity increases overworld travel time.

---

## Skill Values

Each skill tracks:

- **Level:** Current proficiency
- **XP:** Progress toward the next level
- **XP Requirement:** XP needed to gain a level
- **Potential:** Maximum XP awarded by a standard skill-training action

Skills normally initialize at level 1 with 0 XP and require 200 XP to reach level 2.

Starting roles, experience selections, NPC professions, and handedness can change initial skill levels.

---

## Skill Potential

Potential controls how quickly a skill can improve. It does not directly determine success chance or impose a maximum skill level.

Player skill potentials are selected during character creation. NPC potentials are randomized.

For a standard training action, XP is randomly selected from **1 to the skill's potential**.

| Potential | Standard XP Range |
| --- | --- |
| 1 | 1 |
| 25 | 1–25 |
| 50 | 1–50 |
| 100 | 1–100 |

Activity modifiers can reduce the maximum gain. The current calculation caps gains at the skill's potential, so modifiers above 1 do not increase that cap.

---

## Leveling

When accumulated XP reaches the requirement, the skill gains a level.

Excess XP carries over. After leveling, the next requirement becomes:

```text
XP Required = (Current Level + 1) × 100
```

For example:

| Current Level | XP Required for Next Level |
| --- | --- |
| 1 | 200 |
| 2 | 300 |
| 10 | 1,100 |
| 50 | 5,100 |

Higher levels require more XP. The XP gain range is based on potential rather than decreasing automatically with level.

---

## Current Skills

| Skill | Main Use |
| --- | --- |
| Blacksmithing | Crafting metal tools |
| Brewing | Producing drinks |
| Butchering | Processing animal carcasses |
| Cartography | Recording accurate map coordinates |
| Coinsmithing | Minting coins |
| Foraging | Gathering compatible local fruit |
| Hunting | Obtaining animal carcasses |
| Ink Making | Producing ink |
| Left Hand | Proficiency with the left hand |
| Mining | Gathering ore |
| Paper Making | Producing parchment |
| Right Hand | Proficiency with the right hand |
| Smelting | Producing metal bars |
| Strength | Carrying capacity |
| Speed | Overworld movement time |
| Tanning | Producing leather |
| Wood Burning | Producing coal |
| Wood Cutting | Gathering wood |

Skill effects and XP awards depend on the activity. Simplified offscreen routines can differ from local routines.

---

## Strength

Strength determines carrying capacity.

```text
Carrying Capacity = 99 + Strength Level
```

| Strength Level | Carrying Capacity |
| --- | --- |
| 1 | 100 |
| 10 | 109 |
| 50 | 149 |
| 100 | 199 |

Gaining a Strength level immediately recalculates carrying capacity.

Movement training awards Strength XP when carried weight exceeds capacity.

---

## Speed

Speed reduces the time required for overworld movement.

```text
Speed Modifier = 1 + (Speed Level − 1) / 100
```

Successful movement trains Speed when the character is at or below carrying capacity.

Local movement currently takes one tick regardless of Speed.

---

## Hand Skills

Left Hand and Right Hand track proficiency separately.

Handedness affects their starting levels and automatic hand selection.

Activities can use the skill associated with the hand holding a tool. Mining, for example, combines Mining skill, regional mineral abundance, and the working hand's skill.

Mining attempts award XP to both Mining and the hand skill used.

See [Mining](Mining) for the full calculation.

---

## Profession Skills

Gathering and crafting activities use relevant profession skills.

Examples include:

- Hunting improves the chance of obtaining a carcass.
- Wood Cutting improves wood-gathering success.
- Cartography determines a map's coordinate-accuracy chance.
- Crafting skills affect success in their associated reactions.

Individual NPCs use their own skills when performing work.

Abstract settlement production is separate from individual character training.

See [Professions](Professions) and [Cartographers](Cartographers).

---

## Encumbrance

Encumbrance includes:

- Inventory item weight multiplied by quantity
- Carried coin weight multiplied by quantity

The total is rounded to one decimal place.

Held equipment remains part of the inventory and still contributes weight.

Coins stored in checking accounts do not count as carried weight.

---

## Exceeding Carrying Capacity

Characters can carry more than their capacity.

Excess weight applies an overworld travel-time multiplier:

```text
Encumbrance Modifier = Carried Weight / Carrying Capacity
```

At or below capacity, the modifier is 1.

For example, carrying 150 weight with a capacity of 100 applies a **1.5×** travel-time multiplier.

Local movement remains one tick.

---

## Overworld Travel Time

Overworld movement combines local map size, Speed, and encumbrance:

```text
Travel Ticks = max(
    1,
    round(Local Map Size / Speed Modifier × Encumbrance Modifier)
)
```

Higher Speed reduces travel time. Excess weight increases it.

Longer travel also advances needs and world activity, so heavy loads can increase the supplies required for a journey.

---

## Movement Training

Movement trains different skills depending on carried weight:

| Condition | Skill Trained |
| --- | --- |
| Above carrying capacity | Strength |
| At or below capacity, with successful movement | Speed |

The same movement-training call does not award both skills.

The current Strength-training check occurs before the movement-success check. An unsuccessful movement attempt can therefore still award Strength XP while overloaded.

Although movement passes activity modifiers into training, XP gains remain capped by the skill's potential.

---

## Managing Weight

Ways to reduce carried weight include:

- Selling goods at Markets
- Dropping items while in town
- Consuming supplies
- Using materials in crafting
- Depositing coins into a checking account

Mining adds ore directly to inventory and does not automatically stop when carrying capacity is exceeded.

Plan journeys around both supplies and the weight of goods you expect to collect.

---

## Related Pages

- [Character Creation](Character-Creation)
- [Items](Items)
- [Mining](Mining)
- [Professions](Professions)
- [Banks](Banks)
- [Exploration & Maps](Exploration-&-Maps)