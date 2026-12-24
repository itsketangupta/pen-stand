# Pen stand

A desktop organizer modeled in Onshape for pens and stationery.

## CAD preview

![Pen stand rendered from the supplied STEP model](images/pen-stand-cad-preview.png)

![Four printable sections](images/pen-stand-print-sections.png)

The supplied STEP export contains one fused solid. The included print set divides that body into four sections for a desktop printer; the cuts do not create separate removable drawer bodies. A CAD export with separate drawer solids is needed for moving drawers.

## Print files and assembly

The four files are in `print-parts/`:

- `Pen_stand_section_Q1.stl`
- `Pen_stand_section_Q2.stl`
- `Pen_stand_section_Q3.stl`
- `Pen_stand_section_Q4.stl`

All sections fit a 220 x 220 x 250 mm build area. Glue the flat cut faces with cyanoacrylate or epoxy. The split files have no alignment pins.

## Material and print estimate

The four sections use about **1829.0 g** of PLA and take about **146.46 hours** to print one after another. Estimated filament cost is **INR 1736 to INR 2778**. The estimate covers filament only; power, labor, supports and adhesive are excluded.

CuraEngine 5.14.1 estimate: 220 x 220 x 250 mm bed, 0.4 mm nozzle, 1.75 mm PLA, 0.2 mm layer, 2 walls, 20% infill, 4 top/bottom layers, supports off. Print times add each STL separately.

PLA price assumption checked 24 Dec 2026: INR 949/kg ([Aurum3D](https://www.aurum3d.com/product/aurum3d-pla-1-75mm-filament-1kg-white/)) to INR 1,519/kg ([Robocraze](https://robocraze.com/products/esun-pla-basic-1-75mm-1kg-3d-printing-filament-black-color)); excludes tax/shipping where applicable.

## Files

- `Part Studio 1 (1).step`: supplied CAD solid.
- `pen_stand.x_t`: Parasolid source export.
- `BOM.csv`: bill of materials and print estimate.
- `print-parts/`: four STL sections.
- `images/`: model-derived preview images.

## Original preview images

<img width="1443" height="905" alt="{C081A96E-325F-4B04-AEAE-8A13E90AEB5F}" src="https://github.com/user-attachments/assets/bf75201d-1892-4dc4-a5f4-4ce6e53d5b75" />
<img width="1500" height="897" alt="{CF71AC5F-FE14-4ED1-A247-3C345B04E9AF}" src="https://github.com/user-attachments/assets/edfcc58d-7bcd-4416-8c01-49b17d2ee9ad" />
<img width="1543" height="896" alt="{FA3EBD26-1E02-43EA-BAB0-5A02F49D29E8}" src="https://github.com/user-attachments/assets/b8c10468-6c18-45a8-bd4e-0cc1205890fb" />
<img width="1436" height="887" alt="{E0407FF4-07AA-4B81-B570-1C0189726BAE}" src="https://github.com/user-attachments/assets/2d713424-13ac-4373-86db-3bb81ce8ae81" />
<img width="1492" height="892" alt="{F0BB0BA8-F7CC-4A8B-927A-B3727D3DAB5F}" src="https://github.com/user-attachments/assets/22392bae-5145-4e41-84ed-392e422a410c" />
