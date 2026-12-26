> [Home](Home) · [Missions](Missions#campaign-mission-list) · Masks

# Mission 14: Masks

Manor secrets, exhibition-night high-value treasures, and easter egg books for *Masks*, the fourteenth campaign mission in *Thief II: The Metal Age*.<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Setting** | Lord Gervaisius's Manor (Exhibition Night) |
| **Official Secrets** | `3` |

**Contents:** [Shared manor secret corridors and library secret](#shared-manor-secret-corridors-and-library-secret) · [Lord Gervaisius's 3rd-floor bedroom secrets](#lord-gervaisiuss-3rd-floor-bedroom-secrets) · [High-value exhibition-night treasures](#high-value-exhibition-night-treasures) · [Easter egg books](#easter-egg-books) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Shared manor secret corridors and library secret

*Masks* uses the same manor secret-corridor network documented in [Mission 13: Casing the Joint](Mission-13-Casing-the-Joint):<sup>[&#91;1&#93;](#references)</sup>

- **Three official secret corridors:** 1st-floor elevator-hall corridor, 2nd-floor north service corridor, and 2nd-floor south service corridor, each opened by small arcing wall switches.
- **Additional passages:** Secret stairwell (arcing switch beside the cuckoo clock), garden/chapel wall, Main Stairs panel, and 1st-floor closet passage.
- **Five-book library secret:** Pull the hidden book button on the shelf to open the secret bookshelf door, and read all five library books to dispel the ghost librarian.

---

## Lord Gervaisius's 3rd-floor bedroom secrets

On Exhibition Night, new secret doors open into **Lord Gervaisius's 3rd-floor bedroom**:<sup>[&#91;1&#93;](#references)</sup>

- Trigger the arcing switch on the hallway side or the matching switch inside the bedroom to slide open the secret doors.
- Inside sit three of the mission's top treasures: a **`200g` Purse** in a hope chest, a **`175g` Necklace** beside the bed, and a **`100g` Purse** in the second hope chest.

---

## High-value exhibition-night treasures

| Item | Value | Area | Surroundings & How to Reach |
|---|---:|---|---|
| **Purse** | `200g` (gems) | Lord Gervaisius's bedroom | Inside a hope chest beside the secret door and bed.<sup>[&#91;1&#93;](#references)</sup> |
| **Necklace** | `175g` (`100` gold, `75` gems) | Lord Gervaisius's bedroom | Beside the bed and bedside tables.<sup>[&#91;1&#93;](#references)</sup> |
| **Gemstone** | `175g` (gems) | Back Stairs | Inside a chest near the hard-locked door.<sup>[&#91;1&#93;](#references)</sup> |
| **Serpentile Torc** | `150g` (`100` gold, `50` gems) | Sergeant's Office | Inside the safe near the printed ledger and fireplace.<sup>[&#91;1&#93;](#references)</sup> |
| **Tapestry** | `150g` (goods) | Ballroom Floor | Hanging near the table and painting.<sup>[&#91;1&#93;](#references)</sup> |
| **Gold Coin Stack** | `125g` | Main Stairs secret landing | Inside a chest reached behind the Main Stairs secret panel (arcing switch along the railing).<sup>[&#91;1&#93;](#references)</sup> |
| **Gem Ring** | `100g` | 2nd-floor north secret corridor | Inside a footlocker right inside the secret corridor behind room 60.<sup>[&#91;1&#93;](#references)</sup> |
| **Purse** | `100g` | Lord Gervaisius's bedroom | Inside the second hope chest beside the bed.<sup>[&#91;1&#93;](#references)</sup> |
| **Gold Nuggets (×2)** | `100g` each | 2nd-floor room 49 | Inside hope chests beside the secret doors into the 2nd-floor south service corridor.<sup>[&#91;1&#93;](#references)</sup> |
| **Gold Plate** | `100g` | South loft storage | Inside a footlocker among stacked crates.<sup>[&#91;1&#93;](#references)</sup> |
| **Purse** | `100g` | Guard post | Inside a footlocker near the desk.<sup>[&#91;1&#93;](#references)</sup> |

---

## Easter egg books

- ***"Hunting of the Frumious Bandersnatch by Captain Rufus T. Spaulding"*:** Combines Groucho Marx's character name from *Animal Crackers* / *The Cocoanuts* with Lewis Carroll's *Jabberwocky*.<sup>[&#91;2&#93;](#references)</sup>
- ***"Bawdy Bedtime Limericks for Discerning Adults by Andelwine Meuse"*:** Humorous manor bookshelf read.<sup>[&#91;2&#93;](#references)</sup>

*(Older unreferenced copies of both books also remain in the game's book archive.)*<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Feature | ObjID(s) / Internal Names |
|---|---|
| Mission File | `miss13.mis` (`FindSecretTrap`: `Hid1 #184`, `Hid2 #196`, `Hid8 #991`) |
| Shared corridors & passages | `F1_Hall_Secret` (`Hid8 #991`), `F2_Hall_Secret_N` (`Hid1 #184`), `F2_Hall_Secret_S` (`Hid2 #196`); `Secret_Stairs #283` (`Hid0 #127`, switch `#778`, `CuckooClock #777`), garden/chapel (`Hid3 #370`, switch `#371`), Main Stairs (`Hid7 #198`, switch `#983`), 1st-floor closet (`Hid6 #151`/`#152`, switch `#42`) |
| 5-book library secret | `CamoButton-Book #1339`, `LibSecretDoor #2137` (`Hid9`), `=31:LibBooks`, `LibraryApparition #1013`, `DestroyTrap #934` |
| Lord Gervaisius's bedroom (`#911`) | Hallway switch `#512` → `3x6secret-door #1412`; bedroom switch `#1318` → `#1413`; bed `#1167`; `Purse #749` (`200g`, `VicHopeChest #1073`); `Necklace #1298` (`175g`, tables `#1236`/`#1237`); `Purse #1244` (`100g`, `VicHopeChest #1168`) |
| Other high-value loot | `Gemstone #1499` (`175g`, `Back Stairs #744`, `LC_Chest #1495`, door `#847`); `SerpentileTorc #1324` (`150g`, Sergeant's Office `#918`, `Safe #1323`, `M13b11 #286`, fireplace `#38`); `Tapestry #1321` (`150g`, Ballroom `#867`, table `#1221`, painting `#1555`); `GoldCoinStack #1518` (`125g`, `Pad7 #899`, `LC_Chest #1516`, `Hid7 #198`, switch `#983`); `GemRing #1389` (`100g`, `F2_Hall_Secret_N #809`, `FootLocker #1382`, `F2_Room60 #139`); `GoldNugget #129`/`#270` (`100g` each, `F2_Room49 #840`, `VicHopeChest #1474`/`#263`, doors `#135`/`#134`); `GoldPlate #700` (`100g`, `LoftStorage_S1 #923`, `FootLocker #699`, crates `#368`/`#374`/`#751`); `Purse #272` (`100g`, Guard post `#921`, `FootLocker #271`, desk `#1508`) |
| Easter egg books | Active: `M13B18.STR` (*Frumious Bandersnatch*), `M13B21.STR` (*Bawdy Bedtime Limericks*). Unreferenced duplicates in `books/english/`: `m12b18.str`, `m12b21.str`. |

---

## References

1. `miss13.mis` and `dark.gam`.
2. `books/english/M13B18.STR` and `M13B21.STR` (plus unreferenced `m12b18.str` and `m12b21.str`).

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
- [Mission 13: Casing the Joint](Mission-13-Casing-the-Joint)
