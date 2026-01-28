# HPGL Handbook
_Draphera Technical Handbook Series — Apparel Geometry Edition_

This handbook defines the complete HP‑GL command profile relevant to the apparel and fashion CAD industry.
It is part of the **Draphera Handbook Series**, a collection of technical documents covering all major CAD and plotting formats used in patternmaking.

The goal is to provide a **clear, authoritative, and apparel‑focused reference** — a practical handbook for engineers, developers, and anyone working with HP‑GL in garment workflows.

***

## Master Index HPGL
_A complete ledger of HP‑GL commands — apparel‑focused_

### 0. System & Initialization
* IN – Initialize
* DF – Default settings
* PG – Page eject
* SP – Select pen

### 1. Coordinate System & Positioning
* PA – Plot absolute
* PR – Plot relative
* IP – Input P1/P2
* IW – Input window
* SC – Scale

### 2. Movement & Drawing
* PU – Pen up
* PD – Pen down
* VS – Velocity select
* LT – Line type
* PW – Pen width
* CI – Circle
* AA – Arc absolute
* AR – Arc relative
* EA – Edge rectangle
* RA – Filled rectangle

### 3. Text & Labels
_(HP‑GL commands, but excluded from apparel geometry)_
* LB – Label
* SI – Character size
* SL – Character slant
* DI – Text direction
* CP – Character plot
* DT – Define terminator

### 4. Fill, Patterns & Hatching
* FT – Fill type
* FP – Fill polygon
* PM – Polygon mode
* EP – Edge polygon
* PT – Pen thickness

### 5. Device Control & Status
* OH – Output hard clip limits
* OP – Output P1/P2
* OW – Output window
* CO – Comment
* RQ – Request status
* RS – Request state
* WG – Write graphics

### Draphera HP‑GL Support Table
_Support status for VISION/BEAST in apparel workflows_

| Command | Support     | Notes                | Apparel Relevance   |
|---------|-------------|----------------------|----------------------|
| IN      | ✔ Full      | Resets state         | Always present       |
| DF      | ✔ Full      | Normalizes defaults  | Common               |
| PG      | ✔ Full      | Page boundary        | Frequent             |
| SP      | ✔ Full      | Semantic layers      | Crucial              |
| PA      | ✔ Full      | Absolute mode        | Core geometry        |
| PR      | ✔ Partial   | Auto‑converted to PA | Legacy CADs          |
| IP      | ✖ Ignored   | Digitizing only      | Not used             |
| IW      | ✖ Ignored   | Input window         | Not used             |
| SC      | ✔ Partial   | Unit detection       | Vendor‑specific      |
| PU      | ✔ Full      | Movement             | Core                 |
| PD      | ✔ Full      | Drawing              | Core                 |
| VS      | ✔ Partial   | Cutter speed         | Rare                 |
| LT      | ✔ Partial   | Semantic hint        | Vendor‑dependent     |
| PW      | ✔ Partial   | Normalized/ignored   | Rare                 |
| CI      | ✔ Full      | Drill holes          | Crucial              |
| AA      | ✔ Full      | Arc geometry         | Common               |
| AR      | ✔ Partial   | Converted to AA      | Less common          |
| EA      | ✔ Full      | Bounding boxes       | Some CADs            |
| RA      | ✔ Partial   | Treated as EA        | Rare                 |
| LB      | ✖ Ignored   | Text                 | Excluded             |
| SI      | ✖ Ignored   | Text                 | Excluded             |
| SL      | ✖ Ignored   | Text                 | Excluded             |
| DI      | ✖ Ignored   | Text                 | Excluded             |
| CP      | ✖ Ignored   | Text                 | Excluded             |
| DT      | ✖ Ignored   | Text                 | Excluded             |
| FT      | ✖ Ignored   | Fill                 | Not used             |
| FP      | ✖ Ignored   | Fill                 | Not used             |
| PM      | ✖ Ignored   | Polygon mode         | Not used             |
| EP      | ✖ Ignored   | Edge polygon         | Not used             |
| PT      | ✖ Ignored   | Pen thickness        | Device‑specific      |
| OH      | ✖ Ignored   | Hard clip            | Not relevant         |
| OP      | ✖ Ignored   | Output P1/P2         | Not relevant         |
| OW      | ✖ Ignored   | Output window        | Not relevant         |
| CO      | ✔ Partial   | Logged but ignored   | Sometimes present    |
| RQ      | ✖ Ignored   | Status request       | Not used             |
| RS      | ✖ Ignored   | State request        | Not used             |
| WG      | ✖ Ignored   | Write graphics       | Not used             |
