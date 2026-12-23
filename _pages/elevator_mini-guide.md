---
layout: modpage
title: Elevator Mini-guide
include_in_header: false
include_in_footer: false
---

# FISSION Elevator Mini-Guide
> Configure Existing Elevators, Add Explicit Elevators, and Create Automatic Elevators

FISSION loads elevator definitions from configuration files. You can change individual properties of existing elevators, add new scripted elevators, or let FISSION find and connect elevator shafts automatically from the scenery placed on your maps.

This guide assumes you already have a working FISSION mod folder, such as `mods/mod_mytown/` (see the Quick Start Guide).

---

## 1. The Elevator Files

FISSION uses a main elevator definition file supplied with the game:

- Fallout 2: `data/elevators.txt`
- Fallout 1: `data/fallout1/elevators.txt`

A mod can add or override elevator definitions with its own file:

- `mods/mod_mytown/data/elevators_mytown.cfg`

Replace `mytown` with your mod's internal name. For example, if your mod's internal name is `vaultproject`, the file should be `elevators_vaultproject.cfg`.

FISSION loads elevator settings in this order:

1. The built-in `elevators.txt` definitions.
2. The legacy sfall `elevator.ini` file, when configured in `fission.cfg`.
3. Enabled mods' `elevators_<modname>.cfg` files, in mod load order.

A later mod can override properties supplied by an earlier mod when both target the same existing elevator with `LegacyId`. A property that the later mod does not specify is left unchanged.

