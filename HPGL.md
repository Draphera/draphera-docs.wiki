# HPGL for Apparel (PLT)

## Scope of This Document
This documentation focuses **exclusively on the HPGL subset used in the apparel and fashion CAD industry** for **geometric output** (outlines, internal lines, notches, drill holes, markers, etc.).  

It does **not** cover:
- text/label handling
- HPGL/2-specific features
- vendor-specific extensions

Those aspects are documented separately (e.g. in *HPGL/2 for Apparel* or *Vendor-Specific Plotter Formats*).

---

## Overview
HPGL (Hewlett-Packard Graphics Language) is used in the apparel industry primarily as a **geometric plotting language** for:

- pattern outlines  
- internal construction lines  
- notches  
- drill holes  
- marker plotting  

Most `.plt` files in this context contain a **restricted geometric subset** of HPGL, without text or advanced layout features.

---

## Technical Specification (Apparel Geometry)

### Coordinate System
- 2D Cartesian system  
- Origin typically at bottom-left  
- Units: **plotter units (PU)**  
  - Common apparel mappings:  
    - 40 PU = 1 mm  
    - 1016 PU = 1 inch  
- Absolute mode (`PA`) is usually the default after `IN`  
- Coordinates may be provided as single pairs or as lists

### Command Syntax Notes
- Commands are two uppercase letters  
- Parameters follow immediately (no space required)  
- Commands end with `;`  
- `PU` and `PD` accept **multiple coordinate pairs**  
- Whitespace is generally ignored  

---

# HPGL Commands Used in Apparel (Geometry Only)

## 1. Movement & Drawing
| Command | Meaning | Apparel Usage |
|--------|---------|----------------|
| `IN` | Initialize | Always at file start |
| `PU x,y` | Pen Up | Move without drawing |
| `PD x,y` | Pen Down | Draw outlines and internal lines |
| `PA` | Absolute Coordinates | Default mode in most outputs |
| `PR` | Relative Coordinates | Used by some legacy systems |
| `VS n` | Velocity Select | Used by cutters to control speed (device-dependent) |

## 2. Pen & Line Control
| Command | Meaning | Apparel Usage |
|--------|---------|----------------|
| `SP n` | Select Pen | Used to separate outline vs internal vs technical lines |
| `LT` | Line Type | Dashed, dotted, internal lines |
| `PW` | Pen Width | Rare but supported by some plotters |

## 3. Pattern-Specific Geometry
| Command | Meaning | Apparel Usage |
|--------|---------|----------------|
| `CI r` | Circle | Drill holes |
| `AA x,y,angle` | Arc Absolute | Curved segments, notches, arcs |
| `AR x,y,angle` | Arc Relative | Less common |
| `EA x1,y1,x2,y2` | Edge Rectangle | Bounding boxes, piece frames |
| `RA x1,y1,x2,y2` | Filled Rectangle | Rare in apparel plotting |

## 4. Plotter Control
| Command | Meaning | Apparel Usage |
|--------|---------|----------------|
| `DF` | Default Settings | Reset state |
| `PG` | Page Eject | End of plotting page |
| `SC` | Scale | Used by some CAD systems to normalize units |

---

# Commands Not Used in This Apparel HPGL Profile

The following commands are part of the official HPGL specification but are **not considered part of the apparel HPGL geometric profile** described here:

| Command | Reason Excluded |
|---------|------------------|
| `LB` | Label/Text – handled in HPGL/2 or vendor-specific formats, not in this geometric profile |
| `SI` | Character Size – text-related |
| `DI` | Text Direction – text-related |
| `RO` | Coordinate rotation – apparel uses fixed orientation |
| `IP` | Input P1/P2 – digitizing handled differently in apparel workflows |
| `IW` | Input Window – not used in plotting geometry |
| `FT` | Fill Type – apparel focuses on outlines, not filled areas |
| `PT` | Pen Thickness – rarely used, device-specific |
| `CO` | Comment – ignored by most apparel devices |
| `WG` | Write Graphics – not relevant in this context |

Text, labels, and advanced layout are documented separately under **HPGL/2 for Apparel** or **Vendor Extensions**.

---

# Common Issues in Apparel HPGL (Geometry)

- inconsistent PU/mm scaling between systems  
- missing `PU` before `PD`, causing unintended strokes  
- arcs (`AA`/`AR`) with invalid or negative angles  
- drill holes represented inconsistently (`CI` vs tiny `PD` loops)  
- vendor-specific use of `SP` and `LT` to encode semantics (outline vs internal vs notch)  

---

# Draphera Interpretation
Draphera implements an **apparel-focused geometric HPGL parser**:

- automatic unit detection based on garment-scale heuristics  
- reconstruction of `PU`/`PD` sequences into clean polylines  
- conversion of `AA`/`AR` arcs into parametric curves or segmented approximations  
- normalization of `CI` drill holes into a standard internal representation  
- interpretation of `SP`/`LT` as semantic layers (outline, internal, technical)  
- device- and vendor-specific quirks auto-corrected when possible  

---

# Validation Rules
- non-numeric coordinates → blocking error  
- `PD` without a preceding `PU` → auto-fix + warning  
- invalid arc radius or angle → error  
- bounding box outside garment scale → scale warning  
- unsupported commands (outside this profile) → ignored with log entry  

---

# Examples

### Typical Apparel HPGL Snippet (Geometry Only)
`IN;
SP1;
PA;
PU0,0;
PD1000,0;
PD1000,500;
PD0,500;
PD0,0;
PU;
SP2;
PU200,200;
CI10;`

---


### Interpretation
- `SP1` → outline layer  
- `SP2` → technical/auxiliary layer  
- closed polyline → pattern piece boundary  
- `CI10` → drill hole  

---

# References
- HPGL Programmer’s Manual (Hewlett-Packard, 1985)  
- HPGL/2 and RTL Reference Guide  
- Apparel industry reverse-engineering notes  
- Draphera internal documentation  
