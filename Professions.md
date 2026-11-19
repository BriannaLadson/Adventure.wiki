# Professions

Professions define how NPCs gather resources, manufacture goods, and earn money.

Settlements have profession distributions based on their civilization's configuration. Individual NPCs receive professions, relevant skills, and starting supplies when generated.

Profession activity supplies local Markets and connects gathering with manufacturing.

---

## NPC Work

NPCs work during their assigned shifts, provided other priorities do not take precedence.

Their AI prioritizes survival and migration before work.

A profession does not guarantee a successful career. Workers can lack resources, ingredients, tools, customers, or enough local currency to purchase supplies.

### Work Shifts

| Shift | Working Hours |
| --- | --- |
| 1st Shift | 6:00 AM–2:00 PM |
| 2nd Shift | 2:00 PM–10:00 PM |
| 3rd Shift | 10:00 PM–6:00 AM |

### Local Work

When the player is in a town, NPCs perform detailed work routines.

Depending on their profession, they may:

- Travel to a workplace
- Gather resources
- Craft products
- Travel to a Market
- Sell finished goods
- Buy replacement materials or tools

Movement and building interactions occur on the local map.

### Offscreen Work

Each game hour, the offscreen AI selects one living NPC from each inactive settlement.

The selected NPC's needs update first. If survival or migration does not take priority, an NPC whose work shift is active can perform a simplified profession action.

Offscreen work resolves results without simulating each movement step.

Not every worker acts every hour.

---

## Gathering Professions

| Profession | Main Product | Main Requirements |
| --- | --- | --- |
| Hunter | Animal carcasses | Regional fauna and biome-compatible animals |
| Miner | Ore | Mine building and usable pickaxe |
| Tree Cutter | Wood | Regional trees |
| Water Collector | Water | Regional water |
| Forager | Fruit | Regional flora and biome-compatible fruit |

### Hunter

Hunters obtain carcasses from animal species available in the settlement's biome.

Success depends on regional fauna abundance and Hunting skill.

Carried carcasses can be sold at Markets, supplying Butchers with materials.

### Miner

Miners gather ore at Mine buildings and sell it at Markets.

Mining requires a usable equipped pickaxe. Success depends on mineral abundance, Mining skill, and the skill of the hand holding the tool.

Pickaxes lose durability through use. Miners can attempt to purchase replacements when available and affordable.

See [Mining](Mining).

### Tree Cutter

Tree Cutters gather Wood using regional tree abundance and Wood Cutting skill.

They sell carried Wood at Markets.

### Water Collector

Water Collectors gather Water using regional water abundance and sell it at Markets.

Water supports compatible characters' needs and brewing reactions.

### Forager

Foragers gather fruit varieties supported by the region's biome and sell them at Markets.

Foragers gather fruit rather than water. Water collection is handled by Water Collectors.

See [Natural Resources](Natural-Resources) for gathering conditions.

---

## Manufacturing Professions

| Profession | Products | Main Ingredients |
| --- | --- | --- |
| Butcher | Species-specific meat and hides | Matching carcasses |
| Tanner | Species-specific leather | Matching hides |
| Paper Maker | Species-specific parchment | Matching hides |
| Wood Burner | Coal | Wood |
| Ink Maker | Ink | Coal |
| Brewer | Fruit wines | Matching fruit and water |
| Smelter | Metal bars | Matching ore and coal |
| Blacksmith | Metal pickaxes | Matching bars, coal, and wood |
| Coinsmith | Coins | Matching bars and coal |

Exact ingredient and product quantities depend on the crafting reaction.

### Butcher

Butchers process carcasses into matching meat and hides.

The animal definition determines the quantities produced.

### Tanner

Tanners turn animal hides into matching leather.

### Paper Maker

Paper Makers turn animal hides into species-specific parchment.

Parchment supports map production.

### Wood Burner

Wood Burners turn Wood into Coal.

Coal supplies several other manufacturing professions.

### Ink Maker

Ink Makers use Coal to produce Ink.

Ink is used by Cartographers.

### Brewer

Brewers combine fruit and Water to produce matching wine varieties.

Their supplies can also satisfy their own needs when compatible, potentially reducing the ingredients available for production.

### Smelter

Smelters combine matching Ore and Coal to produce metal Bars.

Bars supply Coinsmiths and Blacksmiths.

### Blacksmith

Blacksmiths combine metal Bars, Coal, and Wood to produce metal-specific Pickaxes.

Their products support player and NPC mining.

### Coinsmith

Coinsmiths use metal Bars and Coal to mint Coins.

Successfully minted coins enter the worker's wallet rather than being sold as ordinary inventory goods.

---

## Cartographers

Cartographers create maps using Parchment, Ink, and knowledge of locations.

See the dedicated [Cartographers](Cartographers) page for their work routines, location knowledge, map accuracy, and pricing.

---

## Skills and Starting Supplies

NPC professions define relevant starting skills and supplies.

Workers receive randomized profession skill levels and individual skill potentials.

Starting supplies can include randomized item variants, such as species-specific materials or metal-specific tools.

Some professions also receive recipe selections based on their skill levels.

Workers can improve relevant skills through their activities. Success and XP rules depend on the activity.

---

## Trade and Earnings

Workers sell goods through the settlement's Market and receive its local currency.

Markets have unlimited transaction funding, so sales do not depend on the settlement treasury.

Purchasing materials still requires:

- Available Market stock
- Enough local currency in the worker's wallet

NPCs can exchange foreign currency at a local Bank when their AI selects an eligible exchange goal.

Income depends on successful work, available supplies, and current prices. Workers are not guaranteed enough money to support themselves.

---

## Settlement Production

Alongside individual NPC work, settlements retain an abstract production system.

The daily update runs settlement production at midnight.

For each profession with assigned workers, the production routine selects an active worker count between one and the configured worker count.

Gathering output depends on regional resources. Manufacturing consumes materials from settlement stock and adds products to it.

This settlement-level production is separate from individual NPC inventories, work shifts, and earnings.

### Production Order

Professions run sequentially in their registered order.

Materials produced earlier can be used by later professions in the same cycle.

Several professions compete for ingredients:

- Wood Burners consume Wood to make Coal.
- Smelters consume Ore and Coal to make Bars.
- Coinsmiths consume Bars and Coal to make Coins.
- Blacksmiths consume Bars, Coal, and Wood to make Pickaxes.
- Ink Makers consume Coal to make Ink.

Production order and ingredient availability can affect which goods reach the Market.

---

## Civilization Differences

Civilizations use configured profession distributions.

These distributions influence which workers and industries are common in their settlements.

Actual output also depends on regional resources, worker skills, supplies, and competing uses for materials.

Migration can bring workers from other ancestries into a settlement.

---

## Related Pages

- [Cartographers](Cartographers)
- [Mining](Mining)
- [Natural Resources](Natural-Resources)
- [Market](Market)
- [Needs](Needs)
- [Items](Items)