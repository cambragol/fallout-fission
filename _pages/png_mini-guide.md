---
layout: modpage
title: PNG Art Mini-guide
include_in_header: false
include_in_footer: false
---

# FISSION PNG Art Modding Mini-Guide  
> Add or replace art with indexed PNGs instead of FRMs

This guide assumes you have a working mod folder (e.g., `mods/mod_mytown.dat/`). PNG support is built into FISSION's art loader - there is no config switch to enable it.

---

## 1. What You Need

Your existing mod folder: `mods/mod_mytown.dat/`. (a folder for development, compress into actual .dat for release)

You will work with **two kinds of files**:

- `data/art/<category>/<name>.png` - your PNG art (indexed, 8-bit, ≤256 colors)
- `mod_mytown.dat/art/<category>/<category>_mytown.lst` - optional mod list that declares new assets or remaps vanilla slots

You do **not** need an FRM to add a new asset. For drop-in replacements, FISSION finds sibling `.frm` files automatically and uses them for metadata inheritance.

---

## 2. How PNG Art Is Selected

FISSION checks for PNG art in two places, in this order:

1. **Explicit `.lst` declaration** - a line in `art/<category>/<category>_<modname>.lst` (or `fission.lst`) names a `.png` file directly.
2. **Automatic drop-in** - if a `.png` with the same base name exists beside a vanilla `.frm`, it overrides it with **no `.lst` change required**.

For critters and heads, the drop-in probe runs **per animation** (`artBuildFilePath`), so you can replace just `hmjmpsaa.png` (idle) and leave every other animation as an FRM.

**Metadata resolution order** (from `pngResolveLayout`):

```
meta tokens  ->  inherited FRM header  ->  defaults (1 frame, 1 rotation, full image)
```

---

## 3. Export Your Starting Point

You almost never hand-author a PNG from scratch. Point FISSION at an existing FRM and it writes a PNG you can edit.

**File:** `mods/mod_mytown/data/mod_mytown.cfg`

```ini
[debug]
export_png = critters
```

Accepted values:

| Value | Effect |
|-------|--------|
| `1`, `true`, `yes`, `all` | Export every category |
| `critters`, `critter` | Export only critters (aliases: `item`, `interface`) |
| `0`, `false`, `no` | Disabled (default) |

Run the game once. Exports land at:

```
<game>/data/art/<category>/<name>.png
```

Existing files are **skipped** (modder edits survive a re-run). This is safe to iterate on.

**Format of exported PNGs:**

- 8-bit indexed PNG, 256-entry PLTE from `_cmap` (or a sibling `.pal` if the FRM has one)
- PLTE written as `v6 << 2` - round-trips losslessly through the loader's 8->5-bit reduction
- `tRNS` chunk with alpha 0 at palette index 0, 255 everywhere else

This is the round-trip-safe format. Edit in an indexed-palette editor (Aseprite, GIMP "Indexed" mode) to preserve it.

---

## 4. Metadata Tokens

`pngParseMetaTokens` accepts `key=value` pairs separated by **whitespace or commas**:

| Token | Meaning | Overrides |
|-------|---------|-----------|
| `fps=N` | Frames per second | Inherited FRM fps (default 10) |
| `action=N` | Action frame index | Inherited FRM action frame |
| `rot=N` | Rotation count (1-6) | Inherited FRM rotation count |
| `frames=N` | Frames per rotation | Inherited FRM frame count |
| `fw=N` / `fh=N` | Frame cell width/height | Grid cell size (must divide evenly) |
| `ox=N` / `oy=N` | Offset X/Y | **Global override**, applies to all frames |

Unknown tokens are silently ignored. Numbers accept decimal or `0x` hex.

> **Note:** `fw` / `fh` set the **grid cell** size, not the drawn frame. When inheriting from an FRM, the drawn dimensions still come from the FRM's per-frame headers. So `fw`/`fh` only need to be **≥** the inherited per-frame dims - they don't resize the drawn art.

> **Note:** `ox` / `oy` are the only offset overrides available. There is **no per-frame offset token**, and the six rotation-level `xOffsets[] / yOffsets[]` are always copied from the inherited FRM.

---

## 5. Drop-in PNG Replacement (No `.lst` Change)

**Place `<same-base>.png` at:**

```
<mod>/data/art/<category>/<vanilla_base>.png
```

If the file is found, `artTryApplyPngOverride`:

1. Rewrites the vanilla slot's filename to `.png`
2. Stashes the original `.frm` name in `inheritedFrmNames[]` (the metadata-inheritance source)

