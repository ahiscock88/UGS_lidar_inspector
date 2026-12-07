# UGS Lidar & Raster Data Inspector

A single-file, browser-based geospatial metadata inspection tool built for the **Utah Geological Survey (UGS)** workflow. Drop in Digital Elevation Models (DEMs), GeoTIFF rasters, Esri ASCII grids, or ASPRS Lidar point clouds (`.las` / `.laz`) to inspect Horizontal & Vertical Coordinate Reference Systems (CRS), datums, Ground Sampling Distance (GSD), point cloud density, and maximum bare-earth DEM resolution—all locally in the browser with no backend server required.

---

## Features

### 1. Raster / DEM Inspector (`.tif`, `.tiff`, `.asc`)
* **Horizontal & Vertical CRS + Datums**: Decodes GeoTIFF `GeoKeyDirectoryTag` entries, embedded GDAL metadata, and optional companion `.prj` (OGC WKT1/WKT2) files to report planar/geographic frames, datums, ellipsoids, EPSG codes, and vertical height datums (e.g., NAVD88, NGVD29, EGM96, EGM2008, CGVD2013, and ellipsoidal heights).
* **Ground Sampling Distance (GSD) & Resolution**: Reports native pixel scales, checks pixel isotropy (`PixelIsArea` vs. `PixelIsPoint`), and converts projected units (meters, International feet, US Survey feet) or geographic degrees (arc-seconds) into true ground meters per pixel.
* **Interactive Surface Preview & Probe**: Renders downsampled DEM previews with selectable color ramps (**Hypsometric + Hillshade**, **Hypsometric Terrain**, **Analytical Hillshade**, **Viridis**, **Magma**, and **Grayscale**) along with a live hover/touch coordinate and elevation ($X, Y, Z$) readout.
* **Raw Metadata Inspection**: Lists all decoded GeoKeys with human-readable descriptions alongside raw WKT and GDAL metadata tags.

### 2. Point Cloud Inspector (`.las`, `.laz`)
* **Fast Header & VLR/EVLR Slicing**: Reads ASPRS LAS 1.0–1.4 Public Headers, Variable Length Records (VLRs), and Extended VLRs (EVLRs) via byte-range slicing so multi-gigabyte tiles can be inspected without exhausting browser memory.
* **Point Cloud Summary**: Displays total point counts, Point Data Record Format (PDRF), return count distributions, creation date, GPS time type, generating software, scale/offset precision, and 2D/3D bounding extents.
* **Point Density & Max DEM Resolution**: Computes aggregate point density, 1st-return pulse density, ground (ASPRS Class 2) density, Nominal Point Spacing (NPS), USGS 3DEP Quality Level (`QL0/QL1`, `QL2`, `QL3`), theoretical finest DSM cell size, practical **Maximum Bare-Earth DEM Resolution**, and a recommended standard GIS grid tier.
* **Interactive Canopy / Ground Return Slider**: Automatically measures the Class 2 ground return percentage on sampled uncompressed `.las` files, or lets you interactively adjust the estimated ground return percentage on compressed `.laz` and unclassified files.
* **Interactive Point Cloud Preview**:
  * **`.las` files**: Samples up to 65,000 evenly distributed points across the file to render a top-down preview colored by **Elevation ($Z$)**, **ASPRS Classification**, or **Intensity** with a live point probe.
  * **`.laz` files**: Displays a header return-number distribution chart and DEM feasibility summary.

### 3. Plain-Text Export & Local Privacy
* **`.txt` Report Export**: Copy the full structured metadata report directly to the clipboard or download it as a formatted `<filename>_metadata_report.txt` file.
* **Auto-Routing Drag & Drop**: Dropping any supported raster or point cloud file into either tab automatically switches to the appropriate inspector.
* **100% Local Execution**: Files are read directly from disk in your browser and are never uploaded to an external server.

---

## Supported File Formats

| Category | Extensions | Notes |
| :--- | :--- | :--- |
| **GeoTIFF / DEM** | `.tif`, `.tiff`, `.gtiff` | Supports standard GeoTIFF, BigTIFF, and Cloud Optimized GeoTIFF (COG). |
| **Esri ASCII Grid** | `.asc` | Parses ASCII grid headers and downsampled elevation surfaces. |
| **Point Clouds** | `.las`, `.laz` | Supports ASPRS LAS 1.0–1.4 headers, VLRs, and LAS 1.4 EVLRs. |
| **Companion Projection** | `.prj` | Drop alongside a raster or point cloud to supply external OGC WKT CRS definitions. |

