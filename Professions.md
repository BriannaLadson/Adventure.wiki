# Overview

Professions represent the workforce of a settlement. Each settlement contains workers assigned to different professions. Worker counts depend on the settlement's civilization and its configured profession ranges.

During each production cycle, professions attempt to produce items. Some gather resources directly from the environment, while others consume ingredients to create products.

Professions supply the local Market with goods and support the settlement's economy.

***

# Production Cycles

Settlement production runs at midnight. Production also runs during world generation to establish initial inventories.

For each profession, the number of active workers is randomly selected between one and its assigned worker count. Professions with no workers do not produce anything.

Gathering output depends on regional resources. Manufacturing depends on available ingredients.

Having workers in a profession does not guarantee that its products will be available.

***

# Profession List

## Resource Gathering

| Profession | Produces | Regional Resource |
| --- | --- | --- |
| Hunter | Animal Corpse | Fauna |
| Miner | Ore | Mineral |
| Tree Cutter | Wood | Trees |
| Water Collector | Water | Water |
| Forager | Biome-compatible Fruit, Water | Flora, Water |

Foragers gather fruit varieties compatible with the region's biome.

***

## Manufacturing

| Profession | Produces | Ingredients |
| --- | --- | --- |
| Butcher | Animal Meat and Animal Hide | Animal Corpse |
| Tanner | Animal Leather | Animal Hide |
| Wood Burner | Coal | Wood |
| Smelter | Metal Bars | Matching Ore, Coal |
| Blacksmith | Metal Pickaxes | Matching Bar, Coal, Wood |
| Paper Maker | Parchment | Parchment, Ink Maker | Ink | Coal |
| Brewer | Fruit Wines | Matching Fruit |

Butchers produce both meat and hide from each processed corpse.

Brewing recipes are generated from the loaded fruit varieties. Metal bars and pickaxes are generated from metal definitions.

***

## Services

| Profession | Produces | Ingredients |
| --- | --- | --- |
| Cartographer | Maps | Parchment, Ink |
| Coinsmith | Settlement Currency | Matching Bar, Coal |

Cartographers create individual maps with a destination and cartography level. Recorded coordinates may be inaccurate.

Coinsmiths produce the currency used by their settlement. Minted coins enter the settlement's wallet rather than its Market inventory.

***

# Ingredients and Demand

Manufacturing professions require sufficient ingredients before production can succeed.

Successful production consumes ingredients and adds the resulting goods to the settlement's inventory.

Missing ingredients prevent production and increase demand for those materials.

Professions that randomly select a product may attempt a recipe whose ingredients are unavailable, even when another recipe could be completed.

***

# Production Order

Professions run sequentially in their registered order.

Items produced earlier in a cycle can be used by professions that run later in the same cycle.

Professions can also compete for ingredients. For example:

- Wood Burners consume Wood to produce Coal.
- Smelters consume Ore and Coal to produce Bars.
- Coinsmiths consume Bars and Coal to produce Currency.
- Blacksmiths consume Bars, Coal, and Wood to produce Pickaxes.
- Ink Makers consume Coal to produce Ink.

Production order can therefore affect which goods are available in the Market.

***

# Civilization Preferences

Different civilizations have different distributions of professions. This affects the goods their settlements are likely to produce.

For example:

- Humans have a more balanced distribution of professions.
- Dwarves place greater emphasis on mining, smelting, coin production, brewing, and blacksmithing.

Actual output also depends on regional resources, available ingredients, and the number of active workers.