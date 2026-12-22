[![Cedric Singa · Geospatial Data Scientist and Machine Learning Engineer](./terrain.svg)](https://github.com/csinga/kinshasa-terrain-analysis)

I’m Cedric Singa, a geospatial data scientist based in Pennsylvania. I’ve spent more than 12 years working with satellite imagery, field observations and GIS. Today I build spatial benchmarks for AI agents and predictive models for fleet operations.

At OSFAC, I contributed to the FACET forest atlases of the Democratic Republic of the Congo, the Republic of the Congo and Gabon. During research visits to the University of Maryland’s GLAD Lab, I studied changes in forest cover and exposed soil. At Kintrack, I built GPS tracking tools, mobile applications and fleet dashboards.

[Project history](./PROJECTS.md) · [LinkedIn](https://www.linkedin.com/in/cedric-singa-57761044/) · English, français, lingála

## Three questions behind my work

| Question | Explore the project |
| --- | --- |
| Can the closest hospital actually take the demand? | [Hospital access and capacity](https://github.com/csinga/hospital-access-planning) compares simple proximity with an optimized allocation. In the example, 20 of 82 visits travel farther because the nearest site is full. |
| How much land surrounds a forest loss patch? | [Central African forest loss](https://github.com/csinga/Forest-Cover-Loss-Analysis-GIS-Project) converts classified rasters to polygons and dissolves overlapping buffers so land is counted once. |
| Can an AI agent explain the numbers on its map? | [GeoAI evaluation](https://github.com/csinga/geoai-evaluation) recomputes zoning and wildfire exposure from a grid and flags a plausible but incorrect answer. |

## Project directory

The collection includes original work, such as my capstone notebooks and Allegheny County map, alongside independent examples of methods I used on collaborative or private projects. The examples use simulated inputs where the source data stays private.

<details open>
<summary>Earth observation, forests and terrain</summary>

| Project | Method |
| --- | --- |
| [FACET forest loss](https://github.com/csinga/Forest-Cover-Loss-Analysis-GIS-Project) | GDAL polygonization, a 10 ha cutoff and four buffer distances |
| [Vegetation and agriculture](https://github.com/csinga/vegetation-change-monitor) | Same-month NDVI comparisons with cloud masking |
| [Satellite disturbance alerts](https://github.com/csinga/satellite-disturbance-alerts) | Burn and bare ground indicators, recovery checks and connected patches |
| [Forest biomass and carbon](https://github.com/csinga/forest-biomass-carbon) | LiDAR canopy features, field plots and spatial cross-validation |
| [Conservation surveys](https://github.com/csinga/conservation-survey-planning) | Stratified field checks and area-weighted classification accuracy |
| [Water and vegetation moisture](https://github.com/csinga/water-and-soil-monitoring) | Surface water turnover and moisture change on stable land |
| [Kinshasa terrain](https://github.com/csinga/kinshasa-terrain-analysis) | Drainage paths, contributing area and gully erosion screening |
| [Urban growth](https://github.com/csinga/urban-growth-monitor) | Infill, edge expansion and isolated development |
| [Appalachian forest gradient](https://github.com/csinga/appalachian-forest-gradient) | Forest loss rates by distance from a corridor |

</details>

<details>
<summary>Spatial data science, access and planning</summary>

| Project | Method |
| --- | --- |
| [Allegheny County household income](https://github.com/csinga/allegheny-county-gis) | Regression kriging and a QGIS map of simulated income across 402 tracts |
| [Hospital access and capacity](https://github.com/csinga/hospital-access-planning) | Distance bands, constrained optimization and allocation checks |
| [Denver transit access](https://github.com/csinga/denver-transit-access) | Reachable jobs with walking, waiting and transfers |
| [Philadelphia park access](https://github.com/csinga/philadelphia-park-access) | Walking routes to park gates and a proposed crossing |
| [Houston flood exposure](https://github.com/csinga/houston-flood-exposure) | Partial intersections between building footprints and water depth cells |
| [Geospatial data audit](https://github.com/csinga/geospatial-data-audit) | QGIS source paths, coordinate systems and GeoPackage geometry |

</details>

<details>
<summary>AI evaluation, natural language and computer vision</summary>

| Project | Method |
| --- | --- |
| [GIS agent evaluation](https://github.com/csinga/geoai-evaluation) | Independent reference statistics, scoring criteria and diagnostic feedback |
| [Multimodal annotation review](https://github.com/csinga/multimodal-annotation-qa) | Object matching, caption timing and bilingual word error rates |
| [Language model response ranking](https://github.com/csinga/llm-response-ranking) | Bradley-Terry preferences and reviewer agreement |
| [Bilingual support assistant](https://github.com/csinga/support-assistant) | English and French article retrieval with source IDs and abstention |
| [Malaria microscopy capstone](https://github.com/csinga/MalariaDetection) | CNNs, augmentation, VGG16 and transparent reporting of archived test results |

</details>

<details>
<summary>Fleet analytics, forecasting and recommendations</summary>

| Project | Method |
| --- | --- |
| [GPS replay](https://github.com/csinga/fleet-telemetry) | Geofences, dwell time and signal gaps |
| [Vehicle stop prediction](https://github.com/csinga/Predictive-Analytics-Vehicle-Stops) | Four classifiers compared on later departures |
| [Route and travel time forecasting](https://github.com/csinga/fleet-route-forecasting) | Joint prediction of distance and duration against route medians |
| [Fleet maintenance](https://github.com/csinga/fleet-maintenance) | Anomaly detection and seven-day service labels |
| [Supply chain forecasting](https://github.com/csinga/supply-chain-forecasting) | Lead-time demand, validation errors and reorder points |
| [Customer segmentation](https://github.com/csinga/customer-segmentation) | Recency, frequency, spending and cluster profiles |
| [Network recommendations](https://github.com/csinga/network-recommendations) | Shared interaction paths and held-out ranking metrics |
| [PaperDesk](https://github.com/csinga/paperdesk-research) | Offline walk-forward research, transaction costs and drawdown checks |

</details>

<details>
<summary>Interactive education and developer training</summary>

| Project | What to try |
| --- | --- |
| [Bilingual anatomy](https://github.com/csinga/bilingual-anatomy) | Explore 39 structures in English and French and follow a guided sequence |
| [EyeView](https://github.com/csinga/eyeview-optics) | Watch the anatomy tour and change the focal length in an optical model |
| [Little Lessons](https://github.com/csinga/early-learning-animations) | Try 35 animated cards on letters, preschool routines, school buses and street awareness |
| [Map Notes](https://github.com/csinga/map-notes-practice) | Practice Git branches, validation and review with GeoJSON |

</details>

## Technical background

I work with Python, SQL, PostGIS, GDAL, QGIS, ArcGIS Pro and Google Earth Engine for spatial analysis. My machine learning projects use scikit-learn, TensorFlow and Keras. I build applications and dashboards with FastAPI, JavaScript, Swift, Kotlin, Power BI and Tableau.

I studied Agricultural Engineering and Natural Resources at the University of Kinshasa and completed the Applied Data Science Program at MIT Professional Education in 2024. I also train analysts in satellite change detection, cartography and reproducible GIS workflows.

The contour lines above come from the [simulated elevation grid](https://github.com/csinga/kinshasa-terrain-analysis/blob/main/example.json) in my terrain project.
