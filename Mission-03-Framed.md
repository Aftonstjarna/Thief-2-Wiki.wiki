> [Home](Home) · [Missions](Missions#campaign-mission-list) · Framed

# Mission 03: Framed

Easter eggs, haunted cellblock details, joke notes, unused wanted poster text, and secret areas for *Framed*, the third campaign mission in *Thief II: The Metal Age*.<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Setting** | Shoalsgate City Watch Station |
| **Official Secrets** | `2` |

**Contents:** [Dancing Zombies easter egg](#dancing-zombies-easter-egg) · [Haunted basement cellblock](#haunted-basement-cellblock) · [In-game joke notes and references](#in-game-joke-notes-and-references) · [Unused wanted poster strings](#unused-wanted-poster-strings) · [Hidden treasures and secret areas](#hidden-treasures-and-secret-areas) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Dancing Zombies easter egg

Two zombies are placed out of bounds behind the spiked iron fence to the left of the mission start, beside a streetlamp and a winter tree.<sup>[&#91;1&#93;](#references)</sup>

- Both zombies carry a custom dancing actor tag that overrides their normal shambling motion, causing them to loop a dancing animation in the unmapped alley.
- To see them without cheats, toss a **Scouting Orb** over the spiked iron fence to the left right at mission start and look down the alley.

---

## Haunted basement cellblock

The basement prison wing holds seven ghostly apparitions configured as neutral, non-hostile phantoms that cannot be harmed by fire or weapons.<sup>[&#91;1&#93;](#references)</sup>

- The **Hammer Haunt** in the cellblock is built on the phantom template rather than the hostile combat Haunt template, so it is intentionally non-hostile and never attacks Garrett.<sup>[&#91;1&#93;](#references)</sup>
- Three of the prisoner phantoms take part in scripted cellblock conversations.

---

## In-game joke notes and references

| Item / Reference | Location / Details |
|---|---|
| **`!!!KICK ME!!!` note** | Crumpled paper on the floor in the 1st-floor Main Office.<sup>[&#91;2&#93;](#references)</sup> |
| **Coroner's Report** | Basement Morgue report listing a sewage-tunnel body's Cause of Death as *"Pagan worship"*.<sup>[&#91;2&#93;](#references)</sup> |
| **Dumbwaiter memo** | Sheriff Truart's hallway notice near the front desk warning officers: *"The Dumbwaiter in the Mess Hall is not a toy. Please refrain from using it for rides."*<sup>[&#91;2&#93;](#references)</sup> |
| **Internal map names** | Holding-cell corridor is internally named `GreenMile`. Four Watch guards are named **Ethelbert**, **Egbert**, **Albert**, and **Philbert**.<sup>[&#91;1&#93;](#references)</sup> |
| **Lord Mani Rammstein** | Secure Records blackmail dossier naming a wealthy importer after the band Rammstein.<sup>[&#91;2&#93;](#references)</sup> |

---

## Unused wanted poster strings

Six placeholder and joke wanted-poster texts are included in the game files, though none of them appear on any readable object in the mission:<sup>[&#91;3&#93;](#references)</sup>

| Poster | Text |
|---|---|
| Poster 1 | *"Wanted / the one-eyed thief"* |
| Poster 2 | *"The annual Policeman's Ball will be held at Captain Pearsal's Mansion in Dayport. Open bar and all you can eat buffet provided by our friends at the Crippled Burick. Live music by The Taffer Boys who will perform all your steam punk favorites. All are welcome to attend. - Sheriff Truart"* |
| Poster 3 | *"Remember always be nice to your game testers"* |
| Poster 4 | *"These will all be wanted posters once we get the art for it so hang tight."* |
| Poster 5 | *"Who are you? What do you want? Why are you here? Where are you going?"* (*Babylon 5* reference) |
| Poster 6 | *"Hey Garrett... DUCK!!!"* |

---

## Hidden treasures and secret areas

Unlike *Shipping ... and Receiving*, the vault keypad has **no hidden easter-egg codes** — **`4026`** (the legitimate vault maintenance code found in the station notes) is the only keypad trigger in the mission.<sup>[&#91;1&#93;](#references)</sup><sup>[&#91;2&#93;](#references)</sup>

### Secret doors and passages

| Area | Surroundings & How to Reach | Contents / Destination |
|---|---|---|
| **Front Desk (1st floor)** | Behind the Front Desk, press the hidden button right beside the *Alarm Enable* and *Main Gate* plaques. | Four **Gold Coin Stacks**. |
| **Armory (1st floor)** | Press the hidden button to open the stone secret door. | Invisibility Potion, Flashbomb, two Healing Potions, Water Crystal. |
| **Warden Affairs Division → Evidence Room** *(official secret)* | In the 2nd-floor Warden Affairs Division, trigger the hidden book button or wall switch to open the secret banner. Climb the vertical ladder up the flue and flip the upper switch. | Secret access straight into the 3rd-floor Evidence Room. |
| **Truart's Office fireplace & clockworks flue** *(official secret)* | Pull the torch lever (or upper switch) near Truart's fireplace. | Hidden clockworks passage behind the clock face. |
| **Records Hall** | Flip the wall switch near the hidden book button to open the bookshelf door. | Hidden Records Hall shortcut. |
| **Main Office (1st floor)** | Pull the torch lever near the Locker Room sign for one wall passage; flip the flat switch beside the ladder for the other. | Hidden Main Office wall passages. |
| **Basement tunnels** | Pull the torch lever near the barred door for one stone passage, and the torch lever near the control panel for the other. | Hidden basement stone passages. |

### High-value treasures (`≥100g`)

| Item | Value | Room / Area | Surroundings & How to Reach |
|---|---:|---|---|
| **Tiara** | `125g` (`75` gold, `50` gems) | 3rd-floor Vault / Crime Scene | Inside the Evidence Vault (disable sentries with maintenance code `4026`), beside statues and Copper Coin Stacks. |
| **Gem Rings (×2)** | `100g` each | 3rd-floor Vault / Crime Scene | Inside the same vault beside Silver Coin Stacks and the cannon turret. |
| **Purse** | `100g` | Basement Morgue | Carried by the posed corpse lying beside the *"Pagan worship"* coroner's report. |
| **Gold Ring** | `100g` | 2nd-floor Robbery Office | On/beside the Victorian desk, lamp, and gold desk accessories. |
| **Gold Vase** | `100g` | 2nd-floor Waiting Room | On the table between the Victorian couches. |
| **Indigo Vase** | `100g` | 3rd-floor Truart's Office | Beside the decorative plate and plain vase near the fireplace secret. |

---

## Technical Data

### Mission Metadata & Easter Eggs

- Mission file: `miss4.mis` (`miss3` unused). Official secrets: `FindSecretTrap #2044`, `#2045`.
- Vault keypad trigger: `#1065` (`"4026:door_combo"`, maintenance code from `M04B10.STR`).
- Dancing Zombies: behind `10'ironFence` (`#995`, `#1882`, `#1883`) left of `StartingPoint #720`, beside streetlamp `#1697` and winter tree `#1059`. `FemZombie #1693` and `FreshZombie #1743` carry `P$MotActorT = "DancerOne"` (`Motion -> ActorTagList`) and share `L$AICurrent` to patrol point `#952` (`zompt`).
- Joke notes & DromEd names: `!!!KICK ME!!!` (`#423`, `M04B18.STR`), morgue report (`#2060`, `M04B06.STR`), dumbwaiter memo (`#869`, `M04B03.STR`), *Lord Mani Rammstein* (`M04B21.STR`), room `GreenMile` (`#1867`), guards `Ethelbert` (`#764` / `#2049` `DrkEthelbert`), `Egbert` (`#785`), `Albert` (`#787`), `Philbert` (`#806`).
- Unused wanted poster files (`books/english/`): `M04wp01.str`, `M04wp02.str`, `M04wp03.str`, `M04wp04.str`, `M04wp05.str`, `M04WP06.STR` (Posters 1–6 above).

### Basement Cellblock Phantoms

Around ambient markers `#1828`–`#1830` (`amb prison*`), on `MalePaganPhantom` (`-2251`) → `Phantom` (`-2250`) in `dark.gam`. Inherited defaults: `AI_Team = 1` (`Neutral`), `AI_NonHostility = 6` (`Always`), `NonPhysCreature = 1`, `RenderType = 2` (`Unlit`), `FireProof`, `WeaponProof` (vs. combat `Haunt` `-1320`).

| ObjID | Model | Metaprops / Notes |
|---:|---|---|
| `#168` | `paganm01` | Inherits `MalePaganPhantom` defaults (`RenderAlpha = 1.0`, `RenderType = 0`). |
| `#251` | `ThiefM02` | `M-NoBabble`, voice `vthief2`; conversation `#932` (`ThiefPris`). |
| `#254` | `ThiefW01` | Inherits `MalePaganPhantom` defaults. |
| `#281` | `PrisW01` | `M-NoBabble`; conversation `#1136` (`LadyPris`). |
| `#285` | `PrisM03` | Inherits `MalePaganPhantom` defaults. |
| `#286` | `PrisM01` | `M-NoBabble`; conversation `#1264` (`GuyPris`). |
| `#908` | `haunt01` | Hammer Haunt phantom; `SpchVoice = "vhaunt"`, `Class Tags = "CreatureType Haunt"`, `RenderAlpha = 0.05`. |

### Secret Doors & Loot ObjIDs

| Feature | ObjID(s) |
|---|---|
| Front Desk | Panel `#1537`, `Button #1104`, plaques `M04sgn26.str` / `M04sgn27.str`, Gold Coin Stacks `#135`, `#1080`, `#1117`, `#1123` |
| Armory | Door `#1165`, `ElevatorButton #633`, Invisibility Potion `#1386`, Flashbomb `#390`, Healing Potions `#1304`/`#1306`, Water Crystal `#596` |
| WAD → Evidence Room | `FindSecretTrap #2045`, `CamoButton-Book #1863`, switch `#195`, `Inverter #140`, `secretbanner #74`, ladder `#1299`, `Up/Down Switch #1577`, door `#670` |
| Truart's fireplace & flue | `FindSecretTrap #2044`, panels `#415`/`#1121`/`#1594`, `TorchLever #1511`/`#1579`, `Up/Down Switch #1595`, fireplace `#740`/`#1522`, `SL26`, `ClockWorks #877`, clock face `#860` |
| Records Hall (`RH10`) | `LibSecretDoor #597`, `Up/Down Switch #599`, `CamoButton-Book #937` |
| Main Office | Doors `#222`/`#1759`, `TorchLever #226` (`M04sgn01.str`), `Flat Switch #1858`, ladder `#232` |
| Basement (`Tunnel1`, `Tunnel2`) | Doors `#343`/`#207`, `TorchLever #27` (paired with `#1758` via `FrobProxy`), barred door `#1009`, `TorchLever #205`, `ControlPanel #153` |
| High-value loot | `Tiara #224` (`125g`, room `#993`, statues `#854`/`#855`, Copper stacks `#960`/`#961`); `GemRing #603`/`#613` (`100g`, Silver stacks `#953`/`#987`, `CannonTurret #1622`); `Purse #77` (`100g`, room `#1550`, corpse `#376`, `#2060`/`M04B06.STR`); `GoldRing #2012` (`100g`, room `#1926`, desk `#1255`, lamp `#1193`); `GoldVase #2008` (`100g`, room `#1924`, table `#916`, couches `#914`/`#1380`); `IndigoVase #1557` (`100g`, room `#1593`, plate `#1938`, vase `#1555`, `#1594`) |

---

## References

1. `miss4.mis` and `dark.gam`.
2. `books/english/M04B03.STR`, `M04B06.STR`, `M04B10.STR`, `M04B18.STR`, and `M04B21.STR`.
3. `books/english/M04wp01.str`–`M04WP06.STR` (unassigned in `miss4.mis`).

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
