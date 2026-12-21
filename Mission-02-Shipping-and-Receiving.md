> [Home](Home) · [Missions](Missions#campaign-mission-list) · Shipping ... and Receiving

# Mission 02: Shipping ... and Receiving

Verified keys, safes, switches, and puzzle items for *Shipping ... and Receiving* (`miss2.mis`), the second campaign mission in *Thief II: The Metal Age*.

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Mission File** | `miss2.mis` |
| **Setting** | Shoalsgate Docks (Building A and Building B storage warehouses) |
| **Verified Against** | `miss2.mis`, `dark.gam`, `strings/english/TITLES.STR`, `books/english/M02P*.STR`, `books/english/M02B11.STR`, `books/english/M02B14.STR`, `books/english/M02BB14.STR`, `intrface/miss2/english/PAGE003–004.PCX` |

**Contents:** [6013 (Mynell Steaks) cooling room and safe key](#6013-mynell-steaks-cooling-room-and-safe-key) · [Building B and Captain Davidson's spice caches](#building-b-and-captain-davidsons-spice-caches) · [All 7 spice bags](#all-7-spice-bags) · [Ship cargo hold secret (zombie crate)](#ship-cargo-hold-secret-zombie-crate) · [Secret keypad codes (0420, 0666, 7002)](#secret-keypad-codes-0420-0666-7002) · [Other hidden treasures and secret areas](#other-hidden-treasures-and-secret-areas) · [Keys and puzzle items](#keys-and-puzzle-items) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

---

## 6013 (Mynell Steaks) cooling room and safe key

Two identical copies of the key (`Key5`, `KeySrc (0, 1, 4)`) unlock the safe (`#1011`) in **6013 (Mynell Steaks)**:

1. **Cooling room ceiling hatch (`#1897`)**: Sits on top of ceiling hatch `#1892` above the 2nd-floor spider-filled cold storage room and is visible from the rafters. The three ceiling hatches (`#1892`, `#2131`, `#2132`) are not directly frobbable; use the **wall button (`#2133`)** on the **inside wall right next to the cooling room doorway** (around eye level, just inside entry door `#1889`, which is opened by the exterior control panel `#1891`). Pressing `#2133` opens all three hatches and drops `#1897` down.
2. **Backup copy in 5188 (`#1932`)**: A second copy of the 6013 safe key is stored inside a small metal moneybox (`#1933`) on the floor of the blood-stained room in **5188 (T.M. Blackheart's)** on the first floor, near Blackheart's wax cylinder recording (`#1148`).

---

## Building B and Captain Davidson's spice caches

**Captain Davidson** (`#1230`) uses the `ThiefMale` (`-1518`) archetype, so he appears as a patrolling thief/smuggler carrying **Davidson's key** (`#1233`, `Name_davkey`, `KeySrc (0, 1, 3)`). His patrol links run between his ship moored at the docks south of Building B and the main 1st-floor warehouse hall in Building B, so you can take the key either aboard the ship or inside Building B.

On the in-game Building B maps (`PAGE003.PCX` and `PAGE004.PCX`), **left is west** (Material Storage / Project Bay side), **right is east** (Packaging / Rare Artifact Bay side), and **bottom is south** (facing the docks). Beneath the two rows of 2nd-floor offices sit the **west and east 1st-floor crate aisles**, each lined with three slanted breakable glass skylights (`BreakWin`) along the exterior 2nd-floor catwalks (reached via the exterior metal ladders `#491` on the west side and `#396` on the east side).

All four of Davidson's Building B hidden cache lockboxes match `KeyDst (0, 1, 3)` with no `PickCfg`, so they cannot be lockpicked and require Davidson's key (`#1233`):

| Cache | Location & Surroundings | Lockbox / Panel | How to Reach | Contents |
|---|---|---|---|---|
| **Cache 1** | **J. Osterlind's Office** (2nd floor, southwest / bottom-left office on the map). Flush secret panel sits on the **south (dock-facing) wall** right beside Osterlind's desk, which holds Osterlind's letter to Davidson (`m02b10.str`). | Lockbox `#1245` / Panel `#1135` | Both the inner (`#417`) and outer (`#469`) doors are locked and take Davidson's key (`#1233`). | Rare spice (`#285`) |
| **Cache 2** | **East (right) 1st-floor crate aisle, south/dock end.** Carved into the top of a **tall stacked crate** directly under the **south-east exterior skylight (`#857`)**, below J. Hermann's and the Accounting Secretary's offices and near the south-east red exterior door (`#509`). Panel faces east toward the skylight. | Lockbox `#1246` / Panel `#1241` | Drop through skylight `#857` or climb the stepped crates from the east-side floor. Continuing south along the same upper crate ledge leads to a secret (`FindSecretTrap #2125`) with a locked Footlocker (`#928`) holding a Rope Arrow (`#1242`). | Rare spice (`#280`) |
| **Cache 3** | **East (right) 1st-floor crate aisle, north end.** Inside a **square hollow pocket carved into the top of the large north-end crate stack** against the Mechanist Packaging Bay wall, under the **north-east exterior skylight (`#859`)** below the Mechanist City Planner's office and near the north-east red exterior door (`#475`). Panel sits inside the pocket facing south. | Lockbox `#1249` / Panel `#1243` | Drop through skylight `#859` onto the north crate stack, or mantle up the stepped crates from the north-east floor and drop into the pocket. | Rare spice (`#286`) |
| **Cache 4** | **West (left) 1st-floor crate aisle, middle section.** Ground-level **walled-in crate pit** directly below **Mechanist Project Planning** (middle office on the west/left row) and east of the middle west-side red door (`#483`, secure door). | Lockbox `#1250` / Panel `#1244` | No ground doorway leads in: break and drop through the **middle west-side exterior skylight (`#862`)** onto the lower crates and down into the pit. Mantle back out using the lower stepped crates on the west/north edge. | Rare spice (`#284`), Invisibility Potion (`#1247`), and Flare (`#1248`) |

Davidson's key (`#1233`) also unlocks his Building B doors (`#417`, `#469`), ship door (`#1132`), and ship sea chests (`#1175`, `#2124`).

---

## All 7 spice bags

The mission objective asks for **5** bags of spice, and `miss2.mis` contains **7** spice objects (`20` goods each). `QUEST_DB` initializes `spice_count` to **`413`**, and every bag increments it via `QuestVarTrap #282` (`+1:spice_count`), so the **`420 Counter`** odometer (`#289`, `P$TrapQVar = "spice_count"`) inside secret panel `#1173` in Captain Davidson's cabin counts from **`0413`** up to **`0420`** across all 7 bags:

| Bag | ObjID | Area | How to Obtain / Trigger |
|---|---:|---|---|
| **1** | `#285` | Building B, 2nd floor (southwest office) | Cache 1: J. Osterlind's Office, secret panel `#1135` / lockbox `#1245` on the south wall beside Osterlind's desk (requires Davidson's key `#1233`). |
| **2** | `#280` | Building B, east 1st-floor crate aisle (south end) | Cache 2: top of the tall crate stack under south-east skylight `#857`, panel `#1241` / lockbox `#1246` facing east (requires Davidson's key `#1233`). |
| **3** | `#286` | Building B, east 1st-floor crate aisle (north end) | Cache 3: hollow pocket atop the north-end crate stack under north-east skylight `#859`, panel `#1243` / lockbox `#1249` facing south (requires Davidson's key `#1233`). |
| **4** | `#284` | Building B, west 1st-floor crate aisle (middle pit) | Cache 4: walled-in ground-level crate pit under middle west-side skylight `#862`, panel `#1244` / lockbox `#1250` (requires Davidson's key `#1233`). Also holds Invisibility Potion `#1247` and Flare `#1248`. |
| **5** | `#283` | Captain Davidson's ship, mid-deck (west) | Carried by pirate/smuggler `#708` (`ThiefMale`) near the barrels on the west side of the mid-deck. Triggers `RelayTrap #1950` → `QuestVarTrap #282`. |
| **6** | `#287` | Captain Davidson's ship, mid-deck (east) | Inside frobbable secret sliding wall panel `#1240` (`3.5x4secret-door`, `FindSecretTrap #1036`) on the east side of the mid-deck, beside two apples and a cucumber. |
| **7** | `#288` | Off-map blue room (teleported on trigger) | **Easter-egg / secret bag.** Spawns via either trigger below (can only be looted once). |

### The 7th spice bag (`#288`)

Bag `#288` starts off-map in the blue room and is wired to two separate `TeleportTrap` triggers that move the same single object into the level:

1. **`0420` keypad easter egg (Building A Main Office)**: Entering **`0420`** on any Building A `door_combo` keypad fires `QuestVarTrigger #1271` (`"0420:door_combo`) → `TeleportTrap #1272`, spawning `#288` directly above the Main Office keypad odometer (`#1017`). See [Secret keypad codes (0420, 0666, 7002)](#secret-keypad-codes-0420-0666-7002).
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

## Secret keypad codes (0420, 0666, 7002)

All four Building A bay-control keypads (`#1017` in the Main Office, `#670`, `#1479`, and `#1058` in the east Building A shack) share a single `door_combo` quest variable. Entering any of the three hidden codes on any Building A keypad fires its matching `QuestVarTrigger`:

| Code | Trigger & Trap Chain | Target Object(s) | Effect |
|---|---|---|---|
| **`0420`** | `QuestVarTrigger #1271` (`"0420:door_combo`) → `TeleportTrap #1272` | Spice bag `#288` (`20` goods) | Teleports the 7th spice bag directly above the Building A Main Office keypad (`#1017`). Shares the same object as the Ship's Wheel + Telescope secret, so it adds no extra loot if already collected there. |
| **`0666`** | `QuestVarTrigger #322` (`"0666:door_combo`) → `TeleportTrap #1906` | Statue `stat7` (`#534`, `15` goods) | Moves the existing `stat7` statue out of **Lord Porter's Fine Art (`6937`, 1st floor)** onto the floor of the **east Building A keypad shack (`#1058`)**. Adds no extra loot. |
| **`7002`** | `QuestVarTrigger #1899` (`"7002:door_combo`) → `TeleportTrap #1896` (`#1894`) & `TeleportTrap #1898` (`#1215`) | Scrolls `#1215` (`M02B14.STR`) and `#1894` (`M02BB14.STR`) | Swaps Lord Porter's regular appointments scroll (`#1215`) on the 2nd-floor desk in **6937** into the off-map blue room and replaces it with the alternate, explicit brothel appointments scroll (`#1894`). An additional unused `QuestVarTrigger #1030` (`"7002 trig"`) points to an empty `TeleportTrap #1028`. |

### Discovery notes

- The **`7002`** scroll-swap code and the **`420 Counter`** odometer (`#289`) were documented early in classic *Thief II* guides and on Thief Wiki.
- For the **`0420` keypad trigger**, the earliest publicly indexed recording online is the YouTube video [*"Thief 2 - Shipping and Receiving - Spice bag glitch, easter egg, secret?"*](https://www.youtube.com/watch?v=xmYQ4QQ9amE) (uploaded **June 18, 2020**), followed by a **January 8, 2023** r/Thief comment by `Wispmage` covering both `0420` and `0666`.
- An earlier discovery in an unindexed **TTLG forum (`ttlg.com/forums`)** thread is possible, since search engines do not reliably crawl TTLG's full 2000–2020 archive and all three `door_combo` triggers (`0420`, `0666`, `7002`) sit in plain view inside `miss2.mis`.

---

## Other hidden treasures and secret areas

Beyond the Building B spice caches, ship hold crate, and `door_combo` easter eggs above, `miss2.mis` tracks additional `FindSecretTrap` secrets and hidden supply panels across the docks:

| Area | Secret / ObjID | Surroundings & How to Reach | Contents |
|---|---|---|---|
| **7933 (Gilver Exporting)** | `FindSecretTrap #202` | Upper office near Gilver's journal (`m02b06.str`) and archery practice dummies (`#1344`, `#1345`). Look beside/behind the astrology chart (`AstroChart2 #1220`). | **`100g` Gemstone (`#1221`)** |
| **6937 (Lord Porter's Fine Art), 1st floor** | `FindSecretTrap #1800` | Press the hidden `ElevatorButton #144` beside `Painting8 #257` and gold plaque `m02p12.str` (near the floor lamps). | Secret passage trigger |
| **6937 (Lord Porter's Fine Art), 2nd floor** | `FindSecretTrap #1801` | On the `6937a` catwalk near elevator platform `#748`, press hidden `ElevatorButton #820`. | Secret catwalk access |
| **0266 (Lucky Selentura)** | `FindSecretTrap #2126` | Open **Safe `#1959`** using Lucky's key (`#1958`, inside moneybox `#1957`). | Gold Dice (`#1008`) and Gold Candlestick (`#895`) |
| **0590 (Kilgore Weapon Smithing)** | `FindSecretTrap #2129` | Open **`FootLocker #1833`** behind the iron fence in the spider area. | `GoldHammer` (`#299`) |
| **6013 (Mynell Steaks)** | `FindSecretTrap #2130` | Open **Safe `#1011`** using the 6013 safe key (`#1897` from cooling room hatch or `#1932` from 5188). | Safe loot |
| **Exterior burnt-wood shack (`0_005`)** | `FindSecretTrap #1903` & panel `#1149` | Open `FootLocker #1901` in the burnt-wood shack. Nearby beside the `CannonTurret #1103`, open sliding panel `#1149`. | `RopeArrow` (`#1902`); panel `#1149` hides `stat3` (`#1267`), three Flares (`#1269`, `#1270`, `#1273`), and a Scouting Orb (`#1614`) |
| **Collector Tower cache (`0_000`)** | Panel `#1141` | Sliding panel `#1141` near the Collector Tower (`#1888`) and `QuestVarTrigger #290` (`>417:spice_count`). | Two Flashbombs (`#1268`, `#1274`) and a Flare (`#1275`) |
| **Building B, 3rd floor (President Rampone's Office)** | `FindSecretTrap #1635` | Pull **`CamoButton-Book #1144`** on the bookshelf near Rampone's journal (`m02b07.str`) to open `LibSecretDoor #1139`. | Hidden room with Gold Candlestick (`#1143`) |
| **Building B, 2nd floor (Rare Artifact Bay loft)** | `FindSecretTrap #1956` | Hidden loft near the elevator buttons (`#838`–`#840`) by the Rare Artifact Bay (`secret trig #1955`). | Two Footlockers (`#1951`, `#1952`), Scouting Orb (`#1953`), and Invisibility Potion (`#1954`) |
| **Captain Davidson's Ship (cabin sea chests)** | `FindSecretTrap #1190`, `#2128` | Unlock `SeaChest #1175` near Davidson's log (`m02b11.str`) and `SeaChest #2124` near cabin door `#1132` (both take Davidson's key `#1233`). | `#2124` holds **`100g` GoldNugget (`#755`)** |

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
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