> **Compatibility:** The original sfall `elevator.ini` format is still supported. Its settings are read separately from the newer FISSION elevator files; see [Legacy sfall `elevator.ini` compatibility](#7-legacy-sfall-elevatorini-compatibility).

---

## 2. How Explicit Elevator Definitions Work

The main file and each mod file use an INI-style format. Numeric sections such as `[00]`, `[01]`, and `[02]` define explicit elevators or overrides.

Here is a small example of a two-stop elevator definition:

```ini
[00]
Name=My Town Elevator
BackgroundFrm=148
PanelFrm=-1
LevelCount=2
Level1Label=1
Level1Map=MYTOWN_MAP
Level1Elevation=0
Level1Tile=12345
Level2Label=2
Level2Map=MYTOWN_MAP
Level2Elevation=1
Level2Tile=23456
```

Each setting means:

| Setting | Meaning |
|---------|---------|
| `LegacyId` | Targets an existing elevator ID. In a mod file, its presence makes the section an override rather than a new elevator. |
| `Name` | A readable name for the elevator definition. |
| `BackgroundFrm` | Interface artwork ID for the main elevator screen. |
| `PanelFrm` | Interface artwork ID for the button-panel overlay. Use `-1` for no separate panel. |
| `LevelCount` | Number of destinations in this elevator. The normal selector supports up to four. |
| `LevelXLabel` | The label shown/used for that destination, such as `1`, `2`, or `G`. |
| `LevelXMap` | The map's `lookup_name`, as defined in the map list. |
| `LevelXElevation` | Which elevation of that map to use. |
| `LevelXTile` | The arrival tile on that map. |
| `GaugePositionForLevelX` | Optional starting gauge position when entering the elevator from that logical level. See [Gauge position overrides](#5-gauge-position-overrides). |

`Level1Map` must use the map's lookup name, not its `.map` filename. For example, if your map definition has `lookup_name = MYTOWN_MAP`, use `Level1Map=MYTOWN_MAP`.

Background and panel artwork IDs can be found in FISSION's `art_list.txt` report.

---

## 3. Override an Existing Elevator

To change an existing elevator, add a numeric section to your mod's `elevators_<modname>.cfg` file and set `LegacyId` to the ID of the elevator you want to override.

**When `LegacyId` is present, the section is a property-by-property override.** You only need to include the settings you want to change. Every omitted setting keeps its current value. You do not need to repeat the elevator's name, artwork, floor count, or destination data unless you want to change them.

For example, to change only the background and one floor's starting gauge position on elevator ID 8:

```ini
[08]
LegacyId=8
BackgroundFrm=146
GaugePositionForLevel1=2
```

This changes only `BackgroundFrm` and `GaugePositionForLevel1`. All other properties of elevator 8 remain as they were.

You can also change several properties at once:

```ini
[08]
LegacyId=8
Name=My Replacement Elevator
BackgroundFrm=148
PanelFrm=-1
LevelCount=2
Level1Label=1
Level1Map=MYTOWN_MAP
Level1Elevation=0
Level1Tile=12345
Level2Label=2
Level2Map=MYTOWN_MAP
Level2Elevation=1
Level2Tile=23456
```

Any combination of the definition properties can be supplied in an override, including individual floor properties such as `Level2Tile` or `Level3Elevation`.

### `LegacyId` and section names

The numeric section name is a label for that definition within your mod file. **`LegacyId` is what identifies the existing elevator being overridden.** For clarity, a mod can use a section such as `[08]` with `LegacyId=8`, but the section number itself does not select the target elevator.

A section with `LegacyId` is treated as an override. If the specified ID does not identify an existing elevator, the override is not applied.

---

## 4. Add a New Explicit Elevator

To add an elevator with fixed destinations, create a numeric section and leave out `LegacyId`:

```ini
[00]
Name=My Secret Lift
BackgroundFrm=148
PanelFrm=-1
LevelCount=2
Level1Label=B
Level1Map=MYTOWN_MAP
Level1Elevation=0
Level1Tile=12345
Level2Label=G
Level2Map=MYTOWN_MAP
Level2Elevation=1
Level2Tile=23456
```

A new elevator must have a complete definition: `Name`, `BackgroundFrm`, `PanelFrm`, `LevelCount`, and the label, map, elevation, and tile for each destination.

FISSION creates a stable ID for the new elevator using your mod's internal name and the numeric section name. You do not need to choose an ID yourself.

Use a different numeric section for each new elevator in the same mod file, for example `[00]`, `[01]`, and `[02]`.

### Mixing new elevators and overrides

A mod file can contain new elevators and overrides side by side. For example:

```ini
[00]
Name=My First New Elevator
BackgroundFrm=148
PanelFrm=-1
LevelCount=2
Level1Label=1
Level1Map=MYTOWN_MAP
Level1Elevation=0
Level1Tile=12345
Level2Label=2
Level2Map=MYTOWN_MAP
Level2Elevation=1
Level2Tile=23456

[01]
Name=My Second New Elevator
BackgroundFrm=148
PanelFrm=-1
LevelCount=2
Level1Label=G
Level1Map=MYTOWN_MAP
Level1Elevation=0
Level1Tile=13579
Level2Label=1
Level2Map=MYTOWN_MAP
Level2Elevation=1
Level2Tile=24680

[08]
LegacyId=8
GaugePositionForLevel1=2
```

Here, `[00]` and `[01]` add new elevators. `[08]` changes only the specified property of existing elevator ID 8. The sections do not need to be consecutive, and their position in the file does not determine which existing elevator is overridden; `LegacyId` does that.

---

## 5. Gauge Position Overrides

Use `GaugePositionForLevelN` to set the initial gauge position shown when the player enters an elevator from a particular logical level.

The `N` refers to the level entry in the elevator definition:

- `GaugePositionForLevel1` applies when entering from the first defined level.
- `GaugePositionForLevel2` applies when entering from the second defined level.
- And so on.

The gauge position value is zero-based: `0` is the first position, `1` is the second, `2` is the third, and `3` is the fourth. Use a value that is valid for the elevator's number of levels.

For example, this three-level override deliberately changes the starting gauge position for each floor:

```ini
[10]
LegacyId=10
GaugePositionForLevel1=2
GaugePositionForLevel2=0
GaugePositionForLevel3=1
```

The result is:

| Player enters from | Initial gauge position |
|--------------------|------------------------|
| Level 1 | Third position (`2`) |
| Level 2 | First position (`0`) |
| Level 3 | Second position (`1`) |

You can specify only the floors that need a different starting position. For example:

```ini
[10]
LegacyId=10
GaugePositionForLevel1=2
```

The other floors keep their existing behaviour.

These settings change the selector's **initial gauge position only**. They do not change a destination's map, map elevation, or arrival tile.

An explicit `GaugePositionForLevelN` setting takes precedence over the built-in Fallout 1/2 gauge adjustments and any legacy sfall gauge adjustment for that starting level. If no explicit setting is supplied for a level, the normal compatibility adjustments remain in effect.

You do not need to configure the original game's special gauge behaviour in `elevators.txt`. FISSION handles those compatibility details internally. In particular, the Fallout 1 Glow elevator's original adjustment is handled by the engine; it does not need `GaugeAdjust...` entries in the Fallout 1 definitions.

> **Important:** Do not put the old `GaugeAdjust...` or `Fallout2DefaultGaugeAdjust...` settings in the new `elevators.txt` or `elevators_<modname>.cfg` files. Use `GaugePositionForLevelN` for new FISSION definitions. The old sfall adjustment keys remain available only through the legacy `elevator.ini` compatibility path described below.

---

## 6. Add an Automatic Elevator

Automatic elevators are different from explicit elevators. Instead of listing every destination and arrival tile, you place the elevator scenery on the map and let FISSION find the matching floors.

To make a scenery type eligible, add an `AutomaticElevator` section to `elevators.txt` or to a mod's elevator configuration file:

```ini
[AutomaticElevator:elevator]
BackgroundFrm2Buttons=148
PanelFrm2Buttons=-1
BackgroundFrm3Buttons=148
PanelFrm3Buttons=150
BackgroundFrm4Buttons=148
PanelFrm4Buttons=151
```

The name after `AutomaticElevator:` is the scenery artwork's **base filename**, without `.frm` or `.png`. For example, use `velev03`, not `velev03.frm`.

Artwork names are matched without regard to upper- or lowercase. The same declaration works whether the game loads the scenery graphic from an FRM or PNG file.

### Button artwork settings

Each button count can have its own background and panel:

| Setting | Used when the elevator has |
|---------|-----------------------------|
| `BackgroundFrm2Buttons` | 2 destinations/buttons |
| `PanelFrm2Buttons` | 2 destinations/buttons |
| `BackgroundFrm3Buttons` | 3 destinations/buttons |
| `PanelFrm3Buttons` | 3 destinations/buttons |
| `BackgroundFrm4Buttons` | 4 destinations/buttons |
| `PanelFrm4Buttons` | 4 destinations/buttons |

The values are interface artwork IDs from `art_list.txt`, not filenames.

- If no background is assigned, FISSION uses the generic background FRM 148.
- Use `-1` for the generic background or for no separate panel.
- A panel is optional. The game still creates the clickable buttons when no panel overlay is used.
- An invalid artwork ID or an artwork file that cannot be loaded is ignored. A bad mod override will not replace a previously loaded valid setting.

**Important:** Do not leave an automatic elevator section completely empty. Add at least one setting so the section is retained by the configuration reader. For example, this declares an elevator type that uses the generic background and no custom panel:

```ini
[AutomaticElevator:velev03]
BackgroundFrm2Buttons=-1
```

### How automatic discovery works

Once the artwork is declared:

1. The player uses a scenery object with that artwork.
2. FISSION looks for matching elevator scenery across the map's elevations.
3. Existing scripted elevators are left alone. The automatic search ignores matching artwork near the original `elevstub` marker.
4. When several elevators are present, FISSION compares their positions and looks for a clear, nearest match on the other elevations.
5. FISSION builds a temporary elevator from the matching destinations and opens the normal elevator selector.

You do not need to add a script or list each floor's map and tile for an automatic elevator. FISSION calculates the landing tile from the elevator artwork.

If the map contains multiple shafts, keep the corresponding elevator scenery in roughly matching positions between elevations. If the positions are too far apart or the match is ambiguous, FISSION will refuse the automatic connection rather than guess and send the player to the wrong shaft.

---

## 7. Legacy sfall `elevator.ini` Compatibility

FISSION continues to load the original sfall `elevator.ini` file for compatibility with existing mods, including mods such as RPU. The file path is configurable in `fission.cfg`.

This is a separate compatibility path. Keep existing sfall settings in `elevator.ini`; do not copy the old gauge-adjustment keys into the newer `elevators.txt` or `elevators_<modname>.cfg` files.

The legacy parser continues to support the original elevator settings, including:

- `MainFrm` and `ButtonsFrm` for the elevator background and panel.
- `ButtonCount` for legacy custom elevator entries.
- `ID1` through `ID4`, `Elevation1` through `Elevation4`, and `Tile1` through `Tile4` for destinations.
- `Image` for reusing another elevator's appearance, floor count, and floor labels.
- `GaugeAdjust1...` and `GaugeAdjust2...` for the two legacy gauge adjustment rules.

A legacy gauge rule can use a minimum elevation, a maximum elevation, and an adjustment amount. The minimum and maximum are optional; the amount is the value added to the gauge elevation when the rule matches.

For example, the legacy format can contain:

```ini
[4]
GaugeAdjust1MinElevation=4
GaugeAdjust1MaxElevation=4
GaugeAdjust1Amount=-2
```

In Fallout 2, the legacy gauge rules are applied additively with FISSION's built-in elevator-specific compatibility adjustments. The shared Fallout 2 adjustment is then applied in its original order. An explicit FISSION `GaugePositionForLevelN` setting takes precedence for the corresponding starting level.

The old shared `[Settings]` keys `Fallout2DefaultGaugeAdjustMinElevation` and `Fallout2DefaultGaugeAdjustAmount` are no longer needed in FISSION's `elevators.txt`; the original Fallout 2 shared adjustment is handled internally.

---

## 8. Organise Your Mod's Elevator File

Your mod's elevator file can contain:

- Numeric sections for new explicit elevators.
- Numeric sections with `LegacyId` for partial or complete overrides of existing elevators.
- `AutomaticElevator` sections for automatic elevator artwork.

Example location:

```text
mods/
└─ mod_mytown/
   └─ data/
      └─ elevators_mytown.cfg
```

An automatic elevator section can add a new scenery type or change only the artwork settings you need:

```ini
[AutomaticElevator:mytownlift]
BackgroundFrm2Buttons=148
PanelFrm2Buttons=5500
```

You do not need to repeat the other button-count settings. Values not supplied by your mod remain as they were in the base file or an earlier mod.

A single file can mix new elevators and overrides. For example, you can use `[00]`, `[01]`, and `[02]` for new elevators, then `[08]` with `LegacyId=8` to change an existing elevator. Choose a unique numeric section name for each definition in your mod file.

---

## 9. Test Your Elevators

1. Run FISSION with your mod enabled.
2. Check that the file is in `mods/mod_<modname>/data/` and is named `elevators_<modname>.cfg`, using the mod's internal name.
3. For a new explicit elevator, make sure the section has a complete definition and does not contain `LegacyId`.
4. For an override, make sure the section contains the correct `LegacyId`. Include only the properties you want to change.
5. Enter a map containing the elevator and check the selector's destinations, initial gauge position, and artwork.
6. Test travel in both directions and try each shaft separately if the map has more than one.

### Quick Troubleshooting

| Problem | Likely Fix |
|---------|-------------|
| Automatic elevator is ignored | Check that its `AutomaticElevator:` section uses the artwork name without `.frm` or `.png`, and contains at least one setting. |
| Elevator opens with the generic background | No valid custom background is assigned for that button count. Check the ID in `art_list.txt` and make sure the interface artwork file is available. |
| Panel does not appear | Check `PanelFrmXButtons`. Use a valid interface artwork ID, or `-1` for no panel. |
| Elevator is found, but the wrong shaft is selected or no connection is made | Check that the elevator scenery is positioned consistently between elevations. Ambiguous or distant matches are rejected. |
| Explicit elevator does not load | Check that the section is numeric, `LevelCount` is valid, and every destination in the new definition has a label, map lookup name, elevation, and tile. |
| Existing elevator does not change | Check that the mod section includes the correct `LegacyId`, and that the mod file uses the correct internal-name suffix. |
| Gauge starts at the original position | Check that `GaugePositionForLevelN` is in a section with the correct `LegacyId`, and that `N` matches the floor's position in that elevator definition. |
| Old sfall gauge adjustment is not applied | Check that the setting is in the configured legacy `elevator.ini`, not in `elevators.txt` or the new mod `.cfg` file. |

---

## 10. Important Notes

- Built-in definitions load first, followed by the configured legacy sfall `elevator.ini`, then enabled mods in mod load order.
- Use `LegacyId` in a mod section to override an existing elevator. Each supplied property replaces that property; omitted properties remain unchanged.
- Leave `LegacyId` out when adding a new explicit elevator. New elevators require complete definitions and receive stable IDs generated from the mod's internal name and section name.
- Numeric section names identify definitions within a mod file. For an override, `LegacyId` identifies the existing elevator being changed.
- A mod file can mix new explicit elevators, partial or complete overrides, and automatic elevator artwork settings.
- Use `GaugePositionForLevelN` for new FISSION gauge-position overrides. Keep old `GaugeAdjust...` settings in the legacy sfall `elevator.ini` for compatibility.
- Automatic elevator artwork names do not include the file extension. Background and panel settings use numeric interface artwork IDs.
- Keep your mod's internal name consistent with the name used in `elevators_<modname>.cfg`.

That's it! You can now adjust individual properties of original elevators, add your own fixed-destination elevators, preserve older sfall elevator configurations, or create automatic elevator shafts by placing matching scenery on your maps.
