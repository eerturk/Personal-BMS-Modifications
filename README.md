# Personal BMS Modifications

Skins, cockpits, airbases and fixes for Falcon BMS 4.38. This page always points to the latest version of each package.

Unofficial, personal modifications. Each package includes the original files it replaces, so you can go back. Credits are in each README.

## Latest versions

| Package | File | Download | Readme |
|---|---|---|---|
| F16CM-50: Skin Slot 3 - Arctic Splinter | `Skin3_ArcticSplinter_Original_v2_FULL.zip` | [Release](../../releases/tag/block50-skins-2026-12-18) | [Read](readmes/Skin3_ArcticSplinter_Original_v2_FULL.txt) |
| F16CM-50: Skin Slot 4 - TuAF 152. Raiders | `Skin4_Akincilar152_v24_FULL.zip` | [Release](../../releases/tag/block50-skins-2026-12-18) | [Read](readmes/Skin4_Akincilar152_v24_FULL.txt) |
| F16CM-50: Skin Slot 5 - TuAF 181. Pars | `Skin5_Pars181_v8_FULL.zip` | [Release](../../releases/tag/block50-skins-2026-12-18) | [Read](readmes/Skin5_Pars181_v8_FULL.txt) |
| F16CM-50: Skin Slot 6 - TuAF 161. Eagles / Bats | `Skin6_KartallarYarasalar_v8_FULL.zip` | [Release](../../releases/tag/block50-skins-2026-12-18) | [Read](readmes/Skin6_KartallarYarasalar_v8_FULL.txt) |
| F16CM-50: Skin Slot 7 - 192. Arctic Tiger (2012) | `Skin7_ArcticTiger192_v2_FULL.zip` | [Release](../../releases/tag/block50-skins-2026-12-18) | [Read](readmes/Skin7_ArcticTiger192_v2_FULL.txt) |
| F16CM-50: Skin Slot 8 - TuAF 191. Kobra | `Skin8_Kobra191_v1_FULL.zip` | [Release](../../releases/tag/block50-skin8-kobra-v1) | [Read](readmes/Skin8_Kobra191_v1_FULL.txt) |
| F16DM-52: Skin Slot 1 - TuAF 161. Eagles / Bats | `F16D_Block52_Korea_KartallarYarasalar_v5_FULL.zip` | [Release](../../releases/tag/f16d-block52-eagle-bat-v5) | [Read](readmes/F16D_Block52_Korea_KartallarYarasalar_v5_FULL.txt) |
| F16DM-52+ RSAF: Skin Slot 1 - Polish Air Force | `Polish_F16D_Block52plus_v1_FULL.zip` | [Release](../../releases/tag/f16d-52plus-polish-v1) | [Read](readmes/Polish_F16D_Block52plus_v1_FULL.txt) |
| F16-PXIV: Skin Slot 3 - TuAF 161. Eagles / Bats | `THK_Block50plus_Korea_Balkans_v6_FULL.zip` | [Release](../../releases/tag/korea-balkans-50plus-v6) | [Read](readmes/THK_Block50plus_Korea_Balkans_v6_FULL.txt) |
| HTO - TuAF Model Upgrade and Skin Pack v1.3 | `HTO_TuAF_Model_Upgrade_and_Skin_Pack_v1.3.zip` | [Release](../../releases/tag/hto-tuaf-pack-v1.3) | [Read](readmes/HTO_TuAF_Model_Upgrade_and_Skin_Pack_v1.3.txt) |
| F-16 cockpits: Canopy Scratches v4.1 | `F16_Canopy_Scratches_v4.1_FULL.zip` | [Release](../../releases/tag/canopy-scratches-v4) | [Read](readmes/F16_Canopy_Scratches_v4.1_FULL.txt) |
| HTO - THK F-16 Cockpit Flag v3 | `F16_THK_Cockpit_Flag_v3_FULL.zip` | [Release](../../releases/tag/thk-cockpit-flag-v3) | [Read](readmes/F16_THK_Cockpit_Flag_v3_FULL.txt) |
| HTO - Bandirma AB Spawn Point Priority Change | `Bandirma_LTBG_Spawn_Priority_v5_FULL.zip` | [Release](../../releases/tag/bandirma-spawn-v5) | [Read](readmes/Bandirma_LTBG_Spawn_Priority_v5_FULL.txt) |

