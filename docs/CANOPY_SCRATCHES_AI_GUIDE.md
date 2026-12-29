# CANOPY_SCRATCHES_AI_GUIDE

Audience: AI agents. Purpose: understand how "F-16 Canopy Scratches v4.1" for Falcon BMS works, and reuse the method on another aircraft.

```yaml
package: F16_Canopy_Scratches_v4.1_FULL.zip
release_tag: canopy-scratches-v4        # tag is linked from outside, keep it for later versions
game: Falcon BMS 4.38.2
theater_addon: Hellas (HTO) 1.0.5
type: texture + materials.mtl edit      # no model change, no shader change
visible: inside the cockpit only
```

## 1. STATUS

```yaml
flown_ok: [standard medium, few-micro medium, few-micro lighter]   # F-16C 50+ THK, Hellas WCP, VR
file_checks_only: [standard lighter, standard stronger, few-micro stronger, all other cockpits]
other_aircraft: never tried
```

Words used below: FACT = read from game files, compiled shader or seen in flight. UNTESTED = plausible, not tried.

## 2. COCKPIT MODELS COVERED

| model | materials.mtl folder (below the BMS root) | used by |
|---|---|---|
| 888 | `Data/TerrData/Objects/Models/888` | F-16CM-50, F-2A |
| 899 | `Data/TerrData/Objects/Models/899` | F-16CM-40, F-16C-52+ PXIV (Korea) |
| 4125 | `Data/Add-On Hellas/TerrData/Objects/Models/4125` | F-16C Block 30, 50 THK (Hellas, Hellas WCP) |
| 4126 | `Data/Add-On Hellas/TerrData/Objects/Models/4126` | F-16C Block 40, 50+ THK (Hellas, Hellas WCP) |

Hellas and Hellas WCP also use 888 and 899 for their F-16CM-50 and F-16CM-40. One texture set in `Data/TerrData/MiscTex` serves all four models.

## 3. OPTIONS

Each option is a complete set. The user copies exactly one `Data` folder into the BMS root.

| folder | strength | short hairline scratches |
|---|---|---|
| `Data` | medium | all |
| `OPTION_Lighter/Data` | lighter | all |
| `OPTION_Stronger/Data` | stronger | all |
| `OPTION_FewMicroScratches_Lighter/Data` | lighter | about 8% |
| `OPTION_FewMicroScratches_Medium/Data` | medium | about 8% |
| `OPTION_FewMicroScratches_Stronger/Data` | stronger | about 8% |
| `ORIGINAL_BACKUP/Data` | stock `materials.mtl` x4 | none |

- The four `materials.mtl` are identical in all six options. Only textures differ.
- Strength changes opacity, tilt and roughness. It does not move marks.
- "Few micro" keeps every other mark at the same place: same random sequence, 56,314 of 700,929 hairlines drawn. The fine dashes in slot 16 are thinned too, to about 10%.

## 4. FILES IN ONE SET

| file in `Data/TerrData/MiscTex` | slot | size | format | content |
|---|---|---|---|---|
| `CanopyG_Worn_ALB.dds` | 0 | 8192, 14 mips | BC7_UNORM_SRGB | RGB colour of the marks, A opacity |
| `CanopyG_Worn_ARMW.dds` | 1 | 2048, 12 mips | BC7_UNORM | R ambient occlusion 214, G roughness, B metal 0, A 239 |
| `CanopyG_Worn_Normals.dds` | 2 | 8192, 14 mips | BC5_UNORM | tilt of each mark, 128 = flat |
| `CanopyScratches_Worn.dds` | 16 | 2048, 12 mips | BC7_UNORM | tiled glints, visible near the sun only |
| `CanopyScratches_Worn_Normals.dds` | 17 | 64, 7 mips | BC5_UNORM | black (0,0), neutralises the stock tiled tilt |

Slot 3 (`CanopyG_RFL.dds`, painted cockpit reflection) stays stock. Extra graphics memory: about 75 MB.

Stock sizes for reference: ALB 4096 BC7 sRGB, ARMW 8192 BC7, RFL 8192 BC7 sRGB, CanopyScratches 1024 BC7, CanopyScratchesNormals 1024 BC5.

## 5. EXACT CHANGE IN materials.mtl

File is JSON, UTF-8, CRLF. Only the material `"Name": "Canopy Glass"` is touched. Its template: `{"File": "PBR", "Material": "PBR-Cockpit-Canopy"}`.

```json
"Constants": {
    "canopyReflectionIntensity": 6.0,
    "canopyScratchesTilingFactor": 12.0
}
```

