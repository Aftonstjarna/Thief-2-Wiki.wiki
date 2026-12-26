> [Home](Home) · [Missions](Missions#campaign-mission-list) · Blackmail

# Mission 07: Blackmail

Secret areas, Benny cameo, and high-value treasures for *Blackmail*, the seventh campaign mission in *Thief II: The Metal Age*.<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Setting** | Sheriff Truart's Estate |
| **Official Secrets** | `6` |

**Contents:** [Official secret areas](#official-secret-areas) · [Library secret door and Benny cameo](#library-secret-door-and-benny-cameo) · [High-value treasures](#high-value-treasures) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Official secret areas

| Secret | Surroundings & How to Reach | Contents |
|---|---|---|
| **Graveyard** | Walk into the small graveyard among the gravestones to trigger Garrett's comment. | **Fire Crystal** and **Flare**.<sup>[&#91;1&#93;](#references)</sup> |
| **2nd-floor bedroom** | Pull the torch lever beside the painting and four-poster bed to open the secret door. | **`100g` Gold Vase**.<sup>[&#91;1&#93;](#references)</sup> |
| **3rd-floor weapon room** | Press the hidden button near the archery bullseye. | **Mine**, **Fire Crystal**, and two **Earth Crystals**.<sup>[&#91;1&#93;](#references)</sup> |
| **2nd-floor chapel** | Press the hidden button near the Hammer icon. | Broadhead arrow and chapel supplies.<sup>[&#91;1&#93;](#references)</sup> |
| **1st-floor torture chamber & Haunt Dungeon** | Turn the rotating valve beside the ladder to open the secret door, or flip the flat wall switch in the 2nd-floor dining room fireplace. | The torture chamber holds a posed corpse on a rack with a Purse and leads to the **Haunt Dungeon**, where a Haunt guards a **`100g` Gold Skull** beside a sarcophagus and an **Invisibility Potion**.<sup>[&#91;1&#93;](#references)</sup> |
| **3rd-floor game room** | Press the hidden wooden button near the Crayman trophy, archery bullseye, and astrology chart. | Hidden game room compartment.<sup>[&#91;1&#93;](#references)</sup> |

---

## Library secret door and Benny cameo

- **3rd-floor Library:** Pull the **red book** on the bookshelf near the hutch to slide open the secret bookshelf door.<sup>[&#91;1&#93;](#references)</sup>
- **Drunk Benny cameo:** City Watch guard **Benny** appears drunk beside liquor bottles in a scripted conversation with a maid. He carries a **Purse** and a **key**.<sup>[&#91;1&#93;](#references)</sup>

---

## High-value treasures

| Item | Value | Area | Surroundings & How to Reach |
|---|---:|---|---|
| **Gold Vase** | `100g` | 3rd-floor Great Hall | On the bedside table near the red drapes and balcony railing.<sup>[&#91;1&#93;](#references)</sup> |
| **Gold Vase** | `100g` | 3rd-floor Pool | On the bedside table beside the beige drapes and purple bed.<sup>[&#91;1&#93;](#references)</sup> |
| **Gem Ring** | `100g` | Starting house | Inside a moneybox on the desk right beside the note.<sup>[&#91;1&#93;](#references)</sup> |
| **Gold Vase** | `100g` | 2nd-floor Bedroom | Inside the secret compartment opened by the torch lever beside the painting.<sup>[&#91;1&#93;](#references)</sup> |
| **Gold Skull** | `100g` | Haunt Dungeon | Beside the sarcophagus and death statues, guarded by a Haunt.<sup>[&#91;1&#93;](#references)</sup> |
| **Indigo Vase** | `100g` | 3rd-floor Bedroom | On a fancy table.<sup>[&#91;1&#93;](#references)</sup> |

---

## Technical Data

| Feature | ObjID(s) / Internal Names |
|---|---|
| Mission File | `miss9.mis` (`FindSecretTrap`: `#1557`, `#1586`–`#1589`, `#1763`) |
| Graveyard | `FindSecretTrap #1557`, `grave sec trig #1556`, gravestones `m09p02`–`04.str`, `VOTrap #1719`, Fire Crystal `#1519`, Flare `#1558` |
| 2nd-floor bedroom | `2_008 bedroom #1450`, `FindSecretTrap #1586`, `3x6secret-door #295`, `TorchLever #302`, `Painting12 #1003`, bed `#110`, `GoldVase #304` (`100g`) |
| 3rd-floor weapon room | `3_005 weapon room #1431`, `FindSecretTrap #1587`, `ElevatorButton #675`, bullseye `#552`, Mine `#1579`, Fire Crystal `#686`, Earth Crystals `#684`/`#685` |
| 2nd-floor chapel | `2_014 Chapel #841`, `FindSecretTrap #1588`, `ElevatorButton #353`, `HammerIcon #890`, Broadhead arrow `#1628` |
| Torture chamber & Haunt Dungeon | Rooms `#1413` → `1_000 haunt dungeon #1411`, `FindSecretTrap #1589`, `3.5x4secret-door #968`, door `#959`, `RotatingValve #979`, ladder `#969`, `Flat Switch #963`, dining fireplace `#1051`/`#1052`, `FemZombie #328`, rack `#320`, Purse `#1590`, Haunt `#239`, `GoldSkull #225` (`100g`), `Sarcophagus #125`, death statues `#223`/`#1302`, Invisibility Potion `#1627` |
| 3rd-floor game room | `3_009 gameroom #1317`, `FindSecretTrap #1763`, wooden button `#1769`, Crayman trophy `#474`, bullseye `#466`, astrology chart `#1007` |
| Library & Benny | `3_001 library #1425`, `red book #1064`, hutch `#1249`, `LibSecretDoor #988`; Benny `#470` (`P$MotActorT = "WithSword 0, drunk 0"`, `Bennys conversation #1321`), bottles `#1304`/`#1305`/`#1676`–`#1680`, maid `#1319`, Purse `#1019`, `Key5 #1276` |
| Other high-value loot | `GoldVase #1597` (`100g`, `3_003 greathall #242`, table `#1594`, red drapes `#1266`/`#1267`, railing `#832`); `GoldVase #1570` (`100g`, `3_006 pool #1433`, table `#1567`, beige drapes `#921`/`#926`–`#928`, bed `#1041`); `GemRing #336` (`100g`, `0_003 #1337`, `MoneyBox #293`, desk `#181`, note `m09b01.str`/`#337`); `IndigoVase #861` (`100g`, `3_019 c bedoom #1794`, table `#1010`) |

---

## References

1. `miss9.mis` and `dark.gam`.

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
