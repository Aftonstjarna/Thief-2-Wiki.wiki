> [Home](Home) · [Missions](Missions#campaign-mission-list) · Life of the Party

# Mission 10: Life of the Party

Secret areas, the *Book of Ash* easter egg, and high-value treasures for *Life of the Party*, the tenth campaign mission in *Thief II: The Metal Age*.<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Setting** | Dayport Rooftops & Angelwatch Tower |
| **Official Secrets** | `0` |

**Contents:** [Book of Ash easter egg and Necromancer's Spire](#book-of-ash-easter-egg-and-necromancers-spire) · [Rooftop secret areas](#rooftop-secret-areas) · [Angelwatch Tower secrets and loot](#angelwatch-tower-secrets-and-loot) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Book of Ash easter egg and Necromancer's Spire

Inside **Azaran the Cruel's Necromancer's Spire**:<sup>[&#91;1&#93;](#references)</sup>

- **The *Book of Ash* (*Army of Darkness* homage):** A note warns about Azaran's *Book of Ash*.<sup>[&#91;2&#93;](#references)</sup> Frobbing the book spawns **two zombies** into the spire.
- **Hidden wall button secret:** Opens a secret door revealing a **Speed Potion**, **Healing Potion**, zombie heads, and a skull.
- **Bookshelf switch:** Pull the hidden book button to slide open the wide secret wall door.
- **Unusual Cherub:** A Mechanist cherub tagged internally as a Keeper rests right beside a key.

---

## Rooftop secret areas

| Area | Surroundings & How to Reach | Contents |
|---|---|---|
| **Starting belltower** | Near the purple book and tables, use the **telescope** to open the secret door. | **Explosive Charge** and **Fire Crystal**.<sup>[&#91;1&#93;](#references)</sup> |
| **Center rooftop path** | Pull the **torch lever** near the guard patrol to open the secret door. | **Invisibility Potion**, **Gas Mine**, and two **Noisemaker Arrows**.<sup>[&#91;1&#93;](#references)</sup> |
| **Upper rooftop secret room** | Enter through the upper window shutters near the wall switch. | **`100g` Purse** beside the fancy table and fern pot, plus a Gold Goblet.<sup>[&#91;1&#93;](#references)</sup> |

---

## Angelwatch Tower secrets and loot

### Secret doors

| Area | Surroundings & How to Reach | Contents |
|---|---|---|
| **Office** | Press the hidden button near the Mechanist plaque and desk chair. | Hidden office compartment.<sup>[&#91;1&#93;](#references)</sup> |
| **Floor 5** | Flip the flat wall switch near the Mechanist plaque and door. | Hidden metal wall passage.<sup>[&#91;1&#93;](#references)</sup> |
| **Floor 5 (near Harp)** | Press the hidden button near the harp and door. | **Speed Potion**, **Healing Potion**, **Air Crystal**, and **Mine**.<sup>[&#91;1&#93;](#references)</sup> |

### High-value treasures (`≥100g`)

| Item | Value | Area | Surroundings & How to Reach |
|---|---:|---|---|
| **Gold Coin Stack** | `120g` | Floor 3 | Inside a chest in a noblewoman's bedroom beside the bed.<sup>[&#91;1&#93;](#references)</sup> |
| **Purse** | `100g` | Upper rooftop secret room | Beside the fancy table and fern pot behind the window shutters.<sup>[&#91;1&#93;](#references)</sup> |
| **Gold Vase** | `100g` | Lady Louisa's suite | Near the fireplace, formal couch, and painting.<sup>[&#91;1&#93;](#references)</sup> |
| **Gold Vase** | `100g` | Sir Cullen's suite | Near the fancy table, ornate bowl, and cradle.<sup>[&#91;1&#93;](#references)</sup> |
| **Purse** | `100g` | Lady's suite | Carried by a noblewoman.<sup>[&#91;1&#93;](#references)</sup> |
| **Purse** | `100g` | Ballroom | Carried by a nobleman.<sup>[&#91;1&#93;](#references)</sup> |
| **Purse** | `100g` | Floor 5 | Carried by a noblewoman near the Floor 5 elevator.<sup>[&#91;1&#93;](#references)</sup> |

---

## Technical Data

| Feature | ObjID(s) / Internal Names |
|---|---|
| Mission File | `miss11.mis` (`FindSecretTrap` count: `0`) |
| Necromancer's Spire (`#438`) | Warning note `#529` (`M11B10.STR`); `BookOfAsh #327` → `TeleportTrap #71`/`#77` → `Zombie #68`, `FemZombie #1738`; `Button #74` → `3.5x4secret-door #132` (Speed Potion `#1149`, Healing Potion `#1150`, zombie heads `#1016`/`#1151`, skull `#1092`); `CamoButton-Book #267` → `7x6secret-door #263`; `MechCherub #1820` (`P$MotActorT = "keeper"`) beside `Key1 #364` |
| Starting belltower | `belltower_region #598`, `PurpleBook m11b04` (`#1197`), tables `#326`/`#1247`, `Telescope #1004` → `3x6secret-door #1067`, Explosive Charge `#1109`, Fire Crystal `#374` |
| Center rooftop path | `center_path #1021`, `TorchLever #2049` → `3x6secret-door #2046`, Invisibility Potion `#861`, Gas Mine `#626`, Noisemaker Arrows `#1833`/`#1891` |
| Upper rooftop secret room | `Secret room #639`, shutters `#900`/`#902`/`#2110`/`#2113`, `Up/Down Switch #332`, `Purse #2031` (`100g`), table `#2028`, fern pot `#576`, Gold Goblet `#186` |
| Angelwatch secret doors | Office `#927` (`Button #977`, `MechPlaque m11b06 #16`, chair `#976`, `3.5x4secret-door #943`); Floor 5 `#894` (`Flat Switch #1469`, `#16`, door `#553`, metal `3x6secret-door #1430`); Floor 5 harp (`ElevatorButton #1280`, `Harp #712`, door `#559`, `3x6secret-door #1396`, Speed Potion `#1807`, Healing Potion `#1800`, Air Crystal `#264`, Mine `#896`) |
| High-value loot | `GoldCoinStack #910` (`120g`, Floor 3 `#276`, `Chest #885`, `FemaleNoble #915`, bed `#1655`); `Purse #2031` (`100g`, `#639`); `GoldVase #1841` (`100g`, Louisa `#1020`, fireplace `#462`/`#463`, couch `#874`, painting `#1483`); `GoldVase #383` (`100g`, Cullen `#434`, table `#191`, bowl `#309`, cradle `#2048`); `Purse #393` (`100g`, `LadyTrig #1216`, `FemaleNoble #1185`); `Purse #302` (`100g`, Ballroom `#929`, `MaleNoble #786`); `Purse #102` (`100g`, Floor 5 `#894`, `FemaleNoble #554`, elevator `#535`) |

---

## References

1. `miss11.mis` and `dark.gam`.
2. `books/english/M11B10.STR`.

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
