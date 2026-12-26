> [Home](Home) · [Missions](Missions#campaign-mission-list) · Casing the Joint

# Mission 13: Casing the Joint

Hidden service corridors, the 5-book library secret, and high-value treasures for *Casing the Joint*, the thirteenth campaign mission in *Thief II: The Metal Age*.<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Campaign Missions](Missions#campaign-mission-list) |
| **Setting** | Lord Gervaisius's Manor (Pre-Exhibition) |
| **Official Secrets** | `3` |

**Contents:** [Hidden service corridors (official secrets)](#hidden-service-corridors-official-secrets) · [Five-book library secret and ghost librarian](#five-book-library-secret-and-ghost-librarian) · [Additional manor secret passages](#additional-manor-secret-passages) · [High-value treasures](#high-value-treasures) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Hidden service corridors (official secrets)

Three hidden service corridors run behind the manor's walls and open from either side via small arcing wall switches:<sup>[&#91;1&#93;](#references)</sup>

| Secret Corridor | Connects | Switch Locations |
|---|---|---|
| **1st-floor service corridor** | Elevator hall, rooms 17, 19, and 20, and the back stairs. | Four arcing wall switches along the connected rooms and halls. |
| **2nd-floor north service corridor** | Northeast hall, rooms 60, 61, and 62, and the 2nd-floor back stairs. | Four arcing wall switches along the connected rooms and halls. |
| **2nd-floor south service corridor** | 1st-floor library and 2nd-floor rooms 40, 47, and 49. | Four arcing wall switches along the connected rooms and halls. |

---

## Five-book library secret and ghost librarian

The manor library spans two floors and hides a secret room guarded by a **ghost librarian**:<sup>[&#91;1&#93;](#references)</sup>

1. Pull the hidden **book button** on the 1st-floor library shelf. This opens the secret bookshelf door and checks off the first of five books.
2. Read the four remaining **purple books** scattered in the library.
3. Once all five have been activated, the ghost librarian is dispelled and the secret library reward triggers.

---

## Additional manor secret passages

| Passage | Surroundings & How to Reach |
|---|---|
| **Secret stairwell** | In the 2nd-floor library hall, trigger the arcing switch right beside the **cuckoo clock**.<sup>[&#91;1&#93;](#references)</sup> |
| **Garden / chapel wall** | Trigger the arcing switch along the vine-covered garden wall.<sup>[&#91;1&#93;](#references)</sup> |
| **Main Stairs panel** | Trigger the arcing switch along the Main Stairs railing leading to the hidden landing.<sup>[&#91;1&#93;](#references)</sup> |
| **1st-floor closet passage** | Trigger the arcing switch connecting 1st-floor rooms 4 and 6 through a hidden closet corridor.<sup>[&#91;1&#93;](#references)</sup> |

---

## High-value treasures

| Item | Value | Area | Surroundings & How to Reach |
|---|---:|---|---|
| **Gold Plate** | `150g` | North loft storage | Inside a footlocker beside stacked crates.<sup>[&#91;1&#93;](#references)</sup> |
| **Gold Goblet** | `100g` | North loft storage | Inside the footlocker directly next to the Gold Plate footlocker.<sup>[&#91;1&#93;](#references)</sup> |
| **Guard purses (×9)** | `100g` each | Grounds, foyer, halls, ballroom balconies | Carried by patrolling guards (including the Porter).<sup>[&#91;1&#93;](#references)</sup> |

---

## Technical Data

| Feature | ObjID(s) / Internal Names |
|---|---|
| Mission File | `miss12.mis` (`FindSecretTrap`: `Hid1 #184`, `Hid2 #196`, `Hid8 #991`) |
| 1st-floor service corridor | `Hid8` (`#991`); connects `F1_Hall_Elevator` (`#786`), `F1_Room17` (`#873`), `F1_Room19` (`#874`), `F1_Room20` (`#875`), `Back_Stairs` (`#744`); `SmallArcingUnlabelled` switches `#980`, `#1033`, `#1035`, `#1037` |
| 2nd-floor north corridor | `Hid1` (`#184`); connects `F2_Hall_NE` (`#798`), `F2_Room60` (`#842`), `F2_Room61` (`#843`), `F2_Room62` (`#851`), `Back_Stairs_F2` (`#925`); switches `#40`, `#206`, `#216`, `#389` |
| 2nd-floor south corridor | `Hid2` (`#196`); connects `Library_F1` (`#928`), `F2_Room40` (`#167`), `F2_Room47` (`#168`), `F2_Room49` (`#840`); switches `#194`, `#197`, `#200`, `#202` |
| 5-book library secret | `LibSecretRoom #865`, `LibraryApparition #1013`; `CamoButton-Book #351` opens `LibSecretDoor #329` (`Hid9`) and sets bit `1` of `LibBooks` (`RelayTrap #1148` → `#836`); `PurpleBook`s `#362` (`!2:LibBooks`), `#364` (`!4:LibBooks`), `#365` (`!8:LibBooks`), `#367` (`!16:LibBooks`); `QuestVarTrigger #189` (`=31:LibBooks`) fires `DestroyTrap #228` and activates `CreateTrap #161`/`#935` |
| Extra passages | `Secret_Stairs #283` (`Hid0 #127`, `F2_Hall_Library #807`, switch `#778`, `CuckooClock #777`); garden wall (`Hid3 #370`, switch `#371`, `Garden #837`); Main Stairs (`Hid7 #198`, switch `#983`, railing `#421`, `Pad7 #899`); 1st-floor closet (`Hid6 #151`/`#152`, switch `#42`, `F1_Room4 #871`, `F1_Hall_ClosetSecret #792`, `F1_Room6 #872`) |
| High-value loot | `GoldPlate #480` (`150g`, `LoftStorage_N1 #803`, `FootLocker #467`, crates `#382`/`#442`–`#445`); `GoldGoblet #484` (`100g`, `FootLocker #483`); 9 `BramGuard` purses (`100g` each: `#142`, `#392` Porter, `#976`, `#1004`, `#1085`, `#1119`, `#1150`, `#1151`, `#133`) |

---

## References

1. `miss12.mis` and `dark.gam`.

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Easter Eggs and Hidden Treasures](Easter-Eggs-and-Hidden-Treasures)
- [Mission 14: Masks](Mission-14-Masks)
