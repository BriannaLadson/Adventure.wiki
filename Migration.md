# Migration

NPCs can leave their settlements, travel across the overworld, and establish a new home elsewhere.

Migration allows characters of different ancestries and professions to appear in settlements beyond their starting civilization.

---

## Migration Traits

Generated NPCs receive one randomly selected migration trait.

| Trait | Stay Duration |
| --- | --- |
| Settler | Indefinite |
| Wanderer | One calendar year |
| Nomad | A random number of days from 1 to the shortest month's length |

### Settler

Settlers do not have a departure countdown and currently remain in their home settlement.

### Wanderer

Wanderers stay for a number of days equal to the total days in the configured calendar year.

After arriving elsewhere, they begin another stay of the same duration.

### Nomad

Nomads receive a randomized stay duration.

The maximum is the number of days in the shortest configured month. For example, if the shortest month has 28 days, Nomads stay for **1–28 days**.

A new duration is rolled after each arrival.

---

## Departure Timers

Departure timers decrease during daily updates, including for residents of offscreen towns.

Reaching zero makes an NPC eligible to leave. Departure is handled through AI rather than occurring immediately when the timer expires.

Survival goals can take priority over migration.

### Departing the Active Town

When the player is in the NPC's town, the NPC selects a reachable map edge and walks toward it.

Pathfinding accounts for walkable terrain and occupied tiles.

Once the NPC reaches the selected edge, they leave the town's resident list and enter overworld travel.

### Departing an Offscreen Town

Offscreen settlements select one living resident each hour.

If the selected resident is eligible to migrate and no survival goal takes priority, they depart directly. Their walk to the town boundary is omitted.

An NPC can therefore remain in an offscreen town after their timer expires while waiting to be selected.

---

## Choosing a Destination

Traveling NPCs use their remembered locations to choose destinations.

The settlement they most recently departed is excluded from destination selection.

### Known Settlements

If the NPC knows another settlement, they randomly select an eligible known settlement as their destination.

Selection is not restricted by ancestry or civilization. A Dwarf can move into a Human town, for example.

A chosen settlement remains the destination while it is still eligible.

### Exploring Without a Known Destination

If the NPC knows no eligible settlement, they select a random overworld tile and travel toward it.

If they reach that tile without finding a settlement, they select another exploration target.

Once an eligible settlement is discovered, the NPC can switch from exploration to traveling toward a known settlement.

---

## Overworld Travel

Every living traveling NPC receives a movement update each game hour.

This is separate from the one-resident selection used by offscreen towns.

During an update, an NPC can move:

- One tile horizontally
- One tile vertically
- One tile diagonally

Movement follows the target coordinates and accounts for the world's wrapped edges.

Migration currently uses this fixed hourly movement rate rather than the player's Speed and encumbrance travel calculation.

### Discovering Locations

After moving, the NPC checks their current tile and the eight surrounding tiles for locations.

New discoveries are added to their memory.

Discovery also works across wrapped world boundaries.

---

## Arrival

When an NPC reaches their destination settlement:

1. They leave the traveling NPC list.
2. The destination becomes their current settlement.
3. They join its resident list.
4. Their travel target is cleared.
5. Their migration trait determines a new departure timer.

If the player is already inside the destination town, the game attempts to place arriving residents on available ground tiles.

Otherwise, they are placed when the town's local map is loaded.

---

## Life After Migration

Migrants retain their individual identity and attributes, including:

- Name and ancestry
- Profession and skills
- Inventory and wallet
- Needs and dietary compatibility
- Migration trait
- Known locations

Once settled, they participate in the destination's local or offscreen AI.

Moving does not automatically convert their money into the new settlement's currency. They may need to exchange foreign coins at a Bank before purchasing local supplies.

A profession also does not guarantee successful work in the destination. Resources, buildings, materials, prices, and available funds still matter.

---

## Returning to Earlier Homes

Migration excludes the most recently departed settlement.

It does not permanently exclude every settlement an NPC has lived in.

After living elsewhere, an NPC can eventually select an older home again.

---

## Observing Migration

You may encounter residents whose ancestry differs from the town's founding civilization.

When debugging is enabled, `overworld_debug.txt` records migration activity, including:

- Departures
- Hourly travel positions
- Current targets
- Newly discovered locations
- Arrivals
- New departure timers

Migration state persists through saving and loading.

---

## Related Pages

- [NPCs & AI](NPCs-&-AI)
- [Professions](Professions)
- [Exploration & Maps](Exploration-&-Maps)
- [Needs](Needs)
- [Banks](Banks)