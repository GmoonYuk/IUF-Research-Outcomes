===============================================================================
README - FLOOD-INDUCED BUSINESS INTERRUPTION LOSS ESTIMATION
Practical Exercise | Dorimcheon Watershed, Seoul, Republic of Korea
Software: util_loss.exe | Package: util_loss.zip
Maximum-inundation-depth-only practical exercise

Copyright (c) 2026 Kyungpook National University, Sangju Campus
Principal Investigator: Professor Younghun Jung, Ph.D.
Research Professor: Kidoo Park, Ph.D., P.E.
Researcher: Hae Kang Shin 
===============================================================================

1. PURPOSE OF THE EXERCISE
-------------------------------------------------------------------------------
This exercise demonstrates how maximum simulated inundation depths, building inventories,
and regional economic statistics can be combined to estimate flood-induced
business interruption losses. Participants will learn to:

  - Prepare and inspect flood, terrain, building and economic input data.
  - Run the supplied Windows executable without writing Python code.
  - Understand flood exposure, depth-dependent interruption and recovery days,
    and the allocation of economic loss to individual buildings.
  - Compare losses based on inundated land area, building footprint area,
    gross floor area and basement floor area.
  - Interpret the results using an interactive building-level flood-loss map.

MAX_H.asc is the only hydraulic simulation result required for this exercise.
Terrain, building inventory and economic CSV inputs must also be retained.
The supplied case is identified by the scenario folder 202607150000. The
hydraulic simulation has already been performed. This program estimates losses
from its results; it does not run a new rainfall-runoff or hydraulic simulation.


2. SOFTWARE AND SYSTEM REQUIREMENTS
-------------------------------------------------------------------------------
  - A 64-bit Windows computer (the supplied EXE is a Windows x64 executable).
  - A ZIP extraction utility, such as Windows Extract All.
  - A modern web browser, such as Microsoft Edge or Google Chrome.
  - Sufficient free disk space for all extracted files and temporary files.
    Allow several GB of free space for extraction and execution.
  - Optional: Excel or a text editor for CSV inspection; QGIS for raster and
    shapefile inspection.
  - Internet access is recommended for online map tiles and web libraries used
    by the HTML map. A new KMA or VIIRS data download is not required for the
    default loss calculation.

The EXE contains a bundled Python runtime and libraries. A separate Python or
GIS installation is not normally required to run the supplied executable.
QGIS and Excel are optional tools for inspecting the inputs and results.


