# Midterm Assignment – Answer Sheet

**Student name:** Wouter Jansen
**Date:** 16 December 2026

## Preparation: existing Digital Twins

### Example 1: Virtual Singapore

**Link for access:** https://www.nrf.gov.sg/programmes/virtual-singapore

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | A national 3D city model that government agencies use to plan, test and communicate decisions about the city. |
| What questions can it answer? | For example: where is solar energy potential high, how does a new building affect its surroundings, and how do people move through an area? |
| What is positive? | One shared 3D model for many agencies, so different departments work with the same data. |
| What would you have done differently? | Make more of it open to the public, and model the subsurface as well, not only what is above ground. |
| Who are the target audience and stakeholders? | Government agencies and urban planners, and also researchers and companies. |
| How are outcomes measured? | Through the results of the analyses for each project, for example solar potential in kWh per roof. No public set of indicators is available. |

### Example 2: 3D Amsterdam

**Link for access:** https://3d.amsterdam.nl

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | An open 3D model of Amsterdam in the browser, for exploring plans and sharing them with residents. |
| What questions can it answer? | How does a planned building look in its surroundings, and what is around a location (buildings, height, public space)? |
| What is positive? | It runs in a web browser without software, anyone can use it, and you can upload your own models. |
| What would you have done differently? | Give more numbers instead of only images, for example volumes and conflicts with the subsurface. |
| Who are the target audience and stakeholders? | The municipality, project developers, architects and residents. |
| How are outcomes measured? | Mainly through use in participation and planning processes. There are no fixed indicators. |

## 1. Decision Making

### 1.1 Your study case

**Study case:** The subsurface of the municipality of Enschede (about 143 km²), built tile by tile. Tile 1 is a 1.5 × 1.5 km pilot tile in the city centre. Tile 2 is the University of Twente campus, where detailed utility data is available for the clash check (Figure 1).

Enschede lies on the flank of an ice-pushed ridge. In the pilot tile the ground level varies from 35 to 49 m NAP. Sand layers lie on top of less permeable loam and clay, so the groundwater is shallow. In the pilot tile, the mean highest groundwater level (GHG) lies about 1.3 m below ground level (range 0.8–2.8 m), and the mean lowest level (GLG) lies about 2.2 m below ground level. Even a shallow excavation for a basement or a sewer can therefore reach the groundwater. Within the municipal boundary, the BRO contains 503 CPTs, 80 geotechnical boreholes and 653 groundwater monitoring wells.

![Figure 1: Municipality of Enschede with the two test tiles and the BRO data that will be used.](figures/location_map.png)

**What is your Digital Twin goal?**

Before mandatory geotechnical and hydrological research starts, give a quick scan of the subsurface at a future excavation. The scan shows how much soil comes out, of which type, how much of it is wet, and whether dewatering is needed.

**What questions can your Digital Twin answer?**

- If I excavate a building pit to this depth, how many cubic metres of which soil type will come out, how much of it is wet, and do I need dewatering?
- How does the groundwater level change through the year (per month), and when is the best time to excavate?
- Does a slope fit, or is a sheet pile wall needed?
- How much soil must be transported, how much can be reused, and how much fill is needed?
- Which buildings and underground utilities are in or next to the pit?

The twin does not replace geotechnical investigation. Instead, it shows where that investigation is most needed.

**Who are your target audience and stakeholders?**

I set up the requirements together with a colleague at Witteveen+Bos (geotechnical and civil engineers), and made sure the application is useful for general use.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| Civil engineer (main user) | Engineer at a firm like Witteveen+Bos who prepares a building pit, sewer trench or raised road. | A fast first estimate without waiting for an expert. | Volumes per soil type, wet/dry share and a dewatering warning, in plain numbers, plus export to Civil 3D. | Medium: uses CAD and some GIS, but not the BRO. | Medium: knows excavations, but not how to read CPTs and groundwater series. |
| Contractor | Company that carries out the excavation. | Knowing in advance how much soil to transport and when to dig. | Cut-and-fill balance, best season to excavate, conflicts with utilities. | Low: works with drawings, not GIS. | High: practical experience with excavations. |
| Geotechnical / hydrological expert | Specialist who does the detailed research later. | Fewer simple questions, and a clear view of where research is needed. | Honest uncertainty (ranges) and traceable data sources. | High: works with BRO and GIS daily. | High. |
| Municipality of Enschede | Owner of public space, sewers and permits. | Fewer surprises and damage during works. | Groundwater levels per month for dewatering permits; reuse of open data. | Medium. | Medium. |
| University of Twente (campus) | Owner of the campus utility networks. | No damage to their pipes and cables. | Utility data used only locally and not published. | Medium. | Medium. |

