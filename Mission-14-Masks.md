> [Home](Home) · [Missions](Missions#campaign-mission-list) · Masks

# Mission 14: Masks

Verified manor secrets, exhibition-night high-value treasures, and easter egg books for *Masks* (`miss13.mis`), the fourteenth campaign mission in *Thief II: The Metal Age*.

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Mission File** | `miss13.mis` |
| **Setting** | Lord Gervaisius's Manor (Exhibition Night) |
| **Official Secrets** | `3` (`FindSecretTrap` `Hid1 #184`, `Hid2 #196`, `Hid8 #991`) |
| **Verified Against** | `miss13.mis`, `dark.gam`, `books/english/M13B*.STR` |

**Contents:** [Shared manor secret corridors and library secret](#shared-manor-secret-corridors-and-library-secret) · [Lord Gervaisius's 3rd-floor bedroom secrets](#lord-gervaisiuss-3rd-floor-bedroom-secrets) · [High-value exhibition-night treasures](#high-value-exhibition-night-treasures) · [Easter egg books](#easter-egg-books) · [See also](#see-also)

---

## Shared manor secret corridors and library secret

*Masks* uses the same manor secret-corridor network documented in [Mission 13: Casing the Joint](Mission-13-Casing-the-Joint):

- **Three official `FindSecretTrap` corridors:** `F1_Hall_Secret` (`Hid8 #991`), `F2_Hall_Secret_N` (`Hid1 #184`), and `F2_Hall_Secret_S` (`Hid2 #196`), each opened by small arcing wall switches (`SmallArcingUnlabelled`).
- **Additional passages:** `Secret_Stairs #283` (`Hid0 #127`, switch `#778` beside `CuckooClock #777`), garden/chapel wall (`Hid3 #370`, switch `#371`), Main Stairs panel (`Hid7 #198`, switch `#983`), and 1st-floor closet passage (`Hid6 #151`/`#152`, switch `#42`).
- **Five-book library secret:** Pull **`CamoButton-Book #1339`** to open `LibSecretDoor #2137` (`Hid9`), and read all five `LibBooks` entries (`=31:LibBooks`) to dispel `LibraryApparition #1013` (`DestroyTrap #934`).

---

## Lord Gervaisius's 3rd-floor bedroom secrets

On Exhibition Night, new secret doors open into **Lord Gervaisius's 3rd-floor bedroom (`#911`)**:

- Trigger arcing switch **`#512`** on the hallway side to open `3x6secret-door #1412`, or switch **`#1318`** inside the bedroom to open `#1413`.
- Inside sit three of the mission's top treasures: **`200g` Purse (`#749`)** in `VicHopeChest #1073`, **`175g` Necklace (`#1298`)** beside the bed (`#1167`), and **`100g` Purse (`#1244`)** in `VicHopeChest #1168`.

---

## High-value exhibition-night treasures

| Item | Value | Room / Area | Surroundings & How to Reach |
|---|---:|---|---|
| **Purse (`#749`)** | `200g` (gems) | Lord Gervaisius's bedroom (`#911`) | Inside **`VicHopeChest #1073`** beside secret door `#1413` and bed `#1167`. |
| **Necklace (`#1298`)** | `175g` (`100` gold, `75` gems) | Lord Gervaisius's bedroom (`#911`) | Beside bed `#1167` and bedside tables (`#1236`, `#1237`). |
| **Gemstone (`#1499`)** | `175g` (gems) | Back Stairs (`#744`) | Inside **`LC_Chest #1495`** near hard-locked door `#847`. |
| **SerpentileTorc (`#1324`)** | `150g` (`100` gold, `50` gems) | Sergeant's Office (`#918`) | Inside **`Safe #1323`** near printed ledger `M13b11` (`#286`) and fireplace `#38`. |
| **Tapestry (`#1321`)** | `150g` (goods) | Ballroom Floor (`#867`) | Hanging near table `#1221` and painting `#1555`. |
| **Gold Coin Stack (`#1518`)** | `125g` | Main Stairs secret pad (`Pad7 #899`) | Inside **`LC_Chest #1516`**, reached behind secret panel `Hid7 #198` (arcing switch `#983`). |
| **Gem Ring (`#1389`)** | `100g` | `F2_Hall_Secret_N` (`#809`, `Hid1`) | Inside **`FootLocker #1382`** right inside the secret corridor behind `F2_Room60` (`#139`). |
| **Purse (`#1244`)** | `100g` | Lord Gervaisius's bedroom (`#911`) | Inside **`VicHopeChest #1168`** beside bed `#1167`. |
| **Gold Nuggets (`#129`, `#270`)** | `100g` each | `F2_Room49` (`#840`) | Inside `VicHopeChest`s **`#1474`** and **`#263`**, beside secret doors `#135`/`#134` into `F2_Hall_Secret_S`. |
| **Gold Plate (`#700`)** | `100g` | South loft storage (`LoftStorage_S1 #923`) | Inside **`FootLocker #699`** among stacked crates (`#368`, `#374`, `#751`). |
| **Purse (`#272`)** | `100g` | Guard post (`#921`) | Inside **`FootLocker #271`** near desk `#1508`. |

---

## Easter egg books

- **`M13B18.STR` (*"Hunting of the Frumious Bandersnatch by Captain Rufus T. Spaulding"*):** Combines Groucho Marx's character name from *Animal Crackers* / *The Cocoanuts* with Lewis Carroll's *Jabberwocky*.
- **`M13B21.STR` (*"Bawdy Bedtime Limericks for Discerning Adults by Andelwine Meuse"*):** Humorous manor bookshelf read.

*(Older unreferenced copies under `m12b18.str` and `m12b21.str` also sit in `books/english/`.)*

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
- [Mission 13: Casing the Joint](Mission-13-Casing-the-Joint)