Same base name -> same FID -> **saved games keep working**.

### Critters and Heads

The critter probe in `artBuildFilePath` uses a literal `data/` prefix; the heads probe goes through the VFS. Both end up at:

| Category | Physical path |
|----------|---------------|
| `critters` | `data/art/critters/<base><anim><weapon>.png` |
| `heads` | `data/art/heads/<base><c1><c2>.png` |

Because critters are probed per-animation, you can override just one animation:

```
<mod>/data/art/critters/hmjmpsaa.png   ->  overrides idle only
```

The inheritance source for critters is the **rotation-0** FRM (`<base><anim><weapon>.frm`), shared across all 6 rotations.

---

## 6. Explicit `.lst` Declarations

Mod `.lst` files live at:

```
<mod>/art/<category>/<category>_mytown.lst
```

`artLoadModAssets` accepts exactly two filename patterns:

- `fission.lst` - global mod list, processed **first** (highest priority)
- `<category>_<modname>.lst` - per-mod list

Any other `.lst` in the category folder is skipped with a warning. The vanilla `<category>.lst` is also skipped (already loaded).

### Step A: Add a New PNG Asset

**File:** `mods/mod_mytown/art/items/items_mytown.lst`

```
my_artifact.png
plasma_rifle_mk2.png frames=1 rot=1
big_anim_thing.png frames=8 rot=1 fps=15 fw=64 fh=48
```

Rules:

- Filename **must include `.png`**. Without an extension, `artBuildFilePath` appends `.frm`.
- Stable art index is derived from the base name via `artGetStableIndex` (keeps `_`, letters, digits; everything else dropped). `my_artifact.png` and `my_artifact.frm` share an index.
- Place the file at `<mod>/data/art/<category>/my_artifact.png`.

### Step B: Remap a Vanilla Slot to a PNG

**File:** `mods/mod_mytown/art/intrface/intrface_mytown.lst`

```
@IFACE_SW=new_iface_sw.png
@MAINMENU=fallout1/mainmenu.png
```

Syntax: `@<vanilla_base>=<new_path> [metadata]`

- Matched against the **base name** of each vanilla entry (`getBaseNameWithoutExtension`).
- The original FRM path is stashed for metadata inheritance before the remap.
- Logged to `data/lists/art_list.txt` under **CONFLICT DETAILS** with an `@` prefix.

> **Tip:** Only the **first** vanilla match is remapped. If the base name is ambiguous (e.g. `BOOK`), add a prefix like `MYTOWN_BOOK`.

### Step C: Critter and Head Entries

For `critters` and `heads`, the `.lst` entry is a **base name** (no extension):

```
# mods/mod_mytown/art/critters/critters_mytown.lst
mycritter
othercritter,5,1       # alias=5, run=1
mycritter2 rot=6 frames=10 fps=10
```

Metadata tokens apply to the PNG sheets for that critter base. PNGs go at `data/art/critters/<base><anim><weapon>.png` - let `export_png = critters` generate the correct filenames.

---

## 7. Grid Layout Rules

Every PNG is validated as a **grid**: `frames` columns x `rotations` rows.

```
pngW == fw * frames
pngH == fh * rotations
```

| Situation | Result |
|-----------|--------|
| Grid divides evenly | Works |
| Doesn't divide; no `fw`/`fh`/`frames`/`rot` given | Falls back to **1 frame x 1 rotation** (whole image) |
| Inherited FRM dims > cell dims | PNG **rejected**, falls back to the FRM, warning logged |
| `fw*frames != pngW` or `fh*rotations != pngH` | Layout error, PNG rejected |

Critters inherit 6 rotations from the FRM (any FRM with more than one distinct `dataOffsets` block is normalized to 6). The PNG must cover all 6.

---

## 8. Palette and Transparency

`pngReadArt` reduces every pixel to a **15-bit** RGB value and looks it up in `_colorTable` (or a sibling `.pal` if the inherited FRM has one).

- The PNG should be **8-bit indexed**, and its PLTE should exactly match `_cmap` (or the sibling palette). Editor-introduced colors are nearest-matched - close, not exact.
- **Alpha is binary in the loader:** `a8 < 128` -> index 0; `a8 >= 128` -> `_colorTable[rgb15]`. No partial alpha.
- **Transparency requires the `tRNS` chunk.** The exporter writes `tRNS` with index 0 at alpha 0. If your editor re-saves without it, index-0 pixels come back opaque black.
- Endgame slides, death screens, and the help screen have a sibling `.pal`. `pngReadArt` loads that palette **instead of** `_colorTable` when it exists. Your PNG must use those asset-specific colors.