**Summary of the user requirements: what are the expected outcomes and measurements?**

The user wants to draw an excavation on a map and directly see:

1. the volume of soil per soil type (sand, loam, clay, peat);
2. how much of that soil is dry, fluctuating or wet, based on GHG and GLG;
3. the expected groundwater level per month, with a warning when dewatering is likely;
4. conflicts with buildings and underground utilities;
5. a 3D view, a cross-section, and a PDF or LandXML export they can use in their own project.

**Functional requirements**

1. Design an excavation: draw a building pit, trench or fill on the map, with depth and slopes or sheet piles per side; import designs from Civil 3D (LandXML, DXF).
2. Calculate the cut-and-fill balance: volume per soil type, dry and wet share, and the fill that is needed.
3. Estimate the groundwater level: GHG and GLG at the location, the expected level per month, and a dewatering warning.
4. Show possible conflicts with buildings (Kadaster and 3DBAG) and underground utilities (UT campus data; KLIC later).
5. Share the result: 3D view and cross-sections, PDF report and LandXML export for Civil 3D.

**Non-functional requirements**

1. **Usable by non-experts:** it runs in a web browser without GIS software, and the answer is given in plain numbers.
2. **Open and reproducible:** only open data is used, and one script downloads the data and rebuilds the model.
3. **Up to date:** groundwater statistics are recalculated when new BRO measurements arrive.
4. **Honest about uncertainty:** results are shown as ranges, not as single exact values.

**How will you measure these outcomes?**

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Soil volume per type | Volume of each soil class inside the designed excavation, from the voxel model. | m³ per soil class | Per design |
| Wet share | Share of the excavated volume below the GHG (wet) and between GHG and GLG (fluctuating). | % of excavated volume | Per design |
| Monthly groundwater level | Expected groundwater level below ground level at the excavation, per calendar month, from the nearest wells. | m below ground level | Monthly, updated when new BRO data arrives |
| Model agreement | Share of borehole intervals where the main soil type in the model matches the borehole (target ≥ 80 %). | % of intervals | Each time the model is rebuilt |
| Time to a quick scan | Time a test user needs from opening the viewer to a volume and wet/dry result (target < 15 minutes). | minutes | Once, in the user test in week 3 |

## 2. Collection and Interactions

### 2.1 Data needs

All datasets except KLIC and the UT utility data are open and are retrieved through web services by one download script.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| CPTs | Soil type per 0.5 m | Partly (clustered along public projects) | Open, CC0 | BRO, https://publiek.broservices.nl | BRO REST API (XML) |
| Geotechnical boreholes (BHR-GT) | Validation of the model | Partly (80 in the municipality) | Open, CC0 | BRO, https://publiek.broservices.nl | BRO REST API (XML) |
| Groundwater wells and level series | GHG, GLG and monthly levels: wet / dry | Yes | Open, CC0 | BRO, https://publiek.broservices.nl | BRO REST API (XML, CSV) |
| Elevation (AHN4) | Ground level, basis for volumes | Yes | Open, CC0 | PDOK, https://www.pdok.nl | WCS (GeoTIFF) |
| Buildings (3DBAG) | 3D context and conflicts | Yes | Open, CC BY 4.0 | https://3dbag.nl | 3D Tiles / CityJSON |
| Topography (BGT) | Map context | Yes | Open, CC BY 4.0 | PDOK, https://www.pdok.nl | OGC API – Features (GeoJSON) |
| Aerial photo | Background | Yes | Open, CC BY 4.0 | PDOK, https://www.pdok.nl | WMTS (image tiles) |
| Subsurface model REGIS II | Background layers where CPTs are missing | Yes | Open (cite TNO) | TNO, https://www.dinoloket.nl | OPeNDAP (NetCDF) |
| Cables and pipes (KLIC) | Clash check (planned) | No (costs money) | Proprietary | Kadaster | Uploaded by the user (later) |
| Utilities UT campus | Clash check on the campus | Yes, for the campus only | Proprietary, local use only | University of Twente | DWG drawings (22 networks) and shapefiles, used locally and not published |

**What the licences mean**

