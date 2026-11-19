# Natural Resources

Regions have natural resources that influence gathering, NPC work, and the goods available in local Markets.

Resource abundance is generated from ranges defined by the region's biome. Settlements use the resources of their region.

Abundance values represent gathering conditions rather than a count of individual trees, animals, or deposits.

---

## Resource Types

| Resource | Represents | Main Use |
| --- | --- | --- |
| Fauna | Wildlife abundance | Hunting |
| Flora | Plant abundance | Fruit foraging |
| Mineral | Mineral abundance | Mining |
| Trees | Timber abundance | Wood cutting |
| Water | Accessible water | Water collection |

Standard abundance values range from **0–100**. Higher values generally improve gathering success.

---

## Fauna

Fauna represents the availability of wildlife.

Hunters use regional fauna abundance and their Hunting skill to determine their chance of obtaining a carcass.

```python
hunting_chance = min(100, max(0, (fauna + hunting_level) / 2))
```

A successful hunt produces one carcass selected from the animal species available in the region's biome.

Carcasses support other professions:

- Butchers produce meat and hides.
- Tanners turn hides into leather.
- Paper Makers turn hides into parchment.

Greater fauna abundance improves hunting success rather than increasing the number of carcasses awarded by a successful attempt.

---

## Flora

Flora represents the abundance of plants and natural vegetation.

Foragers gather fruit from varieties that:

- Allow foraging in their definitions
- Include the current biome among their supported biomes

In local-map AI, foraging success combines flora abundance and the character's Foraging skill:

```python
foraging_chance = min(100, max(0, (flora + foraging_level) / 2))
```

The current simplified offscreen routine uses flora abundance directly as its percentage chance of success.

A successful attempt produces one randomly selected eligible fruit.

Foragers gather fruit; water collection is handled separately by Water Collectors.

---

## Mineral

Mineral represents the abundance of mineral resources.

Both player mining and NPC Miners use this value.

Mining success combines:

- Regional mineral abundance
- Mining skill
- The skill of the hand holding the pickaxe

A usable pickaxe must be equipped. Mining wears down its durability.

Successful mining produces one randomly selected ore from the loaded ore definitions.

Mineral abundance affects the chance of finding ore. It does not determine which ore type is selected.

See [Mining](Mining) for requirements, timing, durability, and the full success calculation.

---

## Trees

Trees represents the availability of timber.

Tree Cutters combine regional tree abundance with their Wood Cutting skill:

```python
woodcutting_chance = min(100, max(0, (trees + woodcutting_level) / 2))
```

A successful attempt produces one Wood.

Tree Cutters do not begin gathering when tree abundance is zero.

Wood supports production chains such as:

- Coal production
- Blacksmithing

---

## Water

Water represents accessible sources of water.

Water Collectors use water abundance directly as their percentage chance of gathering one Water.

For example, a region with water abundance of **60** provides a **60%** success chance per collection attempt.

Water Collectors do not begin gathering when water abundance is zero.

Collected water can be:

- Sold at Markets
- Consumed by compatible characters
- Used in brewing reactions

---

## Biomes and Available Goods

Biomes influence both resource abundance and the varieties of goods that can be gathered.

Two regions with similar abundance values can still provide different products.

For example:

- Fruit availability depends on each fruit's supported biomes.
- Animal availability depends on species habitats.
- Ore selection currently uses all loaded ore definitions rather than biome-specific deposits.

Resource abundance alone does not guarantee that a compatible fruit or animal species is available.

---

## Resources and the Economy

Gathered resources enter NPC inventories before being sold through their work routines.

Market availability therefore depends on more than regional abundance. It also depends on:

- Which professions live in the settlement
- Whether workers are working
- Whether their needs or migration take priority
- Gathering success
- Whether goods have been sold or consumed
- Demand from other production chains

A resource-rich settlement does not necessarily have abundant Market stock at every moment.

NPC gathering also continues through simplified offscreen AI when the player is elsewhere.

---

## Resource Depletion

Current gathering routines do not reduce regional abundance when resources are collected.

Abundance acts as a persistent gathering condition rather than a finite reserve.

Market stock remains finite and changes as characters gather, produce, buy, sell, and consume goods.

---

## Modding

Biome definitions control the ranges used to generate regional resource abundance.

Fruit and animal definitions control which varieties are available in each biome.

See:

- [Biomes](Biomes)
- [Fruits](Fruits)
- [Ores](Ores)
- [Professions](Professions)