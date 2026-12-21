> [Home](Home) · [Missions](Missions#campaign-mission-list) · Shipping ... and Receiving

# Mission 02: Shipping ... and Receiving

Verified keys, safes, switches, and puzzle items for *Shipping ... and Receiving* (`miss2.mis`), the second campaign mission in *Thief II: The Metal Age*.

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Mission File** | `miss2.mis` |
| **Setting** | Shoalsgate Docks (Building A and Building B storage warehouses) |
| **Verified Against** | `miss2.mis`, `dark.gam`, `strings/english/TITLES.STR`, `books/english/M02P*.STR`, `books/english/M02B11.STR` |

**Contents:** [6013 (Mynell Steaks) cooling room and safe key](#6013-mynell-steaks-cooling-room-and-safe-key) · [Building B and Captain Davidson's spice caches](#building-b-and-captain-davidsons-spice-caches) · [All 7 spice bags](#all-7-spice-bags) · [Ship cargo hold secret (zombie crate)](#ship-cargo-hold-secret-zombie-crate) · [Keys and puzzle items](#keys-and-puzzle-items) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

---

## 6013 (Mynell Steaks) cooling room and safe key

Two identical copies of the key (`Key5`, `KeySrc (0, 1, 4)`) unlock the safe (`#1011`) in **6013 (Mynell Steaks)**:

1. **Cooling room ceiling hatch (`#1897`)**: Sits on top of ceiling hatch `#1892` above the 2nd-floor spider-filled cold storage room and is visible from the rafters. The three ceiling hatches (`#1892`, `#2131`, `#2132`) are not directly frobbable; use the **wall button (`#2133`)** on the **inside wall right next to the cooling room doorway** (around eye level, just inside entry door `#1889`, which is opened by the exterior control panel `#1891`). Pressing `#2133` opens all three hatches and drops `#1897` down.
2. **Backup copy in 5188 (`#1932`)**: A second copy of the 6013 safe key is stored inside a small metal moneybox (`#1933`) on the floor of the blood-stained room in **5188 (T.M. Blackheart's)** on the first floor, near Blackheart's wax cylinder recording (`#1148`).

---

## Building B and Captain Davidson's spice caches

**Captain Davidson** (`#1230`) uses the `ThiefMale` (`-1518`) archetype, so he appears as a patrolling thief/smuggler carrying **Davidson's key** (`#1233`, `Name_davkey`, `KeySrc (0, 1, 3)`). His patrol links run between his ship moored east of Building B (`(431.0, 76.3, -4.6)` / `#703`) and the **Building B ground floor** (`#705` at `(237.0, 67.7, -8.5)`), so you can take the key either aboard the ship or inside Building B.

All four of Davidson's Building B hidden cache lockboxes match `KeyDst (0, 1, 3)` with no `PickCfg`, so they cannot be lockpicked and require Davidson's key (`#1233`):

| Cache | Lockbox ObjID | Secret Panel | Level / Position | Contents |
|---|---:|---:|---|---|
| **Cache 1** | `#1245` | `#1135` | Upper floor (`(301.9, 26.4, 15.3)`) | Rare spice (`#285`) |
| **Cache 2** | `#1246` | `#1241` | Mid-level (`(284.1, 114.1, 6.0)`) | Rare spice (`#280`) |
| **Cache 3** | `#1249` | `#1243` | Mid-level (`(234.6, 111.2, 0.1)`) | Rare spice (`#286`) |
| **Cache 4** (skylight crate pit) | `#1250` | `#1244` | Bottom floor (`(269.7, 29.9, -8.9)`) | Rare spice (`#284`), Invisibility Potion (`#1247`), and Flare (`#1248`) |

Davidson's key (`#1233`) also unlocks his Building B doors (`#417`, `#469`), ship door (`#1132`), and ship sea chests (`#1175`, `#2124`).

---

## All 7 spice bags

The mission objective asks for **5** bags of spice, and `miss2.mis` contains **7** spice objects (`20` goods each). `QUEST_DB` initializes `spice_count` to **`413`**, and every bag increments it via `QuestVarTrap #282` (`+1:spice_count`), so the **`420 Counter`** odometer (`#289`, `P$TrapQVar = "spice_count"`) inside secret panel `#1173` in Captain Davidson's cabin counts from **`0413`** up to **`0420`** across all 7 bags:

| Bag | ObjID | Area | How to Obtain / Trigger |
|---|---:|---|---|
| **1** | `#285` | Building B, upper floor | Cache 1: lockbox `#1245` / secret panel `#1135` (`(304.5, 26.5, 14.5)`), requires Davidson's key `#1233`. |
| **2** | `#280` | Building B, mid-level | Cache 2: lockbox `#1246` / secret panel `#1241` (`(284.0, 111.9, 4.7)`), requires Davidson's key `#1233`. |
| **3** | `#286` | Building B, mid-level | Cache 3: lockbox `#1249` / secret panel `#1243` (`(231.8, 111.8, -0.7)`), requires Davidson's key `#1233`. |
| **4** | `#284` | Building B, bottom floor (skylight crate pit) | Cache 4: lockbox `#1250` / secret panel `#1244` (`(271.2, 31.5, -9.7)`), requires Davidson's key `#1233`. Also holds Invisibility Potion `#1247` and Flare `#1248`. |
| **5** | `#283` | Captain Davidson's ship, mid-deck (west) | Carried by pirate/smuggler `#708` (`ThiefMale`) near the barrels (`(417.0, 75.8, -5.4)`). Triggers `RelayTrap #1950` → `QuestVarTrap #282`. |
| **6** | `#287` | Captain Davidson's ship, mid-deck (east) | Inside frobbable secret sliding wall panel `#1240` (`3.5x4secret-door` at `(452.2, 78.0, -5.2)`, `FindSecretTrap #1036`), beside two apples and a cucumber. |
| **7** | `#288` | Blue room (teleported on trigger) | **Easter-egg / secret bag** (`(-82.1, -104.7, -3.1)` initially). Spawns via either trigger below (can only be looted once). |

### The 7th spice bag (`#288`)

Bag `#288` starts off-map in the blue room and is wired to two separate `TeleportTrap` triggers that move the same single object into the level:

1. **`0420` keypad easter egg (Building A Main Office)**: Entering **`0420`** on the Building A Main Office keypad (`#1047`–`#1056`) fires `QuestVarTrigger #1271` (`"0420:door_combo`) → `TeleportTrap #1272`, spawning `#288` directly above the keypad odometer (`#1017` at `(-24.1, -28.7, 19.7)`).
2. **Ship's Wheel + Telescope secret (Captain Davidson's ship)**: Using both the **Ship's Wheel (`#1203`)** and the **Telescope (`#1204`)** on the ship's stern/bridge satisfies `RequireAllTrap #1205`, which triggers `FindSecretTrap #308`, opens secret panel `#1173` in Captain Davidson's cabin (next to the `420 Counter` odometer `#289`, which displays `spice_count` starting from `0413` and ticking up to `0420` as you collect bags), and teleports `#288` (`TeleportTrap #1191`) together with a bottle of `FineWine` (`#528`, `TeleportTrap #1206`).

Because both traps move the same `#288` object, you can only collect this bag once — whichever trigger you activate and loot first claims it. Both the `0420` keypad trigger and the `420 Counter` odometer are part of Looking Glass's "rare spice" / 420 easter egg.

---

## Ship cargo hold secret (zombie crate)

In the lower cargo hold of Captain Davidson's ship, a crate built from five sliding `3.5x4secret-door` panels (`#1980`, `#1989`, `#1991`, `#1992`, and `#1993`) conceals a body (`#2000` at `(447.7, 81.6, -20.8)`) alongside a **`JewelledDagger`** (`#2026` at `(449.0, 81.8, -20.2)`).

Captain Davidson's ship log (`books/english/M02B11.STR`) only discusses spice smuggling and raiding Gilver's merchantmen, with no mention of the crate or the body, leaving it an unexplained environmental detail.

### Why throwing the body into the sea plays a zombie groan

- `#2000` is a **`FreshZombie`** (`-2393`), inheriting from `ZombieTypes` (`-1321`, `P$SpchVoice = "vzombie"`).
- To keep it lying still like a corpse, the level places the **`M-NewSleeper`** metaprop (`-5704`, `P$CretPose = "bh114321"`) and **`P$AI_Mode = 5`** (`kAIM_Dead`) on it, while `P$FrobInfo = (1, 17, 0)` lets Garrett pick it up and carry it.
- Unlike `M-PosedCorpse` (`-1832`), which zeroes `P$AirSupply = 0` and `P$BreathCon = (0, 0, 0)`, `M-NewSleeper` leaves breath settings untouched. `#2000` keeps `P$AirSupply = 4000` ms and inherits `ZombieTypes`'s `P$BreathCon` (`max_air = 4000`, `drown_freq = 500`, `drown_damage = 500`, compared to `12` HP).
- When dropped into the ocean, Dark Engine's breath simulation drains the 4-second air supply and applies 500 drowning damage, slaying `#2000` (`SlayResult = 1`) and triggering its `vzombie` death groan.

---

## Keys and puzzle items

All 12 `KeySrc` objects in `miss2.mis`, sorted alphabetically by item name:

| Item | ObjID(s) | Internal Name | `KeySrc` | Location / Holder | Unlocks (`KeyDst`) |
|---|---|---|---|---|---|
| **Building A key** (3 copies) | `#959`, `#970`, `#1330` | `Name_BldAKey` | `(0, 1, 0)` | Held by Building A guards (`#671`, `#667`); one loose copy (`#970`) | Building A lockboxes (`#316`, `#940`, `#954`, `#967`, etc.) |
| **Building B key** | `#500` | `Name_BldbKey` | `(0, 1, 1)` | Held by a Building B sword guard (`#679`) | Building B lockboxes (`#988`, `#991`, `#993`, `#994`, etc.) |
| **Davidson's key** | `#1233` | `Name_davkey` | `(0, 1, 3)` | Held by Captain Davidson (`#1230`, `ThiefMale`), patrolling between his ship and Building B's ground floor | Four unpickable Building B spice lockboxes (`#1245`, `#1246`, `#1249`, `#1250`), doors (`#417`, `#469`, `#1132`), and ship sea chests (`#1175`, `#2124`) |
| **False shipping label** | `#279` | `name_shiplabel` | `(0, 2, 9)` | Loose item (`(65.7, -83.6, -5.0)`) | Shipping label slot (`#320`) |
| **Kilgore's key** | `#1592` | `KilgoreKey` | `(1, 1, 0)` | Held by Kilgore (`#1510`) | Master bit set for Region 1; opens Region 1 locks including `#507` and `#730` |
| **Lucky's safe key** | `#1958` | `lucky's key` | `(0, 1, 5)` | Inside moneybox `#1957` | Lucky Selentura's safe (`#1959`) |
| **Metal gear** | `#1961` | `Name_metgear` | `(0, 2, 1)` | Loose item (`(29.8, 112.2, -4.0)`) | Metal gearbox (`#1960`) |
| **Mynell Steaks 6013 safe key** (2 copies) | `#1897`, `#1932` | `Key5` | `(0, 1, 4)` | `#1897` on cooling room hatch `#1892`; `#1932` inside moneybox `#1933` in 5188 | 6013 safe (`#1011`) |
| **Warehouse door key** | `#1621` | `Key2` | `(0, 1, 2)` | Loose key (`(-24.0, -31.7, 17.9)`) | Doors `#1528`, `#1540`, and `#1904` |

---

## Notes and quirks

- Ceiling hatches `#1892`, `#2131`, and `#2132` inherit `3x6secret-door` and are linked via `ControlDevice` exclusively to wall button `#2133`, so they do not highlight when frobbed directly.
- Exterior control panel `#1891` only operates the cooling room entry door (`#1889`); the hatch button (`#2133`) is mounted on the inside wall beside the doorway.
- Kilgore's key (`#1592`) has `master_bit = 1` for Region 1, allowing it to open Region 1 locks that match that region mask.

---

## See also

- [Home](Home)
- [Mission Index](Missions)
