> [Home](Home) · [Missions](Missions#campaign-mission-list) · Running Interference

# Mission 01: Running Interference

Verified tiara location, hidden compartment switch, and complete gem loot breakdown for *Running Interference* (`miss1.mis`), the first campaign mission in *Thief II: The Metal Age*.

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Mission File** | `miss1.mis` |
| **Setting** | Lady Rumford's Estate |
| **Loot Totals** | `682` total (`266` gold, `250` gems, `166` goods) |
| **Expert Loot Objective** | `600` total loot including `200` gems (`goal_loot_4 = 600`, `goal_gems_4 = 200`) |
| **Verified Against** | `miss1.mis`, `dark.gam`, `strings/english/TITLES.STR`, `strings/miss1/english/GOALS.STR` |

**Contents:** [Tiara location (West Wing)](#tiara-location-west-wing) · [Other high-value treasures](#other-high-value-treasures) · [All gem loot items](#all-gem-loot-items) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

---

## Tiara location (West Wing)

The **Tiara** (`#24`) is in the **West Wing**, on the **3rd floor (Lofts)** (`WestWingWest` `#210`, bedroom with the four-poster bed). It is worth **`75` gold + `100` gems (`175` total)**.

1. Enter the bedroom containing the four-poster bed (`#861`).
2. Look beside the potted fern stand (`#22`, `#628`) next to the bed and flip the hidden **lever (`#27`, `Up/Down Switch`)**.
3. The lever triggers `ControlDevice: #27 -> #209`, opening the sliding wall panel (`#209`, `LockerDoor`) high above the bed canopy.
4. Climb onto the bed and headboard to grab the tiara inside the compartment.

On **Expert**, the tiara is required for the `200`-gem objective: total gem value across the entire mission is `250`, leaving only `150` gems without it.

---

## Other high-value treasures

- **Necklace (`#409`, `120g` — `45` gold + `75` gems):** In the **East Wing, 3rd floor (Lofts)** (`EastWingWest` `#549`), resting on the small square side table (`#411`) beside the Victorian couch (`#706`), coffee table (`#707`), cushioned chair (`#714`), ottoman (`#715`), and framed painting (`#850`).
- **Gold Nugget (`#907`, `100g`):** In the **underground machinery room** (`PhysPlant` `#407`), tucked beside glowing mushrooms (`#905`), a Silver Nugget (`#906`), machinery gears (`#964`), and a tray holding bread and candlesticks (`#922`, `#927`–`#929`).

---

## All gem loot items

Every object carrying gem value in `miss1.mis`, sorted alphabetically by item:

| Item | ObjID | Archetype | Gold | Gems | Total | Location |
|---|---|---|---:|---:|---:|---|
| **Gem ring** | `#408` | `GemRing` | `15` | `25` | `40` | East Wing, 3rd-floor loft bedroom |
| **Necklace** | `#409` | `Necklace` | `45` | `75` | `120` | East Wing, 3rd-floor loft (`EastWingWest`), on square side table `#411` beside the couch, coffee table, and ottoman |
| **Purse** | `#376` | `Purse` | `0` | `50` | `50` | Basement / lower level |
| **Tiara** | `#24` | `Tiara` | `75` | `100` | `175` | West Wing, 3rd-floor loft bedroom (`WestWingWest`), secret panel `#209` above the four-poster bed opened by lever `#27` |

---

## Notes and quirks

- Sliding panel `#209` is linked via `ControlDevice` to hidden lever `#27` beside the potted plant stand next to the four-poster bed.
- Only four items in `miss1.mis` contribute to the gem total (`250` gems combined), so completing Expert requires the tiara (`100` gems) plus at least two of the remaining three gem items.

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
- [Mission 02: Shipping ... and Receiving](Mission-02-Shipping-and-Receiving)
