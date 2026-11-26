

# DockWall

### A Modular Desk Organizer on the Wall

A custom 3D-printed storage system that turns the wall of a bookshelf into useful desk space.

**Designed in Autodesk Fusion 360 · Intended for 3D printing · STEP export included**

</div>

---

## Overview

<img width="570" height="507" alt="image" src="https://github.com/user-attachments/assets/3c849a8d-83b6-4ebf-b957-e225a7503c19" />

DockWall is a modular organizer designed to make better use of the vertical space beside a desk. This project is inspired by the Ikea SKADIS board. DockWall combines a multi-section mounting panel, separate connectors, and interchangeable accessories for everyday items such as pencils, a mouse, and headphones.

Instead of taking up more desktop area, DockWall moves storage to the wall of a nearby bookshelf. Its modular layout is intended to let accessories be repositioned as needs change.

## Features

- **Modular panel:** Six nominal 240 × 240 mm sections arranged in three columns and two rows.
- **Vertical storage:** Uses the side of a bookshelf instead of additional desktop space.
- **40 mm grid:** Intended 40 mm center-to-center spacing for accessory placement.(Dimensions of a SKADIS board)
- **Interchangeable accessories:** Includes a pencil bin, shelf, mouse tray, and headphone rack.
- **Separate connectors:** Custom connector bodies are designed to align and join the panel sections.
- **3D-printable design:** Intended for fused-filament fabrication using PLA.
- **No-drill mounting goal:** Designed for adhesive attachment to a suitable flat furniture surface, pending validation.
- **CAD interchange:** Modeled in Fusion 360 and exported as a STEP file.

## Design at a Glance

| Specification | Current design |
| --- | --- |
| Project name | DockWall |
| CAD software | Autodesk Fusion 360 |
| CAD exchange format | STEP |
| Intended manufacturing | FDM / fused-filament 3D printing |
| Intended material | PLA |
| Panel sections | 6 |
| Nominal section size | 240 × 240 mm |
| Intended overall panel size | 720 × 480 mm |
| Intended grid spacing | 40 mm center-to-center |
| Main body shell thickness | 3 mm |
| Intended mounting surface | Flat side of a wooden bookshelf |
| Mounting approach | Adhesive; validation pending |
| Verified load capacity | Not established |
| Physical fit testing | Pending |

## System Design

DockWall is made up of three main parts: the panel sections, panel connectors, and storage accessories.

### 1. Panel Sections

The panel provides the grid where compatible accessories attach. The intended full panel area is approximately **720 × 480 mm**, assembled from six 240 × 240 mm sections.

Splitting the panel into smaller sections is intended to make manufacturing and assembly more manageable than producing one oversized part. The main body shell thickness was revised to 3 mm during design development to balance material use and weight.

### 2. Connectors

Separate connector bodies are included to align and join the panel sections. Connector fit is important: too much clearance can allow movement, while too little can prevent assembly or damage the printed parts.

The connector count and fit should be confirmed against the final CAD model and assembly plan before manufacturing the full set.

### 3. Accessories

The current CAD export includes the following accessory designs:

| Accessory | Intended use |
| --- | --- |
| **Pencil Bin** | Pencils and lightweight stationery |
| **Shelf** | A small platform for compatible items |
| **Mouse Tray** | A dedicated place to store a computer mouse |
| **Headphone Rack** | Support for headphones when not in use |

These are the accessories currently represented in the design. Their final fit, usability, and load capacity have not yet been verified through physical testing.

Example:
<img width="1547" height="445" alt="Screenshot 2026-10-17 144808" src="https://github.com/user-attachments/assets/bddde43c-310c-476d-8237-4c8f60c8fc32" />

## CAD Files

### `DockWall.step`

`DockWall.step` is the current exported CAD file. STEP is a neutral CAD interchange format that transfers solid geometry between compatible CAD applications and manufacturing workflows.

The export contains multiple separately named solid bodies, including:

- `Connector1` through `Connector10`
- `Pencil_Bin`
- `Shelf`
- `Mouse_Tray`
- `Headphone Rack`
- Panel geometry

A STEP file can preserve separate solid bodies, but manufacturing services may interpret multi-body files differently. Before ordering a print, confirm that the provider can identify and manufacture the bodies separately as intended.

## Bill of Materials

[BOM](BOM.csv)
Hackclub will provide $65 but I am covering the rest


## Software and Tools

- **Autodesk Fusion 360** — CAD modeling and design revisions
- **STEP** — neutral CAD exchange format for manufacturing preparation
- **FDM 3D printing** — intended fabrication method
- **PLA filament** — intended printed material
- **GitHub** — project files, documentation, and version history


<div align="center">

</div>
