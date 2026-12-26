> [Home](Home) · [Missions](Missions#campaign-mission-list) · Sabotage at Soulforge

# Mission 15: Sabotage at Soulforge

Secret rooms, hidden supply alcoves, secret manufacturing recipes, and the Looking Glass developer quote scroll for *Sabotage at Soulforge*, the fifteenth and final campaign mission in *Thief II: The Metal Age*.<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Setting** | Soulforge Cathedral |
| **Official Secrets** | `4` |

**Contents:** [Secret plans room and supply alcoves](#secret-plans-room-and-supply-alcoves) · [Secret crafting recipes and Quote List easter egg](#secret-crafting-recipes-and-quote-list-easter-egg) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Secret plans room and supply alcoves

| Area | Surroundings & How to Reach | Contents |
|---|---|---|
| **Secret Plans Room** *(official secret)* | Inside the Plans Room, flip the flat wall switch to slide open the wide secret door (a second flat switch beside the ladder opens the side door). | Mechanist book, astrology chart, **Flare**, **key**, and blueprint notes.<sup>[&#91;1&#93;](#references)</sup> |
| **Upper Factory Bay** | Flip the flat wall switch to open the twin secret panels. | Extra crafting components: Flare Mixtures, Flux Spheroids, Wire Spools, and Bantam Nodes.<sup>[&#91;1&#93;](#references)</sup> |
| **Subway** | Flip the up/down wall switch near the ladder and pressure gauges. | Two **Vine Arrows**.<sup>[&#91;1&#93;](#references)</sup> |
| **Cathedral Bay** | Flip the up/down switch near the crank for one passage; pull the big floor lever near the gauges for the twin bay doors. | Hidden factory bay passages.<sup>[&#91;1&#93;](#references)</sup> |

---

## Secret crafting recipes and Quote List easter egg

Beyond the required Guiding Beacon steps, Soulforge's factory machines include one developer easter egg and three secret crafting recipes that each count as an official secret:<sup>[&#91;2&#93;](#references)</sup>

| Machine | Inputs | Output | Secret / Easter Egg |
|---|---|---|---|
| **Rolling Machine** | Combat Bot Boiler (slot 1) + Metal Plate (slot 2), **5 times** | **Developer Quote List** | **13-page Looking Glass Developer Quote List** (including Kevin C.'s *"Frog beast, I choose you!"* joke and development stories from *Thief II*). |
| **Amalgamation Machine** | Iron Chassis + Flare Mixture | **Flash Mine** | Counts as an official secret. |
| **Fusing Machine** | Metal Plate + Flux Spheroid | **Flashbomb** | Counts as an official secret. |
| **Sealing Machine** | Mine Bulb (slot 1) + Bantam Node (slot 2) | **Explosive Charge** | Counts as an official secret. |

---

## Technical Data

| Feature | ObjID(s) / Internal Names |
|---|---|
| Mission File | `miss16.mis` (`FindSecretTrap`: `#1171`, `#1172`, `#1178`, `#1672`) |
| Secret Plans Room | `SecretPlansRoom #1671`, `FindSecretTrap #1672`, `PlansRoom #1669`, `Flat Switch #200` → `4x8secret-door #199`, `Flat Switch #1446` (ladder `#1463`) → `3.5x4secret-door #1444`; `MechBook m16b50 #1458`, `AstroChart1 #1464`, Flare `#1460`, `Key1 #1901`, blueprints `m16b05`/`m16b06`/`m16b51`/`m16b52` |
| Upper Factory Bay (`Up1 #2239`) | `Flat Switch #2118` → `SecretDoor7x4` `#1397`/`#2172`; `FlareMixture #2167`/`#2168`, `FluxSpheroid #2169`/`#2170`, `WireSpool #2161`/`#2162`, `BantamNode #2165`/`#2166` |
| Subway (`#2596`) | `Up/Down Switch #640` (ladder `#639`, gauges `#516`/`#527`) → `3.5x4secret-door #638`; Vine Arrows `#1412`/`#1413` |
| Cathedral Bay (`Cath13 #2207`) | `Up/Down Switch #1042` (crank `#2461`) → door `#1041`; `BigFloorLever #1428` (gauges `#43`/`#2026`/`#2030`) → doors `#1421`/`#1426` |
| Rolling Machine recipe | `CombatBotBoiler` (slot 1) + `PlateO'Metal` (slot 2) ×5 → `QuoteList #-6575` (`M16B66.STR`) |
| Amalgamation Machine recipe | `IronChassis` + `FlareMixture` → `FlashMine` (`ManufactureSecret1 #1171`) |
| Fusing Machine recipe | `PlateO'Metal` + `FluxSpheroid` → `Flashbomb` (`ManufactureSecret2 #1178`) |
| Sealing Machine recipe | `MineBulb` (slot 1) + `BantamNode` (slot 2) → `ExplosiveCharge` (`ManufactureSecret3 #1172`) |

---

## References

1. `miss16.mis` and `dark.gam`.
2. `miss16.osm` manufacturing logic and `books/english/M16B66.STR`.

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
