> [Home](Home) · [Missions](Missions#campaign-mission-list) · Shipping ... and Receiving

# Mission 02: Shipping ... and Receiving

Verified keys, safes, switches, and puzzle items for *Shipping ... and Receiving* (`miss2.mis`), the second campaign mission in *Thief II: The Metal Age*.

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Mission File** | `miss2.mis` |
| **Setting** | Shoalsgate Docks (Building A and Building B storage warehouses) |
| **Verified Against** | `miss2.mis`, `dark.gam`, `strings/english/TITLES.STR`, `books/english/M02P*.STR` |

**Contents:** [6013 (Mynell Steaks) cooling room and safe key](#6013-mynell-steaks-cooling-room-and-safe-key) · [Building B and Captain Davidson's spice caches](#building-b-and-captain-davidsons-spice-caches) · [Keys and puzzle items](#keys-and-puzzle-items) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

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