- **CC0:** public domain. Anyone may use, change and share the data, also commercially, without crediting the source.
- **CC BY 4.0:** anyone may use, change and share the data, also commercially, as long as the source is credited.
- **Open (cite TNO):** free to use, but TNO must be mentioned as the source.
- **Not open:** only the party that received the data may use it, for its own purpose. It may not be published or passed on.

BRO data is public, so the processed model can be published. CC BY 4.0 requires attribution, which the viewer shows. The UT utility data is only used locally for the campus test.

**Why are there few CPTs?** Only government bodies (municipality, province, Rijkswaterstaat, ProRail) are obliged to deliver their CPTs to the BRO. CPTs for private projects do not have to be delivered and are usually missing. As a result, CPTs are clustered along public infrastructure projects (Figure 1), and large parts of the municipality have few CPTs.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

- **AHN4 + CPTs:** CPT depths are converted to NAP with the ground level, so all CPTs share one vertical reference.
- **CPTs + REGIS II:** where CPTs are missing, REGIS layers fill in the background; near CPTs, the CPTs are leading.
- **CPTs + boreholes:** boreholes are kept out of the model and used to check it.
- **Groundwater wells + AHN4:** measured levels (m NAP) are converted to depth below ground level, so they can be compared with the soil layers.
- **Voxel model + groundwater + designed excavation:** the excavation is cut out of the voxel model, and each voxel is labelled dry, fluctuating or wet based on GHG and GLG. This gives volumes per soil type and per groundwater zone.
- **Excavation + 3DBAG + utilities:** the excavation outline is intersected with buildings and pipes to find conflicts.

### 3.2 How can you process the data?

1. **Collect.** A download script queries the BRO REST API, REGIS and AHN4 (WCS) for the bounding box of each tile.
2. **Classify.** Per 0.5 m, the soil behaviour type index of each CPT is translated into soil classes.
3. **Interpolate.** Per layer, class probabilities of the nearest CPTs are interpolated into voxels of 25 × 25 × 0.5 m.
4. **Groundwater statistics.** GHG, GLG and the mean level per month are calculated per well from the measured series and interpolated as depth below ground level.
5. **Validate.** The model is compared with the boreholes per interval; the target is 80 % agreement on the main soil type.
6. **Serve.** The model is published via OGC API – Features and loaded in the viewer.
7. **Design and calculate.** The drawn excavation is intersected with the model to get volumes per soil type and per groundwater zone.
8. **Report and export.** Results can be exported as a PDF report or LandXML.

Steps 1 to 6 are first done for the pilot tile and then repeated for the other tiles of the municipality (about 64 tiles).

**3D representation and level of detail.** The user needs volumes, so the subsurface must be a volume model: voxels of 25 × 25 × 0.5 m, in the same classes as GeoTOP (GeoTOP has no coverage in Twente). The vertical size of 0.5 m matters most: the difference between GHG and GLG is often less than a metre, so coarser layers would hide whether the soil is wet. Horizontally, 25 m follows the edges of a pit, while CPTs are usually 50 to 500 m apart. Smaller voxels would suggest a precision the data does not have. Buildings come from 3DBAG: LoD1.2 would be enough for conflicts, but LoD2.2 is freely available at no extra cost and makes the scene easier to recognise. LoD3 and higher do not help to answer the excavation question.

### 3.3 Flowchart

![Flowchart of the Digital Twin](figures/flowchart.png)

**Architecture.** Open data is processed in Python into a model of the subsurface and groundwater levels, stored as files and served by a small web server to a browser application (CesiumJS).

![Architecture of the Digital Twin](figures/architecture.png)

- **Services consumed:** BRO REST API, TNO REGIS II via OPeNDAP, PDOK (AHN4 via WCS, aerial photo and BGT via WMTS, BGT via OGC API – Features), and 3DBAG as 3D Tiles.
- **Services provided:** the voxel model and groundwater statistics via OGC API – Features (GeoJSON), the 3D scene as 3D Tiles, and results as a PDF report and LandXML (for Civil 3D).
- **Alternative:** calculating everything live in the browser from the BRO API. I chose to compute the model in advance per tile, because the heavy interpolation then happens once, and the user only waits for the volume calculation.

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Collect data | Web service requests per tile | Python (requests) | One script makes the model reproducible. |
| Classify CPTs | Soil behaviour type index per 0.5 m | Python (pandas, numpy) | Standard, well-documented method. |
| Interpolate soil | Inverse-distance weighting of class probabilities | Python (numpy, scipy) | Simple and shows uncertainty as probabilities. |
| Groundwater statistics | GHG, GLG and monthly mean per well, interpolated as depth | Python (pandas) | Uses the measured series directly. |
| Validate | Compare model with boreholes per interval | Python | Gives a clear percentage of agreement. |
| Serve | OGC API – Features, 3D Tiles | Small Python web server | Open standards that other systems can read. |
| Visualise and design | 3D viewer with drawing tools | CesiumJS in the browser | Runs without GIS software and handles 3D Tiles and terrain. |
| Export | PDF and LandXML | Python | Fits the user's own tools (Civil 3D). |