```json
{ "File": "Data/Terrdata/Misctex/CanopyG_Worn_ALB.dds",             "Slot": 0 },
{ "File": "Data/Terrdata/Misctex/CanopyG_Worn_ARMW.dds",            "Slot": 1 },
{ "File": "Data/Terrdata/Misctex/CanopyG_Worn_Normals.dds",         "Slot": 2 },
{ "File": "<unchanged stock CanopyG_RFL path>",                     "Slot": 3 },
{ "File": "Data/Terrdata/Misctex/CanopyScratches_Worn.dds",         "Slot": 16 },
{ "File": "Data/Terrdata/Misctex/CanopyScratches_Worn_Normals.dds", "Slot": 17 }
```

Diff against stock:
1. `canopyScratchesTilingFactor` 45.0 -> 12.0
2. slots 0, 1, 16, 17: new file names
3. slot 2: new entry, stock has none
4. nothing else

Rules:
- Texture path forms: `X.dds` = own model folder. `888/X.dds` = folder of model 888. `Data/...` = from the BMS root.
- Edit the text lines. Do not parse and re-write the JSON: in some of these files the `"Cull"` value is spelled with Greek capital letters that look like `NONE`. Keep the bytes.

## 6. HOW THE SHADER USES THE SLOTS (FACT, `psPBRCockpitCanopy`, simplified)

```text
uv            = model texture coordinates, texture unit 0
uvT           = uv * canopyScratchesTilingFactor

t             = slot2(uv).rg + slot17(uvT).rg              # SUM, not average
n.xy          = 2*t - 1                                    # flat when t = (0.5, 0.5); BMS rain can flatten it further
n.z           = sqrt(1 - min(1, dot(t, t)))                # uses t, not n.xy

sunMark       = |slot16(uvT).rgb| * sat(dot(viewDir, sunDir))^8 * tilingFactor / 32
opacity       = (slot0.a + 0.625 * sunMark * |sunColour|) ^ 1.75
colour        = PBR(slot0.rgb, slot1, n) + sun mark + slot3(uv) * canopyReflectionIntensity
output        = alpha blend over the scene
```

Consequences:
- Opacity: `alpha = visible_opacity ^ (1/1.75)`. Stock clean glass: alpha 38/255 = 3.6% visible.
- Slot 2 missing in stock = 0, stock slot 17 is centred on 0.5, sum is flat. With a real tilt map in slot 2, slot 17 MUST be black, or the surface is wrong everywhere.
- Slot 17 has its own file, so slot 16 can keep tiling for the sun glints.
- Slot 16 alone: visible only close to the sun. Tiling factor also scales its brightness.
- Slot 0 marks are lit by sun and sky like any surface, so they follow time of day.
- Slot 2 + roughness make marks flash when jet, sun or head moves. v3 had no slot 2 map and looked flat.
- Because `n.z` uses `t`, a tilt lies flattest towards +u and +v. Most scratches were tilted that way.
- The template also binds BMS's own rain (slots 18-21). Leave it alone.

## 7. HOW THE TEXTURES WERE MADE

Everything is computed by scripts (Node.js), no photos. Fixed random seed, so a rebuild gives the same picture.

### 7.1 Coordinate frame (F-16 glass only)

```yaml
u: around the canopy; crown (top centre line) at u = 0.705; right side = smaller u
v: front to back
scale: 8192 px = about 2620 mm   # 0.32 mm per px
parts: main bubble u > 0.41, rear window u < 0.41
```

Glass triangles (position + uv) were read from the cockpit model first, to get this frame, a mask and the distance to the frame.

### 7.2 Layers, painted at 8192

| layer | content |
|---|---|
| S scratches | few long ones, often in pairs; arcs of fine wiping streaks; small rub marks; very many short hairlines; small patches of parallel cracks |
| D dust, water | dried drops with a broken pale rim, merged drops, runs down the sides, streaks to the back, dust in patches |
| K dark dirt | specks, more near the frame |
| H film | soft haze, stored at 1024 |
| tilt | direction per pixel, strongest wins |
| roughness | raised where dust, water or dirt lies |

Placement rules: patches instead of an even spread; more dirt at the frame; cleaner straight ahead; marks right above the head about half size; drops on top and front; runs on the sides.

### 7.3 Combine