A new version replaces the old one only after it is tested in BMS and approved.

## Test versions

These have passed file checks, but they are **not tested in BMS yet**. The versions above are the tested ones.

| Package | New | File | Download | Readme |
|---|---|---|---|---|
| HTO - TuAF Model Upgrade and Skin Pack v1.4 | Block 50+ skin 2 | `HTO_TuAF_Model_Upgrade_and_Skin_Pack_v1.4_TEST.zip` | [Release](../../releases/tag/hto-tuaf-pack-v1.4-test) | [Read](readmes/HTO_TuAF_Model_Upgrade_and_Skin_Pack_v1.4_TEST.txt) |
| F16-PXIV: Skin Slots 3 and 4 - TuAF 161. Eagles / Bats, v7 | Skin 4 | `THK_Block50plus_Korea_Balkans_v7_FULL_TEST.zip` | [Release](../../releases/tag/korea-balkans-50plus-v7-test) | [Read](readmes/THK_Block50plus_Korea_Balkans_v7_FULL_TEST.txt) |

Both add the large Kartallar / Yarasalar (Eagle / Bat) tail to the THK 50+ as an extra skin: the big eagle on the left, the bat with the missile on the right, and the black band with the names on top. The skins that were there stay as they are. Tail numbers 07-1001, 07-1004, 07-1006, 07-1010.

![THK 50+ with the large eagle and bat tail, rendered from the texture files](previews/THK_50plus_large_EagleBat_07-1006.jpg)

## What each package does

Every package is a full set, never an update. Each zip has a README in English and Turkish with the install steps: for most packages you copy its `Data` folder into your `Falcon BMS 4.38` folder and allow it to replace files. Back up the listed files first. Most packages also include an `ORIGINAL_BACKUP` folder with the stock files, so you can go back. Nothing changes until you copy the files in, and only the files listed below are replaced.

### F16CM-50 skins, slots 3 to 8 (Korea, base game)
Each package replaces one skin of the F-16CM Block 50 (model 1052): two paint textures and two shine/wetness textures in `Data\TerrData\Objects\Models\1052`. Choose the F-16CM-50 in the mission editor and pick the skin number. The outside view and the body you see from the cockpit both change. The other skins, the cockpit, the flight model and the weapons stay the same.
- **Skin 3, Arctic Splinter:** grey splinter camouflage on top and under the fuselage.
- **Skin 4, TuAF 152. Raiders (Akıncılar):** Turkish greys and markings, 152 Filo tail, rescue and warning markings, white walkway line.
- **Skin 5, TuAF 181. Pars:** the same Turkish airframe with the 181 Filo leopard tail and DIYARBAKIR band. Tail numbers 07-1018, 07-1005, 07-1011, 07-1006.
- **Skin 6, TuAF 161. Eagles / Bats:** the same tail as the THK 50+: grey and black eagle head on the left of the fin, bat on the right, checkered band near the top. Tail numbers 92-0018, 92-0019, 92-0020, 92-0021.
- **Skin 7, 192. Arctic Tiger (2012):** the NATO Tiger Meet tail on the Akıncılar airframe. Whatever was in skin 7 before is replaced.
- **Skin 8, TuAF 191. Kobra:** the tail of the real 191 Filo jets, drawn from photos: the cobra, the black band with KOBRA 191, the flag. Tail numbers 93-0679, 93-0681, 93-0684, 94-0071. The body is the same as the Pars skin. Replaces the stock USAF skin 8 (SW).

### F16DM-52: Skin Slot 1 - TuAF 161. Eagles / Bats
The two-seat F-16DM-52 gets the eagle and bat tail as **skin 1**. The original skin 1 moves to slot 3, and skin 2 stays. Every F-16DM-52 flight that uses skin 1, including in campaigns, now shows the Turkish skin. Changes models 2002 (outside) and 1801 (seen from the cockpit). Other theaters that use the base game's F-16DM-52 get it too.