## 4. Insights

### 4.1 UI mockup

To help visualise this plan, I built a quick prototype with AI assistance that shows what a digital twin of the subsurface could look like. The prototype covers the pilot tile in the city centre and combines BRO soil and groundwater data with AHN4 and 3DBAG in a web viewer. It is not the final result but a first test of the ideas in this plan, to check whether the data and the workflow are feasible. The mockup below is based on this prototype.

![UI mockup of the Digital Twin](figures/ui-mockup.png)

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

The interface has one screen with a map or 3D view and a details panel. The toolbar (1) offers only three design tools (2): building pit, trench and fill. When the user picks one, the drawing bar (3) shows only the options for that tool, such as the shape, the depth and snapping to buildings or CAD lines.

The user designs the pit on the map (4) and sets working space, slope or sheet pile per side, and depth. The details panel (5) shows key figures, the soil volume per type (6) and the dry, fluctuating and wet share (7), with a warning when dewatering is likely. A groundwater graph (9) shows the measured levels of the nearest well, so the user can see the seasonal variation behind the wet/dry numbers. A cross-section (10) through the pit shows the soil layers, the slopes, the GHG and GLG, and the pipes. Underground utilities (11) are shown on the map, and clashes with the pit are flagged. Finally, the user exports a PDF report or LandXML for Civil 3D.

**What are the expected outcomes?**

- A volume per soil type and a dry / fluctuating / wet share for each designed excavation, shown as ranges.
- A dewatering warning and the expected groundwater level per month, so the user can schedule the work in the dry season or include dewatering in the budget and permit from the start.
- A list of conflicts with buildings and underground utilities.
- A PDF report and LandXML file that the user can use in their own project.
- A map that shows where the data is sparse, so the user knows where extra CPTs are most needed.

## Work plan

| Week | Dates | Work |
| --- | --- | --- |
| 1 | 5–9 Jan | Split the municipality into tiles, download the data for all tiles, and build and validate the model per tile. |
| 2 | 12–16 Jan | Load tiles in the viewer only when needed; finish the design tools, the volumes per soil type and wet/dry, and LandXML import and export. |
| 3 | 19–23 Jan | OGC API – Features for the whole municipality, PDF report and clash check with the UT utility data; test with two colleagues at Witteveen+Bos. Presentation on 22 Jan. |
| 4 | 26–29 Jan | Fix the test findings, write the final report and the AI section, clean up the repository, and hand in on 29 Jan. |

**Risks**

- **Uneven data coverage.** Only government bodies must deliver CPTs to the BRO, so large parts of the municipality have few CPTs. The model there relies mainly on REGIS and is less certain.
- **Poor groundwater series.** Some wells have short or interrupted series, or measure a deeper aquifer instead of the shallow groundwater.
- **Performance.** The whole municipality is about 64 times the pilot tile; loading everything at once would make the browser slow.
- **Utility data.** The UT drawings date from 2016–2019 and are in DWG. KLIC data costs money and will not be used in this project.
- **Time.** Only four working weeks remain and the presentation falls in week 3.

**Fallback options**

1. If the whole municipality takes too long, the twin covers the pilot tile plus a few tiles with many CPTs, such as the station area and the south of the city. The method stays the same.
2. Where data is sparse, the twin shows the low certainty clearly and advises the user to order a CPT.
3. Wells are filtered on filter depth. If too few remain outside the city, the national groundwater depth model is used there as a background value.
4. Tiles are loaded only when the user zooms in, and only the outer faces of the voxels are drawn.
5. If the clash check is not finished, the UT utilities are only shown on the map for a visual check.
6. Priority order: wet/dry volumes per soil type first, then the service, then report and export, and the clash check last.



AI Statement:
text has been grammarly corrected, and checked on structure and gave feedback. Visualastion of the datastructure has been done trough AI.
