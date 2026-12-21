> [Home](Home) · Easter Eggs and Hidden Treasures

# Easter eggs and hidden treasures

Cross-mission reference for verified easter eggs, hidden treasures, secret manufacturing recipes, and notable unused developer strings across all 15 campaign missions in *Thief II: The Metal Age*.

| At a Glance | Details |
|---|---|
| **Category** | [Home](Home) |
| **Scope** | All 15 campaign missions (`miss1.mis`–`miss16.mis`, `miss3` unused) |
| **Single Highest-Value Loot** | `400g` Gemstone (`#1156`) in the hidden Pirate Cave in *Precious Cargo* (`miss14.mis`) |
| **Verified Against** | `miss1.mis`–`miss16.mis`, `dark.gam`, `books/english/*.STR`, `miss16.osm` manufacturing logic |

**Contents:** [Major easter eggs by mission](#major-easter-eggs-by-mission) · [Hidden treasures and secret areas](#hidden-treasures-and-secret-areas) · [Soulforge secret manufacturing recipes](#soulforge-secret-manufacturing-recipes) · [Notable unused developer strings](#notable-unused-developer-strings) · [See also](#see-also)

---

## Major easter eggs by mission

| Order | Mission | File | Easter Eggs & References |
|---:|---|---|---|
| 2 | [Shipping ... and Receiving](Mission-02-Shipping-and-Receiving) | `miss2.mis` | Three secret Building A `door_combo` keypad codes: **`0420`** (teleports spice bag `#288`), **`0666`** (relocates `stat7 #534` from `6937` to the east keypad shack), and **`7002`** (swaps Lord Porter's appointments note for the explicit `M02BB14.STR`). Also features the **`420 Counter`** odometer (`#289`, ticking `0413` → `0420` across the 7 spice bags) and the ship cargo hold **`FreshZombie` (`#2000`)** posed dead with `M-NewSleeper` so it drowns and groans when dropped into the sea. |
| 3 | [Framed](Mission-03-Framed) | `miss4.mis` | Out-of-bounds **Dancing Zombies** (`FemZombie #1693` and `FreshZombie #1743`, `P$MotActorT = "DancerOne"`) behind the spiked iron fence left of start (viewable with a Scouting Orb). Also includes the **`!!!KICK ME!!!`** crumpled note (`#423`), Truart's dumbwaiter memo (`#869`), the morgue report *"Cause of Death: Pagan worship"* (`#2060`), *"Lord Mani Rammstein"* (`M04B21.STR`), room `GreenMile` (`#1867`), and guards `Ethelbert`, `Egbert`, `Albert`, and `Philbert`. |
| 4 | [Ambush!](Mission-04-Ambush) | `miss5.mis` | **"The Big W"** (*It's a Mad, Mad, Mad, Mad World* homage): a **`200g` Purse (`#861`)** submerged in the canal beneath three torches (`#850`, `#855`, `#858`) and wooden boards nailed into a giant "W" in southern Helena Way. Also includes the scripted `BigFella` (`#977`) and `Prostitute` (`#978`) encounter (`ProstConv #458`, `100g` Purse `#829`). |
| 7 | [Blackmail](Mission-07-Blackmail) | `miss9.mis` | **Drunk Benny cameo** (`#470`, `P$MotActorT = "WithSword 0, drunk 0"`, `Bennys conversation #1321`). |
| 9 | [Trail of Blood](Mission-09-Trail-of-Blood) | `miss10.mis` | Hidden phantom family vignette (`ConvDoll #269` / `RmConvDoll #282`) featuring `KidPaganPhantom #303`, `FemPaganPhantom #325`, `PaganDoll #1421`, and `amb sad music #1530`. |
| 10 | [Life of the Party](Mission-10-Life-of-the-Party) | `miss11.mis` | **The Book of Ash** (*Army of Darkness* homage) in Azaran the Cruel's Necromancer's Spire: note `#529` (`M11B10.STR`) warns about it, and frobbing `BookOfAsh #327` triggers `TeleportTrap #71` and `#77` to spawn two zombies (`#68`, `#1738`). Also contains `MechCherub #1820` tagged `P$MotActorT = "keeper"` beside `Key1 #364`. |
| 11 | [Precious Cargo](Mission-11-Precious-Cargo) | `miss14.mis` | **Hidden Pirate Cave** (`MainPirate #878`, `PirateFindVO #828`) lined with `PirateFlag`s (`#866`, `#873`, `#881`), a `DeadfallTrap` (`#951`), a teleporting Haunt (`#726` via `TeleportTrap #954`), and the campaign's single highest-value gem (`400g`, `#1156`). |
| 13–14 | [Casing the Joint](Mission-13-Casing-the-Joint) / [Masks](Mission-14-Masks) | `miss12.mis`, `miss13.mis` | **Groucho Marx & Lewis Carroll homage** in `M13B18.STR` (*"Hunting of the Frumious Bandersnatch by Captain Rufus T. Spaulding"*), *"Bawdy Bedtime Limericks"* (`M13B21.STR`), *"1 Child of the Builder. Some assembly required."* (`m12b09.str`, unreferenced copy in `books/english/`), and the **5-book library secret (`=31:LibBooks`)** opening `LibSecretRoom #865` with `LibraryApparition #1013`. |
| 15 | [Sabotage at Soulforge](Mission-15-Sabotage-at-Soulforge) | `miss16.mis` | **13-page Looking Glass Developer Quote List** (`QuoteList #-6575`, `M16B66.STR`), crafted by running a `CombatBotBoiler` and a `PlateO'Metal` through the **Rolling Machine 5 times**. See [Soulforge secret manufacturing recipes](#soulforge-secret-manufacturing-recipes). |

---

## Hidden treasures and secret areas

Verified `FindSecretTrap` counts and top high-value loot items (`≥100g`) across all 15 missions:

| Order | Mission | File | `FindSecretTrap` | Notable Hidden Treasures & Secret Areas |
|---:|---|---|---:|---|
| 1 | [Running Interference](Mission-01-Running-Interference) | `miss1.mis` | 0 | West Wing Tiara (`#24`, `175g`), Necklace (`#409`, `120g`), GoldNugget (`#907`, `100g`). |
| 2 | [Shipping ... and Receiving](Mission-02-Shipping-and-Receiving) | `miss2.mis` | 14 | 7 spice bags (5 required on Expert), `100g` GoldNugget (`#755`), `100g` Gemstone (`#1221`). |
| 3 | [Framed](Mission-03-Framed) | `miss4.mis` | 2 | Secret walls/doors (`#415`, `#670`, `secretbanner #74`, `LibSecretDoor #597`), `125g` Tiara (`#224`), six `100g` items. |
| 4 | [Ambush!](Mission-04-Ambush) | `miss5.mis` | 0 | `200g` "Big W" Purse (`#861`), `100g` Purse in supply cache (`#254`), `100g` Purse (`#829`). |
| 5 | [Eavesdropping](Mission-05-Eavesdropping) | `miss6.mis` | 0 | Underground Haunt crypt (`#92`, `#94`) with `200g` Necklace (`#357`), second `200g` Necklace (`#779`), `125g` Tiara (`#701`). |
| 6 | [First City Bank and Trust](Mission-06-First-City-Bank-and-Trust) | `miss7.mis` | 2 | `SecretRoom #1532` (`#997`) and `SecretRoom2 #1148` (`#1149`), 6 secret doors (`#61`, `#99`, `#117`, `#215`, `#265`, `#1570`), `150g` Purse (`#621`), `100g` Vase (`#955`). |
| 7 | [Blackmail](Mission-07-Blackmail) | `miss9.mis` | 6 | `1_000 haunt dungeon` (`#1411`, Haunt `#239`) with `100g` GoldSkull (`#225`) and Invisibility Potion (`#1627`); seven other `100g` items. |
| 8 | [Trace the Courier](Mission-08-Trace-the-Courier) | `miss8.mis` | 0 | Three hidden possum zombies (`M-ZombiePossum`: `#1219`, `#1264`, `#1294`) and five `100g` purses. |
| 9 | [Trail of Blood](Mission-09-Trail-of-Blood) | `miss10.mis` | 0 | Triple `100g` GoldNugget cluster (`#737`–`#739`, `300g` total), `100g` Gemstone (`#912`), six other `100g` items. |
| 10 | [Life of the Party](Mission-10-Life-of-the-Party) | `miss11.mis` | 0 | `Secret room #639`, `120g` GoldCoinStack (`#910`), and 12 other `100g` items. |
| 11 | [Precious Cargo](Mission-11-Precious-Cargo) | `miss14.mis` | 0 | Pirate Cave **`400g` Gemstone (`#1156`)**, `NavGlobe #550`, `125g` GoldCoinStack (`#172`), five `100g` items. |
| 12 | [Kidnap](Mission-12-Kidnap) | `miss15.mis` | 0 | `150g` DrillBit (`#714`), two `100g` GoldNuggets (`#1381`, `#1656`), two `100g` purses. |
| 13 | [Casing the Joint](Mission-13-Casing-the-Joint) | `miss12.mis` | 3 | `Hid1`/`Hid2`/`Hid8`, `LibSecretRoom #865`, `150g` GoldPlate (`#480`), ten `100g` items. |
| 14 | [Masks](Mission-14-Masks) | `miss13.mis` | 3 | `Hid1`/`Hid2`/`Hid8`, `LibSecretRoom #865`, `200g` Purse (`#749`), `175g` Necklace (`#1298`), `175g` Gemstone (`#1499`), `150g` SerpentileTorc (`#1324`), `150g` Tapestry (`#1321`). |
| 15 | [Sabotage at Soulforge](Mission-15-Sabotage-at-Soulforge) | `miss16.mis` | 4 | `SecretPlansRoom #1671` (`#1672`) and `ManufactureSecret1–3` (`#1171`, `#1178`, `#1172`). |

---

## Soulforge secret manufacturing recipes

Beyond the required Guiding Beacon steps, *Sabotage at Soulforge* (`miss16.mis`) contains four secret/easter-egg factory recipes verified against `miss16.osm` manufacturing logic:

| Machine | Inputs | Output | Secret / Trigger |
|---|---|---|---|
| **Rolling Machine** | `CombatBotBoiler` (slot 1) + `PlateO'Metal` (slot 2), **5 times** | `QuoteList` (`#-6575`, `M16B66.STR`) | 13-page Looking Glass developer quote scroll (includes the *"Frog beast, I choose you!"* joke). |
| **Amalgamation Machine** | `IronChassis` + `FlareMixture` | `FlashMine` | Triggers `ManufactureSecret1` (`#1171`). |
| **Fusing Machine** | `PlateO'Metal` + `FluxSpheroid` | `Flashbomb` | Triggers `ManufactureSecret2` (`#1178`). |
| **Sealing Machine** | `MineBulb` (slot 1) + `BantamNode` (slot 2) | `ExplosiveCharge` | Triggers `ManufactureSecret3` (`#1172`). |

---

## Notable unused developer strings

- **`M04wp01.str`–`M04WP06.STR` (*Framed*):** Six unassigned placeholder and joke wanted-poster files (documented in full on [Mission 03: Framed](Mission-03-Framed#unused-wanted-poster-strings)).
- **`m14b01.str` (*Precious Cargo*):** Unassigned placeholder script referring to *"Lotus, the Pagancicle"* for the prescripted conversation between Garrett and Lotus.
- **`m12b07.str`–`m12b23.str` / `m13b01.str`–`m13b06.str`:** Unreferenced duplicate book files in `books/english/` left behind when *Casing the Joint* (`miss12.mis`) and *Masks* (`miss13.mis`) split their active `P$Book` references between `m12b01`–`m12b06` and `M13b07`–`M13b24`. For example, `M13B18.STR` (*Frumious Bandersnatch*) and `M13B21.STR` (*Bawdy Bedtime Limericks*) are actively placed in *Masks*, while their older `m12b18.str` / `m12b21.str` copies sit unused.

---

## See also

- [Home](Home)
- [Mission Index](Missions)
- [Mission 01: Running Interference](Mission-01-Running-Interference)
- [Mission 02: Shipping ... and Receiving](Mission-02-Shipping-and-Receiving)
- [Mission 03: Framed](Mission-03-Framed)