### F16DM-52+ RSAF: Skin Slot 1 - Polish Air Force
The two-seat F-16D Block 52+ CFT RSAF becomes a Polish Air Force jet: grey camouflage, red and white checkerboards, tail numbers 4077, 4084, 4085, 4086. The aircraft has only one skin, so the Singapore skin is replaced: a Polish jet fits the European theaters better than a Singapore one. Changes 13 textures in `KoreaObj` (3011-3017, 3019-3024). Korea, Balkans and LKTO use these textures, so the Polish skin shows in all of them. HTO has its own copies of the textures, so in HTO this jet still has the Singapore skin.

### F16-PXIV: Skin Slot 3 - TuAF 161. Eagles / Bats (Korea, Balkans, LKTO-)
Turns the **F-16C Block 52+ PXIV** into a THK Block 50+: the THK cockpit with WAR HUD, the eagle and bat skin as skin 3 (skins 1 and 2 stay Greek), and a Turkish weapon list without Greek equipment (no IRIS-T, no HARM). The name in the menu, the flight model, the engine and the avionics stay PXIV. The Greek PXII and PXIII keep their weapons.

### F-16 cockpits: Canopy Scratches (Korea, Hellas, Hellas WCP)
Makes the canopy glass look used, seen from inside the cockpit: scratches, wiping marks, dried rain, dust and a little dirt. Around the sun the marks light up as short, bright glints, and they change as you turn the jet or move your head.

**Video from BMS, standard medium version:** https://youtu.be/avFZrn7CvYs

The zip has six versions, and each one is a complete set. Copy only one `Data` folder:

| | Standard | Few micro scratches |
|---|---|---|
| Lighter | `OPTION_Lighter/Data` | `OPTION_FewMicroScratches_Lighter/Data` |
| Medium | `Data` | `OPTION_FewMicroScratches_Medium/Data` |
| Stronger | `OPTION_Stronger/Data` | `OPTION_FewMicroScratches_Stronger/Data` |

"Few micro scratches" is new in v4.1: about 8% of the many short hairline scratches are left, everything else is the same. The standard versions are the same as in v4.

- **Korea:** F-16CM-40, F-16CM-50, F-16C-52+ PXIV, F-2A.
- **Hellas and Hellas WCP:** F-16C Block 30, 40, 50 and 50+ THK, F-16CM-40, F-16CM-50. The 52+ PXIV inside Hellas is not included.

