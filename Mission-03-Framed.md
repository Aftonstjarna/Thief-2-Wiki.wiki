> [Home](Home) · [Missions](Missions#campaign-mission-list) · Framed

# Mission 03: Framed

Verified easter eggs, joke notes, unused text strings, and secret notes for *Framed* (`miss4.mis`, since `miss3` is unused), the third campaign mission in *Thief II: The Metal Age*.

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Mission File** | `miss4.mis` |
| **Setting** | Shoalsgate City Watch Station |
| **Official Secrets** | `2` (`FindSecretTrap #2044`, `#2045`) |
| **Verified Against** | `miss4.mis`, `dark.gam`, `books/english/M04*.STR` |

**Contents:** [Dancing Zombies easter egg](#dancing-zombies-easter-egg) · [Haunted basement cellblock](#haunted-basement-cellblock) · [In-game joke notes and references](#in-game-joke-notes-and-references) · [Unused wanted poster strings](#unused-wanted-poster-strings) · [Hidden treasures and secret areas](#hidden-treasures-and-secret-areas) · [See also](#see-also)

---

## Dancing Zombies easter egg

Two zombies are placed out of bounds behind the spiked `10'ironFence` (`#995`, `#1882`, `#1883`) to the left of the mission start (`StartingPoint #720`), beside a streetlamp (`#1697`) and a winter tree (`#1059`):

- **`#1693` (`FemZombie`)** and **`#1743` (`FreshZombie`)** both carry `P$MotActorT = "DancerOne"` (`Motion -> ActorTagList`) and share a single patrol link (`L$AICurrent`) to patrol point **`#952` (`zompt`)**.
- That actor tag overrides their normal shambling animation, causing both zombies to loop a dancing motion in the unmapped alley.
- To see them without cheats, toss a **Scouting Orb** over the spiked iron fence to the left right at mission start and look down the alley.

---

## Haunted basement cellblock

The basement prison wing (around ambient markers `#1828`–`#1830`, `amb prison*`) holds seven ghostly apparitions placed on the `MalePaganPhantom` (`-2251`) → `Phantom` (`-2250`) archetype chain in `dark.gam`:

- Every phantom inherits `AI_Team = 1` (`Neutral`), `AI_NonHostility = 6` (`Always`), `NonPhysCreature = 1`, `RenderType = 2` (`Unlit`), plus the `FireProof` and `WeaponProof` metaprops.
- **Hammer Haunt (`#908`)** overrides `ModelName = "haunt01"`, `SpchVoice = "vhaunt"`, `Class Tags = "CreatureType Haunt"`, and `RenderAlpha = 0.05`. Because it inherits from `Phantom` instead of the combat `Haunt` (`-1320`) archetype, it is intentionally non-hostile and never attacks Garrett.

| ObjID | Model | Metaprops / Notes |
|---:|---|---|
| `#168` | `paganm01` | Inherits `MalePaganPhantom` defaults (`RenderAlpha = 1.0`, `RenderType = 0`). |
| `#251` | `ThiefM02` | `M-NoBabble`, voice `vthief2`; linked to conversation `#932` (`ThiefPris`). |
| `#254` | `ThiefW01` | Inherits `MalePaganPhantom` defaults. |
| `#281` | `PrisW01` | `M-NoBabble`; linked to conversation `#1136` (`LadyPris`). |
| `#285` | `PrisM03` | Inherits `MalePaganPhantom` defaults. |
| `#286` | `PrisM01` | `M-NoBabble`; linked to conversation `#1264` (`GuyPris`). |
| `#908` | `haunt01` | Hammer Haunt phantom; voice `vhaunt`, `Class Tags = "CreatureType Haunt"`, `RenderAlpha = 0.05`. |

---

## In-game joke notes and references

| Item / Reference | ObjID / File | Location / Details |
|---|---|---|
| **`!!!KICK ME!!!` note** | `#423` (`M04B18.STR`) | Crumpled paper on the floor in the 1st-floor Main Office. |
| **Coroner's Report** | `#2060` (`M04B06.STR`) | Basement Morgue report listing a sewage-tunnel body's Cause of Death as *"Pagan worship"*. |
| **Dumbwaiter memo** | `#869` (`M04B03.STR`) | Sheriff Truart's hallway notice near the front desk warning officers: *"The Dumbwaiter in the Mess Hall is not a toy. Please refrain from using it for rides."* |
| **Internal DromEd names** | `miss4.mis` | Holding-cell corridor room `#1867` is named `GreenMile`. Four Watch guards are named `Ethelbert` (`#764` / `#2049` `DrkEthelbert`), `Egbert` (`#785`), `Albert` (`#787`), and `Philbert` (`#806`). |
| **Lord Mani Rammstein** | `M04B21.STR` | Secure Records blackmail dossier naming a wealthy importer after the band Rammstein. |

---

## Unused wanted poster strings

Six placeholder and joke string files (`books/english/M04wp01.str`–`M04WP06.STR`) are included in the game files, though none of them are assigned to any `P$Book` object in `miss4.mis`:

| File | Text |
|---|---|
| `M04wp01.str` | *"Wanted / the one-eyed thief"* |
| `M04wp02.str` | *"The annual Policeman's Ball will be held at Captain Pearsal's Mansion in Dayport. Open bar and all you can eat buffet provided by our friends at the Crippled Burick. Live music by The Taffer Boys who will perform all your steam punk favorites. All are welcome to attend. - Sheriff Truart"* |
| `M04wp03.str` | *"Remember always be nice to your game testers"* |
| `M04wp04.str` | *"These will all be wanted posters once we get the art for it so hang tight."* |
| `M04wp05.str` | *"Who are you? What do you want? Why are you here? Where are you going?"* (*Babylon 5* reference) |
| `M04WP06.STR` | *"Hey Garrett... DUCK!!!"* |

---

## Hidden treasures and secret areas

Unlike *Shipping ... and Receiving*, the vault keypad in `miss4.mis` has **no hidden easter-egg codes** — `#1065` (`"4026:door_combo"`) is the only `QuestVarTrigger` in the mission (the legitimate vault maintenance code from `M04B10.STR`).

### Secret doors and passages

| Area | ObjID(s) | Surroundings & How to Reach | Contents / Destination |
|---|---|---|---|
| **Front Desk (1st floor)** | Panel `#1537` | Behind the Front Desk, press hidden **`Button #1104`** right beside the *Alarm Enable* (`M04sgn26.str`) and *Main Gate* (`M04sgn27.str`) plaques. | Four **Gold Coin Stacks** (`#135`, `#1080`, `#1117`, `#1123`). |
| **Armory (1st floor)** | Door `#1165` | Press hidden **`ElevatorButton #633`** to open stone secret door `#1165`. | Invisibility Potion (`#1386`), Flashbomb (`#390`), two Healing Potions (`#1304`, `#1306`), Water Crystal (`#596`). |
| **Warden Affairs Division → Evidence Room** | `FindSecretTrap #2045`, `secretbanner #74`, door `#670` | In the 2nd-floor Warden Affairs Division (`WAD`), trigger **`CamoButton-Book #1863`** / switch `#195` (through `Inverter #140`) to open `secretbanner #74`. Climb vertical ladder `#1299` up the flue and flip **`Up/Down Switch #1577`** to open `#670`. | Secret access straight into the 3rd-floor Evidence Room. |
| **Truart's Office fireplace & clockworks flue** | `FindSecretTrap #2044`, panels `#415`, `#1121`, `#1594` | Pull **`TorchLever #1511`** or **`#1579`** (and **`Up/Down Switch #1595`**) near Truart's fireplace (`#740`, `#1522`). | Hidden clockworks passage (`SL26`, beside `#877` ClockWorks and clock face `#860`). |
| **Records Hall (`RH10`)** | `LibSecretDoor #597` | Flip **`Up/Down Switch #599`** near `CamoButton-Book #937` to open the bookshelf door. | Hidden Records Hall shortcut. |
| **Main Office (1st floor)** | Doors `#222`, `#1759` | Pull **`TorchLever #226`** near the Locker Room sign (`M04sgn01.str`) for `#222`; flip **`Flat Switch #1858`** beside ladder `#232` for `#1759`. | Hidden Main Office wall passages. |
| **Basement tunnels (`Tunnel1`, `Tunnel2`)** | Doors `#343`, `#207` | Pull **`TorchLever #27`** (paired with **`#1758`** via `FrobProxy`) near the barred door (`#1009`) for `#343`, and **`TorchLever #205`** near `ControlPanel #153` for `#207`. | Hidden basement stone passages. |

### High-value treasures (`≥100g`)

| Item | Value | Room / Area | Surroundings & How to Reach |
|---|---:|---|---|
| **Tiara (`#224`)** | `125g` (`75` gold, `50` gems) | 3rd-floor Vault / Crime Scene (`#993`) | Inside the Evidence Vault (disable sentries with maintenance code `4026`), beside statues (`#854`, `#855`) and Copper Coin Stacks (`#960`, `#961`). |
| **Gem Rings (`#603`, `#613`)** | `100g` each | 3rd-floor Vault / Crime Scene (`#993`) | Inside the same vault beside Silver Coin Stacks (`#953`, `#987`) and the `CannonTurret #1622`. |
| **Purse (`#77`)** | `100g` | Basement Morgue (`#1550`) | Carried by posed corpse `#376` lying beside the *"Pagan worship"* coroner's report (`#2060`, `M04B06.STR`). |
| **Gold Ring (`#2012`)** | `100g` | 2nd-floor Robbery Office (`#1926`) | On/beside Victorian desk `#1255`, lamp `#1193`, and gold desk accessories. |
| **Gold Vase (`#2008`)** | `100g` | 2nd-floor Waiting Room (`#1924`) | On table `#916` between the Victorian couches (`#914`, `#1380`). |
| **Indigo Vase (`#1557`)** | `100g` | 3rd-floor Truart's Office (`#1593`) | Beside decorative plate `#1938` and plain vase `#1555` near the fireplace secret (`#1594`). |

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
