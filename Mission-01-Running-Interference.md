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

**Contents:** [Tiara location (West Wing)](#tiara-location-west-wing) · [All gem loot items](#all-gem-loot-items) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

---

## Tiara location (West Wing)

The **Tiara** (`#24`, `pos = (40.8, -100.0, 32.2)`) is in the **West Wing**, on the **3rd floor (Lofts)** (`WestWingEast` `#551` / `WestWingWest` `#210`, bedroom around `y = -100`). It is worth **`75` gold + `100` gems (`175` total)**.

1. Enter the bedroom containing the four-poster bed (`#861`).
2. Look beside the potted fern stand (`#137`, `#22`, `#628`) next to the bed and flip the hidden **lever (`#27`, `Up/Down Switch`, `pos = (37.5, -102.6, 25.0)`)**.
3. The lever triggers `ControlDevice: #27 -> #209`, opening the sliding wall panel (`#209`, `LockerDoor`, `pos = (41.2, -100.0, 32.5)`) high above the bed canopy.
4. Climb onto the bed and headboard to grab the tiara inside the compartment.

On **Expert**, the tiara is required for the `200`-gem objective: total gem value across the entire mission is `250`, leaving only `150` gems without it.

---

## All gem loot items

Every object carrying gem value in `miss1.mis`, sorted alphabetically by item:

| Item | ObjID | Archetype | Gold | Gems | Total | Location |
|---|---|---|---:|---:|---:|---|
| **Gem ring** | `#408` | `GemRing` | `15` | `25` | `40` | East Wing, 3rd floor / Lofts (`(63.8, 114.8, 27.1)`) |
| **Necklace** | `#409` | `Necklace` | `45` | `75` | `120` | East Wing, 3rd floor / Lofts (`(38.2, 115.7, 27.1)`) |
| **Purse** | `#376` | `Purse` | `0` | `50` | `50` | Basement / lower level (`(-44.9, 78.6, 3.2)`) |
| **Tiara** | `#24` | `Tiara` | `75` | `100` | `175` | West Wing, 3rd floor / Lofts bedroom secret compartment (`(40.8, -100.0, 32.2)`), opened by lever `#27` |

---

## Notes and quirks

- Sliding panel `#209` is linked via `ControlDevice` to hidden lever `#27` beside the potted plant stand next to the four-poster bed.
- Only four items in `miss1.mis` contribute to the gem total (`250` gems combined), so completing Expert requires the tiara (`100` gems) plus at least two of the remaining three gem items.

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Mission 02: Shipping ... and Receiving](Mission-02-Shipping-and-Receiving)
