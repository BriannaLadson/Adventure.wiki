# NPCs & AI

Adventure's NPCs have individual professions, skills, inventories, wallets, needs, and migration traits.

Their activity continues both in the player's current town and in offscreen settlements. Different simulation routines provide detailed local actions and simplified offscreen results.

---

## NPC Generation

Starting NPCs are generated for settlements during world creation.

Their ancestry and professions are selected using settlement demographics and profession distributions.

Generated NPCs receive individual attributes, including:

- Names
- Profession skills and skill potentials
- Profession-defined starting supplies
- Work shifts
- Needs and dietary compatibility
- Migration traits
- Known locations

NPCs persist when the player leaves a settlement and when the game is saved and loaded.

---

## Simulation Layers

| Layer | When It Runs | What It Simulates |
| --- | --- | --- |
| Local town AI | During time-advancing actions in the player's current town | Movement, building visits, and queued actions |
| Offscreen settlement AI | Each game hour | One randomly selected living resident per inactive settlement |
| Overworld migration | Each game hour | Traveling NPCs moving between locations |

Offscreen settlement activity continues while the player is inside a town. The active town is excluded from offscreen selection because its residents use local AI.

While the player travels on the overworld or explores wilderness, towns continue using offscreen AI.

Detailed local NPC routines currently apply to town maps.

---

## AI Priorities

NPC decisions follow these broad priorities:

1. **Survival:** Address needs when an eligible survival goal is selected.
2. **Migration:** Leave when their departure timer has expired.
3. **Work:** Perform profession activities during their work shift.
4. **Other activity:** Choose an available general goal.

Decisions depend on the NPC's state and the available goals. An NPC cannot buy food that is unavailable or purchase supplies without enough local currency.

Need-related decisions are probabilistic: the chance of attempting to address a need increases as its value falls.

---

## Local Town AI

In the player's current town, NPCs carry out activities through queued actions.

A work routine might involve:

1. Traveling to a Market.
2. Buying materials.
3. Crafting a product.
4. Returning to a Market.
5. Selling the finished product.

Travel requires movement across the local map. Pathfinding accounts for buildings and occupied tiles.

NPCs are hidden while positioned at building entrances to represent being inside.

Some activities take time to complete rather than resolving in a single local update.

### General Activity

When no higher-priority action is assigned, an NPC can choose an eligible general goal.

Current examples include:

- Wandering
- Idling
- Exchanging foreign currency

These are individual decisions rather than a guarantee that every NPC performs each activity.

---

## Offscreen Settlement AI

Every game hour, each inactive settlement selects one random living resident.

The update then:

1. Decays the selected NPC's needs.
2. Evaluates available survival goals.
3. Checks migration eligibility.
4. Runs eligible work or another available goal.

Only the selected resident receives this offscreen update. The entire population does not act every hour.

### Simplified Actions

Offscreen AI changes character and settlement data directly without simulating movement between buildings.

Examples include:

- Consuming a carried item
- Buying and consuming food or drink
- Gathering a resource
- Crafting a product
- Selling goods
- Buying supplies
- Exchanging currency
- Departing a settlement

These actions still require appropriate supplies, funds, resources, or buildings.

An offscreen work update generally resolves one profession activity. A worker may gather goods during one selection and sell them during a later selection.

---

## Needs and Survival

NPCs use their own dietary profiles to determine which supplies can satisfy their needs.

Survival goals can include:

- Consuming compatible carried items
- Purchasing compatible items from the local Market and consuming them

NPCs may consume materials they originally carried for crafting or trade.

### Need Update Frequency

Residents in the active town receive hourly need decay.

In offscreen towns, only the randomly selected resident receives need decay during that settlement's hourly selection.

Individual offscreen residents therefore receive need updates less frequently than residents in the active town.

See [Needs](Needs).

---

## Work and Earnings

NPCs work according to their professions and assigned shifts.

| Shift | Working Hours |
| --- | --- |
| 1st Shift | 6:00 AM–2:00 PM |
| 2nd Shift | 2:00 PM–10:00 PM |
| 3rd Shift | 10:00 PM–6:00 AM |

Workers can gather, manufacture, trade, and purchase supplies.

Sales pay the settlement's local currency into the NPC's wallet. Successfully minted coins also enter the Coinsmith's wallet.

Markets have unlimited transaction funding, but workers still need enough money to buy available supplies.

Employment does not guarantee success or income. Resource shortages, failed attempts, unavailable ingredients, and survival needs can interrupt work.

See [Professions](Professions) for individual work routines.

---

## Currency Exchange

NPCs carrying foreign currency can exchange it at a local Bank when an eligible exchange goal is selected.

Local AI requires traveling to the Bank. Offscreen AI resolves the exchange directly.

The Bank's exchange values and fees apply to NPC transactions.

An exchange must provide a positive amount of local currency after fees to qualify.

See [Banks](Banks).

---

## Migration

Migration traits determine whether and when NPCs leave settlements.

| Trait | General Behavior |
| --- | --- |
| Settler | Remains in their settlement |
| Wanderer | Stays for a calendar year |
| Nomad | Stays for a shorter randomized period |

Local departures involve walking to a map edge. Offscreen departures transfer the NPC directly into overworld travel.

Traveling NPCs move hourly, discover nearby locations, and can join another settlement.

Migration can bring residents of different ancestries into a town and change its individual workforce.

See [Migration](Migration) for departure timing, destination selection, and arrival behavior.

---

## Settlement Production

Individual NPC activity operates alongside abstract settlement production.

Settlement production uses configured profession counts and settlement stock. It does not represent each generated NPC performing a visible action.

Individual NPC routines instead use personal skills, inventories, wallets, and work shifts.

Both systems can affect the goods available in Markets.

See [Professions](Professions).

---

## Debug Logs

When debugging is enabled, AI activity is recorded in separate files:

| File | Contents |
| --- | --- |
| `town_debug.txt` | Local NPC actions, positions, and departure information |
| `overworld_debug.txt` | Offscreen activities, hourly summaries, and migration events |

These logs help track activity that may be difficult to observe directly, such as an NPC buying supplies offscreen or traveling between towns.

---

## Related Pages

- [Professions](Professions)
- [Migration](Migration)
- [Needs](Needs)
- [Market](Market)
- [Banks](Banks)
- [Cartographers](Cartographers)