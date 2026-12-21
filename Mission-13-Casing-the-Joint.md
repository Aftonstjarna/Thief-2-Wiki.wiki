> [Home](Home) · [Missions](Missions#campaign-mission-list) · Casing the Joint

# Mission 13: Casing the Joint

Verified hidden service corridors, 5-book library secret, and high-value treasures for *Casing the Joint* (`miss12.mis`), the thirteenth campaign mission in *Thief II: The Metal Age*.

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Mission File** | `miss12.mis` |
| **Setting** | Lord Gervaisius's Manor (Pre-Exhibition) |
| **Official Secrets** | `3` (`FindSecretTrap` `Hid1 #184`, `Hid2 #196`, `Hid8 #991`) |
| **Verified Against** | `miss12.mis`, `dark.gam` |

**Contents:** [Hidden service corridors (official secrets)](#hidden-service-corridors-official-secrets) · [Five-book library secret and ghost librarian](#five-book-library-secret-and-ghost-librarian) · [Additional manor secret passages](#additional-manor-secret-passages) · [High-value treasures](#high-value-treasures) · [See also](#see-also)

---

## Hidden service corridors (official secrets)

Three hidden service corridors run behind the manor's walls and open from either side via small arcing wall switches (`SmallArcingUnlabelled`):

| Secret | `FindSecretTrap` | Connects Rooms | Switch ObjID(s) |
|---|---|---|---|
| **1st-floor service corridor** | `Hid8` (`#991`) | `F1_Hall_Elevator` (`#786`), `F1_Room17` (`#873`), `F1_Room19` (`#874`), `F1_Room20` (`#875`), and `Back_Stairs` (`#744`). | `#980`, `#1033`, `#1035`, `#1037` |
| **2nd-floor north service corridor** | `Hid1` (`#184`) | `F2_Hall_NE` (`#798`), `F2_Room60` (`#842`), `F2_Room61` (`#843`), `F2_Room62` (`#851`), and `Back_Stairs_F2` (`#925`). | `#40`, `#206`, `#216`, `#389` |
| **2nd-floor south service corridor** | `Hid2` (`#196`) | `Library_F1` (`#928`), `F2_Room40` (`#167`), `F2_Room47` (`#168`), and `F2_Room49` (`#840`). | `#194`, `#197`, `#200`, `#202` |

---

## Five-book library secret and ghost librarian

The manor library spans two floors and hides **`LibSecretRoom #865`** along with **`LibraryApparition #1013`**, controlled by the `LibBooks` bitmask quest variable:

1. Pull **`CamoButton-Book #351`** on the 1st-floor library shelf (`Library_F1 #928`). This opens **`LibSecretDoor #329` (`Hid9`)** and sets bit `1` of `LibBooks` (`RelayTrap #1148` → `#836`).
2. Read the four remaining **`PurpleBook`s** in the library: `#362` (`!2:LibBooks`), `#364` (`!4:LibBooks`), `#365` (`!8:LibBooks`), and `#367` (`!16:LibBooks`).
3. Once all five bits are set (`=31:LibBooks`), `QuestVarTrigger #189` fires `DestroyTrap #228` to dispel `LibraryApparition #1013` and activates `CreateTrap #161`/`#935`.

---

## Additional manor secret passages

| Passage | Door ObjID | Surroundings & How to Reach |
|---|---|---|
| **Secret stairwell (`Secret_Stairs #283`)** | `Hid0` (`#127`) | In `F2_Hall_Library` (`#807`), trigger arcing switch **`#778`** right beside **`CuckooClock #777`**. |
| **Garden / chapel wall** | `Hid3` (`#370`) | Trigger arcing switch **`#371`** along the vine-covered garden wall (`Garden #837`). |
| **Main Stairs panel** | `Hid7` (`#198`) | Trigger arcing switch **`#983`** along the Main Stairs railing (`#421`) leading to `Pad7` (`#899`). |
| **1st-floor closet passage** | `Hid6` (`#151`, `#152`) | Trigger arcing switch **`#42`** connecting `F1_Room4` (`#871`), `F1_Hall_ClosetSecret` (`#792`), and `F1_Room6` (`#872`). |

---

## High-value treasures

| Item | Value | Room / Area | Surroundings & How to Reach |
|---|---:|---|---|
| **Gold Plate (`#480`)** | `150g` | North loft storage (`LoftStorage_N1 #803`) | Inside **`FootLocker #467`** beside stacked crates (`#382`, `#442`–`#445`). |
| **Gold Goblet (`#484`)** | `100g` | North loft storage (`LoftStorage_N1 #803`) | Inside **`FootLocker #483`** directly next to `#467`. |
| **Guard purses (×9)** | `100g` each | Grounds, foyer, halls, ballroom balconies | Carried by patrolling `BramGuard`s (`#142`, `#392` Porter, `#976`, `#1004`, `#1085`, `#1119`, `#1150`, `#1151`, `#133`). |

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
- [Mission 14: Masks](Mission-14-Masks)
