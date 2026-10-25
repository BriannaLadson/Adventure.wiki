# Skills & Encumbrance

Skills improve through supported player activities. Encumbrance measures carried weight and affects overworld travel when the player exceeds their carrying capacity.

Progression is still under development. This page describes the current implementation rather than a finalized balance.

***

# Skills

Characters track a level, current XP, and XP requirement for each skill.

Skills initialize at level 1 with 0 XP and require 200 XP to reach level 2.

Excess XP carries over after leveling. At each new level, the next XP requirement becomes:

```text
XP Required = (Current Level + 1) × 100
```

***

## Strength

Strength determines maximum carrying capacity.

```text
Maximum Encumbrance = 99 + Strength Level
```

| Strength Level | Carrying Capacity |
| --- | --- |
| 1 | 100 |
| 10 | 109 |
| 50 | 149 |
| 100 | 199 |

Movement training awards Strength XP when carried weight exceeds carrying capacity.

The amount carried above capacity increases the XP modifier.

***

## Speed

Speed reduces the time required for overworld movement.

Successful movement awards Speed XP when the character is not over-encumbered.

The Speed modifier is:

```text
Speed Modifier = 1 + (Speed Level − 1) / 100
```

Higher Speed reduces travel time before encumbrance penalties are applied.

Local movement currently takes one tick regardless of Speed.

***

## Mining

Mining improves the chance of collecting ore at Mine buildings.

Each completed mining interval grants Mining XP, even when no ore is found.

Success chance averages regional mineral abundance and Mining level:

```python
mining_chance = min(100, (mineral + mining_level) / 2)
```

A pickaxe is required to mine.

***

## Brewing

Brewing is registered as a character skill.

Settlement Brewers produce wine through the background economy. Their production does not train the player's Brewing skill.

***

# XP Gains

XP gains are randomized.

Before activity modifiers, the maximum possible gain is:

```text
Maximum XP Gain = max(1, 101 − Current Level)
```

The game applies the activity modifier, rounds the maximum to a whole number, and awards a random amount between 1 and that maximum.

Consequently:

- Early levels can receive larger XP gains.
- Higher levels generally receive smaller gains.
- Overworld movement receives a modifier based on local map size.
- Over-encumbrance increases the Strength training modifier.

These rules can produce uneven progression between activities and are subject to revision.

***

# Encumbrance

Encumbrance includes:

- Inventory item weight multiplied by quantity
- Carried coin weight multiplied by quantity

The total is rounded to one decimal place.

Coins stored in checking accounts do not count as carried weight.

***

## Exceeding Carrying Capacity

The player can carry more than their maximum capacity.

Exceeding capacity applies an overworld travel penalty:

```text
Encumbrance Modifier = Carried Weight / Carrying Capacity
```

At or below capacity, the modifier is 1.

For example, carrying 150 weight with a capacity of 100 applies a 1.5× travel-time multiplier.

Local movement remains one tick.

***

## Overworld Travel Time

Overworld movement combines local map size, Speed, and encumbrance:

```text
Travel Ticks = round(
	Local Map Size / Speed Modifier × Encumbrance Modifier
)
```

The result cannot be less than one tick.

Higher Speed reduces travel time. Excess weight increases it.

Longer journeys also advance character needs, so heavy loads can increase the supplies required to reach a destination.

***

## Movement Training

Movement trains different skills depending on carried weight:

| Condition | Skill Trained |
| --- | --- |
| Over carrying capacity | Strength |
| At or below capacity, with successful movement | Speed |

The current implementation does not award both skills from the same movement training call.

Strength training checks encumbrance before checking whether movement succeeded, so an unsuccessful movement attempt can still grant Strength XP while overloaded.

***

## Managing Weight

Players can reduce carried weight by:

- Selling items
- Dropping items
- Consuming supplies
- Depositing coins into a checking account

Mining adds collected ore directly to the inventory and does not automatically stop when carrying capacity is exceeded.