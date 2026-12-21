> [Home](Home) · [Missions](Missions#campaign-mission-list) · Sabotage at Soulforge

# Mission 15: Sabotage at Soulforge

Verified secret rooms, hidden supply alcoves, secret manufacturing recipes, and the Looking Glass developer quote scroll for *Sabotage at Soulforge* (`miss16.mis`), the fifteenth and final campaign mission in *Thief II: The Metal Age*.

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Mission File** | `miss16.mis` |
| **Setting** | Soulforge Cathedral |
| **Official Secrets** | `4` (`FindSecretTrap` `#1171`, `#1172`, `#1178`, `#1672`) |
| **Verified Against** | `miss16.mis`, `dark.gam`, `books/english/M16B66.STR`, `miss16.osm` manufacturing logic |

**Contents:** [Secret plans room and supply alcoves](#secret-plans-room-and-supply-alcoves) · [Secret crafting recipes and Quote List easter egg](#secret-crafting-recipes-and-quote-list-easter-egg) · [See also](#see-also)

---

## Secret plans room and supply alcoves

| Area | Secret / Door ObjID | Surroundings & How to Reach | Contents |
|---|---|---|---|
| **Secret Plans Room** (`SecretPlansRoom #1671`) | `FindSecretTrap #1672`, doors `#199`, `#1444` | Inside `PlansRoom #1669`, flip **`Flat Switch #200`** to slide open `4x8secret-door #199` (and **`Flat Switch #1446`** beside ladder `#1463` opens `3.5x4secret-door #1444`). | `MechBook m16b50` (`#1458`), `AstroChart1 #1464`, **Flare (`#1460`)**, **`Key1 #1901`**, and blueprint notes (`m16b05`, `m16b06`, `m16b51`, `m16b52`). |
| **Upper Factory Bay (`Up1 #2239`)** | Doors `#1397`, `#2172` (`SecretDoor7x4`) | Flip **`Flat Switch #2118`** to open the twin secret panels. | Extra crafting components: `FlareMixture` (`#2167`, `#2168`), `FluxSpheroid` (`#2169`, `#2170`), `WireSpool` (`#2161`, `#2162`), and `BantamNode` (`#2165`, `#2166`). |
| **Subway (`#2596`)** | Door `#638` (`3.5x4secret-door`) | Flip **`Up/Down Switch #640`** near ladder `#639` and pressure gauges (`#516`, `#527`). | Two **Vine Arrows** (`#1412`, `#1413`). |
| **Cathedral Bay (`Cath13 #2207`)** | Doors `#1041`, `#1421`, `#1426` | Flip **`Up/Down Switch #1042`** near the crank (`#2461`) for `#1041`; pull **`BigFloorLever #1428`** near gauges `#43`/`#2026`/`#2030` for `#1421`/`#1426`. | Hidden factory bay passages. |

---

## Secret crafting recipes and Quote List easter egg

Beyond the required Guiding Beacon steps, Soulforge's factory machines include one developer easter egg and three secret crafting recipes that each trip an official `FindSecretTrap`:

| Machine | Inputs | Output | Secret / Easter Egg |
|---|---|---|---|
| **Rolling Machine** | `CombatBotBoiler` (slot 1) + `PlateO'Metal` (slot 2), **5 times** | **`QuoteList` (`#-6575`, `M16B66.STR`)** | **13-page Looking Glass Developer Quote List** (including Kevin C.'s *"Frog beast, I choose you!"* joke and development stories from *Thief II*). |
| **Amalgamation Machine** | `IronChassis` + `FlareMixture` | **`FlashMine`** | Triggers **`ManufactureSecret1` (`#1171`)**. |
| **Fusing Machine** | `PlateO'Metal` + `FluxSpheroid` | **`Flashbomb`** | Triggers **`ManufactureSecret2` (`#1178`)**. |
| **Sealing Machine** | `MineBulb` (slot 1) + `BantamNode` (slot 2) | **`ExplosiveCharge`** | Triggers **`ManufactureSecret3` (`#1172`)**. |

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
