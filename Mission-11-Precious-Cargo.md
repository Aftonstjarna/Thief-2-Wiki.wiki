> [Home](Home) · [Missions](Missions#campaign-mission-list) · Precious Cargo

# Mission 11: Precious Cargo

Hidden Pirate Cave, secret compartments, unused placeholder script note, and high-value treasures for *Precious Cargo*, the eleventh campaign mission in *Thief II: The Metal Age*.<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Setting** | Markham's Isle & Submarine *Cetus Amicus* |
| **Official Secrets** | `0` |
| **Single Highest-Value Loot** | `400g` Gemstone in the hidden Pirate Cave<sup>[&#91;1&#93;](#references)</sup> |

**Contents:** [Hidden Pirate Cave (400g gemstone)](#hidden-pirate-cave-400g-gemstone) · [Lighthouse and submarine secrets](#lighthouse-and-submarine-secrets) · [High-value treasures](#high-value-treasures) · [Unused placeholder script](#unused-placeholder-script) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Hidden Pirate Cave (400g gemstone)

A concealed coastal/underwater grotto holds the single highest-value loot item in *Thief II*:<sup>[&#91;1&#93;](#references)</sup>

1. Follow the trail of **pirate flags** into the hidden cave.
2. Entering triggers Garrett's discovery voice-over and passes a **deadfall trap**.
3. Open the **sea chest** among the rotting barrels and wooden chairs to claim the **`400g` Gemstone**.
4. Watch for a **Haunt** that teleports into the cave.

---

## Lighthouse and submarine secrets

| Area | Surroundings & How to Reach | Contents |
|---|---|---|
| **Lighthouse** | Flip the flat wall switch beside the broken table and crates to open the wooden secret door. | **Navigation Globe**, three **Silver Coin Stacks**, **Healing Potion**, and **Water Crystal**.<sup>[&#91;1&#93;](#references)</sup> |
| **Submarine *Cetus Amicus*** | Twin wall light switches operate hidden hull compartments near the submarine pressure doors. | **Flares** and hidden compartment access.<sup>[&#91;1&#93;](#references)</sup> |
| **Staging area** | Flush hidden wall panel near three **Water Crystals** and a **Scouting Orb**. | Staging supply cache.<sup>[&#91;1&#93;](#references)</sup> |

---

## High-value treasures

| Item | Value | Area | Surroundings & How to Reach |
|---|---:|---|---|
| **Gemstone** | `400g` | Pirate Cave | Inside the sea chest, guarded by a teleporting Haunt.<sup>[&#91;1&#93;](#references)</sup> |
| **Gold Coin Stack** | `125g` | Cargo area | Inside a footlocker near barrels, a statue, and another footlocker.<sup>[&#91;1&#93;](#references)</sup> |
| **Purse** | `100g` | Submarine | Near the desk, chair, and pressure door.<sup>[&#91;1&#93;](#references)</sup> |
| **Gold Vase** | `100g` | Submarine | Near the small table, couch, two Flashbombs, and Mine.<sup>[&#91;1&#93;](#references)</sup> |
| **Purse** | `100g` | Outpost 1 | Near the sealed crates, portal, and big floor lever.<sup>[&#91;1&#93;](#references)</sup> |
| **Purse** | `100g` | Outpost 1 | Near the gym lockers, **Air Potion**, and two Flashbombs.<sup>[&#91;1&#93;](#references)</sup> |
| **Purse** | `100g` | Lighthouse | Carried by a Mechanist guard near the ladder.<sup>[&#91;1&#93;](#references)</sup> |

---

## Unused placeholder script

- An unassigned placeholder text file in the mission's book archive describes the prescripted conversation between Garrett and *"Lotus, the Pagancicle"*.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Feature | ObjID(s) / Internal Names |
|---|---|
| Mission File | `miss14.mis` (`FindSecretTrap` count: `0`) |
| Pirate Cave | `MainPirate #878` / `Pirate #1283`, `PirateFlag`s (`#444`, `#829`, `#866`, `#873`, `#881`, `#990`), `PirateFindVO #828`, `DeadfallTrap #951`, `SeaChest #435`, barrels `#962`/`#963`/`#973`, `Gemstone #1156` (`400g`), `Haunt #726` (`TeleportTrap #954`) |
| Lighthouse (`#486`) | `Flat Switch #1065`, broken table `#554`, crates `#564`/`#565`, wood `3x6secret-door #1063`, `NavGlobe #550`, Silver Coin Stacks `#1067`–`#1069`, Healing Potion `#261`, Water Crystal `#1085` |
| Submarine *Cetus Amicus* (`#336`) | Twin light switches `#812`/`#1239` → `3.5x4secret-door #817`, `#86`/`#1240` → `#823`; Flares `#1151`/`#1152`; pressure doors `#778`/`#779` |
| Staging area (`#385`) | `4x4SecretDoor #616`, Water Crystals `#735`/`#738`/`#860`, Scouting Orb `#870` |
| High-value loot | `GoldCoinStack #172` (`125g`, `Cargo #1282`, `FootLocker #179`, barrels `#240`/`#488`/`#607`, statue `#211`, `FootLocker #171`); `Purse #1090` (`100g`, `#336`, desk `#676`, chair `#677`, door `#322`); `GoldVase #1083` (`100g`, `#336`, table `#1071`, couch `#1062`, Flashbombs `#1040`/`#1041`, Mine `#1033`); `Purse #935` (`100g`, Outpost 1 `#661`, crates `#1216`/`#1217`, portal `#689`, lever `#684`); `Purse #924` (`100g`, `#661`, gym lockers `#441`/`#895`, Air Potion `#923`, Flashbombs `#925`/`#926`); `Purse #690` (`100g`, `#486`, guard `#348`, ladder `#500`) |
| Unused placeholder script | `books/english/m14b01.str` (*"Lotus, the Pagancicle"*) |

---

## References

1. `miss14.mis` and `dark.gam`.
2. `books/english/m14b01.str` (unassigned in `miss14.mis`).

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