Replaces the `materials.mtl` of four cockpits (888, 899, and HTO's 4125 and 4126), only the canopy part, and adds five textures in `Data\TerrData\MiscTex`. The original files are in `ORIGINAL_BACKUP`. No model or shader is changed. Based on BMS 4.38.2 and HTO 1.0.5. Flown in the F-16C 50+ THK: standard medium, and few micro scratches medium and lighter. The other versions and cockpits passed file checks only.

**Guide for AI assistants:** [docs/CANOPY_SCRATCHES_AI_GUIDE.md](docs/CANOPY_SCRATCHES_AI_GUIDE.md) explains how the scratches work: the six options, the files, the exact `materials.mtl` changes, how BMS uses each texture, how the textures were made, what failed on the way, and how to start on another aircraft. Give it to your AI before you ask it to change the canopy. Only the F-16 cockpits above were done; the steps for other aircraft are not tested.

![Original canopy glass on the left, Canopy Scratches v4 medium on the right, calculated from the texture files](previews/F16_Canopy_Scratches_v4_comparison.jpg)

![All six versions side by side, calculated from the texture files](previews/F16_Canopy_Scratches_v4.1_versions.jpg)

*Both pictures are calculated from the texture files with BMS's lighting formulas, they are not screenshots. The video shows it in the game.*

### HTO - THK F-16 Cockpit Flag
A cloth Turkish flag lies over the glareshield of the THK F-16C Block 30, 40, 50 and 50+, in front of the HUD. It has folds, a sewn hem and a fabric surface, and it reads correctly for someone looking at the jet from the front. For Hellas and Hellas WCP.

The zip has four versions, and each one is a complete set. Copy only one `Data` folder. The options use texture files of two other packages on this page; without that package BMS can crash because of missing textures.

| Folder | Flag shows | You need |
|---|---|---|
| `Data` | inside the cockpit | only the Hellas theater |
| `OPTION_Canopy_Scratches/Data` | inside the cockpit | Canopy Scratches v4.1 |
| `OPTION_Outside/Data` | inside, and from outside up to 500 ft away | HTO TuAF pack v1.3, not the v1.4 test version |
| `OPTION_Outside_and_Canopy_Scratches/Data` | inside, and from outside up to 500 ft away | both |

Replaces the model and `materials.mtl` of HTO's cockpits 4125 and 4126; the outside versions also replace the models 5715, 5803, 5809 and 5811. The original files are in `ORIGINAL_BACKUP`. From the seat you normally see only a thin red line; raise your head or lean to the side to look over the panel. Based on BMS 4.38.2 and HTO 1.0.5. The version with both options was flown in BMS with a THK F-16 with the 181. Pars skin; the other versions and jets passed file checks only.

![The flag from the nose, from the front left, from behind the seat and from the seat, rendered from the package files](previews/F16_THK_Cockpit_Flag_v3.jpg)

### HTO - TuAF Model Upgrade and Skin Pack
For the HTO theater only. HTO's THK F-16C Block 30, 40 and 50 get the detailed Korea (KTO) Block 30, 40 and 50 models, and the Block 50+ gets KTO's detailed F-16C Block 52+ PXIV model, all with Turkish skins outside and in the view from the cockpit:
- **Block 30:** 113. Ceylanlar (Gazelle)
- **Block 40:** 161. Kartal-Yarasa (Eagle Bat), 181. Pars
- **Block 50:** 152. Akıncılar (Raiders), 181. Pars, 161. Kartal-Yarasa (Eagle Bat), 192. Tiger Arctic Tiger (2012), 191. Kobra
- **Block 50+ CFT:** 161. Kartal-Yarasa (Eagle Bat)

The cockpit position of the Block 30, 40 and 50 is fixed, so you no longer sit too high. The Block 50+ can carry the AGM-88 HARM on stations 3 and 7, like the Block 50, but without an HTS pod. HTO's old skins for these aircraft can't be chosen while the pack is installed. The names, flight models, radar, cockpits and the other weapons stay HTO's own. Everything is inside `Data\Add-On Hellas`. Use the separate ORIGINAL_BACKUP zip to go back.

### HTO - Bandirma AB Spawn Point Priority Change
I, personally, enjoy the in-shelter starts. Thanks to the creators of the theatre, in HTO, Turkish AF Hangars have great detail, an absolute eye candy for me. Therefore, I have moved the starting priority for the first two players in to in-shelter start inside THK shelters at Bandirma AB. PK 1 and 2 on runway 36, and PK 1 and 6 on runway 17. A few open spots closer to the runway are kept for alert aircraft, so normal flights skip them. Replaces one file, `OCD_00658\PDX_00658.XML`. In multiplayer, only the host needs it.

I am also planning to add more objects around the AB, based on the photos I can collect.

## Previews

Screenshots from BMS, except the F16CM-50 skin 6 tail, which is rendered from the texture files.

| | |
|---|---|
| ![F16CM-50 skin 6, 161. Eagles / Bats, 92-0019](previews/Block50_Skin6_EagleBat_92-0019.jpg) | ![F16-PXIV skin 3, THK 50+ eagle and bat, 07-1006](previews/THK_50plus_EagleBat_07-1006.webp) |
| ![F16CM-50 skin 7, 192. Arctic Tiger (2012)](previews/Block50_Skin7_ArcticTiger.webp) | ![F16DM-52 skin 1, 161. Eagles / Bats, 07-1006](previews/F16D_Block52_EagleBat_07-1006.webp) |
| ![F16CM-50 skin 4, 152. Raiders, 90-0023](previews/Block50_Skin4_Akincilar_90-0023.webp) | ![F16CM-50 skin 3, Arctic Splinter](previews/Block50_Skin3_ArcticSplinter.webp) |
| ![TuAF F-16 from above](previews/TuAF_F-16_top_view.webp) | ![152. Raiders in formation](previews/Block50_Akincilar_formation.webp) |