3. PACKAGE CONTENTS
-------------------------------------------------------------------------------
After extraction, retain the following exercise folder structure. Keep only
MAX_H.asc inside the hydraulic-results folder 202607150000. Preserve the
other input folders and their contents. The READMEs are documentation only.

  util_loss/
  |-- util_loss.exe
  |-- README_Util_Loss.txt
  |-- 1m_DEM/
  |   |-- Dorim_extract_1m.tif
  |   `-- associated GeoTIFF support files
  |-- 202607150000/
  |   `-- MAX_H.asc
  |-- building_info/
  |   |-- seven drainage-area building shapefile datasets and associated files
  |   `-- national building dataset column-definition workbook (.xlsx)
  |-- inputs/
  |   |-- area_info.csv
  |   |-- industry_data_2024.csv
  |   `-- stop_delay_day.csv
  `-- outputs/                         (created automatically during execution)

The folder 202607150000 itself must not be deleted or renamed.

3.1 Terrain data: 1m_DEM/

Dorim_extract_1m.tif is the digital elevation model (DEM) used for the terrain
background. The nominal spatial resolution is 1 m. Keep its associated .tfw,
.xml, .aux.xml and raster attribute files together. The DEM is not the flood
depth raster; using a 1 m terrain background does not imply that the flood
calculation has a 1 m spatial resolution.

3.2 Maximum inundation depth: 202607150000/MAX_H.asc

MAX_H.asc is an ESRI ASCII Grid containing the maximum simulated inundation
depth (m) at each grid cell over the precomputed flood event. The executable
reads this raster directly. No time-step depth rasters, drainage-network
results or pre-rendered flood images are required in this exercise.

  Grid specification:
    Columns: 275; rows: 365; cell size: 10 m; cell area: 100 m2.
    NoData value: -9999; assumed coordinate system: EPSG:5186.

The maximum-depth raster represents the maximum at each location over the
simulation period, not necessarily depths occurring simultaneously. It does
not provide flood arrival time, inundation duration or recession time.
Preserve the file name and scenario folder exactly.

3.3 Building inventory: building_info/

Seven drainage-area building datasets are provided:

  Guro          (구로배수구역_건물)
  Daerim        (대림배수구역_건물)
  Dorim         (도림배수구역_건물)
  Mullae        (문래배수구역_건물)
  Bongcheoncheon (봉천천배수구역_건물)
  Seoul National University (서울대배수구역_건물)
  Sillim        (신림배수구역_건물)

Each dataset contains .shp (geometry), .shx (index), .dbf (attributes), .prj
(coordinate system), .cpg (encoding), .qmd (metadata) and a companion .csv.
The executable reads the shapefiles, not the companion CSVs, for its spatial
building analysis. Preserve all shapefile components and their original names.
The supplied coordinate system is KGD2002 Central Belt 2010 (EPSG:5186).
The Korean filenames and attribute values should not be translated or renamed.

The program uses the following building attributes:

  A12  Building footprint area (m2)
  A14  Gross floor area (m2)
  A15  Site/lot area (m2)
  A24  Building name
  A26  Number of above-ground floors
  A27  Number of basement floors

The supplied column-definition workbook provides further attribute metadata.
The program merges the building datasets, prepares their geometries and
retains at most 25,000 building features, selecting the largest geometry areas
if the processed inventory exceeds this limit. The supplied DBF headers list
72,829 records across the seven files before geometry processing. Therefore,
results should not be interpreted as a complete census of all supplied buildings.

3.4 Economic and recovery parameters: inputs/

(a) area_info.csv
    Defines the regional reference area and the watershed scaling ratio.

      Gwanak-gu reference area:    29.6 km2
      Area scaling ratio:          1.43472973
      Dorimcheon watershed area:   approximately 42.468 km2

    The program calculates the watershed area as 29.6 x 1.43472973; the
    reference watershed-area row in the CSV is informational.

(b) industry_data_2024.csv
    Contains industry codes, industry names, annual value added (million KRW)
    and employee counts. Preserve the original Korean column names:

      구분, 산업분류, 부가가치액_백만원, 산업별종사자수

    The executable excludes industry codes A (agriculture, forestry and
    fishing), B (mining) and F (construction). It treats the supplied value-added
    figures as 2022-price values and multiplies them by 1.083 to obtain 2025-price
    values. Although the filename contains 2024, this is the price-year
    treatment implemented in the executable, not independent verification of
    the economic data's original price basis.

    The supplied file has missing value-added figures for E, M and Q, and a
    negative value for D. The executable skips missing industry losses when
    aggregating totals and retains the negative numeric value. Do not silently
    replace those values; discuss their influence in the exercise.

(c) stop_delay_day.csv
    Defines the flood-depth classes, full business stoppage days (n0), and
    stagnation/recovery days (n1). The exact required headers are:

      bin_label,min_depth,max_depth,n0_stop_days,n1_stagnation_days

    Depth class (m)    n0 (days)    n1 (days)    Original effective days
    -------------------------------------------------------------------
    0.0 to <0.5          4.4          8.8                 8.8
    0.5 to <1.0          6.3         12.6                12.6
    1.0 to <2.0         10.3         20.6                20.6
    2.0 to <3.0         16.8         33.6                33.6
    3.0 and above       22.6         45.2                45.2

    The code uses lower-inclusive and upper-exclusive depth intervals. Keep
    'inf' as the upper boundary of the last class. Flood exposure requires a
    depth greater than 0.001 m; zero and NoData are not flooded.


4. STEP-BY-STEP OPERATING PROCEDURE
-------------------------------------------------------------------------------

STEP 1. Extract the entire ZIP archive.

  Right-click util_loss.zip and select Extract All. Choose a local,
  writable folder. For example:

      C:\FloodLoss\util_loss\

  Do not run the executable from inside the compressed archive. Keep the EXE
  and its four input folders at the same directory level. Keep an unchanged
  copy of the original ZIP as a backup for repeated exercises.
  In the extracted exercise copy only, retain MAX_H.asc in 202607150000 and
  remove the other hydraulic-result files and subfolders. If the simplified
  folder has already been prepared, no further removal is required.

STEP 2. Inspect the inputs.

  Confirm that MAX_H.asc, Dorim_extract_1m.tif, all seven building shapefiles
  with their companion files, and the three input CSVs are present. If using
  Excel to examine the CSVs, do not accidentally change their encoding,
  headers, delimiter, or leading zeros in identification fields. The economic
  CSV reader uses UTF-8 (with or without BOM).

STEP 3. Start the program.

  Double-click util_loss.exe, or use Windows Command Prompt for a better
  view of the messages. No command-line arguments are required for the
  supplied scenario. In Command Prompt, type:

      cd /d "C:\FloodLoss\util_loss"
      util_loss.exe

  To keep a record of console messages and errors, optionally run:

      util_loss.exe > run_log.txt 2>&1

  Use the folder path where you actually extracted the archive. The program
  resolves the input directories relative to the executable itself.

STEP 4. Follow the processing sequence.

  The console reports the start of maximum-depth processing, economic-loss
  calculation, individual-building loss allocation and final HTML generation.
  Messages may be in Korean. The executable performs the following operations:

    1) Loads economic parameters and the fixed VIIRS recovery correction.
    2) Converts MAX_H.asc to an internal flood-depth GeoTIFF.
    3) Loads and processes the building polygons.
    4) Samples flood depth at the centroid of each processed building.
    5) Computes flood statistics and depth-class exposure areas.
    6) Calculates industry-based and aggregated economic losses.
    7) Allocates the relevant losses to flooded buildings.
    8) Generates the final interactive HTML map.

  The bundled executable and spatial operations can take time to initialize.
  Avoid starting multiple copies while one run is in progress. Check the
  console for the final completion message and confirm the HTML file exists.

STEP 5. Open the results.

  Navigate to the outputs folder created beside the executable:

      outputs\building_loss.html

  Double-click building_loss.html to open it in your web browser. If a browser
  does not open automatically, use Open with and select Edge or Chrome.
  Confirm the file modification time to avoid reviewing an older run.


5. CALCULATION METHOD
-------------------------------------------------------------------------------

5.1 Flood exposure and building areas

The maximum flood depth raster is used to calculate the number of flooded
cells, inundated area, mean flood depth and maximum flood depth. Each flooded
cell contributes 100 m2 for the supplied 10 m grid. NoData cells are excluded.

Building flood depth is obtained at the polygon centroid. A building is
classified as flooded when the sampled depth is greater than 0.001 m. This
is a centroid-based exposure approximation, not the maximum depth across the
entire building footprint or a measurement of indoor inundation.

If recorded footprint area is missing or nonpositive, the program substitutes
polygon area. If recorded gross floor area is missing or nonpositive, it uses
corrected footprint area multiplied by an estimated floor count (at least one,
including recorded basement floors when applicable). Basement floor area is
estimated as corrected footprint area multiplied by the basement floor count.

5.2 Effective interruption days and VIIRS recovery correction

The original effective interruption period is:

    T_original = n0 + n1 / 2

where n0 is the full business stoppage period (days), and n1 is the stagnation
or recovery period (days). The factor 1/2 represents the model's weighting of
partial loss during recovery.

The distributed executable uses a previously determined fixed recovery
correction factor based on VIIRS nighttime-light analysis:

    Cr = 0.227273
    Representative recovery threshold = 90 percent
    Representative recovery period = 2.0 days
    Reference effective interruption period = 8.8 days

The correction is applied to both interruption and stagnation periods:

    n0_adjusted = Cr * n0
    n1_adjusted = Cr * n1
    T_adjusted  = n0_adjusted + n1_adjusted / 2
                = Cr * (n0 + n1 / 2)

For example, in the shallowest class:

    T_adjusted = 0.227273 * (4.4 + 8.8 / 2) = approximately 2.00 days.

No ASOS rainfall retrieval, VIIRS imagery download or nighttime-light recovery
curve recalculation is performed in the default distributed version.

5.3 Daily value added per employee

For each eligible industry i:

    P_i = (V_i * 1.083) / (E_i * 365)

where V_i is the input annual value added (million KRW), E_i is the number of
employees, and P_i is the 2025-price daily value added per employee
(million KRW/person/day). The model uses 365 days per year, not a weekday-only
working-day calendar.

5.4 Business interruption loss

For industry i, depth class j, and area basis k, the implemented calculation is:

    L_i,j,k = E_i * (A_j,k / A_w) * T_j * P_i
    L_k     = sum over all eligible industries i and depth classes j of L_i,j,k

where A_j,k is the exposure area (km2) for the selected depth class and area
basis, A_w is the Dorimcheon watershed area (km2), and T_j is the corrected
effective interruption period (days). L is expressed in million KRW.

The four area bases are:

  1) Total inundated raster area: extent of flooded land.
  2) Flooded building footprint area: corrected footprint areas.
  3) Flooded gross floor area: corrected total floor areas.
  4) Basement floor area: estimated basement areas of flooded buildings.

All four use the same watershed-area denominator. The program's aggregate
industry employment is spatially apportioned using these area ratios; it does
not identify actual employees or industry activity at individual buildings.
The gross-floor and basement ratios are area-scaling proxies, not probabilities.
The four loss estimates are alternative or related area-based measures and
must not automatically be added together as independent damage components.

5.5 Allocation to individual buildings

The program distributes the aggregate building-footprint, gross-floor and
basement-area losses in proportion to the corresponding corrected area of each
flooded building within the relevant group. For the gross-floor-area method:

    L_b = L_gross * G_b / sum(G_flooded)

where L_b is the allocated loss of building b (million KRW), L_gross is the
aggregate gross-floor-area-based loss (million KRW), and G_b is the corrected
gross floor area of building b (m2). The denominator is the sum of corrected
gross floor areas of all buildings classified as flooded.

The basement-area loss is allocated similarly among flooded buildings with
basement floors. The result is an area-proportional allocation of aggregate
loss, not an independently observed business loss for each building.


6. CALCULATION RESULTS AND OUTPUT FILES
-------------------------------------------------------------------------------

The principal permanent result for this specific executable is:

    outputs/building_loss.html

The map contains a watershed summary and individual-building information.
The summary reports the following calculated indicators:

  - VIIRS recovery correction, representative recovery threshold and period.
  - Total watershed area (km2).
  - Flooded raster cell count and total inundated area (km2).
  - Mean and maximum flood depth (m).
  - Number of flooded buildings in the processed inventory.
  - Corrected flooded footprint and gross floor areas (km2) and area ratios.
  - Flooded buildings with basements and estimated basement floor area (km2).
  - Total interruption losses for the raster, footprint and gross-floor bases.
  - Basement-area-based loss (million KRW).

The program also calculates internal depth-class, industry and building-level
result tables. However, the distributed executable does not export those
internal tables as separate CSV files in its current execution path. It also
does not generate separate footprint-only or basic flood HTML maps in that
path. Although other output filenames are defined internally, their presence
is not a condition for successful completion.

Temporary flood GeoTIFF and map-overlay data are used during processing. The
current version disables intermediate visual, VIIRS and timestep output files.
The raster images are embedded in the final HTML rather than supplied as
separate permanent PNG files. Separate CSV exports or additional maps would
require a different build or changes to the original source code.

6.1 Independent input-data check for the supplied scenario

The following reference values were independently calculated from the supplied
MAX_H.asc using the executable's flood threshold (>0.001 m). They provide a
check on the raster statistics displayed by the final map. They are NOT results
from a completed Windows executable run.

    Grid cells (all, including NoData)       100,375
    Flooded raster cells                      12,157
    Total flooded raster area                 1.2157 km2
    Mean depth among flooded cells            0.2233 m
    Maximum flooded depth                     1.6466 m

    Flood depth class (m)     Flooded cells    Area (km2)
    ----------------------------------------------------
    0.0 to <0.5                  10,588          1.0588
    0.5 to <1.0                   1,298          0.1298
    1.0 to <2.0                     271          0.0271
    2.0 to <3.0                       0          0.0000
    3.0 and above                     0          0.0000
    ----------------------------------------------------
    Total                        12,157          1.2157

Record the building counts and monetary totals from the HTML map after running
the software. No precomputed building-loss totals are supplied in the archive.

All monetary outputs are in million Korean won (million KRW, 백만원). To convert
an amount from million KRW to KRW, multiply it by 1,000,000.


7. VISUALIZATION: INTERACTIVE FLOOD AND BUSINESS-LOSS MAP
-------------------------------------------------------------------------------

7.1 Open and navigate the map

Open outputs/building_loss.html in a web browser. The map is built using Folium
and Leaflet. Use the mouse wheel or zoom buttons to change scale, and drag the
map to move around the study area.

7.2 Display the layers

Use the map layer control (normally at the upper right) to toggle:

  - Base map: geographic background (online tiles).
  - DEM: terrain elevation background.
  - Flood Depth: maximum inundation depth overlay (blue color scale).
  - Buildings: processed building polygons.

Flooded buildings are rendered in red; non-flooded buildings are gray. Hovering
over a flooded building highlights it and shows a tooltip. Use the map's
layer switches to compare the flood footprint with the building distribution.

The flood overlay displays maximum inundation depths derived from MAX_H.asc.
This exercise does not include a time-dependent flood animation.

7.3 Examine individual-building results

Click a building polygon to display its popup. The final map focuses on the
gross-floor-area-based loss and the basement-area-based loss. Depending on
available attributes, the popup presents the building name, footprint and floor
area information, flood depth, allocated gross-floor-area-based business loss,
and basement-area-based loss. The watershed summary box provides aggregate
results for comparison. Some labels are in Korean because the program and
source attributes use Korean text.

Compare at least three flooded buildings at different flood depths or with
different gross floor areas, and one non-flooded building. Observe that the
allocated building loss depends on the area-proportional allocation, not solely
on the sampled depth of that particular building.

7.4 Preserve and share results

Copy the final HTML file into a separate results folder before running a new
scenario. The map includes embedded raster imagery and building geometry, but
online base tiles and web libraries may still require internet access. A saved
HTML file is preferable to a screenshot for interactive inspection. Take a
screenshot if a static image is required for a class report.


8. SUGGESTED PRACTICAL EXERCISES
-------------------------------------------------------------------------------

Exercise A - Baseline run
  Run the unmodified package. Record all summary values and compare the raster
  statistics against Section 6.1. Save the HTML in a baseline results folder.

Exercise B - Building exposure and loss comparison
  Select flooded buildings with different floor areas and basement floor
  counts. Record their sampled flood depth and individual losses. Compare the
  aggregate land-area, footprint-area and gross-floor-area-based estimates.

Exercise C - Sensitivity to interruption and recovery days
  Make a separate copy of the extracted package. Edit only n0_stop_days and
  n1_stagnation_days in inputs/stop_delay_day.csv while preserving all headers
  and depth bins. For example, increase both durations in the 0.5 to <1.0 m
  class by 10 percent. Run again and compare the total losses with the baseline.
  The fixed VIIRS factor will still be applied. Explain the change in loss.

Exercise D - Alternative maximum flood depth (optional)
  In a separate package copy, replace 202607150000/MAX_H.asc with a compatible
  maximum-depth grid while retaining that filename. Ensure the CRS, extent,
  cell size, depth units and NoData conventions are consistent with the spatial
  inputs. Run again and compare exposure and losses.
  Do not overwrite the original archive or baseline results.

Suggested submission: the baseline HTML, sensitivity-run HTML, a comparison
summary of flood exposure and monetary loss, and a brief explanation of the
assumptions and limitations of the calculation.


9. TROUBLESHOOTING
-------------------------------------------------------------------------------

Problem: The EXE cannot be opened or closes immediately.
  Verify that Windows is 64-bit, extract all files, and run the EXE from Command
  Prompt to retain error messages. Check available disk space and write access.
  If Windows security software blocks the executable, ask the instructor or IT
  administrator to verify its origin and approval. Do not disable protection.

Problem: Input file or shapefile not found.
  Confirm the original directory structure and exact filenames. Keep all
  .shp/.shx/.dbf/.prj/.cpg files together. Confirm MAX_H.asc is inside the
  202607150000 folder, not a nested duplicate folder.

Problem: CSV reading or missing-column error.
  Restore the original input CSV, preserve its header spelling and UTF-8
  encoding, and use comma delimiters. Ensure numeric fields remain numeric and
  that the last depth interval uses inf as its maximum depth.

Problem: No output file or old results are displayed.
  Check the console or run_log.txt for an exception. Verify the outputs folder
  is writable, check the HTML timestamp, and refresh or reopen the browser.
  The expected current output is building_loss.html, not a set of CSVs.

Problem: The HTML opens but the base map is blank.
  Check network access and browser restrictions on external map tiles and
  JavaScript/CSS resources. Verify whether the building and raster overlays
  are enabled. Try another supported browser or approved network.

Problem: Flooded buildings or loss totals appear unexpected.
  Check the source flood grid, its CRS, the NoData value, the building centroid
  locations, the 25,000-feature limit, economic data gaps, and recovery inputs.
  Compare the raster statistics with the reference checks in Section 6.1.


10. IMPORTANT INTERPRETATION AND VERSION NOTES
-------------------------------------------------------------------------------

  - This is an educational scenario-based indirect economic loss estimation
    tool. Its estimates are not verified building-specific insurance claims,
    direct structural damage costs or annual expected losses.
  - Building flood depth is sampled at a centroid; local flood depth around
    entrances or inside basements may differ.
  - Area-based allocation and the building feature limit affect the spatial
    completeness and interpretation of the output.
  - The gross-floor and basement estimates use area proxies and can overlap;
    avoid double counting. Basement loss is not a separately calibrated
    physical depth-damage function for basement structures.
  - The VIIRS factor, price conversion and sector exclusion rules are fixed in
    this compiled version. Input CSV editing does not change those constants.
  - The filename of the economic input does not establish its price base.
    Verify missing/negative value-added data and price assumptions before
    using the results for policy, engineering design or benefit-cost analysis.
  - The default run does not require Earth Engine or KMA API credentials.
    The instructor should review embedded credential material in the executable
    and remove/rotate it before wider redistribution of the package.
  - This README was prepared by inspecting the supplied archive and the
    executable's embedded program logic without running the EXE. Input-raster
    checks were independently calculated. Actual Windows execution, map
    rendering, and building-level economic totals have not been verified here.
  - This revised guide excludes hydraulic results other than MAX_H.asc. The
    original archive is unchanged. A Windows execution test using only the
    retained maximum-depth hydraulic input has not been performed.

===============================================================================
END OF README
===============================================================================
