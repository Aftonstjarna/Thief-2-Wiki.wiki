> [Home](Home) · [Missions](Missions#campaign-mission-list) · Framed

# Mission 03: Framed

Verified easter eggs, joke notes, unused text strings, and secret notes for *Framed* (`miss4.mis`, since `miss3` is unused), the third campaign mission in *Thief II: The Metal Age*.

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Mission File** | `miss4.mis` |
| **Setting** | Shoalsgate City Watch Station |
| **Verified Against** | `miss4.mis`, `dark.gam`, `books/english/M04*.STR` |

**Contents:** [Dancing Zombies easter egg](#dancing-zombies-easter-egg) · [In-game joke notes and references](#in-game-joke-notes-and-references) · [Unused wanted poster strings](#unused-wanted-poster-strings) · [Secrets and keypad note](#secrets-and-keypad-note) · [See also](#see-also)

---

## Dancing Zombies easter egg

Two zombies are placed out of bounds behind the spiked `10'ironFence` (`#995`, `#1882`, `#1883`) to the left of the mission start (`StartingPoint #720`), beside a streetlamp (`#1697`) and a winter tree (`#1059`):

- **`#1693` (`FemZombie`)** and **`#1743` (`FreshZombie`)** both carry `P$MotActorT = "DancerOne"` (`Motion -> ActorTagList`) and share a single patrol link (`L$AICurrent`) to patrol point **`#952` (`zompt`)**.
- That actor tag overrides their normal shambling animation, causing both zombies to loop a dancing motion in the unmapped alley.
- To see them without cheats, toss a **Scouting Orb** over the spiked iron fence to the left right at mission start and look down the alley.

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

## Secrets and keypad note

- **No hidden keypad codes:** Unlike *Shipping ... and Receiving*, the vault keypad in `miss4.mis` has only one `QuestVarTrigger`: `#1065` (`"4026:door_combo"`), the legitimate vault maintenance code from `M04B10.STR`.
- **Official secret triggers:** `miss4.mis` contains **2** `FindSecretTrap` objects:
  - `#2044` — linked from torch levers `#1511` and `#1579` (with `#1511` also opening secret wall `#415`).
  - `#2045` — linked from inverter `#140` (which opens `secretbanner #74`) and switch `#1577` (which opens secret door `#670`).
- Additional hidden switches and secret doors exist without `FindSecretTrap` triggers, such as `LibSecretDoor #597` operated by switch `#599`.

---

## See also

- [Home](Home)
- [Mission Index](Missions)
