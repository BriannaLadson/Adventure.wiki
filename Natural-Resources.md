# Overview
Every location in _Adventure_ has a set of natural resources that influence the types of items produced and sold in the local Market. Resources are generated when a location is created.

Resources range from 0-100, with higher values representing greater abundance.

```
self.resources = {
    "fauna": random.randint(0, 100),
    "flora": random.randint(0, 100),
    "mineral": random.randint(0, 100),
    "trees": random.randint(0, 100),
    "water": random.randint(0, 100),
}
```

***

# Resource Types
## Fauna
Represents the availability of wildlife.

**Used by:**
* Hunter

## Flora
Represents plant life and natural vegetation.

**Used by:**
* Forager

## Mineral
Represents mineral deposits.

**Used by:**
* Miner

## Trees
Represents forests and available timber.

**Used by:**
* Tree Cutter

## Water
Represents accessible water sources.

**Used by:**
* Forager
* Water Collector