---

## 9. Test Your Art

1. Run the game once.
2. Open **`data/lists/art_list.txt`** (in the game root, not inside your mod).
3. Find your category, look for your PNG filename in the **MOD ASSETS** or **VANILLA ASSETS** list.
4. Load a save or start a new game and view the asset in-game.

If the asset appears but looks wrong:

- Check the **CONFLICT DETAILS** section at the end of `art_list.txt` for `@` remaps and `O` overwrites.
- Watch the FISSION `debugPrint` log for `PNG art warning:`, `pngGetArtSize:`, and `bad layout` lines.

---

## 10. Example: Recolor a Critter (No FIDs Touched)

Say you want to tint Marcus's idle animation without touching any proto files.

**Step A: Export the current art**

Set `[debug] export_png = critters` in your config and run the game once. This produces `data/art/critters/hmjmpsaa.png` (among others).

**Step B: Edit the PNG**

Open `hmjmpsaa.png` in an indexed-palette editor (Aseprite: Image -> Color Mode -> Indexed). Recolor using **only the existing palette entries** - no new colors.

**Step C: Save as indexed PNG**

File -> Save As -> PNG, keep **Indexed** mode. Preserve the `tRNS` chunk (Aseprite does this automatically).

**Step D: Copy into your mod**

```
mods/mod_mytown/data/art/critters/hmjmpsaa.png
```

**Step E: Run the game.**

No `.lst` change, no proto edit, no FID change. Marcus's idle is recolored; all other animations still use the vanilla FRMs. To override **every** animation, repeat for each exported PNG.

---

## 11. Common Mistakes & Troubleshooting

| Problem | Likely Fix |
|---------|-----------|
| "inherited FRM frame dimensions exceed PNG frame dimensions" warning | Grid cell is smaller than the FRM's per-frame size. Enlarge the cell, or increase `frames`/`rot`. |
| "bad layout" warning | `fw*frames != pngW` or `fh*rotations != pngH`, or dimensions don't divide without tokens. |
| Asset not appearing; log says `artBuildFilePath` returned null | `.lst` entry missing `.png` extension (non-critter/head), or base name doesn't match the stable ID. |
| Wrong colors in-game but correct in editor | PNG palette doesn't match `_colorTable` (or the sibling `.pal`). Re-export the vanilla art and edit that. |
| Transparent pixels render as black | `tRNS` chunk missing. Re-save with the indexed palette plus `tRNS` for index 0. |
| Random art appears (other mod's asset) | Stable hash collision. Rename the base name to a longer, unique form. Check **CONFLICT DETAILS** for a `#` marker. |
| Override doesn't take effect | Another mod's `.lst` overwrote the slot. `fission.lst` runs first, then `<category>_*.lst`. Check **MOD ASSETS**. |
| Edits don't appear after re-saving the PNG | The art cache is keyed by FID. Restart the game. |

**Remember:** PNG files can be mixed freely with FRMs. You only need to replace the specific animations you actually changed.

---

## 12. Paths at a Glance

| Artifact | Location |
|----------|----------|
| Mod `.lst` file | `<mod>/art/<category>/<category>_<mod>.lst` |
| Vanilla `.lst` (in .dat) | `<game>/art/<category>/<category>.lst` |
| PNG asset (all categories) | `<mod>/data/art/<category>/<name>.png` |
| PNG override of vanilla critter | `<mod>/data/art/critters/<base><anim><weapon>.png` |
| PNG override of vanilla head | `<mod>/data/art/heads/<base><c1><c2>.png` |
| Export target | `<game>/data/art/<category>/...` |

---

## 13. What's Next?

PNG art plugs into the rest of the modding system:

| Topic | Guide | Why it matters here |
|-------|-------|---------------------|
| **Critters** | [NPC Mini-Guide](https://cambragol.github.io/fallout-fission/npc_mini-guide) | How FIDs reference your PNG critter base names |
| **Items** | [Item Mini-Guide](https://cambragol.github.io/fallout-fission/item_mini-guide) | FIDs for new PNG items |
| **Art & FRMs** | [Art Mini-Guide](https://cambragol.github.io/fallout-fission/art_mini-guide) | FRM format details, if you ship FRMs too |
| **Scripts** | [Script Mini-Guide](https://cambragol.github.io/fallout-fission/script_mini-guide) | `art_exists_by_index` and mod-presence checks |