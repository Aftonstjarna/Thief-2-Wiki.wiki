> [Home](Home) · [Missions](Missions#campaign-mission-list) · Running Interference

# Mission 01: Running Interference

Tiara location, hidden compartment switch, and complete gem loot breakdown for *Running Interference*, the first campaign mission in *Thief II: The Metal Age*.<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Setting** | Lady Rumford's Estate |
| **Loot Totals** | `682` total (`266` gold, `250` gems, `166` goods)<sup>[&#91;1&#93;](#references)</sup> |
| **Expert Loot Objective** | `600` total loot including `200` gems<sup>[&#91;2&#93;](#references)</sup> |

**Contents:** [Tiara location (West Wing)](#tiara-location-west-wing) · [Other high-value treasures](#other-high-value-treasures) · [All gem loot items](#all-gem-loot-items) · [Notes and quirks](#notes-and-quirks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Tiara location (West Wing)

The **Tiara** is in the **West Wing**, on the **3rd floor (Lofts)**, inside the bedroom with the four-poster bed. It is worth **`75` gold + `100` gems (`175` total)**.<sup>[&#91;1&#93;](#references)</sup>

1. Enter the bedroom containing the four-poster bed.
2. Look beside the potted fern stand next to the bed and flip the hidden **up/down wall lever**.
3. The lever opens a sliding wall panel high above the bed canopy.
4. Climb onto the bed and headboard to grab the tiara inside the compartment.

On **Expert**, the tiara is required for the `200`-gem objective: total gem value across the entire mission is `250`, leaving only `150` gems without it.<sup>[&#91;2&#93;](#references)</sup>

---

## Other high-value treasures

- **Necklace (`120g` — `45` gold + `75` gems):** In the **East Wing, 3rd floor (Lofts)**, resting on the small square side table beside the Victorian couch, coffee table, cushioned chair, ottoman, and framed painting.<sup>[&#91;1&#93;](#references)</sup>
- **Gold Nugget (`100g`):** In the **underground machinery room**, tucked beside glowing mushrooms, a Silver Nugget, machinery gears, and a tray holding bread and candlesticks.<sup>[&#91;1&#93;](#references)</sup>

---

## All gem loot items

Every object carrying gem value in the mission, sorted alphabetically by item:<sup>[&#91;1&#93;](#references)</sup>

| Item | Gold | Gems | Total | Location |
|---|---:|---:|---:|---|
| **Gem ring** | `15` | `25` | `40` | East Wing, 3rd-floor loft bedroom |
| **Necklace** | `45` | `75` | `120` | East Wing, 3rd-floor loft, on the square side table beside the couch, coffee table, and ottoman |
| **Purse** | `0` | `50` | `50` | Basement / lower level |
| **Tiara** | `75` | `100` | `175` | West Wing, 3rd-floor loft bedroom, secret panel above the four-poster bed opened by the hidden lever |

---

## Notes and quirks

- The hidden sliding panel above the four-poster bed is triggered exclusively by the lever beside the potted plant stand next to the bed.<sup>[&#91;1&#93;](#references)</sup>
- Only four items in the mission contribute to the gem total (`250` gems combined), so completing Expert requires the tiara (`100` gems) plus at least two of the remaining three gem items.<sup>[&#91;1&#93;](#references)</sup><sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

### Mission Metadata

| Property | Value |
|---|---|
| Mission File | `miss1.mis` |
| Expert Objectives | `goal_loot_4 = 600`, `goal_gems_4 = 200` |
| `FindSecretTrap` Count | `0` |

### Objects, Rooms & Triggers

| Item / Feature | ObjID(s) | Archetype / Room / Link |
|---|---|---|
| Tiara | `#24` | `Tiara` (`75` gold, `100` gems, `175` total) |
| Tiara bedroom | `#210` | `WestWingWest` |
| Four-poster bed | `#861` | — |
| Potted fern stand | `#22`, `#628` | — |
| Hidden lever | `#27` | `Up/Down Switch`; `ControlDevice: #27 -> #209` |
| Sliding wall panel | `#209` | `LockerDoor` |
| Necklace | `#409` | `Necklace` (`45` gold, `75` gems, `120` total) in `EastWingWest` (`#549`), side table `#411`, couch `#706`, coffee table `#707`, chair `#714`, ottoman `#715`, painting `#850` |
| Gem ring | `#408` | `GemRing` (`15` gold, `25` gems, `40` total) |
| Purse | `#376` | `Purse` (`0` gold, `50` gems, `50` total) |
| Gold Nugget | `#907` | In `PhysPlant` (`#407`), beside mushrooms `#905`, Silver Nugget `#906`, gears `#964`, tray/bread/candlesticks `#922`, `#927`–`#929` |

---

## References

1. `miss1.mis` and `dark.gam`.
2. `strings/english/TITLES.STR` and `strings/miss1/english/GOALS.STR`.

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
- [Mission 02: Shipping ... and Receiving](Mission-02-Shipping-and-Receiving)