```text
A        = 1 - (1-0.0361)*(1-H)*(1-D)*(1-S)*(1-K)
alpha    = A ^ (1/1.75)            # with a little dither
rgb      = opacity-weighted mix, in linear light, of the stock glass tint and the layer colours
colours  : S 238,238,236 | D 230,225,214 | K 34,29,24 | H 218,212,200   (sRGB)
```
Extend mark colours one pixel past the mark, or the rims turn grey when filtered.

### 7.4 Strength values used

| | S | D | K | H | tilt gain | base roughness (0-255) | tilt kept in small mips | slot 16 gain |
|---|---|---|---|---|---|---|---|---|
| lighter | 0.65 | 0.70 | 0.80 | 0.80 | 0.93 | 112 | 0.75 | 0.85 |
| medium | 1.00 | 1.05 | 1.00 | 1.10 | 1.10 | 110 | 0.80 | 1.15 |
| stronger | 1.50 | 1.55 | 1.30 | 1.50 | 1.27 | 106 | 0.90 | 1.50 |

Layer strength g is applied as `x' = 1 - (1-x)^g`.

### 7.5 Tilt map mips

Plain averaging cancels scratches that face opposite ways, and the glints vanish at a distance. So each mip is averaged, then part of the lost tilt length is given back (column "tilt kept in small mips"). Each mip is encoded alone and joined into one DDS.

### 7.6 Encoding (texconv ships with BMS: `Tools/Textureconverter/texconv.exe`)

```text
ALB   : texconv -dx10 -srgb -f BC7_UNORM_SRGB -bc q -m 0 -sepalpha
ARMW  : texconv -dx10 -f BC7_UNORM -m 0 -sepalpha
SUN   : texconv -dx10 -f BC7_UNORM -m 0
TILT  : texconv -dx10 -f BC5_UNORM -m 1        # per mip, value = 128 + tilt, tilt in -127..127
```

## 8. VERSION HISTORY = WHAT FAILED AND WHY

| version | approach | result |
|---|---|---|
| v1 | only slots 16/17 (BMS's own scratch effect) made stronger | not visible in flight |
| v2 | scratches painted into slot 0 with real opacity, matt surface | visible |
| v3 | added rain, dust, wiping marks, dirt; clusters instead of even spread | better look, marks still flat |
| v4 | added slot 2 tilt map, roughness map, hairlines, new slot 16 | glints around the sun, approved |
| v4.1 | added three "few micro scratches" sets | current |

## 9. LESSONS

- Evenly spread scratches in all directions look fake.
- Tilted lines need a soft cross-section 3-4 px wide, or they glint as beads.
- Marks have to be painted in glass scale (mm), not in pixels.
- Marks stay visible with the sun behind the pilot too. Do not claim that they vanish.
- Known weak point: in upward views the short scratches look too equal in length. Vary the length more.
- Slot 3 is a fixed picture with fixed brightness. Do not use it for scratches.

## 10. START ON ANOTHER AIRCRAFT (UNTESTED)

1. Find the cockpit model number: `cockpitmodel` in `Data/Art/CkptArt/<aircraft>/3dCkpit.dat`. A theater can have its own cockpit folder.
2. Open `materials.mtl` in that model's folder. Look for a material with template `PBR-Cockpit-Canopy`.
   - Found: sections 5 and 6 apply.
   - Not found, or no `materials.mtl`: this method does not apply as it is. Stop and find out how that glass is drawn first.
3. Read the glass triangles with uv from the model. Compare with section 7.1.
   - Same layout as the F-16: reuse the textures.
   - Different layout: repaint. Set crown position, front/back direction, mm per px, mask and frame distance for the new glass. Section 7.2-7.6 stay the same.
4. Use new texture file names. Never overwrite stock textures or the F-16 set.
5. Edit `materials.mtl` as in section 5. Check whether other aircraft share that cockpit model: they change too.
6. First flight test: strong set, sun in front, then sun behind. If nothing shows, check that the files are installed and that the right cockpit model was edited, before changing the paint.
7. Ship a full set plus the stock `materials.mtl` as backup.

## 11. CHECKS BEFORE RELEASE

- `materials.mtl`: diff to stock shows only the lines from section 5.
- Every texture path in the material exists on disk with the same spelling.
- DDS: size, mip count and format as in section 4.
- Decode the DDS and compare with the source picture.
- `materials.mtl` base is the user's installed BMS/theater version. After a BMS or theater update, redo the edit on the new file; do not copy the old file over it.
- State in the README which cockpits were flown and which only passed file checks.

## 12. RIGHTS

Textures were made for this package. `materials.mtl` files belong to Falcon BMS and the Hellas theater team (HTO). Unofficial modification.