---

## Getting Started

Because the entire application is self-contained inside `index.html`, no build step, package manager, or backend server is required.

### Run Locally
1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, or Safari).
3. Drag and drop your `.tif`, `.asc`, `.las`, or `.laz` file(s) into the upload zone.

### Host on GitHub Pages
1. Push `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose your `main` branch and `/ (root)` folder, and click **Save**.
4. Your live app will be published at `https://<your-username>.github.io/<repository-name>/`.

---

## Technical Architecture: Scripts, Libraries & Code Breakdown

The application is engineered as a single self-contained HTML file (`index.html`) combining lightweight CDN libraries with custom binary parsers, geodetic calculators, and Canvas rendering engines.

### External Scripts & CDN Dependencies
* **[GeoTIFF.js (`v2.1.3`)](https://geotiffjs.github.io/)** (`cdn.jsdelivr.net/npm/geotiff@2.1.3/dist-browser/geotiff.js`): Used via `GeoTIFF.fromBlob()` to read TIFF file directories, extract `GeoKeyDirectoryTag` metadata, read bounding boxes/pixel scales, and fetch downsampled raster previews via `image.readRasters()`.
* **[Tailwind CSS (Play CDN)](https://tailwindcss.com/)**: Handles responsive dark-mode layout and styling without a build pipeline.
* **[Lucide Icons](https://lucide.dev/)** (`unpkg.com/lucide@latest`): Renders crisp SVG interface icons.
* **[Google Fonts](https://fonts.google.com/)**: Loads `Inter` for UI readability and `JetBrains Mono` for coordinates, EPSG codes, and WKT blocks.

### Custom JavaScript Modules (Built into `index.html`)

1. **EPSG & ASPRS Reference Catalogs**
   * Lookup tables for linear units (EPSG `9001`, `9002`, `9003`, etc.), angular units (`9101`–`9104`), geographic datums/ellipsoids (WGS84, NAD83, NAD83(2011), NAD27, ETRS89), vertical datums (NAVD88, NGVD29, EGM96, EGM2008, CGVD2013), Utah State Plane zones (North, Central, South in meters and US Survey feet), and ASPRS point classification definitions (`ASPRS_CLASSES`).
   * Dynamic EPSG resolver (`lookupProjectedEPSG`) covering all WGS84, NAD83, NAD83(2011), NAD27, and ETRS89 UTM zones without requiring an external CRS database.

2. **OGC WKT1/WKT2 & GeoKey CRS Decoding Engine (`parseWktCrs`, `decodeGeoKeysToCrs`)**
   * Parses compound, projected, geographic, and vertical WKT strings (`COMPD_CS`, `COMPOUNDCRS`, `PROJCS`, `PROJCRS`, `GEOGCS`, `VERT_CS`, `VERTCRS`) from `.prj` files, GeoTIFF citations, or LAS VLR `2112`.
   * Reconciles GeoTIFF GeoKeys with WKT strings and infers vertical datums from metadata citations when explicit vertical EPSG codes are omitted.

3. **Custom Binary ASPRS LAS/LAZ Parser (`parseLasLazFile`, `decodeLasGeoKeyVlrs`, `sampleUncompressedLasPoints`)**
   * Uses the browser's `File.slice()` and `DataView` APIs to read the 227–375 byte LAS Public Header, iterate through 54-byte VLR headers, and seek to 64-bit LAS 1.4 EVLR offsets at the end of the file.
   * Decodes embedded `LASF_Projection` VLRs (`2112` OGC WKT, `34735` GeoKeyDirectoryTag, `34736` GeoDoubleParamsTag, `34737` GeoAsciiParamsTag) and detects LAZ compression via bit flags and `laszip encoded` (Record ID `22204`) VLRs.
   * For uncompressed `.las` files, reads up to 40 evenly spaced binary chunks (up to 65,000 points) to extract $(X, Y, Z)$, intensity, and ASPRS class values (handling both PDRF 0–5 5-bit classes at byte 15 and PDRF 6–10 8-bit classes at byte 16).

4. **Custom Esri ASCII Grid Parser (`parseAsciiGrid`)**
   * Parses standard ASCII grid headers (`ncols`, `nrows`, `xllcorner`/`xllcenter`, `yllcorner`/`yllcenter`, `cellsize`, `nodata_value`) and strided elevation arrays for statistics and preview rendering.

5. **HTML5 Canvas Visualization & Surface Probe (`renderDemCanvas`, `renderLidarCanvas`)**
   * Computes real-time analytical hillshading (azimuth $315^\circ$, altitude $45^\circ$) combined with multi-stop elevation color ramps on an offscreen `ImageData` buffer.
   * Implements interactive mouse and touch probes to map screen pixels back to ground coordinates and elevation values (or nearest sampled Lidar point).

6. **Plain-Text Report Formatter (`formatRasterReportAsTxt`, `formatLidarReportAsTxt`)**
   * Compiles all extracted metadata, CRS fields, GeoKeys/VLRs, and WKT definitions into a structured plain-text summary for clipboard copying or `.txt` download.

---

## Geodetic & DEM Resolution Calculations

### Geographic Ground Sampling Distance (GSD)
When a raster uses a geographic CRS (degrees), pixel spacing in latitude and longitude is converted to true ground meters at the raster's center latitude $\phi$ using WGS84/GRS80 ellipsoidal arc-length approximations:

$$\text{m/deg}_{\text{lat}} = 111132.92 - 559.82 \cos(2\phi) + 1.175 \cos(4\phi) - 0.0023 \cos(6\phi)$$

$$\text{m/deg}_{\text{lon}} = 111412.84 \cos(\phi) - 93.5 \cos(3\phi) + 0.118 \cos(5\phi)$$

Effective mean GSD is computed as the geometric mean of the $X$ and $Y$ ground pixel dimensions:

$$\text{GSD}_{\text{mean}} = \sqrt{\text{GSD}_x \cdot \text{GSD}_y}$$

### Lidar Point Density & Maximum DEM Resolution
Given total points $N$, first-return count $N_1$, 2D footprint area $A$ (in $\text{m}^2$), and ground return fraction $f_g \in (0, 1]$:

* **Aggregate Point Density**: $D_{\text{all}} = \frac{N}{A}$ ($\text{pts/m}^2$)
* **Ground Point Density**: $D_{\text{ground}} = D_{\text{all}} \cdot f_g$ ($\text{pts/m}^2$)
* **Nominal Point Spacing (NPS)**: $\text{NPS} = \frac{1}{\sqrt{D}}$ ($\text{m}$)
* **Theoretical Finest DSM Cell Size**: $\text{Res}_{\text{DSM}} = 1 \times \text{NPS}_{\text{all}}$ ($\text{m/px}$)
* **Practical Maximum Bare-Earth DEM Resolution**: $\text{Res}_{\text{DEM}} = 2 \times \text{NPS}_{\text{ground}}$ ($\text{m/px}$)

USGS 3DEP Quality Levels are evaluated against pulse density and pulse spacing thresholds ($\ge 8\ \text{pts/m}^2$ for QL0/QL1, $\ge 2\ \text{pts/m}^2$ for QL2, and $\ge 0.5\ \text{pts/m}^2$ for QL3).

---

## Known Limitations

* **Compressed `.laz` Point Decompression**: Because `.laz` files use arithmetic LASzip compression without a WebAssembly decompressor loaded in this lightweight single-file build, `.laz` inspection operates in **Header/VLR Mode** (extracting full CRS, datums, bounding boxes, total points, return counts, density, and DEM feasibility, while using the interactive Ground Return % slider rather than rendering individual decompressed points).
* **Uncommon GeoTIFF Compression**: Highly specialized TIFF compression schemes not supported by browser-side `geotiff.js` will still display full CRS and GSD metadata, though the elevation surface preview may be skipped.

---

## Author & Credits

* **Built by**: *[Your Name / GitHub Username]*
* **Organization / Branding**: Designed for workflows at the **Utah Geological Survey (UGS)** (featuring the UGS seal and wordmark).
* **Open-Source Acknowledgments**: Powered in part by [GeoTIFF.js](https://github.com/geotiffjs/geotiff.js), [Tailwind CSS](https://tailwindcss.com/), and [Lucide Icons](https://lucide.dev/).

---

## License

This project is open source and available under the [MIT License](LICENSE) *(update if using a different license)*.
