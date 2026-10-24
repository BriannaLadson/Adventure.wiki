# Overview

Regions in _Adventure_ have natural resources that influence gathering, settlement production, and the goods available in local Markets.

Resources are generated when a region is created, using ranges defined by its biome. Settlements use the resources of their region.

Resource values range from 0–100, with higher values representing greater abundance.

***

# Resource Types

## Fauna

Represents the availability of wildlife.

**Used by:**

- Hunter

Greater fauna abundance increases the quantity of animal corpses produced by Hunters.

***

## Flora

Represents plant life and natural vegetation.

**Used by:**

- Forager

Flora abundance affects the chance of successfully gathering fruit.

The region's biome determines which fruit varieties are available.

***

## Mineral

Represents the abundance of mineral deposits.

**Used by:**

- Miner
- Player mining at Mine buildings

Greater mineral abundance increases ore production by settlement Miners.

For player mining, success chance averages regional mineral abundance and the player's Mining skill:

```python
mining_chance = min(100, (mineral + mining_level) / 2)
```

The player must carry a pickaxe to mine.

***

## Trees

Represents available timber.

**Used by:**

- Tree Cutter

Greater tree abundance increases the quantity of wood produced by Tree Cutters.

***

## Water

Represents accessible water sources.

**Used by:**

- Forager
- Water Collector

Water abundance affects Foragers' chances of gathering water and the quantity produced by Water Collectors.