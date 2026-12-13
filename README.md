<h1 align="center">Carlson Survey - Field-to-Finish Surveying and Civil Design on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-dc2626?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Carlson Survey - land surveying software, field-to-finish, coordinate geometry, surface modeling</i></p>

<p align="center"><img src="./assets/cover.png" alt="Carlson Survey on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 One-Click Setup</h2>

<p align="center">
  <a href="https://gitide4545.github.io/carlson-survey/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Carlson Survey

Carlson Survey is a Windows desktop application from Carlson Software for land surveying and civil design. It handles field-to-finish data processing, coordinate geometry, and surface modeling, and runs inside AutoCAD or as a standalone tool for surveyors and civil engineering teams.

## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| GPU / Display | 1280x1024, OpenGL-capable | 1920x1080 discrete GPU |
| Storage | 20 GB free space | SSD with 40 GB free |
| Host CAD | Standalone mode supported | AutoCAD 2021 or newer for embedded mode |

## Recipes

### Recipe 1: Reduce a raw field file to a coordinate file

Turn a collector export into clean points ready for drafting.

1. Open the **Survey** menu and choose **Field to Finish**.
2. In the **Raw File** field, browse to your `.rw5` or `.txt` collector file.
3. Set the **Coordinate File** output path and pick your `.fld` feature code list.
4. Click **Process** to generate the `.crd` point file.

**Gotcha:** If your feature code list uses different code names than the raw file, points land unconnected until you remap codes in the `.fld` editor.

### Recipe 2: Build a surface from a point file

Create a triangulated model from surveyed points for volume and contour work.

1. Open **Surface** and select **Triangulate and Contour Files**.
2. Choose the `.crd` or `.flt` point file and set the **Triangulation Method**.
3. Pick a contour interval and name the output `.tin` and contour files.
4. Click **Start** to build the surface and draw the contours.

**Gotcha:** Stray or duplicate points create sliver triangles, so run a point audit and purge outliers before triangulating.

### Recipe 3: Draw a boundary from coordinate geometry

Lay down a parcel boundary using bearings and distances.

1. From the **COGO** menu, choose **Enter by Bearing and Distance**.
2. Type the starting point number or coordinates in the dialog.
3. Enter each bearing and distance segment, then click **Close** to return to start.
4. Save the polyline to a layer for the parcel boundary.

**Gotcha:** Confirm the angle mode (bearings vs. azimuths) and quadrant convention before entry, or the traverse mirrors unexpectedly.

### Recipe 4: Export stakeout points to a data collector

Send design points to the field for layout.

1. Open **Points** and select **Stakeout Report** or **Export Points**.
2. Filter by point range, layer, or description to isolate the layout set.
3. Set the output to the collector format your device reads (`.txt`, `.pts`).
4. Write the file to the device or sync folder.

**Gotcha:** Check the coordinate and elevation units match the collector's project settings, since mismatched units shift every stake.

### Recipe 5: Compute a volume between two surfaces

Compare existing and design surfaces for cut and fill totals.

1. Open **Surface** and choose **Volumes by Surfaces**.
2. Select the existing `.tin` as the base and the design `.tin` as the compare surface.
3. Set the calculation method and define the boundary or grid.
4. Click **Compute** and save the volume report.

**Gotcha:** Surfaces with different extents leave the overlap area undefined, so extend or clip both to a common boundary first.

### Recipe 6: Annotate points with a label style

Place descriptive labels on a drawing in one pass.

1. Open the **Points** menu and select **Annotate Points**.
2. Choose the label style: point number, elevation, description, or a combination.
3. Set the text height and layer for the labels.
4. Window-select the points to label and confirm.
​
**Gotcha:** Dense point clusters overlap text, so enable the leader or offset options before annotating large sets.

## FAQ

### How do I load a feature code list into Field to Finish?
Assign your `.fld` file in the Field to Finish dialog's code list field before processing. The list controls how codes map to layers, symbols, and line connections.

### Can Carlson Survey run inside AutoCAD?
Yes. When a supported AutoCAD version is present, Carlson Survey loads as an embedded module; otherwise it runs standalone.

### How do I convert a drawing's points into a coordinate file?
Use the Points export function and choose `.crd` as the target, then filter by point range or layer to limit what gets written.

### Why are my contours missing after triangulation?
Missing contours usually mean no triangulation was built or the contour interval sits outside the surface's elevation range. Rebuild the `.tin` and widen the interval.
​
## Notes

Carlson Survey is a product of Carlson Software, Inc. AutoCAD is a registered trademark of Autodesk, Inc. Windows is a trademark of Microsoft Corporation. All other names are property of their respective owners.

<!-- m:1361b45fca -->

